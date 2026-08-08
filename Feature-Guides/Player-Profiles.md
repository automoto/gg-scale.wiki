# Player Profiles

A profile holds the per-Game Project identity fields for a player: their `email` and an optional external console id (`xuid`). Read it with `GET /v1/profile` and change it with `PATCH /v1/profile`. Both need the API key and the player session token.

The player's display name lives on their global player account, not on the per-Game Project profile, and it appears in public player lookups, friends lists, session-browser entries, and leaderboards. Setting it requires a linked account; an empty value clears it. Avatar images and free-form metadata are not part of the profile API today. Store those in [Cloud Saves](Cloud-Saves) if your game needs them.

## Example

```bash
curl -s -X PATCH http://localhost:8080/v1/profile \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"xuid":"2533274790000000","display_name":"Nova Fox"}'
```

A read returns the profile with its `id`, `project_id`, `external_id`, `email`, verification time, `xuid`, `display_name`, `friend_code`, and `created_at`. The friend code is created automatically on the first profile read.

## Public player lookup

Use these session-authenticated routes when a roster, lobby, or activity feed needs safe public fields:

```
GET /v1/players/{id}
GET /v1/players?ids=42,87,101
```

The response contains only `id`, `display_name`, and `created_at`—never email or external identity. Both routes are Game Project-scoped. A single lookup returns `404` for an unknown or other-Game Project id; the batch route accepts up to 100 ids and simply omits misses.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/profile` and `/v1/players*` operations.
