# Process Lifecycle

The API server (`ggscale-server`) and the relay node (`ggscale-server relay`) share one lifecycle contract, so a deploy tool or load balancer can take either out of service, wait for it to empty, and put it back without a restart. Both use the same routes, JSON, environment variables and token.

| Process | Routes are served on | Alongside |
|---|---|---|
| API server | The main `HTTP_ADDR` listener, at the root (no `/v1` prefix) | `/metrics` |
| Relay node | `RELAY_HEALTH_ADDR` (off when unset) | `/healthz`, `/metrics` |

On the API server these routes share the public listener. Keep `/readyz` and `/lifecycle*` off the public edge as you do `/metrics`, for example with a reverse-proxy rule that forwards only `/v1/*`. They are not in the API reference.

## States

```
starting ──▶ active ◀──▶ draining ──▶ stopping
```

| State | Meaning |
|---|---|
| `starting` | Booting; not ready for traffic. |
| `active` | Accepts new work. |
| `draining` | Refuses new work while work in flight continues. Entered by `POST /lifecycle/drain` or `SIGTERM`. |
| `stopping` | The `SIGTERM` drain wait has ended and the process is shutting down. |

Each process keeps its state in memory only. A restarted process starts in `starting` and becomes `active` once its listeners are up, even if it was draining before.

## Routes

| Route | Auth | Behavior |
|---|---|---|
| `GET /readyz` | Open | `200` in `active`, `503` otherwise. The body is the state name. |
| `GET /lifecycle` | `LIFECYCLE_TOKEN` when set, else open | The JSON below. |
| `POST /lifecycle/drain` | `LIFECYCLE_TOKEN`, required | Moves to `draining`. A repeat returns `200` and changes nothing. |
| `POST /lifecycle/resume` | `LIFECYCLE_TOKEN`, required | Moves back to `active`. Idempotent. Returns `409` once `SIGTERM` has arrived, including during the drain wait. |
| `GET /healthz` (relay), `GET /v1/healthz` (API) | Open | Liveness: `200` in every state while the process runs. |

Both `POST` routes return the same JSON as `GET /lifecycle`.

With `LIFECYCLE_TOKEN` set, send `Authorization: Bearer <token>`; a missing or wrong token gets `401`. Without it, `GET /lifecycle` is open and the `POST` routes return `404`, so nobody can drain an unconfigured process. The token must be at least 32 bytes and supports `LIFECYCLE_TOKEN_FILE`. See [Operator Tokens](Operator-Tokens).

```json
{
  "role": "relay",
  "state": "draining",
  "commit": "abc1234",
  "started_at": "2026-10-26T10:00:00Z",
  "drain_started_at": "2026-10-26T10:30:00Z",
  "active_work": 12,
  "details": {
    "active_allocations": 12,
    "public_ip": "203.0.113.10",
    "transports": ["udp", "tcp"]
  }
}
```

`role` is `relay` or `api`. Times are UTC, and `drain_started_at` is `null` when the process is not draining. A drain is complete when `active_work` reaches `0`. `details` holds the role-specific counts in the next table.

## What counts as work

| | Relay node | API server |
|---|---|---|
| Draining refuses | New TURN Allocate requests. | New WebSocket upgrades on `/v1/ws`, with `503` and `Retry-After`. |
| Keeps working | Existing allocations: Refresh, CreatePermission, ChannelBind, and relayed data. | Open WebSockets. Plain HTTP requests are still served; the load balancer stops sending them once `/readyz` returns `503`. |
| `active_work` | Each admitted Allocate, from admission until its allocation closes. | Realtime WebSockets from admission until cleanup finishes, plus in-flight HTTP requests other than the lifecycle routes. |
| `details` | `active_allocations`, `public_ip`, `transports` | `realtime_connections`, `inflight_requests` |

The API server checks for a drain on `/v1/ws` before authentication, so a refused browser client keeps its one-time ticket and can use it on another node.

Draining does not pause River jobs or the matchmaker worker. River's queue pause is cluster-wide, and both stop cleanly during normal shutdown. The relay embedded in an API server (enabled by `RELAY_PUBLIC_IP`) is not drained either and cannot be registered as a relay node, so run dedicated relay nodes when you need to drain relays. See [Relay Operations](Relay-Operations).

## `SIGTERM`

1. The process enters `draining`: `/readyz` returns `503` and new work is refused.
2. It waits until `active_work` reaches `0` or `DRAIN_TIMEOUT` elapses. With nothing in flight, the wait ends immediately.
3. It enters `stopping`, runs its shutdown path, and exits `0`.

Between steps 2 and 3 the API server closes the remaining WebSockets with code `1001 Going Away` so clients reconnect to another node. The relay closes its remaining TURN allocations when its TURN server shuts down.

A second `SIGTERM` or `SIGINT` during the wait kills the process at once. Open sockets get no `1001` and deferred cleanup does not run.

`DRAIN_TIMEOUT` is a Go duration such as `30s` or `2m`. It defaults to `30s` on the API server and `0s` on a relay node. The relay default is `0s` because you drain a relay with `POST /lifecycle/drain` before stopping it, and TURN allocations usually outlast any short wait anyway. An undrained relay that gets `SIGTERM` closes its allocations and exits at once.

### Container stop timeout

Set the container stop timeout above `DRAIN_TIMEOUT` plus the shutdown that follows, or the runtime kills the process mid-drain or before cleanup. A relay node with `DRAIN_TIMEOUT=0s` stops within Docker's 10s default. The API server does not: after the drain wait it runs these steps in order.

| Step | Bound |
|---|---|
| Close remaining realtime sockets | 5s |
| `http.Server.Shutdown` | 10s |
| Matchmaker worker | 30s |
| River graceful stop | 10s |
| Realtime connection-cap close | 5s |
| Rate-limit store close | 10s |

That adds up to 70s after the drain, or 100s with the default `DRAIN_TIMEOUT`. The database pool and later closers have no bound, so allow about 120s:

```yaml
# docker compose
services:
  server:
    stop_grace_period: 120s
```

```yaml
# Kubernetes pod spec
terminationGracePeriodSeconds: 120
```

## Metrics

Both processes add these to their `/metrics`:

| Metric | Type | Meaning |
|---|---|---|
| `ggscale_lifecycle_state{state="..."}` | gauge | `1` for the current state, `0` for the others. |
| `ggscale_lifecycle_work_refused_total` | counter | New work refused while draining: Allocate requests on the relay, WebSocket upgrades on the API server. |

## Rolling a node

```sh
TOKEN=...                       # LIFECYCLE_TOKEN
NODE=http://10.0.0.5:9091       # relay: RELAY_HEALTH_ADDR. API: the main listener.

# 1. Drain. /readyz turns 503 and the load balancer stops routing here.
curl -fsS -X POST -H "Authorization: Bearer $TOKEN" "$NODE/lifecycle/drain"

# 2. Wait until active_work reaches 0, or give up after your own deadline.
curl -fsS -H "Authorization: Bearer $TOKEN" "$NODE/lifecycle" | jq .active_work

# 3a. Replace the node: SIGTERM finishes the drain and exits 0.
# 3b. Or put it back into service without a restart:
curl -fsS -X POST -H "Authorization: Bearer $TOKEN" "$NODE/lifecycle/resume"
```

For relay nodes, follow the [blue/green sequence](Relay-Operations#replacing-a-node-bluegreen) instead. It also takes the node out of the relay node registry so new credentials stop listing it.
