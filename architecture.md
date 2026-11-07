# Architecture

GG Scale is one Go binary and one Postgres database. You do not deploy a message broker, a cache, or sidecars with it. A deployment can run on one VPS. The same binary can run on more hosts and in more regions with no code change.

This page uses the API names: "tenant" means Account Tenant, and "project" means Game Project.

The `ggscale-server` binary has three modes:

- With no command, it runs the server. The server serves the HTTP and WebSocket API, the matchmaker, the control panel, the player website, and the optional subsystems that you turn on.
- `migrate` shows or repairs the migration state (`version`, `force <n>`). It does not start the server.
- `relay` runs a standalone TURN node. It has no database and no application API. It has the TURN listener and an optional HTTP port for health, metrics, and lifecycle. See [Relay Operations](Relay-Operations).

Startup is one flat function in `cmd/ggscale-server/main.go`. It loads the config, applies migrations, and opens the database pools. Then it builds each subsystem in dependency order and gives them all to one router. There is no dependency-injection framework.

The server builds an optional subsystem only when its setting is on. When a subsystem is off, its routes do not mount. The optional subsystems are:

- The fleet manager and the server browser.
- The relay credential issuer and the embedded relay.
- The MCP endpoint (`POST /mcp`).
- The entitlement API and the billing handoff.
- The control panel and the player website.
- The read replica.

The matchmaker is different. Its queue and worker always run, because a `match_only` ticket needs no fleet. The `matchmaker` key scope controls access to matchmaking.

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
| Identity | `internal/playerauth`, `twofactor.Cipher` | Anonymous, email and password, Steam, and custom-token sign-in, with 2FA and refresh token rotation |
| Matchmaking | `matchmaker.Queue`, `sqlcgen.ClaimMatchmakerBucket` | Ticket-based matchmaking on a claim-commit pattern backed by Postgres `LISTEN/NOTIFY` |
| Sessions | `gamesession.Service` | Lifecycle for peer-to-peer or server-hosted game sessions, with heartbeats |
| Fleet | `fleet.Manager`, `fleet.Backend` | Dedicated server orchestration through Agones (Kubernetes) or a custom gRPC plugin |
| Storage | `storagelimit.LimitStore` | Per-player key-value cloud saves with ETag optimistic concurrency and size limits |
| Relay | `relay.Issuer`, `relay.Server` | TURN-REST credential issuance and a standalone P2P relay built on `pion/turn` |
| Single sign-on | `internal/sso` | Google sign-in for the player website and the control panel. See [Single Sign-On](Single-Sign-On) |
| Agent access | `internal/mcp` | MCP endpoint for coding agents, with tokens that each work for one project. See [MCP Server](MCP-Server) |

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

Each `/v1` route has only the checks that it needs:

```
API key (Bearer)     → which tenant / project is calling
  key type           → publishable (client) vs secret (server)
  key scope          → matchmaker, fleet, p2p_relay
  RBAC permission    → e.g. submit a score, verify a session
  player session     → which player, via X-Session-Token (JWT)
```

The API is a set of typed operations built with [Huma](https://huma.rocks) on a chi router. The server generates `openapi.yaml` from those operations, so the spec always matches the handlers. The Go and C# SDKs are written by hand. Their tests check them against the spec. [Using the API](api_routes#error-shape) gives the error format.

Password sign-in has a fixed limit for each IP address, because each bcrypt check uses much CPU. By default, score submission needs a secret key. This stops a publishable key in a game build from writing scores. A leaderboard can allow client submission. Then a publishable key with a player session can submit to that board.

## Postgres as the source of truth

All shared state that must be correct is in Postgres. Caches and rate limiters stay in the memory of each process. A local cache with a short TTL is accurate enough for rate limits and feature-grant lookups. Without a shared cache, there is one less dependency that can fail.

One limiter needs all hosts to agree: the per-tenant limit on realtime sockets. It uses a lease in Postgres for each deployment region. Each host admits sockets from its own memory. It uses the database only to lease or renew a block of the tenant's capacity.

## Tenant isolation

Isolation has two independent layers. If one layer has a bug, the other layer still blocks access across tenants.

1. Application middleware. Each `/v1` request has a bearer API key. The tenant middleware hashes the key and finds its tenant, and its project if the key has one. It puts these ids in the request context. Handlers read the tenant from the context. They never use a tenant id from the caller.
2. Postgres row-level security (RLS). Before a handler runs its queries, the pool opens a transaction. It sets `app.tenant_id` as a transaction-local variable. RLS policies filter each row against that value. If a query has no `WHERE tenant_id = ...`, it still returns only the caller's rows.

RLS does not apply to a table owner. The database roles make sure that RLS applies:

- An elevated migration role changes the schema and defines the policies. The server uses it one time at startup, and never for requests. In production, it comes from a separate `DB_MIGRATE_URL`.
- A least-privilege login owns no tables. Each pooled connection runs `SET ROLE ggscale_app` when it connects. A check at startup makes sure that this role owns no tenant tables.

RLS blocks all access by default, so some work needs explicit policies:

- Bootstrap policies let the middleware read an API key before it knows the tenant.
- Worker policies let the matchmaker work across tenants.
- A control-panel policy lets an operator read the tenants where they have a membership.

## Identity and authorization

There are three kinds of identity:

- A player in one project.
- A global player account. It links one person across your games. It belongs to no tenant.
- A control-panel user. This is a person with a role in a tenant.

See [Authentication and Players](Authentication-and-Players) and [Player Accounts](Player-Accounts).

An MCP token is a separate credential for coding agents. It works for one project, and it can never do more than the person who made it. See [MCP Server](MCP-Server).

A player session is a short-lived JWT, signed with an HMAC key. On each request, the server compares the token with a stored session epoch. A revoked session stops at its next request, before the JWT expires. Bans and tenant disables work the same way.

Authorization on top of tenant isolation uses Casbin. The policy is in Postgres. Each host loads it again every 10 seconds, so there is no push channel to operate.

A paid feature needs three conditions: the server switch in the environment, a grant on the tenant, and a scope on the API key. A leaked key alone cannot use paid infrastructure.

## Matchmaking and P2P

The matchmaker uses Postgres as its queue. Players create tickets. A background worker does these steps:

1. It claims a batch of the oldest tickets with a lease and a claim id. The rows stay `queued`.
2. It makes groups in memory and finds the mode of each group.
3. It changes the whole group to `matched` in one transaction.

The commit is all-or-none. If a player cancels during a claim, that player is not in a delivered roster. The other players go back to the queue.

The rows stay `queued` until the commit. If a worker stops, no tickets are lost. Its lease expires, and a sweeper takes the tickets back. The worker wakes on a `NOTIFY` after each commit, and on a fallback timer. If a notification is lost, the only effect is a short delay.

Two of the three result modes return a peer-to-peer roster. The roster names a host, which is the player who waited longest. Peers connect directly. Game traffic does not go through GG Scale. When the direct connection fails, an optional TURN relay forwards the traffic.

The API server issues relay credentials as time-limited TURN-REST tokens. A relay node checks each credential and forwards the traffic. A relay node has no database. It uses `RELAY_SHARED_SECRET` to check credentials. Each credential has a key id, so you can change the shared secret with no downtime.

The API server keeps a registry of relay nodes in Postgres. A platform admin registers and retires nodes. A periodic job probes each node. Credentials list only the nodes that pass the probe, and nodes in the client's region come first. An API server can also run an embedded relay. Credentials then also list that relay. See [Relay Operations](Relay-Operations).

The `fleet_allocation` mode and the game-server fleet are beta. See [Matchmaking](Matchmaking), [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay), and [Game Server Fleet](Game-Server-Fleet).

## Realtime delivery

Each host runs an in-process hub. The hub maps each connected player to a socket writer. When a player's socket is on a different host, the hub sends the message through Postgres `NOTIFY`, and that host delivers it. Each producer (match result, presence change, game invite) writes a durable record first. Then it tries the socket. A missing socket is normal. A client gets a missed message when it polls the durable state. The durable record is the delivery guarantee, and the socket is best-effort. Each live socket checks the session epoch and account state again on each heartbeat. This is how a ban reaches a socket that opened before the ban.

## Background jobs and shutdown

Periodic maintenance runs on [River](https://riverqueue.com), a job queue in Postgres. The periodic jobs are leader-elected, so each job runs one time for all hosts. The periodic jobs are:

- Garbage collection of expired game sessions and invites, trusted devices, connection grants, matchmaker records, password reset tokens, and realtime tickets.
- Leaderboard period resets.
- The player deletion purge.
- Relay node probes.
- Storage quota warning emails.
- Removal of tenant sign-up approvals with an expired link.

If River cannot start, the server logs the error and starts anyway. Forgot-password emails then go out from in-process goroutines, and each API server probes the relay nodes itself.

Shutdown has a fixed order. The HTTP server drains first. Then the matchmaker worker stops with its own deadline, so an allocation in progress can commit. See [Process Lifecycle](Process-Lifecycle).

The request deadline is shorter than the server's write timeout. When a request waits too long for a busy connection pool, it fails with a 503 and `Retry-After`. The server does not force the connection closed.

Reads that can be a little stale (leaderboards, friends, presence, storage) use a read pool with read-only transactions. With no replica, that pool uses the primary. Every host runs the same code in both cases.

## Control panel and player website

Two surfaces send server-rendered HTML, not JSON: the control panel for operators, and the player website for global accounts. Both use templ templates, Pico CSS, and cookie sessions. The control panel uses HTMX. The player website runs no JavaScript. Its content security policy blocks all scripts. All assets are self-hosted. There is no CDN and no inline script or style. Each surface mounts only when it is on. Both use the same database and mailer as the API.

## Self-hosting and the commercial boundary

A default deployment needs no secrets. At first start, the server generates its keys into the `server_secrets` table. These are the player-session JWT key, the email verification key, the 2FA key, and the credential encryption key. The insert is race-safe, so several hosts that start at the same time use the same key. Set your own keys in environment variables if you can. Then the keys are not in database backups.

Quotas apply only to a tenant that has enforcement on. A self-hosted tenant has no tier limits by default. Some safety limits always apply. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements).

With `ENV=production` or `ENV=prod`, the server does more config checks at startup. It does not start if one of these is missing:

- An explicit `APP_REGION`.
- A `DB_MIGRATE_URL` that is different from `DATABASE_URL`.
- `CORS_ALLOWED_ORIGINS` with no `*`.
- `CONTROL_PANEL_COOKIE_SECURE=true` and an HTTPS `CONTROL_PANEL_BASE_URL`.
- `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE`, when the control panel is on.
- `JWT_SIGNING_KEY` and `EMAIL_VERIFY_SIGNING_KEY`.
- `METRICS_AUTH_TOKEN`, unless `METRICS_AUTH_DISABLED=true`.

See [Security](Security) and [How to Self-Host GG Scale on a VPS](How-to-Self-Host-gg-scale-on-a-VPS).

Commercial billing is in a separate closed repository. The open-source build has only a declarative entitlement API. An external billing service sends the tier and features that a tenant must have. The server applies them with the same code as an operator's change request. That code updates the tier, inserts or updates the grants, writes an audit record, and emails the admins. For an upgrade link, a signed, short-lived handoff token carries a tenant id to the billing service. The matchmaker is on by default. The relay and the game-server fleet need a grant. The fleet is beta.

## Further reading

- [Core Concepts](Core-Concepts): Account Tenant, Game Project, player, and API key.
- [Configuration Reference](Configuration-Reference): the environment variables that you set most often.
- [Feature Guides](Feature-Guides): per-feature detail.
