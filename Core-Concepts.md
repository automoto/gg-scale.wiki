# Core Concepts

This page explains the main parts of GG Scale and how they connect.

The control panel and this wiki use the names "Account Tenant" and "Game Project". The API and the data model use `tenant` and `project` in paths, field names, and identifiers.

## Account Tenant

An Account Tenant is the isolation boundary. It is usually one studio, customer, or game brand. Game Projects, API keys, per-project players, saves, and leaderboards each belong to one Account Tenant.

An Account Tenant cannot read the data of a different Account Tenant. Postgres Row-Level Security enforces this in the database. If a handler forgets a filter, the database still blocks rows from other Account Tenants.

## Game Project

A Game Project is a partition in an Account Tenant. Most studios use one Game Project for each game. Many also use one for each environment, for example `arcade-prod` and `arcade-staging`. Separate Game Projects keep live data and test data apart. All Game Projects in an Account Tenant share one place for administration and billing.

## Player

A player is one person in one Game Project. Your game signs players in through the `/v1/auth/*` routes. Your game makes these calls for the player with the Game Project's API key. Players do not use the control panel.

A global player account is different. It does not belong to an Account Tenant. A person can link one global player account to players in different Game Projects. This gives the person one identity across games. See [Player Accounts](Player-Accounts).

## API key

An API key identifies your game client or your backend to GG Scale. Each key belongs to one Account Tenant. A key can also be pinned to one Game Project. Player sign-in and most player routes need a pinned key. With a key that is not pinned, they return `400 api key has no project pin`.

GG Scale stores only a hash of the key. The control panel shows the key one time, when you create it. If a key leaks, revoke it and create a new one.

Send the key on every request:

```
Authorization: Bearer <api_key>
```

### Publishable and secret keys

- Use a publishable key in game clients. It can sign players in and call the player-session routes. It cannot call the server-tier routes. It can submit scores only to a leaderboard that allows client submission. A player can extract any value from a game build, so do not treat a publishable key as a secret.
- Use a secret key only on dedicated servers and backends. It can call the server-tier routes. Never put a secret key in a client build.

### Key scopes

A scope gives a key access to one feature. There are three scopes:

- `matchmaker`: matchmaking and parties. Every key that you create on the **API keys** page has this scope.
- `p2p_relay`: TURN relay credentials.
- `fleet`: the dedicated-server fleet and the server browser.

You add `p2p_relay` and `fleet` to a key on the **API keys** page. Two conditions must be true first. The server must have the feature on. The Account Tenant or Game Project must have a grant for it. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). Give each key only the scopes that it needs.

### MCP tokens

An MCP token (`ggm_...`) is a separate credential for coding agents. It is not an API key, and it works only on `/mcp`. See [MCP Server](MCP-Server).

## Session token

When a player signs in, GG Scale returns an `access_token`. This is the session token. It is a short-lived JWT that identifies the player. Send it with the API key on each call that acts for a player:

```
X-Session-Token: <access_token>
```

The response also has a `refresh_token`. When the access token expires, send the refresh token to `POST /v1/auth/refresh` to get a new pair. The player does not sign in again. [Authentication and Players](Authentication-and-Players) gives the token lifetimes.

## How a request fits together

```
your game ──► GG Scale HTTP API
  │
  ├─ Authorization: Bearer <api_key>    → an Account Tenant (and maybe a Game Project)
  └─ X-Session-Token: <access_token>    → a player in that Game Project
        │
        ▼
  Postgres (Row-Level Security)
  Only rows for that Account Tenant are visible.
```

The API key tells which game calls. The session token tells which player the call is for. The database blocks access across Account Tenants.

## Control panel user

A control panel user is a person who manages GG Scale, not a player. Control panel users manage Account Tenants, Game Projects, and keys. Each user has a role in an Account Tenant:

- `owner`: the person who creates the Account Tenant. An owner can do all that an admin can do, plus owner-only actions on the Account Tenant.
- `admin`: manages Game Projects, API keys, players, the team, and settings.
- `member`: can sign in, but cannot open the pages of the Account Tenant.

[Onboarding a New Game](onboarding) shows how to invite your team.
