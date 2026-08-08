# Remote Config

Remote config is a per-Game Project JSON object for values that must change without a game release: kill switches, balance parameters, announcements, and minimum supported client versions. It is available before player login and needs only the Game Project's publishable or secret API key.

## Edit the config

In the control panel, open **Game Projects**, choose a Game Project, then open **Game Project settings**. The **Remote config** editor accepts a top-level JSON object up to 64 KiB. A new Game Project starts with an empty object, so no environment variables or other setup are required.

```json
{
  "minimum_client_version": "1.4.0",
  "maintenance_mode": false,
  "daily_reward_multiplier": 1.5
}
```

Values are deliberately opaque to ggscale. Keep key names and value types stable as part of the game client's wire contract.

## Fetch and revalidate

Fetch `GET /v1/config` with a Game Project-pinned API key before starting the login flow. A successful response is the config object itself and includes an `ETag` and `Cache-Control: no-cache`.

```bash
curl -s http://localhost:8080/v1/config \
  -H "Authorization: Bearer <api_key>"
```

Keep the `ETag` and send it on the next poll as `If-None-Match`:

```bash
curl -s http://localhost:8080/v1/config \
  -H "Authorization: Bearer <api_key>" \
  -H 'If-None-Match: "remote-config-…"'
```

An unchanged config returns `304 Not Modified` with no body. On `200`, replace the cached object and ETag together. Use a short timeout and keep the last valid config during transient failures; the empty object is the safe first-run fallback. An Account Tenant-wide API key is rejected because it does not identify a Game Project.

## Minimum-client-version pattern

Fetch config before presenting login, then compare the running build against `minimum_client_version` using the same version scheme as the game release pipeline. Do not use a plain string comparison; semantic version `1.10.0` is newer than `1.9.0` even though lexicographic ordering says otherwise.

One practical flow:

1. Fetch or revalidate remote config.
2. If `maintenance_mode` is true, show maintenance UI and stop before login.
3. Parse `minimum_client_version` and the client's version as semantic versions.
4. If the client is older, show a required-update screen with the platform store link.
5. Otherwise continue to anonymous creation, signup, or login.

Handle a missing or malformed version value with a documented client fallback. For most games, ignoring that one key and continuing is safer than locking every player out because of an editor typo.

## Common errors

- `401` means a missing or invalid API key.
- An Account Tenant-wide key is rejected because it does not identify a Game Project; use a Game Project-pinned key.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/config` operation.
