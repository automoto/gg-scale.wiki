# Matchmaking

Matchmaking pairs compatible players from a Game Project's queue. A ticket describes the result the player wants, acceptable roster sizes, region preference, and optional typed criteria. All calls need a Game Project-pinned API key with matchmaking access plus the player session token.

## Ticket lifecycle

Create and manage a ticket with:

```
POST   /v1/matchmaker/tickets
GET    /v1/matchmaker/tickets/{id}
DELETE /v1/matchmaker/tickets/{id}
```

A ticket moves through `queued`, `matched`, `cancelled`, or `failed`. A player can hold at most one queued ticket per Game Project, including one currently claimed by a worker. A second create returns `409` with title `ticket_already_active` and an `active_ticket_id`; cancel or keep polling that ticket.

Queued tickets expire after the operator-configured TTL (10 minutes by default). A failed response carries `failure_reason`; current values are `expired` and `attempts_exhausted`, but clients should treat this as an open enum.

## Request fields

| Field | Purpose |
| --- | --- |
| `mode` | `match_only`, `game_session`, or `fleet_allocation`. When omitted, a request with `fleet` becomes `fleet_allocation`; otherwise it becomes `match_only`. |
| `game_mode` | Hard queue partition such as `ranked-2v2` or `ctf`. Only tickets with the same value can match. |
| `region` | Preferred region for P2P modes and placement region for a fleet allocation. |
| `allow_cross_region` | For non-fleet tickets, permit widening after the configured wait. Defaults to `true`; fleet tickets cannot set it. |
| `min_count`, `max_count` | Smallest and largest roster the player accepts. `min_count` defaults to 1 and `max_count` defaults to `min_count`. A `game_session` roster cannot exceed 64. |
| `count_multiple` | Require the final roster size to be a multiple of this value, useful for teams. Defaults to 1. |
| `query` | Boolean criteria evaluated against every prospective peer's properties. Empty or `*` matches all. |
| `string_properties`, `numeric_properties` | Typed values this ticket exposes to other players' queries. |
| `attributes` | Opaque JSON passed to every matched peer in `users[]`; use it for a platform lobby id or connection hint, not matching. Maximum 4 KiB. |
| `fleet` | Fleet name, required only for `fleet_allocation`. |

The worker fills groups oldest-first. A full group commits immediately; after `MATCHMAKER_RELAX_AFTER`, a smaller group can commit when its size satisfies every member's `min_count`, `max_count`, and `count_multiple`. The longest-waiting player becomes `host_player_id` for the P2P modes.

## Property queries

String terms use `key:value`; numeric terms use `=`, `!=`, `>`, `>=`, `<`, or `<=`. Combine them with `AND`, `OR`, `NOT`, and parentheses:

```
map:arena-2 AND skill>=1400 AND skill<=1600
(input:controller OR input:any) AND NOT playlist:hardcore
```

`region` and `game_mode` are implicit read-only string properties. Custom property keys are lowercase letters, digits, and underscores; a request may carry up to 16 string and 16 numeric properties. String values are at most 128 bytes, and the query is at most 512 bytes.

Compatibility is mutual: each member's query must accept every other member's properties. A wide-open ticket therefore cannot bypass another player's strict skill or input rule.

For non-fleet modes, same-region players are preferred. After `MATCHMAKER_REGION_RELAX_AFTER` (60 seconds by default), tickets in different named regions can match only when both set `allow_cross_region: true`. An empty region is compatible with any region. Fleet allocation never widens because server placement uses the requested region.

## Result modes

- `match_only` returns `match_id`, `users`, and `host_player_id`. Exchange connection information through peer-visible `attributes` or your own signaling.
- `game_session` creates a private P2P room and returns `session_id`, `join_code`, `users`, and `host_player_id`. This is the recommended P2P path; the session host and matchmaking host are the same player.
- `fleet_allocation` provisions a dedicated server and returns `match_address` plus an optional `protocol_hint` (`tcp`, `udp`, or `tcpudp`). This mode is **beta** and requires a fleet-scoped key, the `dedicated_servers` entitlement, and a configured fleet backend.

Every roster entry includes `player_id`, region, typed properties, and that player's opaque `attributes` when supplied.

## Getting the result

A completed match arrives as a `matchmaker_matched` event over the WebSocket. If the client misses it, polling the ticket returns the same persisted match result. A dropped connection does not lose the match; reconnect and poll before creating another ticket. See [Realtime WebSocket Events](Realtime-WebSocket-Events).

## Example: skill range and teams

```bash
curl -s -X POST http://localhost:8080/v1/matchmaker/tickets \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "mode":"game_session",
    "game_mode":"ranked-2v2",
    "region":"eu-west",
    "allow_cross_region":true,
    "min_count":4,
    "max_count":4,
    "count_multiple":2,
    "query":"skill>=1400 AND skill<=1600",
    "numeric_properties":{"skill":1512},
    "string_properties":{"input":"controller"},
    "attributes":{"platform_lobby_id":"lobby-42"}
  }'
```

## Common errors

| Status | Meaning |
| --- | --- |
| `400` | Unknown mode or fleet, impossible counts, invalid query/properties, or oversized attributes. |
| `403` | Matchmaking access denied, the player is Account Tenant-banned, or fleet scope/entitlement is missing. |
| `404` | The ticket is unknown or belongs to another player. |
| `409 ticket_already_active` | Reuse or cancel the returned active ticket. |
| `409 ticket already finalised` | A matched, cancelled, or failed ticket cannot be cancelled. |
| `429` | Per-player create/cancel limit, or too many unclaimed fleet allocations; honor `Retry-After` when present. |
| `503` | Fleet mode was requested but no fleet backend is available. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/matchmaker/*` operations. See also [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) and [Game Sessions and Invites](Game-Sessions-and-Invites).
