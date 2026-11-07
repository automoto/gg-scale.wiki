# Friends and Presence

This page covers friend relationships, online status, and remote addresses. Friend routes are under `/v1/friends`. Presence is at `/v1/presence`. All routes need the API key and the session token.

Friend relationships belong to the global player account. An anonymous player must [link an email](Account-Linking) before they can use friends. Every player has a friend code. A friend request succeeds only when both players have linked accounts.

## Friend codes

Each player gets a fixed 8-character `friend_code` on the first `GET /v1/profile`. A player can share it by voice or chat. The lookup ignores case, spaces, and dashes:

```bash
curl -s http://localhost:8080/v1/players/by-code/XKCD-4242 \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

The response is the public profile of the target player. Use its id in `POST /v1/friends/{player_id}/request`.

`POST /v1/profile/friend-code` makes a new code. The old code stops working immediately. A code works only in the caller's Game Project. An unknown code or a code from a different Game Project returns `404`.

## Friends

| Route | Purpose |
| --- | --- |
| `GET /v1/friends` | List friends. Default `status` is `accepted`. Other values: `pending`, `rejected`, `blocked`. `limit`: default 50, maximum 100. `cursor`: the `next_cursor` from the previous page. |
| `POST /v1/friends/{player_id}/request` | Send a request. |
| `POST /v1/friends/{player_id}/accept` | Accept a pending request from this player. |
| `POST /v1/friends/{player_id}/reject` | Reject a pending request. To end an accepted friendship, use `DELETE /v1/friends/{player_id}`. |
| `POST /v1/friends/{player_id}/block` | Block a player. |
| `POST /v1/friends/{player_id}/unblock` | Remove a block. |
| `DELETE /v1/friends/{player_id}` | Remove a friend. |

A request to a player who blocked you returns `404`. This error is the same as for an unknown player, so the block stays hidden.

Each entry in the list has these fields:

| Field | Meaning |
| --- | --- |
| `id` | The id of the friend relationship. |
| `account_id` | The other player's global account id. |
| `player_id` | The other player's id in this Game Project. It is missing when they have no player in this Game Project. |
| `status` | `pending`, `accepted`, `rejected`, or `blocked`. |
| `display_name` | The display name from their global account, when set. |
| `email` | Only for accepted friends. |
| `presence` | Only for accepted friends: `{status, session_id}`. |
| `created_at`, `updated_at` | Timestamps. |

## Presence

`PUT /v1/presence` sets the caller's status. `status` is a string of 1 to 32 characters. `session_id` is optional, for example the current [game session](Game-Sessions-and-Invites).

```bash
curl -s -X PUT http://localhost:8080/v1/presence \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"status":"in lobby"}'
```

The server stores the status with no expiry. A WebSocket connect or disconnect does not change it. Each `PUT /v1/presence` sends a `presence` event to the caller's accepted friends in this Game Project. See [Realtime WebSocket Events](Realtime-WebSocket-Events).

Set the status to a value such as `offline` before the game exits. If the game stops without this call, friends continue to see the last status.

## Remote addresses

A player can share up to 4 addresses that friends use to connect directly. Each address has a `type`:

| `type` | Value |
| --- | --- |
| `ip` | An IP address, with an optional port. The server sets `scope` to `lan` or `public`. |
| `dns` | A DNS name, with an optional port. |
| `iroh` | An [Iroh](https://www.iroh.computer/) endpoint id (64 hex characters). |

| Route | Purpose |
| --- | --- |
| `GET /v1/account/remote-addrs` | Read your own addresses. |
| `PUT /v1/account/remote-addrs` | Replace your own addresses. Body: `{"addresses":[{"type":"ip","address":"203.0.113.10:7777"}]}`. |
| `GET /v1/friends/{player_id}/remote-addrs` | Read the addresses of an accepted friend. |

A game server can read them with the [Server-Tier API](Server-Tier-API#player-remote-addresses).

## Common errors

| Status | Meaning |
| --- | --- |
| `400 cannot friend self` | The target is the caller. |
| `400` | Bad `status` value on the list, or a bad address on `PUT /v1/account/remote-addrs`. |
| `403 link a gg-scale account to use friends` | The caller has no linked account. [Link one](Account-Linking). |
| `403 forbidden` | On remote addresses: the target is not an accepted friend, or a block exists. |
| `404` | The target is unknown, has no linked account, or blocked the caller. On accept or reject: no request exists, or a block hides it. |
| `409 illegal transition` | The request is not in a state that allows this change, for example a reject of a request that is already accepted. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/friends/*`, `/v1/players/by-code/*`, `/v1/profile/friend-code`, `/v1/presence`, and `/v1/account/remote-addrs` operations.
