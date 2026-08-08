# Steam Sign-In

Steam sign-in lets a game client exchange a Steamworks session ticket for a ggscale session. The server verifies the ticket with Valve, so the developer runs no backend and ships no secrets in the game build. Players get a stable identity (`steam:<steamid64>`) created on first sign-in.

## Configure the provider

In the control panel, open **Game Projects**, choose a Game Project, then open **Game Project settings** → **Steam sign-in**. Two values are required:

- **App ID** is your game's numeric Steam App ID.
- **Publisher Web API key** comes from [Steamworks publisher-key settings](https://partner.steamgames.com/doc/webapi_overview/auth#publisher-keys) (Users & Permissions → Manage Groups → your group → Create WebAPI Key). Give the group access to this App ID and the general API permission. Use a publisher key, not a personal key from steamcommunity.com.

The key is stored encrypted and is never shown again. Leave the field blank later to keep it, enter a new value to replace it, or use the disable checkbox to remove it. The endpoint returns an error until both values are set, so an unconfigured Game Project exposes nothing.

Keys are sealed with AES-256-GCM. The sealing key is auto-generated on first boot, so no setup is required. Set `CREDENTIAL_ENC_KEY` (64 hex characters) to keep the sealing key out of database backups.

## Client flow

1. Get a ticket from the Steamworks SDK. Use the Web API ticket call with the identity string `ggscale`:

   ```cpp
   SteamUser()->GetAuthTicketForWebApi("ggscale");
   // handle the GetTicketForWebApiResponse_t callback; hex-encode m_rgubTicket
   ```

2. Post the hex-encoded ticket with your Game Project API key:

   ```bash
   curl -s -X POST http://localhost:8080/v1/auth/steam \
     -H "Authorization: Bearer <api_key>" \
     -H "Content-Type: application/json" \
     -d '{"ticket":"14000000048bcd42..."}'
   ```

3. The response is the standard session shape; use it exactly like the other auth endpoints:

   ```json
   {"access_token":"eyJ...","refresh_token":"9f86...","player_id":87,"expires_at":"2026-01-02T15:04:05Z"}
   ```

Repeat sign-ins with the same Steam account resolve to the same player, with saves, scores, and friends intact.

## Common errors

| Status | Meaning | Client action |
| --- | --- | --- |
| 400 | Steam sign-in is not configured for this Game Project. | Developer fix: set App ID and key in the control panel. |
| 401 | Valve rejected the ticket (expired, wrong app, wrong identity). | Fetch a fresh ticket and retry once; do not retry the same ticket. |
| 403 | The Steam account is VAC- or publisher-banned, or the Account Tenant banned this player. | Do not retry. Show a clear message. |
| 502 | Valve was unreachable or errored. | Retry with backoff, or offer another sign-in method. |

## Notes

- **Family Sharing.** Identity keys on the *playing* account (`steamid`), not the license owner (`ownersteamid`). A friend borrowing the game gets their own player and their own saves.
- **Banned accounts.** A `vacbanned` or `publisherbanned` verdict from Valve rejects the sign-in with `403`. Per-player moderation inside your game stays separate.
- **Old ticket API.** Tickets from `GetAuthSessionTicket` (the pre-2023 call) may still verify, but Valve skips the identity binding for them. Use `GetAuthTicketForWebApi("ggscale")`.
- **Ticket lifetime.** Tickets are single-purpose and short-lived. Request one per sign-in; do not cache them.

To attach Steam to an existing anonymous player instead of signing in fresh, see [Account Linking](Account-Linking).

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/auth/steam` operation.
