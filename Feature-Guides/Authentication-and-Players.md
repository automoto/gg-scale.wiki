# Authentication and Players

Authentication turns a player into a session your game can act for. A player belongs to one Game Project. The same person can also carry a global account that links their identity across your games.

## Auth methods

Every auth call needs the Game Project's API key and lives under `/v1/auth`. Sign-in, signup, verification, refresh, password-reset, and deletion-cancel calls do not need a player session. Linking, password changes, self-service deactivation, and deletion requests act on the current player and also need `X-Session-Token`.

- **Anonymous.** `POST /v1/auth/anonymous` with no body. Good for a first launch, before a player commits to a real account. This is the recommended entry point; see [Account Linking](Account-Linking).
- **Email and password.** `POST /v1/auth/signup` then `POST /v1/auth/login`. Signup returns `202` and sends a verification email; confirm it with `POST /v1/auth/verify`, or request a fresh code with `POST /v1/auth/verify/resend`.
- **Steam.** `POST /v1/auth/steam` exchanges a Steamworks session ticket for a session, with no developer backend. See [Steam Sign-In](Steam-Sign-In).
- **Custom token.** `POST /v1/auth/custom-token` exchanges a short-lived JWT your own backend signed for a ggscale session. Verification is public-key based. Use it to bridge an existing account system; see [Custom Token Sign-In](Custom-Token-Sign-In).

A successful sign-in returns an `access_token` (the session token), a `refresh_token`, and the `player_id`.

## Sessions and refresh

The `access_token` is a short-lived JWT. Send it as `X-Session-Token` on player calls. When it expires, call `POST /v1/auth/refresh` with the refresh token to get a fresh pair. `POST /v1/auth/logout` revokes a refresh token.

## Password and account lifecycle

- `POST /v1/auth/password` changes the current player's password after checking `current_password`. It revokes every refresh token; the caller's current access token keeps working until it expires.
- `POST /v1/auth/password-reset` accepts an email and always returns `202`, so it never reveals whether a player exists. When eligible, ggscale emails a code valid for 15 minutes. Complete it with `POST /v1/auth/password-reset/confirm`; success revokes every existing session and refresh token.
- `POST /v1/auth/disable` deactivates the current player and revokes every session immediately. Credentialed players must supply their password; anonymous and platform-only players can deactivate with the session alone. A Game Project admin can re-enable the player with their data intact.
- `POST /v1/auth/delete` disables the current player, revokes every session, and schedules their data in this Game Project for permanent deletion after the configured grace period. It does not affect their global account or data in other Game Projects.
- `POST /v1/auth/delete/cancel` cancels a pending deletion with email and password. It does not use a session token because the delete request already revoked every session.

See [Player Disable and Data Deletion](Player-Data-Deletion) for client examples, the player-account and control-panel flows, cancellation rules, and the purge lifecycle.

New passwords must be 8–72 characters. Code sending has a one-minute per-recipient cooldown, and repeated wrong codes are throttled with `429`.

## Example

```bash
# 1. get a session
curl -s -X POST http://localhost:8080/v1/auth/anonymous \
  -H "Authorization: Bearer <api_key>"

# 2. use the returned access_token on a player call
curl -s http://localhost:8080/v1/profile \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

## Common errors

- `401` on a player call means the session token is missing, expired, or invalid. Refresh it or sign in again.
- `401` on an auth call means the API key is wrong for this Game Project.
- `400 invalid email or code` on reset confirmation is intentionally opaque. Ask for a new code rather than revealing whether the email exists.
- `429` on verification or reset confirmation means too many attempts. Honor `Retry-After` where present and stop retrying automatically.

## Linking identities to an anonymous player

The recommended onboarding flow starts a player anonymously, then attaches real credentials later without losing any data. `POST /v1/auth/link` attaches email and password, and `POST /v1/auth/link/steam` attaches a Steam identity, both on the current session. See [Account Linking](Account-Linking).

## Global player account

A verified email links the player to a global ggscale account. That account carries the display name and friend graph across your games, while saves, scores, and the numeric `player_id` remain scoped to a Game Project. Anonymous players must link email before they can use friends; Steam sign-in supplies a stable platform identity but can also be combined with email linking.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/auth/*` operations.
