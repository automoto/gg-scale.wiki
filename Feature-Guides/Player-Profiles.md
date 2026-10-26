# Player Profiles

A profile holds the identity fields of a player in one Game Project: `email` and an optional external console id (`xuid`). Read it with `GET /v1/profile`. Change it with `PATCH /v1/profile`. Both calls need the API key and the player session token.

The display name is on the global player account, not on the profile. It shows in public player lookups, friends lists, session browser entries, and leaderboards. The profile API does not hold avatar images or free-form data. If your game needs them, store them in [Cloud Saves](Cloud-Saves).

## Read the profile

`GET /v1/profile` returns `id`, `project_id`, `external_id`, `email`, `email_verified_at`, `xuid`, `display_name`, `friend_code`, and `created_at`. GG Scale makes the friend code on the first read of the profile.

## Change the profile

```bash
curl -s -X PATCH http://localhost:8080/v1/profile \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"xuid":"2533274790000000","display_name":"Nova Fox"}'
```

Send one or more of `email`, `xuid`, and `display_name`. GG Scale checks all fields before it writes. If one field is not valid, it changes nothing.

- `display_name` is 1 to 64 characters, with no control characters. GG Scale removes spaces at the start and end. An empty value clears the name. To set a name, the player must have a linked global account. If not, the call returns `403`. See [Account Linking](Account-Linking).
- `xuid` is 1 to 64 characters, with no control characters. An empty value clears it.
- A new `email` is not verified until the player sends the code from the email to `POST /v1/auth/verify`.

The call returns `202 Accepted` when it sent a verification code to a new email. It returns `204 No Content` for all other changes.

GG Scale sends a maximum of one verification code each minute for each player. If GG Scale sent a code to the player less than one minute ago, it ignores the email change and returns `204`. The other fields in the same call still change. If the email is the same as the verified email, nothing changes.

## Common errors

| Status | Meaning |
| --- | --- |
| `400` | No field was sent, or a field is not valid. |
| `403 link a gg-scale account to set a display name` | The player has no linked global account. |
| `409 email already in use` | Another player in this Game Project has this email. |
| `409 xuid already in use` | Another player in this Game Project has this `xuid`. |

## Public player lookup

Use these routes when a roster, lobby, or activity feed needs public fields. They need a player session.

```
GET /v1/players/{id}
GET /v1/players?ids=42,87,101
```

The response contains only `id`, `display_name`, and `created_at`. It never contains the email or the external id. Both routes find only players in the same Game Project. A single lookup returns `404` for an unknown id or an id from a different Game Project. The batch route accepts a maximum of 100 ids and leaves out ids that it cannot find.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/profile` and `/v1/players*` operations.
