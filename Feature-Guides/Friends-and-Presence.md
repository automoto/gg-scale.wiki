# Friends and Presence

The social layer covers friend relationships and online state. Friends calls sit under `/v1/friends`, and presence sits at `/v1/presence`. All of them need the API key and the session token.

Friend relationships belong to the global player account, so an anonymous player must first [link email](Account-Linking). Friend codes still appear on every player's profile, but a request succeeds only when both players have linked accounts.

## Friend codes

Every player gets a stable, eight-character `friend_code` on the first `GET /v1/profile`. A player can share it by voice or chat; lookup is case-insensitive and ignores spaces and dashes:

```bash
curl -s http://localhost:8080/v1/players/by-code/XKCD-4242 \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

The response is the target's public profile. Send the request with `POST /v1/friends/{player_id}/request`. `POST /v1/profile/friend-code` mints a replacement code and invalidates the old one immediately. Codes resolve only inside the caller's Game Project; unknown and cross-Game Project codes return `404`. A friend request to a blocked target also returns `404`, so it does not reveal the block.

## Friends

- `GET /v1/friends` lists accepted friends by default. Use `?status=pending`, `rejected`, or `blocked` for another state; `limit` and `cursor` paginate the list.
- `POST /v1/friends/{player_id}/request` sends a request; `/accept` and `/reject` answer one.
- `POST /v1/friends/{player_id}/block` and `/unblock` manage blocks.
- `DELETE /v1/friends/{player_id}` removes a friend.

A friend entry carries the other player's id and the display name from their global account.

## Presence

`PUT /v1/presence` sets a non-empty status string (up to 32 characters), optionally tied to a `session_id`. Online state and status changes are pushed only to accepted friends over the realtime WebSocket, so a client usually sets presence once and then listens. See [Realtime WebSocket Events](Realtime-WebSocket-Events).

## Example

```bash
curl -s -X PUT http://localhost:8080/v1/presence \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"status":"in lobby"}'
```

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/friends/*`, `/v1/players/by-code/*`, `/v1/profile/friend-code`, and `/v1/presence` operations.
