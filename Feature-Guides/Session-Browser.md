# Session Browser

The session browser lists open, public game sessions in the caller's Game Project so a player can pick a lobby and join it; this is the classic P2P server-browser flow. It complements the matchmaker and join codes, and does not replace them. For persistent dedicated servers that stay up between matches, use the [Server Browser](Server-Browser) instead.

## Which discovery path

| Path | Use it when |
| --- | --- |
| **Session browser** (`GET /v1/game-sessions`) | The player wants to see the available lobbies and choose one by map, mode, player count, or host name. |
| **Matchmaker** (`POST /v1/matchmaker/tickets`) | The game should pick for the player: skill- or mode-based matching with no lobby list in the UI. |
| **Join code** (`GET /v1/game-session?joinCode=…`) | The player received a code out of band (voice chat, invite) and wants to join that exact session, including a private one. |

A private session (`"private": true` at creation) is never in the browser, for any caller. It stays reachable only by join code or invite, and only for the host, members, and invitees. Matchmade sessions are private, so the matchmaker's sessions never show in the browser.

## List sessions

```bash
curl -s http://localhost:8080/v1/game-sessions \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

```json
{
  "items": [
    {
      "session_id": "gs_9f86d081884c7d659a2feaa0c55ad015",
      "title_id": "my-game",
      "props": {"map": "arena-2"},
      "player_count": 3,
      "max_players": 8,
      "host_player_id": 87,
      "host_display_name": "Nova Fox",
      "created_at": "2026-01-02T15:04:05Z"
    }
  ],
  "next_cursor": ""
}
```

Join a listed session with the normal join endpoint, `POST /v1/game-session/{id}/join`, using the returned `session_id` as `{id}`. The response above contains public fields only; join codes and peer addresses are not in it, and peers become visible after the join succeeds.

### Filters and pagination

- `title_id` returns only sessions created with this `title_id`. Use it to separate game modes or playlists that share one Game Project.
- `limit` sets the page size; default 50, maximum 100.
- `cursor` is the opaque cursor from the previous page's `next_cursor`. An empty `next_cursor` means the last page. The parameters match the friends and storage list endpoints.

## What is listed

A session appears in the browser only while all of these hold:

- it is public (`"private": false`, the default) and in the `open` state,
- it has not expired (`expires_at` is in the future; member heartbeats extend it),
- it has room (`player_count < max_players`),
- at least one member sent a heartbeat in the last 30 seconds.

`player_count` counts the members seen in that same 30-second heartbeat window, the window the roster and capacity checks also use. A lobby whose members all stopped heartbeating is a ghost nobody can play in, so it drops out of the list even before it expires. Keep the host heartbeating (`POST /v1/game-session/{id}/heartbeat`) while the lobby waits for players.

A full session can still be *joined* up to `max_players`; the browser only stops listing it. A race between two players joining the last slot resolves at the join endpoint: the loser gets `409 Conflict` and should refresh the list.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/game-sessions` operation. See also [Game Sessions and Invites](Game-Sessions-and-Invites).
