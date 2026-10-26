# Game Sessions and Invites

A game session is a room before and during a P2P match. One player creates it and gets a 6-character `join_code`. Other players use the code to join. The session keeps the list of peers and their addresses. The recommended P2P handshake uses it to share the host's address. All routes need the API key and the session token.

## Sessions

| Route | Purpose |
| --- | --- |
| `POST /v1/game-session` | Create a session. Returns `201`. The caller becomes the host. |
| `GET /v1/game-session?joinCode=<code>` | Find a session by join code. Returns `{session_id}`. |
| `POST /v1/game-session/{id}/join` | Join a session. |
| `POST /v1/game-session/{id}/heartbeat` | Mark the caller as alive. Returns `ok` and the current `peers`. |
| `GET /v1/game-session/{id}` | Read the session and its peers. Only the host, members, and invited players can read it. |
| `DELETE /v1/game-session/{id}` | A member leaves. If the host calls it, the session ends for all players. Returns `204`. |

### Create fields

| Field | Required | Meaning |
| --- | --- | --- |
| `public_addr` | Yes | The host address: `{"ip":"203.0.113.7","port":7777}`. `port` must be 1 to 65535. |
| `max_players` | No | Default 2, maximum 64. |
| `private` | No | `true` keeps the session out of the [Session Browser](Session-Browser). Default `false`. |
| `title_id` | No | A label for the game mode or playlist. The session browser can filter on it. |
| `props` | No | A JSON object that the session browser shows, for example `{"map":"arena-2"}`. |

The join body also needs `public_addr` for the joining player. The create and join responses have `session_id`, `join_code`, `state`, `expires_at`, and `peers`. Each peer has `player_id`, `display_name` when set, and `addr`.

### Lifetime and heartbeats

- A session lives for 1 hour after it is created.
- A session that [matchmaking](Matchmaking) creates lives for 10 minutes until the first player joins. Then it gets the full hour.
- A member heartbeat extends the session to 1 hour from now when less than 30 minutes remain. So an active session stays open for the full match.
- A peer with no heartbeat for 30 seconds is not active. Send a heartbeat every 10 seconds or less.
- When the match ends, the host must call `DELETE /v1/game-session/{id}`. This frees the open-session slot immediately.

A public session can also be found in the [Session Browser](Session-Browser). Players can join it without a code. A private session accepts only the host, its members, and invited players. For all other players, a private session returns `404`.

### Errors

| Status | Meaning |
| --- | --- |
| `400` | `public_addr.port` is not 1 to 65535, `max_players` is negative or more than 64, or `joinCode` is missing. |
| `404` | The session does not exist, or the caller cannot see it. On heartbeat: the caller is not a member. |
| `409 session is full` | The session has `max_players` active peers. |
| `410 session no longer joinable` | The session ended or expired. |
| `429 session limit reached for this project` | The Game Project has too many open sessions. End old sessions with `DELETE`. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). |

## Invites

An invite sends the join code of a session to a friend.

| Route | Purpose |
| --- | --- |
| `POST /v1/invite` | Send an invite. Body: `to_email` and `session_id`. Returns `201` with `invite_id`. |
| `GET /v1/invite` | List the caller's pending invites. |
| `DELETE /v1/invite/{id}` | The sender cancels an invite, or the recipient declines it. Returns `204`. |

Rules:

- The sender and the recipient must be accepted [friends](Friends-and-Presence), with linked accounts.
- The sender must be the host or a member of the session.
- The session must be open.
- An invite expires after 5 minutes.

Each listed invite has `invite_id`, `from_email`, `session_id`, `join_code`, and `expires_at`. The recipient also gets a `game_invite` event on the [WebSocket](Realtime-WebSocket-Events). To accept, the recipient joins the session with `POST /v1/game-session/{id}/join`. An invite also lets the recipient join a private session.

| Status | Meaning |
| --- | --- |
| `403 players are not friends` | The players are not accepted friends, one has no linked account, or a block exists. |
| `403 sender is not in the session` | The sender is not the host or a member. |
| `404` | No player in this Game Project has `to_email`, or the session does not exist. On delete: the invite does not exist, or the caller is not its sender or recipient. |
| `409 session is not joinable` | The session ended or expired. |

## Signaling

Peers can exchange [WebRTC](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity) session descriptions through the session. You do not need your own signaling server.

- `POST /v1/game-session/{id}/signals` sends one signal. Returns `201` with its `id`.
- `GET /v1/game-session/{id}/signals?after_id=<id>` returns up to 64 signals for the caller, after the given id. Keep the last `id` and send it on the next poll.

| Field | Meaning |
| --- | --- |
| `to_player_id` | The recipient. It must be a different active member of the same session. |
| `negotiation_id` | Your id for one offer and answer exchange. 1 to 128 characters. |
| `kind` | `offer`, `answer`, `restart_offer`, or `restart_answer`. |
| `payload` | The session description as a string, 1 to 65536 bytes (64 KiB). The server does not read it. |

Each signal must hold a complete SDP with all ICE candidates. Trickle ICE is not supported. Wait for ICE gathering to complete before you send the offer or answer. Use `restart_offer` and `restart_answer` for an [ICE restart](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/restartIce).

Each player can send 30 signals per minute in each session. More signals get `429 signal rate limit exceeded`. A signal to or from a player who is not an active member gets `404`.

## Example

```bash
curl -s -X POST http://localhost:8080/v1/game-session \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"max_players":4,"public_addr":{"ip":"203.0.113.7","port":7777}}'
```

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/game-session/*` and `/v1/invite` operations.
