# Authentication and Players

Authentication gives your game a session for a player. Each player belongs to one Game Project. A person can also have a global player account. That account connects their players across your games.

## Auth methods

All auth calls are under `/v1/auth` and need the Game Project's API key. The key must be pinned to a Game Project. If not, the call returns `400 api key has no project pin`. Sign-in, signup, verify, refresh, password reset, and deletion cancel do not need a player session. Linking, password change, disable, and deletion requests act on the current player, so they also need `X-Session-Token`.

- `POST /v1/auth/anonymous` with no body creates a new player. Its `external_id` starts with `anon_`. Use it on first launch, then [link real credentials](Account-Linking) later. This is the recommended entry point.
- `POST /v1/auth/signup` and `POST /v1/auth/login` give email and password sign-in. Signup returns `202` and sends a verification code by email. Confirm the code with `POST /v1/auth/verify`. To get a new code, call `POST /v1/auth/verify/resend`.
- `POST /v1/auth/steam` changes a Steamworks ticket into a session. You do not need your own backend. See [Steam Sign-In](Steam-Sign-In).
- `POST /v1/auth/custom-token` changes a short-lived JWT from your own backend into a session. Use it to connect your own account system. See [Custom Token Sign-In](Custom-Token-Sign-In).

A successful sign-in returns `access_token`, `refresh_token`, `player_id`, and `expires_at`.

## Sessions and refresh

The `access_token` is a JWT. It is valid for 15 minutes. Send it as `X-Session-Token` on player calls.

The `refresh_token` is valid for 30 days. Before the access token expires, call `POST /v1/auth/refresh` with the refresh token. The call returns a new access token and a new refresh token. The old refresh token stops working.

Do not send an old refresh token again. If the server gets a refresh token that a refresh already replaced, it treats the token as stolen. It revokes all sessions of that player, and their access tokens stop working immediately. The player must sign in again. This also occurs when a client loses the refresh response and retries with the old token.

`POST /v1/auth/logout` revokes one refresh token.

## Passwords

- Passwords must be 8 to 72 bytes.
- `POST /v1/auth/password` changes the password of the current player. The body must include `current_password`. The call revokes all refresh tokens. The access token of the caller stays valid until it expires.
- `POST /v1/auth/password-reset` takes an email and always returns `202`. Thus, the response does not show if a player exists. If the player can reset, GG Scale sends a code that is valid for 15 minutes. Send the code to `POST /v1/auth/password-reset/confirm`. When this call succeeds, all sessions and refresh tokens of the player stop working.
- GG Scale sends a maximum of one code each minute to each address.

## Disable and deletion

A player can disable their player, or request deletion of their data in one Game Project. See [Player Disable and Data Deletion](Player-Data-Deletion).

## Linking identities

An anonymous player can add an email and password or a Steam identity later, and keep all data. See [Account Linking](Account-Linking).

## Global player account

When a player verifies an email, GG Scale links the player to the global player account for that email. Global accounts do not belong to one Account Tenant. The global account holds the display name and the friends list. Saves, scores, and the numeric `player_id` stay in one Game Project. A player must have a linked account to use friends and display names. Players manage their global account on the [Player Accounts](Player-Accounts) website.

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

The API key check and the player session check send plain-text bodies (`unauthorized` or `forbidden`). The other errors use the shape in [Using the API](api_routes).

| Status | Meaning | Client action |
| --- | --- | --- |
| `401 unauthorized` | The API key is missing or unknown. On a player call, the session token is missing, expired, or not valid. | Check the key. Refresh the session or sign in again. |
| `403 forbidden` | The API key is revoked, or the Account Tenant is disabled. | Use a valid key. |
| `401 invalid credentials` | The email or password is wrong. | Ask the player to try again. |
| `401 invalid refresh` | The refresh token is unknown, expired, revoked, or already used. | Sign in again. |
| `401` on Steam or custom token | The ticket or token is not valid. | Get a new ticket or token. |
| `403 email not verified` | The password is correct, but the email is not verified. | Show the verify screen. Offer `POST /v1/auth/verify/resend`. |
| `403 account banned` | The Account Tenant banned this player. | Do not retry. |
| `400 invalid email or code` | The code is wrong or expired. The text does not show if the email exists. | Ask for a new code. |
| `429 too many attempts` | The code had 5 wrong attempts and is no longer valid. On password reset, this can also be the 24-hour lock below. | Ask for a new code. |
| `429 account locked, contact support` | Email verification had 20 wrong codes in total. The account stays locked for 24 hours. | Stop. Show a support message. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/auth/*` operations.
