# Account Linking

Account linking is the recommended onboarding flow: start every player anonymously, then let them attach real credentials later. The player is in the game within one call, and nothing is lost on the upgrade. The `player_id`, saves, scores, friends, and current session all stay.

```
POST /v1/auth/anonymous            play immediately
        │
        ▼  (later, from a settings or "save your progress" screen)
POST /v1/auth/link                 attach email + password    ─┐ either,
POST /v1/auth/link/steam           attach a Steam identity     ─┘ or both
```

Both link calls run on the player's current session (`X-Session-Token`) and change the calling player in place. The session keeps working, so the current device does not re-login.

## Link email and password

```bash
curl -s -X POST http://localhost:8080/v1/auth/link \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"email":"player@example.com","password":"correct-horse-battery-staple"}'
```

The call returns `202 Accepted` and emails a verification code. Confirm it with the normal verify endpoint, `POST /v1/auth/verify`, sending the same email and the code.

After verification the player signs in on any device with `POST /v1/auth/login` and gets the same player with all data. The proven email also links the player's global gg-scale account, creating one when none exists; that account is what unlocks display names (`PATCH /v1/profile`) and friends.

## Link a Steam identity

Steam sign-in must be configured for the Game Project first; see [Steam Sign-In](Steam-Sign-In). Get a ticket from `GetAuthTicketForWebApi("ggscale")`, then post it:

```bash
curl -s -X POST http://localhost:8080/v1/auth/link/steam \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"ticket":"14000000048bcd42..."}'
```

The call returns `204 No Content`, and the player's identity is now the Steam account. Every later `POST /v1/auth/steam` sign-in, on any device, resolves to this player. Linking the same Steam account again is a no-op.

## Which to offer

- **Steam builds.** Link Steam silently on first launch, once the anonymous session exists. No UI is needed, and the player becomes portable across devices right away.
- **Everything else.** Offer email linking from a "save your progress" prompt. It is also the path to display names and friends for players who arrived through custom tokens or anonymous sign-in on non-Steam platforms.
- Both can be combined: email gives the global account (names, friends), and Steam gives one-click sign-in.

## Common errors

- `409` on `POST /v1/auth/link` means the calling player already has credentials, or the email already belongs to another player in the Game Project. Nothing is modified either way.
- `409` on `POST /v1/auth/link/steam` means the Steam account already belongs to another player, or the calling player's identity cannot be replaced. Custom-token identities are owned by your backend and never change, and a player already linked to a different Steam account stays linked.
- `400` on email linking means an invalid email or a password outside 8 to 72 characters. Steam ticket failures follow the [Steam Sign-In](Steam-Sign-In) error table.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/auth/link` and `/v1/auth/link/steam` operations.
