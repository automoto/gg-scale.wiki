# Configuration Reference

GG Scale reads its configuration from environment variables. This page lists the
variables you set most often, with their defaults.
[`.env.example`](https://github.com/automoto/gg-scale/blob/main/.env.example)
lists every variable that the server reads. A test keeps it in sync with the code.

A variable set to an empty string counts as unset.

Some secret variables also accept a `<NAME>_FILE` form. The server reads the
value from that file, so you can mount a secret file. The tables mark each
variable that has this form with "Supports `_FILE`". When both forms are set,
`_FILE` wins. `SMTP_PASSWORD` and `RELAY_METRICS_TOKEN` do not have a `_FILE`
form.

## Core

| Variable | Default | Purpose |
|---|---|---|
| `ENV` | `dev` | Set to `production` or `prod` to turn on the production checks below. |
| `HTTP_ADDR` | `:8080` | Address the HTTP server binds. |
| `APP_REGION` | `local` | Region label for the WebSocket connection caps. Production refuses `local`. |
| `LOG_LEVEL` | `info` | Log verbosity. |
| `HTTP_REQUEST_TIMEOUT` | `15s` | Deadline for one request. After it, the server returns `503` with `Retry-After`. |

## Database

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | required | Runtime login DSN. Supports `_FILE`. |
| `DB_MIGRATE_URL` | `DATABASE_URL` outside production | DSN with owner rights for the startup migrations. Production requires it, and it must differ from `DATABASE_URL`. Supports `_FILE`. |
| `MIGRATIONS_DIR` | `/migrations` | Directory the server reads SQL migrations from at startup. |
| `DB_MAX_CONNS` / `DB_MIN_CONNS` | `25` / `2` | pgx pool bounds. `DB_MAX_CONNS` must be 4 or more, because the LISTEN connection holds one slot. `DB_MIN_CONNS` cannot be more than `DB_MAX_CONNS`. |
| `DB_MAX_CONN_LIFETIME` | `1h` | Close a pool connection after this time. |
| `DB_MAX_CONN_IDLE_TIME` | `10m` | Close an idle pool connection after this time. |
| `DB_STATEMENT_TIMEOUT` | `30s` | Statement timeout for each transaction. |
| `DB_READ_URL` | empty | Optional read-replica DSN for read-heavy `GET` requests. Empty sends all reads to the primary. Supports `_FILE`. |
| `DB_READ_MAX_CONNS` | `25` | Read pool size. Used only when `DB_READ_URL` is set. Must be 4 or more. |

## Secrets

The server keeps the secrets that it generates in the `server_secrets` table.

| Variable | Purpose |
|---|---|
| `JWT_SIGNING_KEY` | Signs player session tokens. Production requires it. Outside production, the server generates it when empty. Supports `_FILE`. |
| `EMAIL_VERIFY_SIGNING_KEY` | 32-byte hex key for verification cookies. Production requires it. Outside production, the server generates it when empty. Supports `_FILE`. |
| `TWO_FACTOR_ENC_KEY` | Optional 32-byte hex key that encrypts TOTP secrets at rest. The server generates it when empty, in every environment. Supports `_FILE`. |
| `CREDENTIAL_ENC_KEY` | Optional 32-byte hex key that encrypts stored provider credentials, for example Steam publisher keys. The server generates it when empty, in every environment. Set it to keep the key out of database backups. Supports `_FILE`. |
| `METRICS_AUTH_TOKEN` | Bearer token for `/metrics`, 32 bytes or more. The server never generates it. Production requires it unless `METRICS_AUTH_DISABLED=true`. Supports `_FILE`. |

Before you set or change `TWO_FACTOR_ENC_KEY` or `CREDENTIAL_ENC_KEY`, read
[Security](Security).

## Production checks

With `ENV=production` or `ENV=prod`, the server refuses to start when one of
these is true:

- `APP_REGION` is empty or `local`.
- `DB_MIGRATE_URL` is empty or equal to `DATABASE_URL`.
- `CORS_ALLOWED_ORIGINS` is empty or contains `*`.
- `CONTROL_PANEL_COOKIE_SECURE` is not `true`.
- `CONTROL_PANEL_BASE_URL` is empty or does not start with `https://`.
- `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE` is empty and the control panel is on.
- `JWT_SIGNING_KEY` or `EMAIL_VERIFY_SIGNING_KEY` is empty.
- `METRICS_AUTH_TOKEN` is empty and `METRICS_AUTH_DISABLED` is not `true`.
- The `DATABASE_URL` login can take the role that owns the tables.

In every environment, the server also refuses to start when:

- `RELAY_URLS` is set. See [Upgrading from `RELAY_URLS`](Relay-Operations#upgrading-from-relay_urls).
- `RELAY_PUBLIC_IP`, `RELAY_SHARED_SECRET`, or `RELAY_SHARED_SECRET_NEXT` is set and `FEATURE_P2P_RELAY_ENABLED` is not `true`.
- `RELAY_EMBEDDED_URLS` is set and `RELAY_PUBLIC_IP` is empty.
- `FLEET_BACKEND` is set and `FEATURE_FLEET_ENABLED` is not `true`.
- `ENTITLEMENT_API_TOKEN` is set and `ENTITLEMENT_API_ENABLED` is not `true`.
- Only one variable of an SSO client ID and secret pair is set.

The log names the variable.

## Control panel

| Variable | Default | Purpose |
|---|---|---|
| `CONTROL_PANEL_DISABLED` | `false` | Set to `true` to remove `/v1/control-panel`. |
| `CONTROL_PANEL_BASE_URL` | empty | External origin for links in emails and for SSO redirects. Production requires `https://`. |
| `CONTROL_PANEL_COOKIE_SECURE` | `false` | Must be `true` in production. |
| `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE` | empty | File that receives the first-run token. Production requires it. |

## Players and SSO

| Variable | Default | Purpose |
|---|---|---|
| `PLAYERS_ENABLED` | `true` | Mounts the player site at `/v1/players`, including the [player account portal](Player-Accounts). |
| `PLAYER_SSO_GOOGLE_CLIENT_ID` / `PLAYER_SSO_GOOGLE_CLIENT_SECRET` | empty | Google OAuth app for player sign-in on the account portal. The secret supports `_FILE`. |
| `CONTROL_PANEL_SSO_GOOGLE_CLIENT_ID` / `CONTROL_PANEL_SSO_GOOGLE_CLIENT_SECRET` | empty | Google OAuth app for control panel sign-in. The secret supports `_FILE`. |

Set the client ID and the secret of each pair together. An empty client ID
turns off Google sign-in for that surface. When a pair is set,
`CONTROL_PANEL_BASE_URL` must also be set. Register these redirect URLs on the
Google apps:

- `{CONTROL_PANEL_BASE_URL}/v1/players/account/sso/google/callback`
- `{CONTROL_PANEL_BASE_URL}/v1/control-panel/sso/google/callback`

For the Google setup, see
[Google's OAuth 2.0 guide](https://developers.google.com/identity/protocols/oauth2/web-server).
For the player side, see [Player Accounts](Player-Accounts).

## Email

| Variable | Default | Purpose |
|---|---|---|
| `MAIL_PROVIDER` | `smtp` | `smtp` or `noop`. |
| `SMTP_ADDR` | `localhost:1025` | SMTP server `host:port`. The default is the dev Mailpit. |
| `SMTP_USER` / `SMTP_PASSWORD` | empty | Credentials for an SMTP relay that needs authentication. No `_FILE` form. |
| `SMTP_TLS` | `starttls` | `off`, `starttls`, or `implicit`. |
| `MAIL_FROM` | `noreply@ggscale.dev` | From address on outbound mail. |

## Player lifecycle

| Variable | Default | Purpose |
|---|---|---|
| `PLAYER_DELETE_GRACE_PERIOD` | `720h` | Time that a per-Game Project player deletion stays cancellable. After it, the hourly purge can delete the data. Must be a positive Go duration. |

See [Player Disable and Data Deletion](Player-Data-Deletion) for the request,
cancellation, and purge steps.

## Network and CORS

| Variable | Default | Purpose |
|---|---|---|
| `CORS_ALLOWED_ORIGINS` | empty (`*` in dev) | Allowed browser origins, comma-separated. Production requires a value with no `*`. |
| `CORS_MAX_PROJECT_ORIGINS` | `20` | Maximum origins that one Game Project can add. |
| `TRUSTED_PROXY_HEADER` | empty | Forwarded-IP header to use behind a proxy. |
| `TRUSTED_PROXY_CIDRS` | empty | Networks that can set that header. |

Each Game Project can add its own origins on its settings page. The server
accepts an origin that `CORS_ALLOWED_ORIGINS` or any Game Project lists.

## Realtime and storage

| Variable | Default | Purpose |
|---|---|---|
| `REALTIME_MAX_PER_TENANT` | `0` | Fixed WebSocket connection cap for each Account Tenant. `0` uses the cap of the tier class. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). |
| `REALTIME_MAX_PER_PLAYER` | `4` | Maximum WebSocket connections open for one player. On one app host, a new socket closes the older one. `0` turns off this cap. |
| `STORAGE_MAX_VALUE_BYTES` | `1048576` | Default maximum size of one stored value. Per-Account Tenant and per-Game Project overrides in the control panel change it. |

## Relay (P2P TURN)

The relay is off by default. To turn it on, set `FEATURE_P2P_RELAY_ENABLED=true`
and `RELAY_SHARED_SECRET`. Each Account Tenant also needs the "P2P relay (TURN)"
grant, and the API key needs the `p2p_relay` scope. Without both, the
credentials request returns `403`. See
[P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) for clients
and [Relay Operations](Relay-Operations) for relay nodes and their settings.

| Variable | Default | Purpose |
|---|---|---|
| `FEATURE_P2P_RELAY_ENABLED` | `false` | Relay kill switch. |
| `RELAY_SHARED_SECRET` | empty | TURN-REST signing secret, 32 bytes or more. Supports `_FILE`. |
| `RELAY_SHARED_SECRET_NEXT` | empty | Second secret that the relay accepts during a rotation. Needs `RELAY_SHARED_SECRET`. Supports `_FILE`. |
| `RELAY_CRED_TTL` | `5m` | Lifetime of issued relay credentials. |
| `RELAY_REALM` | `ggscale` | TURN realm. |
| `PLATFORM_ADMIN_TOKEN` | empty | Turns on `/v1/admin/relay-nodes` to register relay nodes. 32 bytes or more. Supports `_FILE`. |
| `RELAY_PROBE_TOKEN` | empty | Bearer token that the probe sends to relay nodes. Set it to their `LIFECYCLE_READ_TOKEN` (on v0.9.73, their `LIFECYCLE_TOKEN`). Supports `_FILE`. |
| `RELAY_PUBLIC_IP` | empty | IPv4 address of the relay embedded in this server. Empty means no embedded relay. |
| `RELAY_BIND_ADDR` / `RELAY_UDP_PORT` | `0.0.0.0` / `3478` | Listener address of the embedded relay. |
| `RELAY_MIN_PORT` / `RELAY_MAX_PORT` | `0` / `0` | UDP port range for relayed media. Set both or neither. `0` / `0` uses the OS ephemeral range. |
| `RELAY_MAX_ALLOCATIONS` | `4000` | Maximum live allocations on the node. Keep it at or below the width of the port range. `0` means no limit. |
| `RELAY_PLAYER_ALLOC_PER_MIN` / `RELAY_PLAYER_ALLOC_BURST` | `6` / `20` | Allocation rate limit for one player. `0` turns it off. |
| `RELAY_ALLOW_PRIVATE_PEERS` | `false` | Lets the relay send traffic to private, loopback, and link-local peers. Use it only on a trusted network. |
| `RELAY_EMBEDDED_URLS` | empty | URIs to advertise for the embedded relay when clients reach it at another port or hostname. Needs `RELAY_PUBLIC_IP`. |
| `RELAY_STUN_URLS` | empty | Optional `stun:` or `stuns:` URIs. |

A relay node (`ggscale-server relay`) reads the same `RELAY_*` names. It also
reads `RELAY_HEALTH_ADDR`, `RELAY_METRICS_TOKEN`, and the TCP and TLS settings.
See [Relay Operations](Relay-Operations).

## Process lifecycle

The API server and relay nodes read these. See [Process Lifecycle](Process-Lifecycle).

| Variable | Default | Purpose |
|---|---|---|
| `LIFECYCLE_TOKEN` | empty | Bearer token for `/lifecycle`. It turns on drain and resume. 32 bytes or more. Supports `_FILE`. |
| `LIFECYCLE_READ_TOKEN` | empty | Read-only token for `GET /lifecycle`; never allows drain or resume. Give it to probes. 32 bytes or more, different from `LIFECYCLE_TOKEN`. Supports `_FILE`. Needs the release after v0.9.73. |
| `DRAIN_TIMEOUT` | `30s` API, `0s` relay | Maximum time that `SIGTERM` waits for work in progress. See [Container stop timeout](Process-Lifecycle#container-stop-timeout). |

## Matchmaking

Matchmaking is on by default. These settings tune the queue and the worker
recovery. The ticket fields set the size and criteria of each match. See
[Matchmaking](Matchmaking).

| Variable | Default | Purpose |
|---|---|---|
| `MATCHMAKER_RELAX_AFTER` | `30s` | After this time, a group below its maximum size can commit at a size that every member accepts. |
| `MATCHMAKER_REGION_RELAX_AFTER` | `60s` | After this time, opted-in non-fleet tickets can match across regions. `0` turns this off. |
| `MATCHMAKER_TICKET_TTL` | `10m` | A ticket that stays queued this long fails. `0` turns off expiry. |
| `MATCHMAKER_WORKER_COUNT` | `4` | Number of match buckets that the worker processes in parallel. |
| `MATCHMAKER_MAX_ATTEMPTS` | `3` | Allocation or session failures before a ticket fails with `attempts_exhausted`. |
| `MATCHMAKER_MAX_UNCLAIMED_FLEET_ALLOCS` | `3` | Unclaimed fleet results that one player can hold. `0` turns off the cap. |
| `MATCHMAKER_INTERVAL` | `5s` | Fallback scan interval. Postgres notifications wake the worker in normal operation. |
| `MATCHMAKER_CLAIM_TTL` / `MATCHMAKER_SWEEP_INTERVAL` | `60s` / `60s` | Claim lease of a worker, and how often the cleanup releases expired claims. |

## Parties

See [Parties](Parties).

| Variable | Default | Purpose |
|---|---|---|
| `PARTY_ENQUEUE_ENABLED` | `true` | Lets party leaders queue and rematch. `false` stops new party queue entries. The other party routes continue to work. |
| `PARTY_CODE_IP_MAX_FAILURES` | `100` | Wrong party codes that one source IP can send for each Game Project in one `PARTY_CODE_COOLDOWN`. |
| `PARTY_CODE_PLAYER_MAX_FAILURES` | `10` | Wrong party codes that one player can send in one `PARTY_CODE_COOLDOWN`. |
| `PARTY_CODE_COOLDOWN` | `15m` | Failure window, and the block time after a limit is reached. |

## MCP

The MCP endpoint lets coding agents use a Game Project. It is off by default.

| Variable | Default | Purpose |
|---|---|---|
| `FEATURE_MCP_ENABLED` | `false` | Mounts `POST /mcp` and adds an "MCP tokens" page to each Game Project. |
| `MCP_TOKEN_MAX_EXPIRY_DAYS` | `365` | Longest lifetime, in days, of an MCP token. |
| `MCP_TOKEN_RATE_PER_SECOND` / `MCP_TOKEN_RATE_BURST` | `5` / `20` | Request rate limit for each token. Each process counts on its own, so with N hosts the limit can be N times larger. |
| `MCP_AUTH_FAILURES_PER_MINUTE` / `MCP_AUTH_FAILURE_BURST` | `10` / `10` | Failed authentications allowed for each source IP. |
| `MCP_MAX_PROJECT_TOKENS` | `20` | Maximum active MCP tokens for each Game Project. |
| `MCP_MAX_PROJECT_API_KEYS` | `20` | The `create_api_key` tool fails when the Game Project has this many active API keys. The control panel has no such limit. |

## Fleet (beta)

The fleet is off unless `FEATURE_FLEET_ENABLED=true`. See
[Game Server Fleet](Game-Server-Fleet).

| Variable | Default | Purpose |
|---|---|---|
| `FEATURE_FLEET_ENABLED` | `false` | Fleet kill switch. |
| `FLEET_BACKEND` | empty | `agones` or `plugin:<name>`. |
| `FLEET_REGION` | `local` | Region label on allocations. |
| `FLEET_PLUGIN_DIR` | `/etc/ggscale/plugins` | Directory that the server scans for plugin binaries. |

## Quotas and entitlements

See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements).

| Variable | Default | Purpose |
|---|---|---|
| `QUOTAS_ENFORCE_NEW_TENANTS` | `false` | When `true`, new Account Tenants start with quota enforcement on. |
| `ENTITLEMENT_API_ENABLED` | `false` | Mounts the private entitlement API at `/internal/entitlements/{tenantID}` for an external billing service. |
| `ENTITLEMENT_API_TOKEN` | empty | Bearer token for the entitlement API, 32 bytes or more. When empty and the API is on, the server generates one. Supports `_FILE`. |

For the other settings, for example Agones and k3s auth, relay TLS, and
billing links, read
[`.env.example`](https://github.com/automoto/gg-scale/blob/main/.env.example).
