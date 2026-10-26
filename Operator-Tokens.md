# Operator Tokens

Operator tokens are bearer tokens for the operations routes. They are separate from Game Project API keys and player sessions. Generate each one with `openssl rand -hex 32`. Every token except `RELAY_METRICS_TOKEN` also accepts a `<NAME>_FILE` variant for file-mounted secrets.

| Token | Set on | Protects | Held by | If it leaks |
|---|---|---|---|---|
| `LIFECYCLE_TOKEN` | API servers and relay nodes | That process's `/lifecycle` routes. See [Process Lifecycle](Process-Lifecycle). | Deploy tooling | The holder can drain the process or put it back into service. |
| `RELAY_PROBE_TOKEN` | API servers | Nothing on the API server. The relay probe sends it to every registered node's `GET /lifecycle`, so it must equal the relay nodes' `LIFECYCLE_TOKEN`. Unset, the probe sends no header, which works only for nodes without a `LIFECYCLE_TOKEN`. | API servers and deploy tooling | Relay nodes can be drained or resumed. |
| `PLATFORM_ADMIN_TOKEN` | API servers | `/v1/admin/*`, which registers, lists and retires relay nodes. See [Relay Operations](Relay-Operations). | Operators who deploy relay nodes | The holder can change which relays clients are sent to and make the API servers probe loopback or private addresses of their choice. By registering a URL they control, they also receive `RELAY_PROBE_TOKEN`. |
| `METRICS_AUTH_TOKEN` | API servers | `/metrics`. Required in production unless `METRICS_AUTH_DISABLED=true`. | Prometheus | Operational metrics are exposed. |
| `RELAY_METRICS_TOKEN` | Relay nodes | The relay's `/metrics`. Optional; unset leaves it open. | Prometheus | Relay metrics are exposed. |
| `ENTITLEMENT_API_TOKEN` | API servers, optional | `/internal/entitlements`, mounted only with `ENTITLEMENT_API_ENABLED=true`. Unset, the server generates one and stores it in the database. | The billing service | The holder can change any tenant's tier and features. A generated token is also in database backups. |

You never set the control panel bootstrap token: the server generates it on a fresh install for the first sign-up. `RELAY_SHARED_SECRET` is a signing key that API servers and relay nodes share for TURN credentials, not a bearer token.

## Give relay nodes their own token

The probe sends `RELAY_PROBE_TOKEN` to every `lifecycle_url` a platform admin registers, often over plain `http` on a private network, so assume relay hosts and platform admins hold it. Give the relay nodes a `LIFECYCLE_TOKEN` that differs from the API servers' own, and set `RELAY_PROBE_TOKEN` to the relay value. A leaked relay token then lets someone drain relays and nothing more, and an admin can already take a relay out of service by retiring it. An API server logs a warning at startup when `RELAY_PROBE_TOKEN` equals its own `LIFECYCLE_TOKEN`.

Keep `RELAY_HEALTH_ADDR` on a private network, or serve it behind TLS, so the token never crosses an untrusted network.

When `RELAY_PROBE_TOKEN` does not match a node's `LIFECYCLE_TOKEN`, the node's probes get `401` and it stops being listed. The mismatch is logged once per node across the cluster. A node accepts one token at a time, so update `RELAY_PROBE_TOKEN` on the API servers when you rotate the relay token, and expect each node to stay unlisted until both sides match.

## What a typical install sets

- Single host with the relay embedded in the API server: `METRICS_AUTH_TOKEN` in production, plus `LIFECYCLE_TOKEN` if you drain the server for deploys.
- Dedicated relay nodes: on the API servers, `PLATFORM_ADMIN_TOKEN`, their own `LIFECYCLE_TOKEN`, and `RELAY_PROBE_TOKEN` set to the relay nodes' token. On the relay nodes, a different `LIFECYCLE_TOKEN`. Add the metrics tokens your scraper uses.
