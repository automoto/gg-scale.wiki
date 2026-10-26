# Configuration Reference

ggscale reads its configuration from environment variables. This page groups the
ones you set most often, with defaults. The complete, drift-tested list lives in
`.env.example` at the repository root, which is the source of truth; every
variable the server reads appears there.

Any secret variable also accepts a `<NAME>_FILE` form that reads the value from a
file, so you can mount a secret instead of passing it in the environment. A
variable set to an empty string counts as unset.

## Core

| Variable | Default | Purpose |
|---|---|---|
| `ENV` | `dev` | Set to `production` to require the hardening config below. |
| `HTTP_ADDR` | `:8080` | Address the HTTP server binds. |
| `APP_REGION` | `local` | Region label for realtime caps. Must be explicit in production. |
| `LOG_LEVEL` | `info` | Log verbosity. |
| `HTTP_REQUEST_TIMEOUT` | `15s` | Per-request deadline before `503` + `Retry-After`. |

## Database

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | required | App login DSN. Supports `_FILE`. |
| `DB_MIGRATE_URL` | falls back to `DATABASE_URL` outside prod | Elevated DSN for startup migrations. Required in production and must differ from `DATABASE_URL`. |
| `MIGRATIONS_DIR` | `/migrations` | Directory the server reads SQL migrations from on startup. |
| `DB_MAX_CONNS` / `DB_MIN_CONNS` | `25` / `2` | pgx pool bounds. |
| `DB_READ_URL` | empty | Optional read-replica DSN for read-heavy GETs. |

## Secrets

Outside production, an empty value here is generated into the `server_secrets`
table on first boot. In production the server requires the marked ones.

| Variable | Purpose |
|---|---|
| `JWT_SIGNING_KEY` | Signs player session tokens. Required in production. |
| `EMAIL_VERIFY_SIGNING_KEY` | 32-byte hex key for verification cookies. Required in production. |
| `TWO_FACTOR_ENC_KEY` | Optional 32-byte hex key that encrypts TOTP secrets at rest. Auto-generated when empty. |
| `CREDENTIAL_ENC_KEY` | Optional 32-byte hex key that encrypts stored provider credentials, including Steam publisher keys. Auto-generated when empty; set it to keep the key out of database backups. |
| `METRICS_AUTH_TOKEN` | Bearer token gating `/metrics` (>= 32 chars). Required in production unless `METRICS_AUTH_DISABLED=true`. |

## Control panel

| Variable | Default | Purpose |
|---|---|---|
| `CONTROL_PANEL_DISABLED` | `false` | Unmount `/v1/control-panel` when true. |
| `CONTROL_PANEL_BASE_URL` | empty | External origin for invite links. Required (`https://`) in production. |
| `CONTROL_PANEL_COOKIE_SECURE` | `false` | Must be `true` in production. |
| `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE` | empty | Writes the first-run token to a file. Required in production. |

## Email

| Variable | Default | Purpose |
|---|---|---|
| `MAIL_PROVIDER` | `smtp` | `smtp` or `noop`. |
| `SMTP_ADDR` | `localhost:1025` | SMTP server `host:port`. Default matches dev Mailpit. |
| `SMTP_USER` / `SMTP_PASSWORD` | empty | Credentials for authenticated relays. |
| `SMTP_TLS` | `starttls` | `off`, `starttls`, or `implicit`. |
| `MAIL_FROM` | `noreply@ggscale.dev` | From address on outbound mail. |

## Player lifecycle

| Variable | Default | Purpose |
|---|---|---|
| `PLAYER_DELETE_GRACE_PERIOD` | `720h` | Time a per-Game Project player deletion stays cancellable before the hourly purge sweep can permanently delete the data. Must be a positive Go duration. |

See [Player Disable and Data Deletion](Player-Data-Deletion) for the request, cancellation, and purge lifecycle.

## Network and CORS

| Variable | Default | Purpose |
|---|---|---|
| `CORS_ALLOWED_ORIGINS` | empty (`*` in dev) | Allowed origins. Required and no `*` in production. |
| `TRUSTED_PROXY_HEADER` | empty | Forwarded-IP header to honor behind a proxy. |
| `TRUSTED_PROXY_CIDRS` | empty | Networks allowed to set that header. |

## Relay (P2P TURN)

Off unless `FEATURE_P2P_RELAY_ENABLED=true` with a shared secret. See
[P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) for clients
and [Relay Operations](Relay-Operations) for relay nodes and their settings.

| Variable | Default | Purpose |
|---|---|---|
| `FEATURE_P2P_RELAY_ENABLED` | `false` | Relay kill switch. |
| `RELAY_SHARED_SECRET` | empty | TURN-REST signing secret (>= 32 bytes). Supports `_FILE`. |
| `PLATFORM_ADMIN_TOKEN` | empty | Enables `/v1/admin/relay-nodes` for registering relay nodes (>= 32 bytes). Supports `_FILE`. |
| `RELAY_PROBE_TOKEN` | empty | Bearer token the probe sends to relay nodes; set it to their `LIFECYCLE_TOKEN`. Supports `_FILE`. |
| `RELAY_EMBEDDED_URLS` | empty | URIs to advertise for the relay embedded in this server, when clients reach it at another port or hostname. |
| `RELAY_STUN_URLS` | empty | Optional `stun:`/`stuns:` URIs. |
| `RELAY_PUBLIC_IP` / `RELAY_UDP_PORT` | `` / `3478` | Relay listener address. |

`RELAY_URLS` has been removed; an API server with it set refuses to start. See
[Upgrading from `RELAY_URLS`](Relay-Operations#upgrading-from-relay_urls).

## Process lifecycle

Read by the API server and relay nodes. See [Process Lifecycle](Process-Lifecycle).

| Variable | Default | Purpose |
|---|---|---|
| `LIFECYCLE_TOKEN` | empty | Bearer token for `/lifecycle`; enables drain and resume (>= 32 bytes). Supports `_FILE`. |
| `DRAIN_TIMEOUT` | `30s` API, `0s` relay | How long `SIGTERM` waits for in-flight work. Set the container stop timeout above it. |

## Matchmaking

Matchmaking is enabled by default. These settings tune queue behavior and worker recovery; ticket fields still decide each match's size and criteria. See [Matchmaking](Matchmaking).

| Variable | Default | Purpose |
|---|---|---|
| `MATCHMAKER_RELAX_AFTER` | `30s` | Let a below-maximum group commit once it has a size every member accepts. |
| `MATCHMAKER_REGION_RELAX_AFTER` | `60s` | Let opted-in non-fleet tickets widen across regions; `0` disables widening. |
| `MATCHMAKER_TICKET_TTL` | `10m` | Fail a ticket that remains queued this long; `0` disables expiry. |
| `MATCHMAKER_WORKER_COUNT` | `4` | Number of match buckets processed in parallel. |
| `MATCHMAKER_MAX_ATTEMPTS` | `3` | Allocation/session-creation failures allowed before a ticket fails with `attempts_exhausted`. |
| `MATCHMAKER_MAX_UNCLAIMED_FLEET_ALLOCS` | `3` | Concurrent unclaimed fleet results allowed per player; `0` disables the cap. |
| `MATCHMAKER_INTERVAL` | `5s` | Fallback scan interval while Postgres notifications handle the normal hot path. |
| `MATCHMAKER_CLAIM_TTL` / `MATCHMAKER_SWEEP_INTERVAL` | `60s` / `60s` | Crashed-worker claim lease and cleanup cadence. |

## Fleet (beta)

Off unless `FEATURE_FLEET_ENABLED=true`. See [Game Server Fleet](Game-Server-Fleet).

| Variable | Default | Purpose |
|---|---|---|
| `FEATURE_FLEET_ENABLED` | `false` | Fleet kill switch. |
| `FLEET_BACKEND` | empty | `agones` or `plugin:<name>`. |
| `FLEET_REGION` | `local` | Region label on allocations. |
| `FLEET_PLUGIN_DIR` | `/etc/ggscale/plugins` | Directory scanned for plugin binaries. |

## Quotas and entitlements

| Variable | Default | Purpose |
|---|---|---|
| `QUOTAS_ENFORCE_NEW_TENANTS` | `false` | New Account Tenants start quota-enforced when true. Self-host default leaves them uncapped. |
| `ENTITLEMENT_API_ENABLED` | `false` | Mount the private entitlement API for an external billing service. |

For everything else, including connection caps, Agones and k3s auth, relay hardening, and billing link-out, read `.env.example`.
