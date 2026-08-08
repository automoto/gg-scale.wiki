# Using the API

Every product endpoint lives under `/v1/`. The rendered [API reference](https://automoto.github.io/ggscale-api-docs/) documents each one: its path, parameters, request and response bodies, and status codes. That reference is built from `openapi.yaml` at the repository root, which is the source of truth.

This page does not repeat the endpoint list. It covers what the reference assumes you already have: how to authenticate, the base URL, and the rules that hold across every route.

## Base URL

All routes are relative to your deployment's host plus the `/v1` prefix. On the local development stack that is `http://localhost:8080/v1`. Against a hosted deployment, use your own host in place of localhost. The `/v1` prefix pins the API version, and the wire contract under it is stable; the Go and C# SDKs are generated from the same `openapi.yaml`.

## Authentication headers

Two headers identify a request, and most routes need both. The API key says which Account Tenant or Game Project is calling. The session token says which signed-in player the call acts for.

- `Authorization: Bearer <api_key>` identifies the Account Tenant or Game Project. Send it on every request.
- `X-Session-Token: <jwt>` identifies the signed-in player. Send it on calls that act for a player.

Some keys carry a narrower scope. Server-tier routes require a secret API key rather than a publishable client key; fleet operations additionally require the `fleet` scope. See [Core Concepts](Core-Concepts) for how keys, scopes, and session tokens fit together, and [Authentication and Players](Authentication-and-Players) for how a player gets a session token.

## Error shape

Every error returns `application/problem+json` (RFC 7807) with the same shape:

```json
{
  "status": 409,
  "title": "ticket_already_active",
  "detail": "player already holds an active ticket",
  "instance": "/v1/matchmaker/tickets"
}
```

`status` is the HTTP code, `title` is a stable short slug you can branch on, and `detail` is a human-readable message. Validation failures add an `errors` array that points at the offending fields. The feature guides call out the titles you meet most.

## Rate limits and quotas

- Requests are rate limited. Over the limit returns `429` with a `Retry-After` header. Back off and retry after the delay.
- A saturated server returns `503` with `Retry-After` rather than queuing indefinitely. The default per-request deadline is 15 seconds.
- A player holds at most one active matchmaking ticket per Game Project. A second create returns `409 ticket_already_active`.
- A single storage object value has a platform cap, 1 MiB by default, which an Account Tenant tier can raise or lower.
- Concurrent WebSocket connections are capped per player and per Account Tenant.
- Account Tenant limits such as open sessions and stored objects come from the Account Tenant's tier class. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements). A default self-hosted deployment runs uncapped.

For anything about a specific endpoint, read the [API reference](https://automoto.github.io/ggscale-api-docs/) or `openapi.yaml`.
