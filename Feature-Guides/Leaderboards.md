# Leaderboards

Leaderboards rank player scores per Game Project. Clients discover boards at runtime and read ranked views. A board's submission policy decides whether the client submits scores directly or a trusted server does. Boards can reset on a calendar schedule; each reset starts a new **period**, and the finished periods can be fetched.

All routes below use a player session (`X-Session-Token`) plus the Game Project API key, except where a secret key is called out. Boards are created and configured from the Game Project's **Leaderboards** page in the control panel.

## Discovering boards

```bash
curl -s http://localhost:8080/v1/leaderboards \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

Each board reports its numeric `id`, display `name`, `sort_order`, `score_operator`, submission policy, optional bounds and `attempt_cap`, and its schedule state (`reset_schedule`, `current_period`, `period_started_at`, `next_reset_at`). Use the returned numeric `id` in every route instead of hardcoding it. `metadata` is a developer-defined JSON object set in the control panel (icons, titles, prize text); the server never interprets it.

## Reading scores

```
GET /v1/leaderboards/{id}/top?limit=10
GET /v1/leaderboards/{id}/around-me?radius=5
GET /v1/leaderboards/{id}/friends
```

All views return entries of the **current period**, ranked 0-based, with `display_name` when the player has one and `metadata` when the submission carried one. The friends view holds the caller plus their accepted friends who are players in this Game Project, ranked within that group; the caller is always included when they have a score, and an anonymous (unlinked) caller sees only their own entry.

## Submitting scores

```bash
curl -s -X POST http://localhost:8080/v1/leaderboards/1/scores \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"score":1500,"metadata":{"ghost":"r-42"}}'
```

`score` is required. `metadata` is an optional JSON object up to 2 KiB, returned in every read view. Submission policy is per board:

- **Server-authoritative (default).** The API key must be a secret key: either the player-session route above (subject is the session), or the server-tier route `POST /v1/server/leaderboards/{id}/scores` (subject is `player_id` in the body, with no player session; see [Server-Tier API](Server-Tier-API)). Publishable keys get `403`.
- **Client submissions (opt-in per board).** For games with no server at all. The player submits their own score with the publishable key and their session. It is guarded by a per-player rate limit (10 per minute, burst 10; `429` with `Retry-After` beyond it) and the board's optional `score_min`/`score_max` bounds (`422` outside them). On an `incr` board the bounds also clamp the accumulated total. No further anti-cheat is applied; keep prize-relevant boards server-authoritative.

### Score operators

The board's `score_operator` is fixed at creation and decides what a repeat submission does:

| Operator | Behavior |
| --- | --- |
| `best` (default) | Keeps the better score per the board's sort order. Metadata updates only when the score improves, so it always describes the record run. |
| `set` | The last submission replaces score and metadata. |
| `incr` | The submitted value adds to a running total; metadata follows the latest submission. |

The operator is always fixed at creation. `sort_order` can change only while the board has no entries in any period; after the first score it is locked because changing it would reinterpret standing and historical results. Create a new board when either rule must change.

## Periods (scheduled resets)

A board with a `reset_schedule` (`daily`, `weekly`, `monthly`) resets on UTC calendar boundaries: daily at midnight, weekly on Monday 00:00, monthly on the 1st 00:00. The reset lands within a few minutes of the boundary. On reset the finished period is archived, `current_period` increments, and the board starts empty; nothing is deleted.

```
GET /v1/leaderboards/{id}/periods
GET /v1/leaderboards/{id}/periods/{period}/top?limit=10
```

The first route lists the current period's state plus finished periods, newest first (`limit`/`cursor` keyset pagination on the period number). The second reads the ranked entries of any period up to and including the current one.

### Attempt cap

A board's optional `attempt_cap` limits how many submissions each player has per period (per board lifetime when the board has no schedule). Over-cap submissions return `403 "attempt cap reached for this period"` and change nothing; the count resets when the period resets. The cap applies to every submission path, including the server tier.

## Common errors

| Status | Meaning |
| --- | --- |
| `401` | Missing or invalid API key or player session. |
| `403 forbidden` | Publishable key on a server-authoritative board. |
| `403 attempt cap reached for this period` | The player spent this period's attempts. |
| `404 leaderboard not found` | Unknown id, deleted board, or a board of another Game Project. |
| `404 period not found` | Period number above the board's current period. |
| `422` | Missing `score`, score outside the board's bounds, or invalid or oversized metadata. |
| `429` | Client-submission rate limit; honor `Retry-After`. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/leaderboards/*` operations.
