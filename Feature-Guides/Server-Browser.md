# Server Browser (beta)

The server browser is for dedicated servers that stay up between matches. Each running server sends heartbeats to a registry. Players get the list of live servers and connect to one directly.

The server browser is part of the beta [Game Server Fleet](Game-Server-Fleet) feature. For lobbies that players host (P2P), use the [Session Browser](Session-Browser).

## Requirements

| Requirement | Without it |
| --- | --- |
| The operator sets `FEATURE_FLEET_ENABLED=true`. | The routes do not exist (`404`). |
| The Account Tenant or Game Project has the `dedicated_servers` feature grant. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). | `403`. |
| The API key has the `fleet` scope. | `403`. |
| The API key is pinned to a Game Project. | `400 api key has no project pin`. |

## For the game server

The server sends `POST /v1/fleets/heartbeat` with a secret API key. A publishable key gets `403`. A success returns `204`. The body can be 8 KiB maximum.

| Field | Required | Meaning |
| --- | --- | --- |
| `agones_name` | Yes | A unique id for this server process. |
| `fleet` | Yes | The fleet name. Clients list servers by this name. |
| `address` | Yes | The address that clients connect to, for example `203.0.113.10:7777`. |
| `max_players` | Yes | Must be more than 0. |
| `current_players` | No | 0 to `max_players`. |
| `name`, `region`, `game_mode`, `level`, `version` | No | Text that clients can show or filter on. |

Send a heartbeat about every 5 seconds. The registry removes a server 15 seconds after its last heartbeat.

## For the client

Players get the live list with `GET /v1/fleets/{fleet}/servers` and their session token. The response has a `servers` array, sorted by `name`. Each entry has `name`, `address`, `region`, `current_players`, `max_players`, `game_mode`, `level`, and `version`. To join, the client connects to `address`. No other GG Scale call is necessary.

```bash
curl -s http://localhost:8080/v1/fleets/arena/servers \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

## Limits

- Each app server process keeps its own registry in memory. With more than one app host, a heartbeat goes to one host only. A list from a different host does not show that server. For a full list, run one app host.
- A restart of the app server clears the registry. Servers show again after their next heartbeat.
- The registry groups servers by Account Tenant and fleet name, not by Game Project. Two Game Projects in the same Account Tenant that use the same fleet name share one list. Use a different fleet name in each Game Project.
- Each Account Tenant can have 1000 live servers. A heartbeat from a new server above this limit gets `429 server list limit exceeded`.

## Common errors

| Status | Meaning |
| --- | --- |
| `400` | A required field is missing, `max_players` is 0 or less, or `current_players` is outside 0 to `max_players`. |
| `403` | The key is not a secret key (heartbeat only), the key has no `fleet` scope, or the Account Tenant has no `dedicated_servers` grant. |
| `413` | The heartbeat body is larger than 8 KiB. |
| `429 server list limit exceeded` | The Account Tenant has 1000 live servers. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/fleets/heartbeat` and `/v1/fleets/{fleet}/servers` operations.
