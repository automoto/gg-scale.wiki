# Relay Operations

A relay node is a dedicated host running `ggscale-server relay`. It runs only the TURN listener, with no database, HTTP API or matchmaker. The API servers issue relay credentials and the relay verifies them with the shared secret. The relay section of `.env.example` lists every setting; [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) covers the client side.

The API servers keep a registry of relay nodes. A platform admin registers and retires nodes through the admin API, a probe reads each node's `GET /lifecycle` every 10 seconds, and credentials list only nodes that are up and `active`. Adding, replacing or rolling back a node needs no API server restart.

## Minimal configuration

On each relay node:

```sh
RELAY_PUBLIC_IP=203.0.113.10        # IPv4 address clients reach
RELAY_SHARED_SECRET=...             # >= 32 bytes, same value as the API servers
RELAY_HEALTH_ADDR=:9091             # /healthz, /metrics, lifecycle routes
LIFECYCLE_TOKEN=...                 # >= 32 bytes, enables drain and resume
```

On the API servers:

```sh
PLATFORM_ADMIN_TOKEN=...            # >= 32 bytes, enables /v1/admin/relay-nodes
RELAY_PROBE_TOKEN=...               # the relay nodes' LIFECYCLE_TOKEN
```

The API servers must be able to reach `RELAY_HEALTH_ADDR`, because the probe reads `GET /lifecycle` there. Give the relay nodes a `LIFECYCLE_TOKEN` that differs from the API servers' own, since the probe sends it to every registered node. [Operator Tokens](Operator-Tokens) lists every token and what a leak exposes.

## Ports

| Port | Protocol | Setting | Default |
|---|---|---|---|
| TURN | UDP | `RELAY_UDP_PORT` | `3478` |
| TURN over TCP | TCP | `RELAY_TCP_PORT` | off |
| TURNS (TLS) | TCP | `RELAY_TLS_PORT`, with `RELAY_TLS_CERT_FILE` and `RELAY_TLS_KEY_FILE` | off |
| Relayed media | UDP | `RELAY_MIN_PORT` to `RELAY_MAX_PORT` | OS ephemeral range |
| Health, metrics, lifecycle | TCP | `RELAY_HEALTH_ADDR` | off |

Set a media port range so the firewall opens only that range, and keep `RELAY_MAX_ALLOCATIONS` at or below its width. Keep `RELAY_HEALTH_ADDR` on a private network such as a tailnet, never on the public interface.

## Health and metrics

`GET /healthz` returns `200` while the process runs, including while draining. `GET /readyz` returns `200` only while the node accepts new allocations. `GET /lifecycle` reports state, live allocations, public IP and transports as JSON; [Process Lifecycle](Process-Lifecycle) documents all three. `GET /metrics` is Prometheus, behind `RELAY_METRICS_TOKEN` when set.

| Metric | Alert on |
|---|---|
| `ggscale_relay_up` | Scrape target down. |
| `ggscale_relay_active_allocations` | Approaching `RELAY_MAX_ALLOCATIONS` or the media port range width. |
| `ggscale_relay_allocations_rejected_total` | Allocations refused by the node cap. |
| `ggscale_relay_auth_failures_total` | Credential probing, or a shared secret that differs from the API servers'. |
| `ggscale_relay_alloc_throttled_total` | One credential hitting the per-player allocation limit. |
| `ggscale_relay_peer_rejected_total` | Attempts to relay into private address space. |
| `ggscale_lifecycle_state` | A node left in `draining` after a deploy. |
| `ggscale_lifecycle_work_refused_total` | Clients still sent to a draining node. |
| `ggscale_relay_no_eligible_nodes_total` | On the API servers: credential requests refused because no node was eligible. |

## Which nodes credentials list

A node is eligible when it is registered and not retired, and its last probe, less than 30 seconds ago, got a `2xx` with `role: "relay"` and `state: "active"`.

`POST /v1/relay/credentials?region=<name>` lists the TURN URLs of every eligible node in that region (matched case-insensitively), in shuffled node order. Each node's URLs keep their registered order. If the region has no eligible node, or the client sends no region, the response lists every eligible node, and its `region` field is `""` when those nodes span regions. With no eligible node anywhere, the request fails with `503` and `Retry-After: 10`.

A node drops out after its next probe if it stops answering, answers non-`2xx`, reports another `role`, or reports `draining`. If probes stop running entirely, it drops out once its last good probe is 30 seconds old. A `401` means `RELAY_PROBE_TOKEN` does not match the node's `LIFECYCLE_TOKEN`, and the API server logs that once per node. The admin list shows why the last probe failed in `last_probe_error`, for example `timeout`, `status 503` or `unauthorized`.

The probe is the River job `relay_node_probe`. It runs on its own queue, once across the API server cluster, so slow jobs on the default queue cannot delay it. If River fails to start, each API server logs a warning and probes the nodes itself every 10 seconds.

A change on a node reaches credentials in about 15 seconds: up to 10 seconds until the next probe, up to 3 for the probe to time out, and up to 2 while each API server uses its cached eligible set. Any delay in running the probe job adds to that. To see when a change has landed, watch the node in the admin list: once its `eligible` and `last_probe_at` fields show it, wait 2 more seconds.

## Admin API

The routes exist only when `PLATFORM_ADMIN_TOKEN` is set, and they take it as a bearer token. The [API reference](https://automoto.github.io/ggscale-api-docs/) lists them under Platform Admin.

```sh
API=https://api.example.com
ADMIN=...                           # PLATFORM_ADMIN_TOKEN

# Register a node. It is listed once a probe sees it active.
curl -fsS -X POST -H "Authorization: Bearer $ADMIN" -H 'Content-Type: application/json' \
  "$API/v1/admin/relay-nodes" -d '{
    "region": "us-east",
    "turn_urls": [
      "turn:relay-2.example.com:3478?transport=udp",
      "turns:relay-2.example.com:5349?transport=tcp"
    ],
    "lifecycle_url": "http://10.0.0.6:9091/lifecycle"
  }'

# List nodes with their last probe and whether they are eligible.
curl -fsS -H "Authorization: Bearer $ADMIN" "$API/v1/admin/relay-nodes"

# Retire a node: never listed or probed again. The row is kept.
curl -fsS -X POST -H "Authorization: Bearer $ADMIN" "$API/v1/admin/relay-nodes/7/retire"
```

A region is lowercase letters, digits and dashes. Only one registered node may use a given `lifecycle_url`, though a retired node's URL can be registered again. `lifecycle_url` may point at a loopback or private address. Link-local addresses (including `169.254.169.254`), cloud metadata addresses, multicast and unspecified addresses are refused at registration and again when the probe connects, after DNS resolution. The probe ignores proxy settings and does not follow redirects.

## The relay embedded in an API server

Setting `RELAY_PUBLIC_IP` on an API server runs a TURN relay inside it, advertised as `turn:<RELAY_PUBLIC_IP>:<RELAY_UDP_PORT>?transport=udp`. If clients reach it at another port or a hostname, for example because the UDP port is published on a different host port, list the URIs to advertise in `RELAY_EMBEDDED_URLS`.

The embedded relay has no region. It is listed only when a response falls back to every eligible node, which includes the case where no registered node is eligible, and when the registry cannot be read. A single-host install therefore needs no registration.

Nothing probes the embedded relay, and it cannot be drained. Do not register it as a node: its `GET /lifecycle` reports `role: "api"`, so the probe marks it unhealthy. To stop listing it, unset `RELAY_PUBLIC_IP` on that API server.

## Replacing a node (blue/green)

A draining relay refuses new TURN Allocate requests, while the allocations it holds keep refreshing and relaying data, so calls in progress continue.

```sh
NEW=http://10.0.0.6:9091            # new node's RELAY_HEALTH_ADDR
OLD=http://10.0.0.5:9091            # old node's RELAY_HEALTH_ADDR
TOKEN=...                           # LIFECYCLE_TOKEN
```

1. Register the new node through the admin API.
2. Wait until `GET $NEW/readyz` returns `200` and the admin list shows the new node with `"eligible": true`, then 2 more seconds.
3. Drain the old node with `POST $OLD/lifecycle/drain`. Wait until the admin list shows it with `"eligible": false` and `last_lifecycle_state` `draining`, then 2 more seconds. New credentials no longer list it.
4. Wait for `.details.active_allocations` in `GET $OLD/lifecycle` to reach `0`. Credentials issued before the drain still list the old node until they expire after `RELAY_CRED_TTL`. The old node refuses new allocations from them, and the client's next credential request lists the new node.
5. Retire the old node with `POST /v1/admin/relay-nodes/<old id>/retire`, then stop it. With nothing left to drain, `SIGTERM` exits at once.

```sh
curl -fsS "$NEW/readyz"
curl -fsS -X POST -H "Authorization: Bearer $TOKEN" "$OLD/lifecycle/drain"
curl -fsS -H "Authorization: Bearer $TOKEN" "$OLD/lifecycle" | jq .details.active_allocations
```

To roll back before step 5, run `POST $OLD/lifecycle/resume` and `POST $NEW/lifecycle/drain`. Each change reaches credentials once a probe records it. Retire the new node once its `active_allocations` is `0`. After step 5, register the old node again instead of resuming it.

`DRAIN_TIMEOUT` defaults to `0s` on a relay node because this sequence drains the node before it stops. If you set a longer one, raise the container stop timeout to match; see [Process Lifecycle](Process-Lifecycle#container-stop-timeout).

## Upgrading from `RELAY_URLS`

`RELAY_URLS` has been removed, and an API server with it set refuses to start. To upgrade:

1. On the API servers, set `PLATFORM_ADMIN_TOKEN` and `RELAY_PROBE_TOKEN` and remove `RELAY_URLS`. Give each relay node a `RELAY_HEALTH_ADDR` the API servers can reach and a `LIFECYCLE_TOKEN` equal to `RELAY_PROBE_TOKEN`.
2. Deploy. Until a node is registered and probed, relay credential requests get `503` unless an API server runs an embedded relay.
3. Register every relay node that was in `RELAY_URLS`.

`RELAY_STUN_URLS` is unchanged.

## Rotating the shared secret

The relay accepts every configured secret and the API servers sign with `RELAY_SHARED_SECRET`, so you can rotate without downtime:

1. Set the new value as `RELAY_SHARED_SECRET_NEXT` on every relay node and API server.
2. Promote it to `RELAY_SHARED_SECRET` everywhere, moving the old value to `RELAY_SHARED_SECRET_NEXT`.
3. After one `RELAY_CRED_TTL`, clear `RELAY_SHARED_SECRET_NEXT`.

Credentials issued before each step stay valid until they expire.
