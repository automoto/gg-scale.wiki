# Matchmaking

Matchmaking puts compatible players from a Game Project's queue into one match. A ticket gives the result type that the player wants, the roster sizes that they accept, a region, and optional criteria. All calls need the player session token and an API key that is pinned to the Game Project. The key must have the `matchmaker` scope.

To queue a group of friends as one unit, use [Parties](Parties).

## Ticket lifecycle

```
POST   /v1/matchmaker/tickets
GET    /v1/matchmaker/tickets/{id}
DELETE /v1/matchmaker/tickets/{id}
```

A ticket has one of these states: `queued`, `matched`, `cancelled`, or `failed`. A player can have one active ticket per Game Project. A ticket that a worker is processing is also active.

A second create returns `409`. The response has `"detail":"ticket_already_active"`. The id of the active ticket is in `errors[0].value`, with `location` set to `active_ticket_id`. Cancel that ticket, or continue to poll it. See [Using the API](api_routes#error-shape) for the full error shape.

A queued ticket expires after `MATCHMAKER_TICKET_TTL` (default 10 minutes). A failed ticket has `failure_reason`. The current values are `expired` and `attempts_exhausted`. Clients must accept other values too.

Each ticket response also has `entry_id`, the id of its queue entry. A solo ticket has its own entry. The tickets of party members share one entry, and they also have `party_id`.

## Request fields

| Field | Purpose |
| --- | --- |
| `mode` | `match_only`, `game_session`, or `fleet_allocation`. If you omit it, a request with `fleet` becomes `fleet_allocation`. All other requests become `match_only`. |
| `game_mode` | A hard queue partition, for example `ranked-2v2` or `ctf`. Only tickets with the same value can match. |
| `region` | The preferred region for P2P modes. The server region for `fleet_allocation`. |
| `allow_cross_region` | For non-fleet tickets, allows other regions after a wait. Default `true`. Fleet tickets cannot set it. |
| `min_count`, `max_count` | The smallest and the largest roster that the player accepts. `min_count` defaults to 1. `max_count` defaults to `min_count`. A `game_session` roster can have 64 players maximum. |
| `count_multiple` | The roster size must be a multiple of this value. Use it for teams. Default 1. |
| `query` | Criteria that each other player's properties must match. Empty or `*` matches all. |
| `string_properties`, `numeric_properties` | Typed values that other players' queries can read. |
| `attributes` | Opaque JSON that each matched player gets in `users[]`. Use it for a platform lobby id or a connection hint. The server does not use it for matching. 4 KiB maximum. |
| `fleet` | The fleet name. Required for `fleet_allocation` only. |

The worker fills groups from the oldest ticket first. A full group commits immediately. After `MATCHMAKER_RELAX_AFTER` (default 30 seconds), a smaller group can commit. Its size must satisfy the `min_count`, `max_count`, and `count_multiple` of each member. In the P2P modes, the player who waited longest becomes `host_player_id`.

## Property queries

A string term uses `key:value`. A numeric term uses `=`, `!=`, `>`, `>=`, `<`, or `<=`. Join terms with `AND`, `OR`, `NOT`, and parentheses:

```
map:arena-2 AND skill>=1400 AND skill<=1600
(input:controller OR input:any) AND NOT playlist:hardcore
```

| Item | Rule |
| --- | --- |
| Property key | 1 to 64 characters. Lowercase letters, digits, and underscores only. A key cannot be a number, for example `123`. |
| Reserved keys | `region` and `game_mode`. Queries can read them, but you cannot set them as properties. Use the ticket fields. |
| Count | 16 string properties and 16 numeric properties maximum. |
| String value | 128 bytes maximum. |
| Query | 512 bytes maximum. |

Compatibility goes in both directions. The query of each member must accept the properties of all other members. So a ticket with no query cannot bypass the strict skill rule of a different player.

For non-fleet modes, the worker prefers players in the same region. After `MATCHMAKER_REGION_RELAX_AFTER` (default 60 seconds), tickets in different named regions can match. Both tickets must have `allow_cross_region: true`. An empty region matches all regions. A fleet allocation always stays in its region, because the server starts in the requested region.

## Result modes

- `match_only` returns `match_id`, `users`, and `host_player_id`. The players exchange connection data through `attributes` or your own signaling.
- `game_session` creates a private P2P [game session](Game-Sessions-and-Invites). It returns `session_id`, `join_code`, `users`, and `host_player_id`. Use this mode for P2P. The session host and the matchmaking host are the same player.
- `fleet_allocation` gets a dedicated server. It returns `match_address` and an optional `protocol_hint` (`tcp`, `udp`, or `tcpudp`). This mode is beta. See [Game Server Fleet](Game-Server-Fleet) for its requirements.

Each entry in `users` has `player_id`, `queue_entry_id`, `region`, the typed properties, and the player's `attributes` when set. Party members also have `party_id`.

## Get the result

The server sends a `matchmaker_matched` event over the WebSocket when the match forms. If the client misses it, a poll of the ticket returns the same result. A dropped connection does not lose the match. Connect again and poll the ticket before you create a new one. See [Realtime WebSocket Events](Realtime-WebSocket-Events).

The server address has a different name in the two paths. The WebSocket event uses `address`. The ticket poll uses `match_address`.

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

The table gives the `detail` text where the client must check it.

| Status | `detail` | Meaning |
| --- | --- | --- |
| `400` | | Unknown mode, unknown fleet, counts that no roster can satisfy, a bad query or property, or `attributes` that are too large. |
| `403` | | The key has no `matchmaker` scope, matchmaking is off for the Game Project, or the fleet scope or grant is missing. |
| `403` | `account banned` | The player is banned in this Account Tenant. |
| `404` | | The ticket is unknown or belongs to a different player. |
| `409` | `ticket_already_active` | The player has an active ticket. Use or cancel the ticket in `errors[0].value`. |
| `409` | `party_member_must_leave` | The player is in a party and cannot create a solo ticket. Queue through [Parties](Parties), or leave the party. |
| `409` | `party_ticket_requires_leader_cancel` | A member tried to cancel a party ticket. Only the party leader can cancel the party queue. |
| `409` | `ticket already finalised` | You cannot cancel a matched, cancelled, or failed ticket. |
| `429` | | Too many creates or cancels, or too many unclaimed fleet allocations. Wait for the `Retry-After` time when it is present. |
| `503` | | Fleet mode was requested, but the server has no fleet backend. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/matchmaker/*` operations. See also [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) and [Game Sessions and Invites](Game-Sessions-and-Invites).
