# Using the API

All product routes are under `/v1/`. The [API reference](https://automoto.github.io/ggscale-api-docs/) gives the path, parameters, bodies, and status codes of each route. The server generates the reference from its typed handlers, as [`openapi.yaml`](https://github.com/automoto/gg-scale/blob/main/openapi.yaml).

This page gives the rules that apply to all routes.

## Base URL

All routes start with your host and `/v1`. On the local stack, the base URL is `http://localhost:8080/v1`. On a hosted deployment, use your own host.

The `/v1` prefix sets the API version. The server is pre-1.0, so the API can still change.

## Authentication headers

Most routes need an API key, and player routes also need a session token. [Core Concepts](Core-Concepts#api-key) explains the two headers, key types, and scopes. [Authentication and Players](Authentication-and-Players) tells how a player gets a session token.

## Error shape

Most errors return `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)). This example is the response to a second matchmaking ticket:

```json
{
  "status": 409,
  "title": "Conflict",
  "detail": "ticket_already_active",
  "errors": [
    {
      "message": "player already has an active matchmaking ticket in this project",
      "location": "active_ticket_id",
      "value": 1234
    }
  ]
}
```

- `status` is the HTTP status code.
- `title` is the standard text for that status code.
- `detail` tells what went wrong. For many errors it is a short code, for example `ticket_already_active`. Use it in your code to select the error.
- `errors` is optional. Each item has a `message`, and can have a `location` and a `value`. Validation errors use it to name the bad fields.

The feature guides give the errors that you get most often.

### Responses that are not problem+json

Some middleware sends a different format:

| Status | Cause | Body |
| --- | --- | --- |
| 401, 403 | API key check, key type check, or key scope check | `text/plain`: `unauthorized` or `forbidden` |
| 429 | Rate limit | `{"error":"rate_limit_exceeded","retry_after_seconds":N}` |
| 503 | Request deadline | `{"error":"request_timeout","retry_after_seconds":N}` |

The 429 and the 503 also send a `Retry-After` header.

## Rate limits and quotas

- The server limits the request rate. Over the limit, it returns `429`. Wait for the `Retry-After` time, then try again.
- Each request has a deadline. The default is 15 seconds (`HTTP_REQUEST_TIMEOUT`). When a request goes past it, the server returns `503`. It does not keep the request in a queue.
- A player can have one active matchmaking ticket in each Game Project. A second ticket returns the `409` above.
- One storage value has a size limit. `STORAGE_MAX_VALUE_BYTES` sets the default, which is 1 MiB. An operator can set a different limit for an Account Tenant or a Game Project.
- The server limits the WebSocket connections of each player and of each Account Tenant.
- The tier class of an Account Tenant sets other limits, for example open sessions and stored data. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements).
- On a self-hosted server, the class limits apply only to Account Tenants with quota enforcement on. Other limits always apply: the rate limits, the WebSocket limits, and a limit of 10,000 open game sessions in each Game Project. The relay and the fleet stay off until an Account Tenant gets a grant.
