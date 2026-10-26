# Cloud Saves (Object Storage)

Object storage is a per-player JSON store for saves, settings, and other small state. Each object has a string `key`, a JSON `value`, and an integer `version`. The first write sets `version` to 1. Each later write adds 1. All routes need the API key and the session token.

| Route | Purpose |
| --- | --- |
| `PUT /v1/storage/objects/{key}` | Create or replace an object. The request body is the stored value. |
| `GET /v1/storage/objects/{key}` | Read one object. |
| `DELETE /v1/storage/objects/{key}` | Delete one object. Returns `204`, also when the object does not exist. |
| `GET /v1/storage/objects` | List the caller's objects. |

## Rules and limits

| Item | Rule |
| --- | --- |
| Key | 1 to 256 printable characters. Control characters and invalid UTF-8 return `400`. |
| Value | Any valid JSON value: object, array, string, number, boolean, or `null`. |
| Value size | 1 MiB (1048576 bytes) by default. The operator sets it with `STORAGE_MAX_VALUE_BYTES`. An operator can set a lower limit for one Account Tenant or one Game Project. |
| Total storage | Each Account Tenant has a storage quota for all its objects. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). |

## List objects

`GET /v1/storage/objects` returns `items` and `next_cursor`. Each item has `key`, `version`, `updated_at`, and `size_bytes`. The list does not include values.

| Query parameter | Effect |
| --- | --- |
| `key_prefix` | Return only keys that start with this text. The key rules apply to it. |
| `limit` | Page size. Default 50, maximum 100. |
| `cursor` | The `next_cursor` value from the previous page. An empty `next_cursor` means the last page. |

## Optimistic concurrency

Send the version you last read in an `If-Match` header. The write occurs only if the stored version is still that value. If the version is different, the server returns `412 Precondition Failed`. Without `If-Match`, the write always occurs.

Do not send `If-Match` on the first write of a key. The object does not exist yet, so the server returns `412`.

## Example

```bash
curl -s -X PUT http://localhost:8080/v1/storage/objects/save-slot-1 \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>" \
  -H "If-Match: 3" \
  -H "Content-Type: application/json" \
  -d '{"level":7,"coins":420}'
```

A write or a read returns the value with its current version:

```json
{"key":"save-slot-1","value":{"level":7,"coins":420},"version":4,"updated_at":"2026-07-31T12:00:00Z"}
```

## Server-side writes

A trusted game server can read, write, and list the same objects for a player with no session token. It uses the [Server-Tier API](Server-Tier-API) routes under `/v1/server/players/{player_id}/storage/objects`. The rules, limits, and errors on this page also apply to these routes. Use them to save match state after a player disconnects. The server tier cannot delete objects. Only the player can delete an object.

## Common errors

| Status | Meaning | Client action |
| --- | --- | --- |
| `400 If-Match must be an integer version` | The `If-Match` header is not an integer. | Send the `version` number only. |
| `400` | The key is empty, too long, or has control characters, or the body is not valid JSON. | Fix the request. |
| `403 storage quota exceeded` | The write makes the Account Tenant go over its storage quota. | Delete old objects or ask the operator for more quota. |
| `404 not found` | The object does not exist. | Treat it as an empty save. |
| `412 Precondition Failed` | The stored version changed, or the object does not exist yet. | Read again, merge, and retry. |
| `413` | The value is larger than the size limit. | Make the value smaller. |

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/storage/objects` operations.
