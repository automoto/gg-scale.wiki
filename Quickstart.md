# Quickstart

This guide starts a local GG Scale server and makes your first API call. You need Git, Make, and Docker. Docker must be running.

## 1. Clone and start

```bash
git clone https://github.com/automoto/gg-scale.git
cd gg-scale
cp .env.example .env
make up
```

`make up` stops if `.env` is missing.

`make up` starts three containers: Postgres, Mailpit, and `ggscale-server`. Mailpit catches all email. Its inbox is at http://localhost:8025. The server listens on http://localhost:8080. At first start, the server applies the database migrations and generates the secrets it needs.

## 2. Check health

```bash
curl -s localhost:8080/v1/healthz
```

The response is `{"status":"ok","version":"v1","commit":"..."}`. If the connection fails, wait a few seconds and look at `make logs`.

## 3. Create the first admin

The control panel stays locked until you claim it with a one-time bootstrap token. Print the token:

```bash
make bootstrap-token
```

1. Open http://localhost:8080/v1/control-panel/setup.
2. Paste the token. Set an email and a password for the first platform admin.
3. The control panel sends a 6-digit code to that email and opens the verify page. Open Mailpit at http://localhost:8025 and copy the code.
4. Type the code on the verify page. The code expires after 15 minutes. After the code is accepted, you are signed in.

## 4. Create an Account Tenant and a Game Project

1. Click **+ New Account Tenant**.
2. Type a name for the Account Tenant, for example your studio. Type a name for the starter Game Project, for example your game.
3. Click **Create Account Tenant**.

The control panel also shows a first API key. Do not use this key in a game client. It has no scopes, so the matchmaking routes return 403 for it.

## 5. Create a publishable key

1. Open the **API keys** page of your Account Tenant. Click **+ New API key**.
2. In **Game Project**, select your Game Project. Player sign-in needs a key that is pinned to one Game Project.
3. In **Type**, select **Publishable**. This key type is for game clients.
4. Type a name and click **Create API key**.
5. Copy the key now. The control panel shows it only one time.

Keys that you create on this page always have the `matchmaker` scope.

## 6. Make your first call

Get an anonymous player session. Use the key from step 5.

```bash
curl -s http://localhost:8080/v1/auth/anonymous \
  -X POST \
  -H "Authorization: Bearer <api_key>"
```

The response has the player session:

```json
{
  "access_token": "eyJ...",
  "refresh_token": "...",
  "player_id": 1,
  "external_id": "anon_...",
  "expires_at": "2026-08-01T00:00:00Z"
}
```

Read the player profile. Send the `access_token` in the `X-Session-Token` header:

```bash
curl -s http://localhost:8080/v1/profile \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

[Core Concepts](Core-Concepts) explains the two headers.

## Where to go next

- [Onboarding a New Game](onboarding) adds your team and connects a game client.
- [Core Concepts](Core-Concepts) explains Account Tenants, Game Projects, keys, and players.
- [Feature Guides](Feature-Guides) has one guide for each feature.

## Stop and reset

- `make down` stops the stack. Your data stays.
- `make clean` stops the stack and deletes the database volume. This removes all admins and Account Tenants. At the next `make up`, the server writes a new bootstrap token.
