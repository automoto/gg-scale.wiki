# Architecture

ggscale is a single Go binary and one Postgres database. There is no message broker, no cache tier, and no sidecars to deploy alongside it. A deployment fits on one VPS. The same binary also scales out to multiple hosts and regions without a code change.

The service is run with these features and command line options:

- `server` (default). Serves the HTTP and WebSocket API, the matchmaker, the control panel, the player website, and any optional subsystems you turn on.
- `migrate`. Inspects or repairs migration state (`version`, `force <n>`) without booting the server.
- `relay`. Runs a standalone TURN node. It has no database and no application API, just the TURN listener and an optional health and metrics endpoint.

Startup is one flat function in `cmd/ggscale-server/main.go`: load config, apply migrations, open the database pools, build every subsystem in dependency order, then hand them to one router. There is no dependency-injection framework. The whole object graph reads top to bottom in a single file.

Optional subsystems (fleet manager, relay issuer, server browser, entitlement API, billing handoff, control panel, read replica) are built only when their config flag or URL is set. When one is off, its value stays nil and its routes never mount, which keeps the running surface equal to the configuration. The matchmaker is the exception. Its queue and worker always run, because a match-only ticket needs no fleet. Access to matchmaking is gated per API key by a scope instead of a startup switch.

## Subsystem map

```mermaid
graph TD
    subgraph "API & Routing"
        A["internal/httpapi/router.go"] -- "Huma/Chi Router" --> B["v1 API"]
        A -- "Web UI" --> C["internal/controlpanel"]
        A -- "Web UI" --> D["internal/players"]
    end

    subgraph "Core Logic"
        E["matchmaker.Queue"]
        F["gamesession.Service"]
        G["fleet.Manager"]
        H["relay.Issuer"]
    end

    subgraph "Persistence & State"
        I[("PostgreSQL")]
        J["db.Pool"]
        K["sqlcgen.Querier"]
    end

    subgraph "Background Processing"
        L["river.Client"]
        M["internal/jobs"]
    end

    B --> E
    B --> F
    B --> H
    E --> G
    J --> I
    K --> J
    M --> L
    L --> J
```

## Capabilities

| Category | Code entities | What it does |
| --- | --- | --- |
| Identity | `internal/playerauth`, `twofactor.Cipher` | Anonymous, email/password, and Steam sign-in, with 2FA and refresh token rotation |
| Matchmaking | `matchmaker.Queue`, `sqlcgen.ClaimMatchmakerBucket` | Ticket-based matchmaking on a claim-commit pattern backed by Postgres `LISTEN/NOTIFY` |
| Sessions | `gamesession.Service` | Lifecycle for peer-to-peer or server-hosted game sessions, with heartbeats |
| Fleet | `fleet.Manager`, `fleet.Backend` | Dedicated server orchestration through Agones (Kubernetes) or a custom gRPC plugin |
| Storage | `storagelimit.LimitStore` | Tenant-scoped key-value cloud saves with ETag optimistic concurrency and quota enforcement |
| Relay | `relay.Issuer`, `relay.Server` | TURN-REST credential issuance and a standalone P2P relay built on `pion/turn` |

## Request flow

```mermaid
sequenceDiagram
    participant Client as Game Client / Admin
    participant Middleware as middleware.Stack
    participant Router as httpapi.Deps
    participant DB as db.Pool (Postgres)
    participant Job as river (Background)

    Client->>Middleware: Request + API Key
    Middleware->>DB: Auth & RBAC Check (internal/rbac)
    Middleware->>Router: Context with Tenant/Project
    Router->>DB: Execute sqlcgen.Querier
    Router-->>Job: Enqueue (e.g. PasswordResetEmailArgs)
    Router->>Client: JSON Response / HTML (Templ/HTMX)
```

Each `/v1` route sits under only the checks it needs:

```
API key (Bearer)     → which tenant / project is calling
  key type           → publishable (client) vs secret (server)
  key scope          → matchmaker, fleet, p2p_relay, ...
  RBAC permission    → e.g. submit a score, verify a session
  player session     → which player, via X-Session-Token (JWT)
```

The API is a set of typed operations built with [Huma](https://huma.rocks) on a chi router. `openapi.yaml` is generated in process from those operations, so it cannot drift from the handlers. The Go and C# SDKs are generated from that spec. Errors use `application/problem+json`.

Two rules exist for cost reasons rather than design symmetry. Password sign-in keeps a fixed per-IP limit, because bcrypt burns real CPU on every attempt. Score submission requires a secret key, which stops a publishable key shipped inside a game binary from writing to a leaderboard.

## Postgres as the source of truth

All shared correctness lives in Postgres. Caches and rate limiters stay process-local. A per-node cache with a short TTL converges fast enough for rate limits and feature-grant lookups, and skipping the shared cache removes a dependency and a failure mode with it.

One limiter does need cross-instance agreement: the per-tenant cap on concurrent realtime sockets. That one is a Postgres-backed lease keyed by deployment region. Sockets are admitted from process memory. The database is touched only to lease or renew a block of the tenant's capacity.

## Tenant isolation

Isolation has two independent layers. A bug in either one still blocks cross-tenant access.

1. Application middleware. Each `/v1` request carries a bearer API key. The tenant middleware hashes it, resolves it to a tenant (and optionally a project), and puts those ids in the request context. Handlers read the tenant from context. They never trust a tenant id sent by the caller.
2. Postgres row-level security. Before a handler's queries run, the pool opens a transaction and sets `app.tenant_id` as a transaction-local variable. RLS policies filter every row against that setting. A query that forgets `WHERE tenant_id = ...` still returns only the caller's rows.

RLS only holds because of the database roles, since a table owner is exempt from it:

- An elevated migration role runs schema changes and defines policies. It is used once at startup and never on the request path. In production it comes from a separate `DB_MIGRATE_URL`.
- A least-privilege login owns nothing. Every pooled connection runs `SET ROLE ggscale_app` on connect, and a boot-time check confirms the effective role is non-owning.

Fail-closed RLS means privileged and pre-tenant work needs explicit carve-outs. Bootstrap policies let the middleware read an API key before any tenant is known, worker policies let the matchmaker act across tenants, and a control-panel policy lets an operator read the tenants they hold a membership in.

## Identity and authorization

There are three kinds of identity: a player scoped to one project, a global player account that links a person's identities across your games, and a control-panel user, meaning a human operator with a role on a tenant. See [Authentication and Players](Authentication-and-Players).

Player sessions are short-lived JWTs signed with an HMAC key. Every request re-checks the token against a stored session epoch. A revoked session therefore stops working on its next request, even before the JWT expires. Bans and tenant disables take hold the same way.

Authorization above tenant isolation uses Casbin. Policy is stored in Postgres and reloaded on a short interval. Instances pick up a change within that interval, which means there is no push channel to operate.

Paid features require three conditions at once: an operator kill switch in the environment, an entitlement grant on the tenant, and a scope on the API key. One leaked key cannot draw paid infrastructure on its own.

## Matchmaking and P2P

The matchmaker treats Postgres as its queue. Players post tickets. A background worker claims a batch of the oldest tickets with a lease and a claim id while the rows stay `queued`, forms groups in memory, resolves each group's mode, then flips the whole group to `matched` in one transaction. That commit is all-or-none. A player who cancels mid-claim never lands in a delivered roster, and the survivors go back to the queue.

Crash recovery comes free with that design. Rows stay queued until commit, so a worker that dies strands nothing. Its lease expires and a sweeper reclaims the tickets. The worker wakes on a post-commit `NOTIFY` and on a fallback ticker, so a lost notification costs latency and nothing else.

Two of the three result modes hand back a peer-to-peer roster with a designated host, the group's longest-waiting player. Peers connect directly and ggscale stays out of the game's data path. When the direct connection fails, an optional TURN relay handles NAT traversal. The application tier mints credentials as standard time-limited TURN-REST tokens. The `relay` VMs only verify credentials and forward media. They hold no database and no signing secret, which is what keeps them stateless and cheap to run in each region. A key id inside each credential lets the shared secret rotate without downtime.

The `fleet_allocation` mode and the game-server fleet behind it are beta. See [Matchmaking](Matchmaking), [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay), and [Game Server Fleet](Game-Server-Fleet).

## Realtime delivery

Realtime is a single in-process hub that maps a connected player to a socket writer. There is no cross-node fan-out, because a single-binary deployment does not need one. Every producer (match result, presence change, game invite) writes a durable record first and then tries the socket. A missing socket is normal. Clients recover a missed message by polling the durable state, which puts the delivery guarantee on the persisted record and leaves the socket as best-effort. Live sockets re-check the session epoch and account state on each heartbeat, and that is how a ban reaches a socket that outlived its handshake.

## Background jobs and shutdown

Periodic maintenance runs on [River](https://riverqueue.com), a Postgres-backed job queue. Garbage collection of expired sessions, invites, trusted devices, and old matchmaker records runs as leader-elected periodic jobs, so each one runs once for the whole fleet. If River cannot start, the server logs the error and still boots. Forgot-password delivery falls back to in-process goroutines.

Shutdown is ordered. The HTTP server drains first, then the matchmaker worker is cancelled with its own deadline. That gives an allocation in flight time to finish committing before the process exits.

Two load-related details are worth knowing. The request deadline stays below the server's write timeout, so a request stuck on a saturated connection pool fails fast with a 503 and `Retry-After` rather than being force-closed. Staleness-tolerant reads (leaderboards, friends, presence, storage) route to a read pool that runs read-only transactions. With no replica configured, that pool aliases the primary, and every host runs identical code either way.

## Control panel and player website

Two surfaces are server-rendered HTML instead of JSON: the control panel for operators and the player website for global accounts. Both use templ templates and Pico CSS with cookie sessions. The control panel uses HTMX. The player website runs no JavaScript at all, and its content-security policy blocks every script. All assets are self-hosted, with no CDN and no inline script or style. Both mount only when enabled, and both share the same database and mailer as the API.

## Self-hosting and the commercial boundary

A default deployment runs with no secrets configured. Keys for player sessions, 2FA, and email verification auto-generate into a `server_secrets` table on first boot, using a race-safe insert and read-back so that several instances starting at once settle on the same key. Supplying your own keys through environment variables is recommended so it keeps it out of database backups. Quotas stay dormant unless a tenant is explicitly marked for enforcement, so a self-hoster is never capped by the tier ladder.

Hardened mode is stricter. Config validation refuses to boot with an unsafe or contradictory live-deployment posture. It requires an explicit region, a distinct migration URL, non-wildcard CORS, secure cookies, an HTTPS control-panel URL, a metrics token, and real player-JWT and email-verification keys. See [Security](Security) and [How to Self-Host gg-scale on a VPS](How-to-Self-Host-gg-scale-on-a-VPS).

Commercial billing lives in a separate closed repository. The open-source build exposes only a declarative entitlement API. An external billing service states a desired tier and feature set for a tenant, and the apply path reuses the same tier update, grant upsert, audit record, and admin email as a human operator's change request. A signed, short-lived handoff token carries a tenant id out to the billing service for an upgrade link. The relay and the game-server fleet are the two entitlement-gated features, and the fleet ships as beta.

## Further reading

- [Core Concepts](Core-Concepts): the API nouns, meaning tenant, project, player, and API key.
- [Configuration Reference](Configuration-Reference): every environment variable.
- [Feature Guides](Feature-Guides): per-feature detail.
