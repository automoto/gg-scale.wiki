# Core Concepts

ggscale has a small set of nouns. Once you see how they fit, the rest of the API reads naturally.

## Account Tenant

An Account Tenant is the isolation boundary. It usually maps to one studio, customer, or game brand. Every other record belongs to exactly one Account Tenant, including Game Projects, API keys, player accounts, saves, and leaderboards. No Account Tenant can read another Account Tenant's data. Postgres Row-Level Security enforces that in the database, underneath the application code, so a missed filter in a handler still cannot leak across Account Tenants.

The API and data model use `tenant` in field names and internal identifiers.

## Game Project

A Game Project is a partition inside an Account Tenant. Most studios run one Game Project per game, and often one per environment, for example `arcade-prod` and `arcade-staging`. Splitting Game Projects keeps live and test data apart while both roll up to a single Account Tenant for administration and billing.

The API and data model use `project` in field names and internal identifiers.

## Player

A player is one person who plays your game, identified inside a single Game Project. Players sign up, log in, and store data through the `/v1/auth/*` endpoints. Your game makes those calls on the player's behalf using the Game Project's API key, so players never touch the control panel.

A global player account can link a player's identities across several of your games, which lets one person keep a stable identity between titles.

## API key

An API key is how your game or trusted backend authenticates to ggscale. It is always scoped to an Account Tenant, and it can be pinned to a single Game Project. The key is generated once and stored as a hash, so copy it when you create it; if it is exposed or abused, revoke it and issue a new one.

Send it on every player-facing request:

```
Authorization: Bearer <api_key>
```

### Publishable and secret keys

- A **publishable** key is for game clients. It can authenticate players and use player-session routes, but it cannot call the server tier or submit scores to a server-authoritative leaderboard. Treat it as identifiable and revocable, not confidential—a player can extract anything shipped in a game binary.
- A **secret** key is for dedicated servers and developer backends. It enables trusted server-authoritative routes and must never ship in a client build.

### Key scopes

A key also carries scopes that limit what it can do, which keeps each key restricted to what it needs. A normal client key covers auth, saves, leaderboard reads, and social calls; client score submission works only on a board that explicitly opts in. Wider actions need a wider scope. Allocating a dedicated game server, for instance, needs a fleet-scoped key together with the `dedicated_servers` entitlement. Give each caller the narrowest key that covers its job.

## Session token

When a player authenticates, ggscale returns an `access_token`. This is the session token, a short-lived JWT that identifies the signed-in player. Send it alongside the API key on any call that acts for a player:

```
X-Session-Token: <access_token>
```

The auth response also carries a `refresh_token`. When the access token expires, exchange the refresh token at `POST /v1/auth/refresh` for a fresh pair instead of making the player log in again.

## How a request fits together

```
your game ──► ggscale HTTP API
  │
  ├─ Authorization: Bearer <api_key>    → an Account Tenant (and maybe a Game Project)
  └─ X-Session-Token: <access_token>    → a Player in that Account Tenant
        │
        ▼
  Postgres (Row-Level Security)
  Only rows for that Account Tenant are visible.
```

The API key answers which game is calling and the session token answers which player, while the database makes sure nothing crosses an Account Tenant boundary even when a handler forgets to filter.

## Control panel user

A control panel user is a human operator, not a player. Operators log in to the control panel to manage Account Tenants, Game Projects, and keys. Each one holds an Account Tenant membership with an `owner`, `admin`, or `member` role. Owners and admins can make changes; members have read-only access. The person who creates an Account Tenant is its owner.
