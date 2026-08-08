# Server-Tier API

The server tier is the set of `/v1/server/…` routes. A dedicated game server, or the developer's own backend, calls them with a **secret API key** alone; there is no player session token. The caller names the player it acts for by `player_id`.

Publishable keys are rejected with `403` on every `/v1/server/…` route. A publishable key ships inside the game binary, so anything it can do, a modified client can do too. Keep secret keys on machines you control.

## Server tier vs. player-session routes

| Route family | Caller | Trust model |
| --- | --- | --- |
| Player-session routes (`/v1/storage/…`, `/v1/leaderboards/…`, …) | The game client, with `X-Session-Token` | The player acts for themselves. The server trusts the session, not the client's claims about other players. |
| Server tier (`/v1/server/…`) | A game server or backend, with a secret key | The caller is trusted infrastructure. It may act for any player in its Game Project. |

Use the server tier when the write must be server-authoritative:

- A match ends and the dedicated server reports each player's score. Clients never see a score-submission credential, so they cannot forge results.
- The server checkpoints match state (inventory, progression) into a player's cloud save, even after that player has disconnected.
- A backend job reads a player's saves for support or migration tooling.

Use the player-session routes for everything a player does for themselves: their own saves from the client, leaderboard reads, friends, profile.

A typical dedicated-server flow combines both tiers:

1. The client connects to the game server and hands over its session token.
2. The server calls `POST /v1/server/player-sessions/verify` to authenticate the player and learn their `player_id`.
3. During and after the match, the server submits scores and writes saves for that `player_id`.

## Score submission

```bash
curl -s -X POST http://localhost:8080/v1/server/leaderboards/1/scores \
  -H "Authorization: Bearer <secret_api_key>" \
  -H "Content-Type: application/json" \
  -d '{"player_id":42,"score":1500,"metadata":{"ghost":"r-42"}}'
```

`201 Created` on success. The leaderboard must belong to the key's Game Project. `score` is required, and `metadata` is an optional JSON object up to 2 KiB. Operator semantics, periods, and the attempt cap all apply here too; see [Leaderboards](Leaderboards).

## Player storage

```
PUT /v1/server/players/{player_id}/storage/objects/{key}
GET /v1/server/players/{player_id}/storage/objects/{key}
GET /v1/server/players/{player_id}/storage/objects?key_prefix=save-&limit=50
```

These behave exactly like the player-session storage routes for the same objects:

- A write can carry `If-Match: <version>`; a version mismatch returns `412 Precondition Failed`. Use it so a slow server never overwrites a newer save.
- Values count against the Account Tenant storage quota, and a single value is capped by the configured maximum size (`413` when exceeded).
- Objects written here are the same objects the player reads from the client, and the other way around.

The server tier has no storage delete. Deletion stays a player-initiated action on the player-session route. See [Cloud Saves](Cloud-Saves) for the object model.

## Player remote addresses

`GET /v1/server/players/{player_id}/remote-addrs` reads the player's opaque platform connection handles, such as a Steam lobby or platform network id. It uses the same secret key and Game Project boundary as the other server-tier routes. Players manage their own list through `/v1/account/remote-addrs`; the server route is read-only.

## Common errors

| Status | Meaning | Server action |
| --- | --- | --- |
| `401` | Missing or unknown API key. | Fix the key configuration. |
| `403 forbidden` | The key is publishable, or lacks the permission. | Use the Game Project's secret key. |
| `403 player disabled` | The player disabled their own account. | Stop acting for this player. |
| `403 player banned` | The player's account is Account Tenant-banned. | Stop acting for this player. |
| `403 attempt cap reached for this period` | The board's attempt cap is spent for this player. | Do not retry until the period resets. |
| `404 player not found` | Unknown, deleted, or other-Game Project `player_id`. | Re-verify the session; check the key's Game Project. |
| `404 leaderboard not found` | Unknown or other-Game Project leaderboard id. | Check the leaderboard id. |
| `412` | `If-Match` version mismatch. | Re-read the object, merge, retry. |
| `422` | Missing `score`, or invalid or oversized `metadata`. | Fix the request body. |

The `player_id` scope is always the key's Game Project. A server can never reach a player from another Game Project or Account Tenant, even with a valid id.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/server/*` operations.
