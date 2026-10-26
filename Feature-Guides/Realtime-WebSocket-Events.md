# Realtime WebSocket Events

One WebSocket at `GET /v1/ws` carries the events that an online client needs. Examples are presence changes from friends, game invites, party changes, and match results. The server pushes each event when it occurs.

## Connect

A native client sends the API key and the session token as headers:

```
GET /v1/ws
Authorization: Bearer <api_key>
X-Session-Token: <access_token>
```

A browser cannot set headers on a [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket). Use a ticket:

1. Call `POST /v1/ws/ticket` with the normal API key and session token headers. The response is `201` with `{"ticket":"...","expires_in_seconds":30}`.
2. Open `wss://<host>/v1/ws?ticket=<ticket>` within 30 seconds.

A ticket works one time. The server checks the API key, the Account Tenant, and the player again when the ticket is used. The page origin must pass the CORS check: the server's `CORS_ALLOWED_ORIGINS` setting or the allowed origins of a Game Project.

## Frames

The server sends each event as one JSON text frame:

```json
{"type":"presence","payload":{"player_id":87,"status":"in lobby","session_id":null}}
```

`type` names the event. `payload` is a JSON object. Use `type` to select the handler. Ignore types that your client does not know, because the server can add new types.

The server ignores frames from the client. Inbound frames can be 1 MiB maximum.

## Event types

| `type` | Payload fields | Sent to | Sent when |
| --- | --- | --- | --- |
| `presence` | `player_id`, `status`, `session_id` | The sender's accepted friends in this Game Project. | A player calls `PUT /v1/presence`. See [Friends and Presence](Friends-and-Presence#presence). |
| `game_invite` | `invite_id`, `session_id`, `join_code` | The invited player. | A player calls `POST /v1/invite`. See [Game Sessions and Invites](Game-Sessions-and-Invites#invites). |
| `matchmaker_matched` | `ticket_id`, `match_id`, `mode`, `users`, and by mode: `session_id`, `join_code`, `host_player_id`, `address`, `protocol_hint` | Each player in the match. | A match forms. See [Matchmaking](Matchmaking#get-the-result). |
| `party_changed` | `party_id`, `version`, `state` | The current members, and the members that the change removed. | A party changes. See [Parties](Parties). |
| `party_invite` | `invite_id`, `party_id`, `from_player_id` | The invited player. | A player gets a party invite. See [Parties](Parties). |

In `matchmaker_matched`, the dedicated server address is in `address`. A ticket poll returns the same address in `match_address`.

The `party_changed` payload does not hold the party. Get the party with the routes on the [Parties](Parties) page.

## Delivery and recovery by polling

The server sends each event one time. It does not store events or send them again. Each event has a REST route that returns the same data:

| Event | REST fallback |
| --- | --- |
| `presence` | `GET /v1/friends` (the `presence` field). |
| `game_invite` | `GET /v1/invite` |
| `matchmaker_matched` | `GET /v1/matchmaker/tickets/{id}` |
| `party_changed`, `party_invite` | The party routes on the [Parties](Parties) page. |

After a reconnect, poll these routes one time to get the current state.

With more than one app host, the server sends `presence`, `game_invite`, and party events to players on other hosts through Postgres `NOTIFY`. A `matchmaker_matched` event goes only to players on the host that formed the match. Players on other hosts get the result when they poll the ticket.

## Connection rules

- The server sends a WebSocket ping every 30 seconds. Most WebSocket libraries answer pings automatically.
- One player gets events on one socket per app host. A new socket from the same player closes the older socket on that host.
- The server closes the socket when the session becomes invalid. Examples: the session is revoked, the player is deleted, or the Account Tenant is disabled. Get a new session token before you reconnect.
- When the server stops, it closes sockets with code `1001` (going away). Reconnect after a short delay. See [Process Lifecycle](Process-Lifecycle).

## Errors on connect

| Status | Body | Meaning |
| --- | --- | --- |
| `401` | | The API key, session token, or ticket is missing, not valid, used, or expired. |
| `503` | `too many connections for this user` | The player has `REALTIME_MAX_PER_PLAYER` sockets open (default 4). Close old sockets. |
| `503` | `too many connections` | The Account Tenant is at its connection limit. Wait for the `Retry-After` time (5 seconds). |
| `503` | `server draining` | The app host is shutting down. Wait for the `Retry-After` time and reconnect. |

These errors are `text/plain`, not `problem+json`.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/ws/ticket` operation, and the matchmaker, invite, and party routes for the polling fallbacks.
