# Security

## Report a vulnerability

Report it privately through GitHub: https://github.com/automoto/gg-scale/security/advisories/new

Do not open a public GitHub issue for a possible vulnerability. Include the affected version or commit, a description, and the steps to reproduce the problem. We reply to confirm that we received the report, and we keep you informed while we fix it.

## Production boot checks

When `ENV` is `production` or `prod`, the server does not start unless all of these are true:

- `APP_REGION` is set to a region name that is not `local`.
- `DB_MIGRATE_URL` is set, and it is different from `DATABASE_URL`.
- `CORS_ALLOWED_ORIGINS` is set and does not contain `*`.
- `CONTROL_PANEL_COOKIE_SECURE` is `true`.
- `CONTROL_PANEL_BASE_URL` is set and starts with `https://`.
- `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE` is set, if the control panel is on.
- `JWT_SIGNING_KEY` is set.
- `EMAIL_VERIFY_SIGNING_KEY` is set.
- `METRICS_AUTH_TOKEN` is set, or `METRICS_AUTH_DISABLED=true`.
- `BILLING_PORTAL_URL`, `BILLING_UPGRADE_URL`, and `K3S_API_URL` use `https://`, if they are set.

The server does not make `METRICS_AUTH_TOKEN` for you. Outside production, the server can make `JWT_SIGNING_KEY` and `EMAIL_VERIFY_SIGNING_KEY` and store them in the `server_secrets` table. See [Configuration Reference](Configuration-Reference) for each variable.

## Operator checklist

The server does not check the items below. You must do them yourself.

### Secrets

- Where a variable has a `<NAME>_FILE` form, use it to mount the secret from a file. Do not pass the value directly.
- Back up Postgres. The `server_secrets` table holds the keys that the server made. If you lose the table, you lose those keys.

### Encryption keys

`TWO_FACTOR_ENC_KEY` encrypts TOTP secrets for control panel users and player accounts. `CREDENTIAL_ENC_KEY` encrypts stored provider keys, for example the Steam Web API key. Each value is 64 hex characters (32 bytes).

If you do not set a key, the server makes one on first boot and stores it in the database. To keep the key out of database backups, set the variable. The same rules apply to both keys:

- You can move from the database key to a key in the variable. The server keeps the database key to decrypt old values.
- You cannot change the variable from one value to a different value. The server does not keep the old value. Users who enrolled in two-factor authentication under the old value cannot sign in. Stored Steam keys stop working until you save them again.
- Do not remove the variable after you set it, for the same reason.

### TLS

Put a TLS proxy in front of the server. The server itself uses plain HTTP.

### Least privilege

- Give each API key only the scopes it needs. The scopes are `fleet`, `p2p_relay`, and `matchmaker`.
- Use `publishable` keys in game clients. Keep `secret` keys on your servers only.
- Give each [MCP token](MCP-Server) only the write scopes that it needs, and a short lifetime.
- Set `DATABASE_URL` to a login role with few permissions. Use a different role in `DB_MIGRATE_URL` for migrations.

### Network surface

- Accept a forwarded client IP header only from your own proxy. Set `TRUSTED_PROXY_HEADER` and `TRUSTED_PROXY_CIDRS` together.
- Keep `/readyz`, `/lifecycle*`, and `/internal/*` private. See [Process Lifecycle](Process-Lifecycle).
- `/mcp` is public when `FEATURE_MCP_ENABLED=true`, because coding agents connect to it. Leave the feature off if you do not use it.
- The entitlement API (`ENTITLEMENT_API_ENABLED`) is off by default. When it is on, it is the `/internal/entitlements` path on the main listener. Block `/internal/` at your proxy.
