# Leaderboards

Leaderboards rank player scores per Game Project. Clients find boards at runtime and read ranked views. Each board has a submission policy. The policy decides if the client or a trusted server submits scores. A board can reset on a calendar schedule. Each reset starts a new period, and you can read the finished periods.

All routes below need a player session (`X-Session-Token`) and the Game Project API key. You create and configure boards on the Game Project's **Leaderboards** page in the control panel.

## Find boards

```bash
curl -s http://localhost:8080/v1/leaderboards \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

The response has a `leaderboards` array. Each board has these fields:

| Field | Meaning |
| --- | --- |
| `id` | Numeric board id. Use it in every route. Do not hardcode it. |
| `name` | Display name. |
| `sort_order` | `asc` or `desc`. |
| `score_operator` | `best`, `set`, or `incr`. See [Score operators](#score-operators). |
| `client_submissions` | `true` when clients can submit with a publishable key. |
| `score_min`, `score_max` | Optional bounds for client submissions. |
| `attempt_cap` | Optional number of submissions per player per period. |
| `reset_schedule` | `none`, `daily`, `weekly`, or `monthly`. |
| `current_period`, `period_started_at`, `next_reset_at` | Period state. |
| `metadata` | A JSON object that you set in the control panel, for example icons or prize text. The server does not read it. |

## Read scores

| Route | Returns | Parameters |
| --- | --- | --- |
| `GET /v1/leaderboards/{id}/top` | The top entries. | `limit`: default 10, maximum 100. |
| `GET /v1/leaderboards/{id}/around-me` | The entries near the caller, and `self_rank`. | `radius`: default 5, maximum 50. |
| `GET /v1/leaderboards/{id}/friends` | The caller and their accepted friends. | Maximum 100 entries. |

All views return entries of the current period. Each entry has `player_id`, `score`, and `rank`. Ranks start at 0. An entry also has `display_name` when the player has one, and `metadata` when the submission had it.

In `around-me`, `self_rank` is the caller's rank. It is `-1` when the caller has no score in the current period. Then `entries` is empty.

The friends view includes accepted friends who are players in this Game Project. The view ranks them within that group. It always includes the caller when the caller has a score. An anonymous (unlinked) caller sees only their own entry.

## Submit scores

```bash
curl -s -X POST http://localhost:8080/v1/leaderboards/1/scores \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"score":1500,"metadata":{"ghost":"r-42"}}'
```

`score` is required. `metadata` is an optional JSON object, 2 KiB (2048 bytes) maximum. Every read view returns it. A success returns `201 Created`. Each board has one of two submission policies.

### Server-authoritative (default)

The API key on the request must be a secret key. A publishable key gets `403 score submission is server-authoritative on this leaderboard`. A game server can also submit for a player with no session. See [Server-Tier API](Server-Tier-API#score-submission).

### Client submissions

Turn on `client_submissions` for a board when the game has no server. The player then submits their own score with the publishable key and their session. These limits apply:

- Each player can submit 10 times per minute, with a burst of 10. More requests get `429` with `Retry-After`.
- A score below `score_min` or above `score_max` gets `422`.
- On an `incr` board, the bounds also limit the total.

The server does no other anti-cheat checks. Keep prize boards server-authoritative.

### Score operators

You set `score_operator` when you create the board. It decides what a new submission does:

| Operator | Behavior |
| --- | --- |
| `best` (default) | Keeps the better score, as set by the board's sort order. Metadata changes only when the score improves, so it always describes the record run. |
| `set` | The last submission replaces the score and the metadata. |
| `incr` | The server adds the submitted value to a running total. Metadata comes from the latest submission. |

You cannot change the operator after you create the board. You can change `sort_order` only while the board has no entries in any period. After the first score, `sort_order` is locked. A change would alter the meaning of current and old results. Create a new board when you must change one of these.

## Periods (scheduled resets)

A board with a `reset_schedule` resets at UTC calendar boundaries:

| Schedule | Reset time |
| --- | --- |
| `daily` | Every day at 00:00. |
| `weekly` | Monday at 00:00. |
| `monthly` | The 1st of the month at 00:00. |

The reset occurs a few minutes after the boundary. The server archives the finished period, adds 1 to `current_period`, and starts the board empty. It deletes no data.

| Route | Returns | Parameters |
| --- | --- | --- |
| `GET /v1/leaderboards/{id}/periods` | The current period state and the finished periods, newest first. | `limit`: default 50, maximum 200. `cursor`: the `next_cursor` from the previous page. |
| `GET /v1/leaderboards/{id}/periods/{period}/top` | The ranked entries of one period. The period can be the current one. | `limit`: default 10, maximum 100. |

### Attempt cap

A board's optional `attempt_cap` sets how many submissions each player has per period. A board with no schedule counts over its full life. A submission over the cap gets `403 attempt cap reached for this period` and changes nothing. The count goes back to 0 when the period resets. The cap applies to every submission route, including the server tier.

## Common errors

| Status | Meaning |
| --- | --- |
| `401` | The API key or the player session is missing or not valid. |
| `403 score submission is server-authoritative on this leaderboard` | A publishable key on a board without `client_submissions`. |
| `403 attempt cap reached for this period` | The player used all attempts for this period. |
| `404 leaderboard not found` | The id is unknown, the board was deleted, or the board is in another Game Project. |
| `404 period not found` | The period number is higher than the board's current period. |
| `422` | `score` is missing, the score is outside the board's bounds, or the metadata is not valid or is too large. |
| `429` | The client-submission rate limit. Wait for the `Retry-After` time. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/leaderboards/*` operations.
