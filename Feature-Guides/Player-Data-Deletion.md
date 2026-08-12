# Player Disable and Data Deletion

Player disable and player data deletion are separate lifecycle actions. Both are scoped to one Game Project: neither changes the player's global ggscale account nor their data in another Game Project.

| Action | Immediate effect | Recovery |
|---|---|---|
| Disable | Blocks sign-in and revokes every session. All player data stays intact. | An operator with player-management permission can re-enable the player. |
| Request deletion | Disables the player, revokes every session, and starts the deletion grace period. | The player or an operator can cancel before the purge runs. |
| Purge | Permanently removes the per-project player and associated data. | None. |

## Disable a player

Call `POST /v1/auth/disable` with the Game Project API key and the player's current session. A credentialed player must also re-enter their password; an anonymous player sends an empty object.

```bash
curl -i -X POST http://localhost:8080/v1/auth/disable \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"password":"<current_password>"}'
```

Success returns `204 No Content`. Every access and refresh token is invalid immediately, and further sign-in attempts fail until a Game Project operator re-enables the player. Disabling never schedules deletion.

## Request permanent deletion

Call `POST /v1/auth/delete` with the same authentication and password rules as disable.

```bash
curl -s -X POST http://localhost:8080/v1/auth/delete \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"password":"<current_password>"}'
```

Success returns the request time and the time at which the player becomes eligible for purge:

```json
{
  "delete_requested_at": "2026-08-10T22:13:25Z",
  "scheduled_purge_at": "2026-09-09T22:13:25Z"
}
```

The request immediately disables the player and revokes every session. Store or display `scheduled_purge_at` so the player knows how long cancellation remains available. A second request while deletion is pending returns `409` and does not restart the timer.

## Cancel a pending deletion

Credentialed players cancel with `POST /v1/auth/delete/cancel`. This route uses the Game Project API key plus email and password, but no `X-Session-Token`: the deletion request revoked the player's sessions and disabled normal sign-in.

```bash
curl -i -X POST http://localhost:8080/v1/auth/delete/cancel \
  -H "Authorization: Bearer <api_key>" \
  -H "Content-Type: application/json" \
  -d '{"email":"player@example.com","password":"<current_password>"}'
```

Success returns `204 No Content`. Unknown email, wrong password, and no pending deletion all return the same `404`, so the route does not reveal deletion state.

Anonymous players have no credentials for this route. They can cancel through a linked global account in the player account portal, or ask a Game Project operator to cancel the request.

Cancellation only removes the disable created by the deletion request. If an operator had already suspended the player, that suspension remains after cancellation. An ordinary re-enable action is rejected while deletion is pending; cancel the deletion first.

## Player account portal

A player with a linked global account can manage the request without going through the game client:

1. Sign in under `/v1/players/account/`.
2. Find the game under linked projects and choose **Delete data**.
3. Review the project name and grace period, then confirm.
4. Use **Cancel deletion** from the pending-deletion state if they change their mind.

The account link cannot be removed while deletion is pending, so the player does not accidentally lose this cancellation path.

## Control panel

An operator with player-management permission can open **Account Tenant → Game Project → Players → Player** and:

- disable or re-enable the player without deleting data;
- request deletion on the player's behalf;
- see the scheduled purge time; or
- cancel a pending deletion.

Requests and cancellations made through the control panel are written to the platform audit log. The eventual purge writes a `player.purge` service audit event.

## What the purge removes

After the grace period, the hourly background sweep permanently deletes the player's row and associated data in that Game Project, including sessions, presence, leaderboard entries, cloud-save storage, matchmaking tickets, game invites, and hosted or joined game-session data.

The global player account and data in other Game Projects remain. Historical audit records also remain, but references to the deleted player are cleared where required.

`scheduled_purge_at` is the eligibility time, not a promise of deletion at that exact second. The purge normally runs on the next hourly sweep. If cancellation races with the purge, one operation completes first; cancellation cannot restore data after the purge wins.

## Configure the grace period

Self-hosted deployments set `PLAYER_DELETE_GRACE_PERIOD` to a positive Go duration. The default is `720h` (30 days):

```env
PLAYER_DELETE_GRACE_PERIOD=720h
```

Changing this value affects when pending requests become eligible for the background purge. Choose a period that matches the promises and legal obligations in your own privacy policy.

[Full reference](https://automoto.github.io/ggscale-api-docs/): `POST /v1/auth/disable`, `POST /v1/auth/delete`, and `POST /v1/auth/delete/cancel`.
