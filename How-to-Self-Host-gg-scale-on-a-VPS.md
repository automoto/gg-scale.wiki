# How to Self-Host GG Scale on a VPS

This guide runs one GG Scale server on one Ubuntu VPS with Docker Compose:

```text
Internet --443--> Caddy (TLS) --> ggscale :8080 --> PostgreSQL :5432
                                     |
                                     +--> your SMTP relay
```

Only Caddy publishes host ports (step 12 adds UDP ports for the relay).
PostgreSQL and the GG Scale HTTP port stay on private Docker networks.

One host is not high availability. If the VPS or its disk fails, the service
stops. Keep off-host backups (step 9).

The TURN relay is off until you do step 12. The game server fleet (beta) is off
in this guide. See [Game Server Fleet](Game-Server-Fleet). Google sign-in and
the endpoint for coding agents are also off. See [Single Sign-On](Single-Sign-On)
and [MCP Server](MCP-Server).

## Before you start

You need:

- an Ubuntu 24.04 LTS VPS with at least 2 vCPU, 4 GB RAM, and 40 GB SSD;
- a hostname for GG Scale, for example `api.example.com`;
- an account with a transactional SMTP provider (do not run your own mail
  server); and
- the current GG Scale release tag, for example
  `ghcr.io/automoto/gg-scale:v0.9.77`. Do not use `latest`.

## 1. Prepare the host

Do these steps with the official guides:

1. Point a DNS `A` record for your hostname to the VPS. Add an `AAAA` record
   only if IPv6 works. Use DNS-only mode. Do not use a CDN proxy, because it
   changes the trusted-proxy setup.
2. Add the SPF, DKIM, and DMARC records that your SMTP provider gives you.
3. Install Docker Engine and the Compose plugin from
   [Docker's Ubuntu guide](https://docs.docker.com/engine/install/ubuntu/).
4. Set the firewall rules below in your VPS provider's firewall and in
   [UFW](https://documentation.ubuntu.com/server/how-to/security/firewalls/).
   Docker can bypass UFW for published ports. Read
   [Docker and UFW](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw).

Open only these inbound ports:

| Port | Source | Use |
|---|---|---|
| TCP 22 | Your admin IP or VPN | SSH |
| TCP 80 | Anywhere | ACME challenge and HTTPS redirect |
| TCP 443 | Anywhere | API, control panel, WebSockets |

Do not open 5432 (PostgreSQL), 8080 (GG Scale plain HTTP), or 2019 (Caddy
admin). The server also needs outbound access to your SMTP port (587 or 465).

## 2. Create the directory and secrets

Do this step one time only. If you do it again, you change the keys and
passwords. Then sessions stop and encrypted data becomes unreadable.

```bash
sudo install -d -m 0750 -o "$USER" -g "$USER" /opt/ggscale
cd /opt/ggscale
install -d -m 0700 secrets
install -d -m 0755 postgres-init
install -d -m 0700 state
sudo chown 65532:65532 state   # the image runs as distroless nonroot (UID 65532)

umask 077
for name in db_owner_password db_app_password jwt_signing_key \
  email_verify_signing_key two_factor_enc_key credential_enc_key metrics_auth_token
do
  openssl rand -hex 32 > "secrets/$name"
done

printf 'postgres://ggscale_runtime:%s@postgres:5432/ggscale?sslmode=disable\n' \
  "$(cat secrets/db_app_password)" > secrets/database_url
printf 'postgres://ggscale_owner:%s@postgres:5432/ggscale?sslmode=disable\n' \
  "$(cat secrets/db_owner_password)" > secrets/db_migrate_url
chmod 0644 secrets/*
```

The `secrets/` directory is `0700`. Other host users cannot read the files.
The containers can read them.

The passwords are hex, so you do not need to encode them in the URL.
`sslmode=disable` is safe only on this private Docker network. A remote
database needs TLS with certificate verification.

`TWO_FACTOR_ENC_KEY` and `CREDENTIAL_ENC_KEY` are optional. If you do not set
them, GG Scale makes them and keeps them in the database. If you set them here,
they stay out of the database backups.

## 3. Write `.env`

Create `/opt/ggscale/.env` and replace each example value:

```dotenv
GGSCALE_IMAGE=ghcr.io/automoto/gg-scale:v0.9.77
GGSCALE_DOMAIN=api.example.com
ACME_EMAIL=ops@example.com

# Any label except "local".
APP_REGION=us-central-1
# Exact browser origins, comma-separated. Never "*". Without a browser
# client, use your own origin: https://api.example.com
CORS_ALLOWED_ORIGINS=https://play.example.com

# A private /24 that no host, VPN, or Docker route uses. Check with `ip route`.
PROXY_SUBNET=172.30.0.0/24

SMTP_ADDR=smtp.provider.example:587
SMTP_USER='provider-user'
SMTP_PASSWORD='provider-password'
# starttls for port 587, implicit for port 465. Never "off" on the internet.
SMTP_TLS=starttls
MAIL_FROM=noreply@example.com
```

```bash
chmod 0600 /opt/ggscale/.env
```

`SMTP_PASSWORD` has no `_FILE` form, so it stays in `.env`. Any user who can
run Docker commands can see it, so give Docker access only to root-level
administrators.

## 4. Add the database role script

This script makes two roles. `ggscale_app` has no login. The baseline
migration gives it the permissions. `ggscale_runtime` is the login that the
server uses. That login can only `SET ROLE ggscale_app`. GG Scale refuses to
start in production if the runtime login can own tables. The script skips a
role that exists, so you can run it again.

Create `/opt/ggscale/postgres-init/10-create-runtime-role.sh`:

```sh
#!/bin/sh
set -eu
psql --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  --set ON_ERROR_STOP=1 \
  --set app_password="$(cat /run/secrets/db_app_password)" <<'SQL'
DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'ggscale_app') THEN
    CREATE ROLE ggscale_app NOLOGIN;
  END IF;
END
$$;
SELECT format('CREATE ROLE ggscale_runtime LOGIN PASSWORD %L
  NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT', :'app_password')
WHERE NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'ggscale_runtime')
\gexec
GRANT ggscale_app TO ggscale_runtime;
SQL
```

```bash
chmod 0755 /opt/ggscale/postgres-init/10-create-runtime-role.sh
```

The [PostgreSQL image](https://hub.docker.com/_/postgres) runs this script only
when the data volume is empty. If the volume already has data, do not delete
the volume. After step 5, run the script yourself:

```bash
cd /opt/ggscale
sudo docker compose up -d postgres
sudo docker compose exec postgres sh /docker-entrypoint-initdb.d/10-create-runtime-role.sh
```

If `ggscale_runtime` already exists with a different password, use
[`ALTER ROLE`](https://www.postgresql.org/docs/17/sql-alterrole.html) to set
it to the value in `secrets/db_app_password`.

## 5. Write `compose.yml`

Create `/opt/ggscale/compose.yml`:

```yaml
name: ggscale

x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "5" }

services:
  postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ggscale
      POSTGRES_USER: ggscale_owner
      POSTGRES_PASSWORD_FILE: /run/secrets/db_owner_password
      POSTGRES_INITDB_ARGS: "--data-checksums --auth-host=scram-sha-256"
    secrets: [db_owner_password, db_app_password]
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./postgres-init:/docker-entrypoint-initdb.d:ro
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ggscale_owner -d ggscale"]
      interval: 5s
      retries: 20
    logging: *logging

  ggscale:
    image: ${GGSCALE_IMAGE:?}
    restart: unless-stopped
    depends_on:
      postgres: { condition: service_healthy }
    environment:
      ENV: prod
      APP_REGION: ${APP_REGION:?}
      DATABASE_URL_FILE: /run/secrets/database_url
      DB_MIGRATE_URL_FILE: /run/secrets/db_migrate_url
      JWT_SIGNING_KEY_FILE: /run/secrets/jwt_signing_key
      EMAIL_VERIFY_SIGNING_KEY_FILE: /run/secrets/email_verify_signing_key
      TWO_FACTOR_ENC_KEY_FILE: /run/secrets/two_factor_enc_key
      CREDENTIAL_ENC_KEY_FILE: /run/secrets/credential_enc_key
      METRICS_AUTH_TOKEN_FILE: /run/secrets/metrics_auth_token
      CONTROL_PANEL_BASE_URL: https://${GGSCALE_DOMAIN:?}
      CONTROL_PANEL_COOKIE_SECURE: "true"
      CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE: /run/ggscale/bootstrap.token
      CORS_ALLOWED_ORIGINS: ${CORS_ALLOWED_ORIGINS:?}
      TRUSTED_PROXY_HEADER: X-Forwarded-For
      TRUSTED_PROXY_CIDRS: ${PROXY_SUBNET:?}
      SMTP_ADDR: ${SMTP_ADDR:?}
      SMTP_USER: ${SMTP_USER:?}
      SMTP_PASSWORD: ${SMTP_PASSWORD:?}
      SMTP_TLS: ${SMTP_TLS:?}
      MAIL_FROM: ${MAIL_FROM:?}
    secrets:
      - database_url
      - db_migrate_url
      - jwt_signing_key
      - email_verify_signing_key
      - two_factor_enc_key
      - credential_enc_key
      - metrics_auth_token
    volumes:
      - ./state:/run/ggscale
    networks: [frontend, backend]
    # See Process-Lifecycle, "Container stop timeout".
    stop_grace_period: 120s
    logging: *logging

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    environment:
      GGSCALE_DOMAIN: ${GGSCALE_DOMAIN:?}
      ACME_EMAIL: ${ACME_EMAIL:?}
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks: [frontend]
    logging: *logging

networks:
  frontend:
    ipam:
      config: [{ subnet: "${PROXY_SUBNET:?}" }]
  backend:
    internal: true

volumes:
  postgres_data:
  caddy_data:
  caddy_config:

secrets:
  db_owner_password: { file: ./secrets/db_owner_password }
  db_app_password: { file: ./secrets/db_app_password }
  database_url: { file: ./secrets/database_url }
  db_migrate_url: { file: ./secrets/db_migrate_url }
  jwt_signing_key: { file: ./secrets/jwt_signing_key }
  email_verify_signing_key: { file: ./secrets/email_verify_signing_key }
  two_factor_enc_key: { file: ./secrets/two_factor_enc_key }
  credential_enc_key: { file: ./secrets/credential_enc_key }
  metrics_auth_token: { file: ./secrets/metrics_auth_token }
```

All other settings use their defaults. For the full list, see
[Configuration Reference](Configuration-Reference). Pin the PostgreSQL and
Caddy images to a patch tag or digest when you go live.

GG Scale trusts the client IP header only from peers in `PROXY_SUBNET`. Only
Caddy and GG Scale are on that network, so public clients cannot spoof their
IP.

Keep `stop_grace_period: 120s` so that the shutdown can finish. See
[Container stop timeout](Process-Lifecycle#container-stop-timeout).

## 6. Write the `Caddyfile`

Create `/opt/ggscale/Caddyfile`:

```caddyfile
{
	email {$ACME_EMAIL}
}

{$GGSCALE_DOMAIN} {
	header Strict-Transport-Security "max-age=31536000"

	@ops path /readyz /lifecycle /lifecycle/* /internal/*
	respond @ops 404

	reverse_proxy ggscale:8080
}
```

GG Scale serves the readiness, lifecycle, and internal routes on the same
port as the API. The `@ops` rule keeps them off the internet. `/metrics` stays
public because it needs a bearer token. For the full rule, see
[Public edge](Process-Lifecycle#public-edge).

Caddy gets and renews the certificate. It also handles WebSockets and sends
`X-Forwarded-For`. See
[Caddy Automatic HTTPS](https://caddyserver.com/docs/automatic-https). Keep the
`caddy_data` volume. If you test the setup many times, use the
[Let's Encrypt staging CA](https://letsencrypt.org/docs/staging-environment/)
so that you do not go over the
[rate limits](https://letsencrypt.org/docs/rate-limits/).

## 7. Start the stack

```bash
cd /opt/ggscale
sudo docker compose config --quiet   # plain "config" prints the SMTP password
sudo docker compose up -d
sudo docker compose logs --tail=200 ggscale
```

At startup, GG Scale applies the database migrations. In production mode, it
refuses to start if one of these is wrong:

- `APP_REGION` is empty or `local`;
- the migration and runtime database URLs are missing or the same;
- the runtime login can own tables;
- `CORS_ALLOWED_ORIGINS` is empty or contains `*`;
- `CONTROL_PANEL_BASE_URL` is not HTTPS, or secure cookies are off;
- `CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE` is unset;
- the JWT or email-verification signing key is missing; or
- `/metrics` has no auth token.

The log names the setting. Fix that setting. Do not change `ENV` to `dev` to
avoid the check.

Then do these checks from a different network:

```bash
curl -fsS https://api.example.com/v1/healthz                        # 200, "status":"ok"
curl -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/metrics   # 401
curl -sS -D - -o /dev/null -H 'Origin: https://play.example.com' \
  https://api.example.com/v1/healthz | grep -i access-control-allow-origin  # your origin
curl -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/lifecycle # 404
```

Also make sure that ports 5432, 8080, and 2019 are closed from the outside.

## 8. Create the first administrator

Read the bootstrap token. GG Scale writes a new token at each restart until the
first administrator exists.

```bash
sudo cat /opt/ggscale/state/bootstrap.token
```

Open `https://api.example.com/v1/control-panel/setup`, paste the token, and
create the administrator. Use a real mailbox. The verification email is your
first SMTP test. If the email does not arrive, fix SMTP. Then sign in and send
the code again. Do not bootstrap a second administrator.

After you sign in, delete the token file. GG Scale does not make it again.

```bash
sudo rm /opt/ggscale/state/bootstrap.token
```

Next, follow [Onboarding a New Game](onboarding) and the
[Quickstart](Quickstart) with a test project. This tests the full path from a
client before real players connect.

## 9. Back up

Back up two things to encrypted off-host storage:

1. Back up the database with `pg_dump`:

   ```bash
   cd /opt/ggscale
   sudo docker compose exec -T postgres pg_dump -U ggscale_owner -d ggscale \
     --format=custom > "ggscale-$(date -u +%Y%m%dT%H%M%SZ).dump"
   ```

   Do not copy the volume directory. At regular intervals, restore a backup into a
   scratch database with
   [`pg_restore`](https://www.postgresql.org/docs/17/app-pgrestore.html) to
   make sure that your backups work.

2. Back up `secrets/`, `.env`, `compose.yml`, and `Caddyfile` separately from
   the database. If you lose `two_factor_enc_key`, players
   with two-factor auth cannot sign in. If you lose `credential_enc_key`, the
   stored provider credentials become unusable.

Do the database backup on a schedule and monitor the backup age.

## 10. Monitor

`/v1/healthz` is public and shows only that the process is alive. `/metrics`
needs the bearer token in `secrets/metrics_auth_token`. Give that token to your
Prometheus scraper. Do not give it to a public uptime monitor. The
`ggscale_build_info` metric gives the release and commit that the process runs.

Set alerts for HTTPS failure, certificate expiry, container restarts, disk
usage, backup age, and SMTP failures.

## 11. Upgrade

New releases apply forward-only migrations at startup. An old image may not run
on the new schema. To roll back, restore the backup that you made before the
upgrade.

1. Read the release notes and make a backup.
2. Change `GGSCALE_IMAGE` in `.env`.
3. Run:

   ```bash
   sudo docker compose pull ggscale
   sudo docker compose up -d ggscale
   sudo docker compose logs --tail=200 ggscale
   ```

4. Do the checks in step 7 again.

On one host, the API is down while the container restarts. The old container
stops new WebSocket connections first. Then it closes the open ones with code
`1001` so that clients reconnect. You do not need `LIFECYCLE_TOKEN` on one
host, because there is no second server to move traffic to. To drain servers
behind a load balancer, see [Process Lifecycle](Process-Lifecycle) and
[Operator Tokens](Operator-Tokens).

A PostgreSQL major-version change is a database migration. Follow the
[PostgreSQL upgrade docs](https://www.postgresql.org/docs/current/upgrading.html).

Do not run `docker compose down -v`. It deletes the database volume.

## 12. Add the TURN relay (optional)

A TURN relay forwards traffic between players when a direct P2P connection
fails. On one host, run the relay inside the GG Scale container. This embedded
relay needs no registration. It uses UDP only.

1. Make the shared secret:

   ```bash
   cd /opt/ggscale
   (umask 077; openssl rand -hex 32 > secrets/relay_shared_secret)
   chmod 0644 secrets/relay_shared_secret
   ```

2. Add the VPS public IPv4 address to `.env`:

   ```dotenv
   RELAY_PUBLIC_IP=203.0.113.10
   ```

3. Add these lines to the `ggscale` service in `compose.yml`, and add the
   secret to the top-level `secrets:` list:

   ```yaml
       environment:
         FEATURE_P2P_RELAY_ENABLED: "true"
         RELAY_SHARED_SECRET_FILE: /run/secrets/relay_shared_secret
         RELAY_PUBLIC_IP: ${RELAY_PUBLIC_IP:?}
         RELAY_MIN_PORT: "49152"
         RELAY_MAX_PORT: "49407"
         # Keep at or below the port range width (256 here).
         RELAY_MAX_ALLOCATIONS: "256"
       secrets:
         - relay_shared_secret
       ports:
         - "3478:3478/udp"
         - "49152-49407:49152-49407/udp"
   ```

   ```yaml
   secrets:
     relay_shared_secret: { file: ./secrets/relay_shared_secret }
   ```

   Each relay allocation uses one port from the range. If you expect more
   players to use the relay at the same time, make the range larger and
   increase `RELAY_MAX_ALLOCATIONS` to match.

4. Open UDP 3478 and UDP 49152-49407 inbound in both firewalls (step 1).
5. Run `sudo docker compose up -d ggscale`.
6. In the control panel, as the platform administrator, open the Account
   Tenant's settings. Grant the "P2P relay (TURN)" feature. Then give the Game
   Project's API key the `p2p_relay` scope. Without both, the relay credentials
   request returns `403` for that Game Project.

To check, call `POST /v1/relay/credentials` as in
[P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay). The `urls`
field must contain `turn:<RELAY_PUBLIC_IP>:3478?transport=udp`.

You cannot drain the embedded relay, and it has no TCP or TLS listener. If
players are behind firewalls that block UDP, or if you need more than one
relay, run dedicated relay nodes. See [Relay Operations](Relay-Operations).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Database role assertion at startup | `DATABASE_URL` uses the owner login, or the role script did not run because the volume already had data. Make sure the runtime URL uses `ggscale_runtime`. To add the roles to a volume that has data, see step 4. |
| Dirty migration | A migration failed and left the schema version marked dirty. See [Dirty migration](#dirty-migration). |
| All players have one IP | A CDN or load balancer is in front of Caddy. Set its ranges as [Caddy trusted proxies](https://caddyserver.com/docs/caddyfile/options#trusted-proxies). |
| Browser calls fail, native clients work | The `Origin` header is not exactly in `CORS_ALLOWED_ORIGINS`. Scheme, host, and port must all match. |
| SMTP auth or TLS error | Use `starttls` for port 587 and `implicit` for port 465. Check that the provider verified the sender. |
| Caddy returns 502 | GG Scale is not running. Read `docker compose logs ggscale`. |

### Dirty migration

Keep the logs. Stop the server, then read the migration version:

```bash
cd /opt/ggscale
sudo docker compose stop ggscale
sudo docker compose run --rm ggscale migrate version   # prints version=N dirty=true
```

Find the last migration that completed. It is usually the version before the
dirty one. Check the logs to make sure. Then set that version and start the
server:

```bash
sudo docker compose run --rm ggscale migrate force <version>
sudo docker compose up -d ggscale
```

`migrate force` only sets the version record and clears the dirty flag. It
does not run or undo SQL. At the next start, the server runs the failed
migration again. If it fails again, restore the backup that you made before
the upgrade (step 11).

For security decisions, see [Security](Security).
