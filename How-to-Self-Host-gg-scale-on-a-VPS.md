# How to Self-Host gg-scale on a VPS

This guide sets up one live gg-scale instance on an Ubuntu VPS with:

- Caddy as the public reverse proxy and TLS terminator;
- automatic Let's Encrypt certificate issuance and renewal;
- the published gg-scale container, pinned to a release rather than `latest`;
- PostgreSQL 17 on a private Docker network;
- separate PostgreSQL migration-owner and runtime identities;
- an authenticated external SMTP relay;
- persistent data, bounded container logs, backups, and repeatable live checks.

Only Caddy publishes host ports. PostgreSQL and gg-scale's plain-HTTP port are
reachable only inside Docker.

```text
Internet
   |
   | TCP 80/443
   v
Caddy (TLS + Let's Encrypt)
   |
   | private frontend network; HTTP :8080
   v
gg-scale
   |
   | private backend network; PostgreSQL :5432
   v
PostgreSQL

gg-scale ------ outbound TLS ------> your SMTP relay
```

This is a single-host deployment. It is a good starting point for a small live
service, but it is not high availability: a VPS or local-disk
failure causes downtime. Keep tested, encrypted, off-host backups.

## Scope and assumptions

The stack includes everything required for the core gg-scale service. It does
not run Mailpit or a public PostgreSQL port. Do not operate your own internet
mail server for this deployment; use a transactional SMTP provider.

The dedicated-server fleet is beta and the TURN relay needs additional public
UDP/TCP ports, capacity planning, and its own hardening. Both are deliberately
disabled here. Add them later with [Game Server Fleet](Game-Server-Fleet) or
[P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay), after this
core deployment passes its acceptance checks.

The commands below assume:

- a fresh 64-bit Ubuntu 24.04 LTS or 26.04 LTS VPS;
- shell access as a non-root user with `sudo`;
- a starting size of at least 2 vCPU, 4 GB RAM, and 40 GB of SSD storage;
- one public IPv4 address; and
- a DNS hostname dedicated to gg-scale, such as `api.example.com`.

Treat the VPS size as a starting point, not a capacity promise. Load-test your
actual player, WebSocket, matchmaking, and storage traffic before launch.

## Inputs the operator must provide

Collect these values before changing the server:

| Input | Example | Notes |
|---|---|---|
| gg-scale hostname | `api.example.com` | A dedicated hostname, without `https://` or a path. |
| VPS public IPv4 | `203.0.113.10` | Create a DNS `A` record to this address. |
| VPS public IPv6 | `2001:db8::10` | Optional. Publish an `AAAA` record only when IPv6 works end to end. |
| ACME email | `ops@example.com` | Used for certificate account notices. |
| Admin source IP | `198.51.100.24/32` | Restrict SSH to this address or your VPN range where possible. |
| Deployment region | `us-central-1` | A stable label; it must not be `local` for a live deployment. |
| Browser origins | `https://play.example.com` | Exact comma-separated origins allowed by CORS; never use `*`. |
| SMTP host and port | `smtp.provider.example:587` | Usually port 587 with STARTTLS or 465 with implicit TLS. |
| SMTP username/password | Provider-issued values | Use a dedicated credential for this deployment. |
| Sender address | `noreply@example.com` | Verify the sender or domain with the SMTP provider. |
| gg-scale image | `buildwrangler/ggscale:v0.9.5` | Use the current tested release; never deploy `latest`. |

If the game has no browser or WebGL client, use the gg-scale origin itself for
`CORS_ALLOWED_ORIGINS`, for example `https://api.example.com`. Native clients do
not use browser CORS, but hardened startup still requires an explicit,
non-wildcard value.

## 1. Create DNS and email records

At your DNS provider, create:

| Type | Name | Value |
|---|---|---|
| `A` | `api.example.com` | The VPS public IPv4 address |
| `AAAA` | `api.example.com` | The VPS IPv6 address, only if it is configured and tested |

Use a low TTL such as 300 seconds during initial cutover. This guide assumes
clients connect directly to Caddy. If your DNS provider offers a CDN or HTTP
proxy mode, leave it in **DNS-only** mode for the first deployment. Adding a CDN
changes the trusted-proxy chain and must be configured separately.

For mail, add the SPF and DKIM records supplied by the SMTP provider. Add a DMARC
record as well; start with the policy your mail administrator or provider
recommends. You do not need an `MX` record just to send mail, although you may
want one for replies or bounce handling.

Check public DNS from the VPS and from another network:

```bash
dig +short A api.example.com
dig +short AAAA api.example.com
```

The `A` result must be the VPS address. If an `AAAA` result exists, HTTPS must be
reachable over that IPv6 address too. Remove a stale or nonfunctional `AAAA`
record before starting Caddy; certificate validation can follow IPv6.

Do not continue until public DNS is correct.

## 2. Patch and firewall the VPS

Update the operating system and install the small set of host tools used below:

```bash
sudo apt update
sudo apt upgrade
sudo apt install ca-certificates curl dnsutils openssl ufw
sudo timedatectl set-ntp true
timedatectl status
```

Apply equivalent rules in the VPS provider's network firewall or security
group. At minimum, allow:

| Direction | Protocol/port | Source or destination | Purpose |
|---|---|---|---|
| Inbound | TCP 22 | Admin IP/VPN only | SSH; replace 22 if SSH uses another port |
| Inbound | TCP 80 | Anywhere | HTTP redirect and ACME validation |
| Inbound | TCP 443 | Anywhere | HTTPS API, control panel, and WebSockets |
| Outbound | TCP 587 or 465 | SMTP provider | Mail delivery |
| Outbound | TCP 53/UDP 53, TCP 80/443 | Resolver/internet | DNS, image pulls, ACME, updates |

Do **not** allow inbound 5432, 8080, or 2019. Port 5432 is PostgreSQL, 8080 is
the unencrypted app listener, and 2019 is Caddy's administration API.

Configure UFW only after confirming the real SSH port and your admin CIDR. Keep
the current SSH session open and have the provider's console available so a bad
rule does not lock you out.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 198.51.100.24/32 to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

Replace the example admin CIDR and SSH port first. If administrators have
changing IP addresses, put SSH behind a VPN or use a carefully rate-limited SSH
rule instead of copying the example CIDR.

Docker-published ports can bypass some UFW paths. This Compose file therefore
publishes only 80 and 443. Treat the provider firewall as an additional required
layer and re-check the host's listening ports after every Compose change.

## 3. Install Docker Engine and Compose

Install Docker from Docker's official apt repository, not the convenience
script. If Docker changes its supported Ubuntu releases or package steps,
follow the current [official Ubuntu installation instructions](https://docs.docker.com/engine/install/ubuntu/)
instead:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

All later Docker commands use `sudo`. Adding a user to the `docker` group
effectively grants that user root access; make that choice deliberately.

## 4. Create the deployment directory

Create one controlled directory and switch into it:

```bash
sudo install -d -m 0750 -o "$USER" -g "$USER" /opt/ggscale
cd /opt/ggscale
install -d -m 0700 secrets
install -d -m 0755 postgres-init
install -d -m 0700 backups
install -d -m 0700 state
sudo chown 65532:65532 state
```

The published gg-scale image runs as the distroless `nonroot` user, UID 65532.
That user needs to write the one-time bootstrap token to `state/`.

The finished directory will look like this:

```text
/opt/ggscale/
├── .env
├── Caddyfile
├── compose.yml
├── backups/
├── postgres-init/
│   └── 10-create-runtime-role.sh
├── secrets/
│   ├── credential_enc_key
│   ├── database_url
│   ├── db_app_password
│   ├── db_migrate_url
│   ├── db_owner_password
│   ├── email_verify_signing_key
│   ├── jwt_signing_key
│   ├── metrics_auth_token
│   └── two_factor_enc_key
└── state/
```

## 5. Generate database credentials and application secrets

Run this block **once on a new installation**. Running it again changes keys and
passwords, which can invalidate sessions or make encrypted data unreadable.

```bash
cd /opt/ggscale
umask 077

for secret_name in \
  db_owner_password \
  db_app_password \
  jwt_signing_key \
  email_verify_signing_key \
  two_factor_enc_key \
  credential_enc_key \
  metrics_auth_token
do
  openssl rand -hex 32 > "secrets/${secret_name}"
done

db_owner_password_value=$(tr -d '\r\n' < secrets/db_owner_password)
db_app_password_value=$(tr -d '\r\n' < secrets/db_app_password)

printf 'postgres://ggscale_runtime:%s@postgres:5432/ggscale?sslmode=disable\n' \
  "$db_app_password_value" > secrets/database_url
printf 'postgres://ggscale_owner:%s@postgres:5432/ggscale?sslmode=disable\n' \
  "$db_owner_password_value" > secrets/db_migrate_url

unset db_owner_password_value db_app_password_value
chmod 0644 secrets/*
```

The generated database passwords contain only hexadecimal characters, so they
are safe in a PostgreSQL URL without percent-encoding. `sslmode=disable` is
intentional only for traffic across this single host's private Docker network.
For a managed or remote database, use TLS with certificate verification.

The secret files are readable inside their assigned containers. On the host,
their parent directory is mode `0700`, so other host users cannot traverse it.
Do not commit, email, or paste these files into tickets or logs.

Back up `secrets/` into an encrypted, access-controlled system separate from the
database backup. In particular, losing `TWO_FACTOR_ENC_KEY` can lock enrolled
two-factor users out, and losing `CREDENTIAL_ENC_KEY` can make stored provider
credentials unusable.

## 6. Configure deployment and SMTP values

Create `/opt/ggscale/.env` with the following contents and replace every example
value:

```dotenv
# Pin tested images. Review release notes before changing them.
GGSCALE_IMAGE=buildwrangler/ggscale:v0.9.5
POSTGRES_IMAGE=postgres:17.10-alpine3.23
CADDY_IMAGE=caddy:2.11.4-alpine

# Public endpoint and certificate account.
GGSCALE_DOMAIN=api.example.com
ACME_EMAIL=ops@example.com

# Application deployment identity.
APP_REGION=us-central-1
CORS_ALLOWED_ORIGINS=https://play.example.com,https://admin.example.com

# This subnet must not overlap a VPS/LAN/VPN route or another Docker network.
PROXY_SUBNET=172.30.0.0/24

# Authenticated SMTP credential example: port 587 + mandatory STARTTLS.
SMTP_ADDR=smtp.provider.example:587
SMTP_USER='provider-issued-user-or-api-key'
SMTP_PASSWORD='replace-with-the-provider-issued-password'
SMTP_TLS=starttls
MAIL_FROM=noreply@example.com
```

Then lock the file down:

```bash
chmod 0600 /opt/ggscale/.env
```

Single quotes make `$`, `#`, and spaces literal in Compose `.env` values. Escape
an embedded single quote as `\'`. Do not run `source .env`; a Compose env file is
configuration, not a shell script.

gg-scale supports file-mounted secrets for its signing keys and database URLs,
but `SMTP_PASSWORD` currently has no `_FILE` form. It is therefore kept in the
owner-only `.env` file. It will also be visible to a host administrator through
Docker container inspection, so access to Docker must be treated as root-level
access.

For an SMTP service on port 465, use:

```dotenv
SMTP_ADDR=smtp.provider.example:465
SMTP_USER='provider-issued-user-or-api-key'
SMTP_PASSWORD='replace-with-the-provider-issued-password'
SMTP_TLS=implicit
MAIL_FROM=noreply@example.com
```

Never set `SMTP_TLS=off` for an internet SMTP relay. The `starttls` mode fails
closed when the server does not advertise STARTTLS; it does not silently send
credentials or mail over cleartext.

Confirm that the proxy subnet is unused before deploying:

```bash
ip route
sudo docker network ls
```

If `172.30.0.0/24` overlaps any host, VPN, LAN, or existing Docker route, choose
another private `/24` and change `PROXY_SUBNET` before creating the network.

## 7. Create the PostgreSQL role initializer

Create `/opt/ggscale/postgres-init/10-create-runtime-role.sh`:

```sh
#!/bin/sh
set -eu

app_password=$(tr -d '\r\n' < /run/secrets/db_app_password)

psql \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set ON_ERROR_STOP=1 \
  --set app_password="$app_password" <<'SQL'
CREATE ROLE ggscale_app NOLOGIN;
CREATE ROLE ggscale_runtime
  LOGIN
  PASSWORD :'app_password'
  NOSUPERUSER
  NOCREATEDB
  NOCREATEROLE
  NOINHERIT;
GRANT ggscale_app TO ggscale_runtime;
SQL

unset app_password
```

Make it executable:

```bash
chmod 0755 /opt/ggscale/postgres-init/10-create-runtime-role.sh
```

The [official PostgreSQL image](https://hub.docker.com/_/postgres) runs this file
only while initializing an empty data directory. `ggscale_owner` owns the
database and applies migrations.
`ggscale_runtime` can only `SET ROLE ggscale_app`, the non-login role to which
migrations grant application permissions. Hardened startup verifies this
separation and refuses an owner-capable runtime login.

If the PostgreSQL volume already contains data, the initializer will not run.
Do not delete an existing volume to make it run; provision the roles manually
or migrate the existing database under a reviewed maintenance plan.

## 8. Create the Docker Compose stack

Create `/opt/ggscale/compose.yml`:

```yaml
name: ggscale

x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "5"

services:
  postgres:
    image: ${POSTGRES_IMAGE:?set POSTGRES_IMAGE in .env}
    restart: unless-stopped
    environment:
      POSTGRES_DB: ggscale
      POSTGRES_USER: ggscale_owner
      POSTGRES_PASSWORD_FILE: /run/secrets/db_owner_password
      POSTGRES_INITDB_ARGS: "--data-checksums --auth-host=scram-sha-256"
    secrets:
      - db_owner_password
      - db_app_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./postgres-init:/docker-entrypoint-initdb.d:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ggscale_owner -d ggscale"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 20s
    shm_size: 256mb
    stop_grace_period: 1m
    logging: *default-logging

  ggscale:
    image: ${GGSCALE_IMAGE:?set GGSCALE_IMAGE in .env}
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      ENV: prod
      HTTP_ADDR: ":8080"
      APP_REGION: ${APP_REGION:?set APP_REGION in .env}
      LOG_LEVEL: info

      DATABASE_URL_FILE: /run/secrets/database_url
      DB_MIGRATE_URL_FILE: /run/secrets/db_migrate_url
      JWT_SIGNING_KEY_FILE: /run/secrets/jwt_signing_key
      EMAIL_VERIFY_SIGNING_KEY_FILE: /run/secrets/email_verify_signing_key
      TWO_FACTOR_ENC_KEY_FILE: /run/secrets/two_factor_enc_key
      CREDENTIAL_ENC_KEY_FILE: /run/secrets/credential_enc_key
      METRICS_AUTH_TOKEN_FILE: /run/secrets/metrics_auth_token

      CONTROL_PANEL_DISABLED: "false"
      CONTROL_PANEL_BASE_URL: https://${GGSCALE_DOMAIN:?set GGSCALE_DOMAIN in .env}
      CONTROL_PANEL_COOKIE_SECURE: "true"
      CONTROL_PANEL_BOOTSTRAP_TOKEN_FILE: /run/ggscale/bootstrap.token
      PLAYERS_ENABLED: "true"

      CORS_ALLOWED_ORIGINS: ${CORS_ALLOWED_ORIGINS:?set CORS_ALLOWED_ORIGINS in .env}
      TRUSTED_PROXY_HEADER: X-Forwarded-For
      TRUSTED_PROXY_CIDRS: ${PROXY_SUBNET:?set PROXY_SUBNET in .env}

      MAIL_PROVIDER: smtp
      SMTP_ADDR: ${SMTP_ADDR:?set SMTP_ADDR in .env}
      SMTP_USER: ${SMTP_USER:?set SMTP_USER in .env}
      SMTP_PASSWORD: ${SMTP_PASSWORD:?set SMTP_PASSWORD in .env}
      SMTP_TLS: ${SMTP_TLS:?set SMTP_TLS in .env}
      MAIL_FROM: ${MAIL_FROM:?set MAIL_FROM in .env}

      FEATURE_FLEET_ENABLED: "false"
      FEATURE_P2P_RELAY_ENABLED: "false"
      ENTITLEMENT_API_ENABLED: "false"
      QUOTAS_ENFORCE_NEW_TENANTS: "false"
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
    expose:
      - "8080"
    networks:
      - frontend
      - backend
    # Above DRAIN_TIMEOUT (30s) plus the shutdown that follows; see Process-Lifecycle.
    stop_grace_period: 120s
    logging: *default-logging

  caddy:
    image: ${CADDY_IMAGE:?set CADDY_IMAGE in .env}
    restart: unless-stopped
    depends_on:
      ggscale:
        condition: service_started
    environment:
      GGSCALE_DOMAIN: ${GGSCALE_DOMAIN:?set GGSCALE_DOMAIN in .env}
      ACME_EMAIL: ${ACME_EMAIL:?set ACME_EMAIL in .env}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - frontend
    stop_grace_period: 30s
    logging: *default-logging

networks:
  frontend:
    ipam:
      config:
        - subnet: ${PROXY_SUBNET:?set PROXY_SUBNET in .env}
  backend:
    internal: true

volumes:
  postgres_data:
  caddy_data:
  caddy_config:

secrets:
  db_owner_password:
    file: ./secrets/db_owner_password
  db_app_password:
    file: ./secrets/db_app_password
  database_url:
    file: ./secrets/database_url
  db_migrate_url:
    file: ./secrets/db_migrate_url
  jwt_signing_key:
    file: ./secrets/jwt_signing_key
  email_verify_signing_key:
    file: ./secrets/email_verify_signing_key
  two_factor_enc_key:
    file: ./secrets/two_factor_enc_key
  credential_enc_key:
    file: ./secrets/credential_enc_key
  metrics_auth_token:
    file: ./secrets/metrics_auth_token
```

There are intentionally no `ports` entries on `postgres` or `ggscale`.
`expose` documents port 8080 for the internal network but does not publish it on
the VPS.

The server applies forward-only migrations from the container image at startup
using `DB_MIGRATE_URL_FILE`. Normal application queries use
`DATABASE_URL_FILE`, connect as `ggscale_runtime`, and immediately `SET ROLE
ggscale_app`.

## 9. Configure Caddy and Let's Encrypt

Create `/opt/ggscale/Caddyfile`:

```caddyfile
{
	email {$ACME_EMAIL}
	acme_ca https://acme-v02.api.letsencrypt.org/directory
}

{$GGSCALE_DOMAIN} {
	encode zstd gzip

	header {
		-Server
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "strict-origin-when-cross-origin"
	}

	reverse_proxy ggscale:8080 {
		health_uri /v1/healthz
		health_interval 30s
		health_timeout 5s
	}

	log {
		output stdout
		format json
	}
}
```

Caddy will request and renew the Let's Encrypt certificate automatically. You
do not need to copy certificate files into the container. Keep `caddy_data`
persistent so Caddy retains its ACME account and certificates across container
replacement. See Caddy's [Automatic HTTPS](https://caddyserver.com/docs/automatic-https)
documentation for the certificate lifecycle.

Caddy also handles WebSocket upgrades automatically. Its
[`reverse_proxy` defaults](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#defaults)
replace untrusted incoming forwarded values and send `X-Forwarded-For`,
`X-Forwarded-Proto`, and `X-Forwarded-Host` to gg-scale. The app accepts the
client-IP header only when the TCP peer is inside `PROXY_SUBNET`. Because only
Caddy and gg-scale join that network and 8080 is unpublished, public clients
cannot directly supply a trusted client IP.

The HSTS header applies only to this hostname. Confirm that this hostname will
remain HTTPS-only before deploying the configuration.

## 10. Check everything before going live

First check for unchanged examples:

```bash
cd /opt/ggscale
grep -nE 'example\.com|provider\.example|replace-with|198\.51\.100|203\.0\.113' .env Caddyfile compose.yml || true
```

Investigate every line printed. The documentation-only IPs do not appear in the
Compose sample, so a result normally means an operator value was not replaced.

Validate Compose without printing the fully rendered configuration, because a
normal `docker compose config` displays the SMTP password:

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
```

The last command may print a one-line active-health-probe failure because
gg-scale is not running yet; `Valid configuration` and a zero exit status are
the required results.

Record the pulled image digests in the change ticket or deployment log:

```bash
sudo docker compose config --images |
while IFS= read -r image_ref
do
  sudo docker image inspect "$image_ref" --format '{{index .RepoDigests 0}}'
done
```

To pin images exactly, you can later replace a tag with the reviewed
`name:tag@sha256:...` reference. Do not `source .env`; Compose can read
it without executing it as shell code.

Re-check DNS immediately before requesting a certificate:

```bash
dig +short A api.example.com
dig +short AAAA api.example.com
```

From a machine outside the VPS network, verify TCP 80 and 443 reach the VPS and
that 5432 and 8080 do not. It is normal for 80/443 to refuse before Caddy starts;
they must not time out at a provider firewall once it does.

## 11. Start PostgreSQL and verify least privilege

Start only PostgreSQL first:

```bash
cd /opt/ggscale
sudo docker compose up -d --wait postgres
sudo docker compose ps
sudo docker compose logs --tail=100 postgres
```

On a fresh volume, the logs should show database initialization and the role
initializer completing without an error. Verify the two roles:

```bash
sudo docker compose exec postgres psql \
  --username ggscale_owner \
  --dbname ggscale \
  --command "SELECT rolname, rolcanlogin, rolsuper, rolcreatedb, rolcreaterole, rolinherit FROM pg_roles WHERE rolname IN ('ggscale_app', 'ggscale_runtime') ORDER BY rolname;"
```

The query should show:

- `ggscale_app`: cannot log in;
- `ggscale_runtime`: can log in, but is not superuser, cannot create databases
  or roles, and has `NOINHERIT` so the app must explicitly `SET ROLE`.

Stop here if initialization or the role check fails.

## 12. Start gg-scale and inspect startup

Start the application without exposing it publicly yet:

```bash
sudo docker compose up -d ggscale
sudo docker compose logs --tail=200 ggscale
sudo docker compose ps
```

On a successful start, the logs show that migrations ran, the database role
check passed, and the HTTP listener started on `:8080`. The container should remain
in the `running` state rather than repeatedly restarting.

Hardened mode intentionally refuses to boot when any of these are wrong:

- the region is empty or `local`;
- migration and runtime database URLs are missing or identical;
- the runtime login can own or assume the owner of tenant tables;
- CORS is empty or contains `*`;
- secure control-panel cookies or the HTTPS base URL are missing;
- JWT or email-verification signing keys are missing; or
- `/metrics` has neither an auth token nor an explicit auth-disable setting.

Fix the named setting; do not work around the check by changing `ENV` to `dev`.

Verify the schema migration state:

```bash
sudo docker compose exec postgres psql \
  --username ggscale_owner \
  --dbname ggscale \
  --command "SELECT version, dirty FROM schema_migrations;"
```

`dirty` must be `false`. If it is `true`, stop and inspect the failed migration
before allowing Caddy to serve traffic. Do not guess a migration version or use
`migrate force` without reviewing the failed SQL and a current backup.

## 13. Start Caddy and obtain the certificate

Start the reverse proxy:

```bash
sudo docker compose up -d caddy
sudo docker compose logs --tail=200 caddy
sudo docker compose ps
```

Caddy should log successful certificate management for the configured hostname.
If issuance fails, leave the app private and check:

- the public `A` and optional `AAAA` records;
- provider and host firewall access to TCP 80/443;
- whether another process already listens on 80/443; and
- whether a CDN/proxy mode is unexpectedly enabled.

Do not repeatedly destroy `caddy_data` and retry against Let's Encrypt's live ACME service. That
can cause unnecessary issuance attempts and rate-limit trouble. For repeated
deployment rehearsals, use a separate test hostname and Let's Encrypt's staging
CA.

## 14. Run the go-live checks

Run these from a machine outside the VPS network, replacing the hostname.

### HTTPS health and HTTP redirect

```bash
curl -fsS https://api.example.com/v1/healthz
curl -sSI http://api.example.com/v1/healthz | head
```

The HTTPS request must return HTTP 200 with JSON containing `"status":"ok"`.
The HTTP request must redirect to the same hostname on HTTPS.

`/v1/healthz` is a liveness check, not a full database transaction. Monitor it,
but also maintain an application-level canary for critical player flows.

### Certificate identity, issuer, and dates

```bash
openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com \
  </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

The subject must cover the configured hostname, the issuer must be Let's
Encrypt, and the dates must be current.

### Metrics authentication

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/metrics
```

Expected: `401`. To test authorized access, run this on the VPS:

```bash
metrics_token=$(tr -d '\r\n' < /opt/ggscale/secrets/metrics_auth_token)
curl -fsS -H "Authorization: Bearer ${metrics_token}" \
  https://api.example.com/metrics | head
unset metrics_token
```

Do not put the metrics token into a public uptime monitor. A Prometheus scraper
can use the same bearer token from its own secret store.

### Public port exposure

On the VPS:

```bash
sudo ss -lntup
sudo docker compose ps
```

From a different network, scan or connect to the VPS address and confirm:

- SSH is reachable only as intended;
- TCP 80 and 443 are reachable;
- TCP 5432 and 8080 are closed or filtered; and
- Caddy's admin port 2019 is not public.

Do not accept the deployment based on UFW output alone. Check from outside
because Docker manages its own packet-filter rules.

### CORS behavior

For a browser origin in the allowlist:

```bash
curl -sS -D - -o /dev/null \
  -H 'Origin: https://play.example.com' \
  https://api.example.com/v1/healthz
```

The response should allow that exact origin. Repeat with an untrusted origin;
it must not receive an `Access-Control-Allow-Origin` grant. Scheme, hostname,
and port are significant, so add each real browser origin explicitly.

### Restart behavior

After the first admin setup below, restart the app during a maintenance window:

```bash
sudo docker compose restart ggscale
sudo docker compose logs --tail=100 ggscale
curl --retry 15 --retry-connrefused --retry-delay 2 --retry-all-errors \
  -fsS https://api.example.com/v1/healthz
```

Then schedule a VPS reboot test and confirm Docker starts the three services and
the health check recovers without manual intervention.

## 15. Complete first-run setup and test SMTP end to end

Wait until the app is stable, then read the current bootstrap token:

```bash
sudo cat /opt/ggscale/state/bootstrap.token
```

Every restart before the first administrator is created generates and writes a
new token, so read it only after the container is stable.

Open:

```text
https://api.example.com/v1/control-panel/setup
```

Paste the token, create the first platform administrator, and use a real mailbox
you control. The verification-code message is the first live SMTP
acceptance test:

1. Confirm it arrives at the intended mailbox.
2. Confirm the `From` address is correct.
3. Enter the six-digit code on the HTTPS verification screen.
4. Sign in to the control panel.
5. Check the message headers for SPF and DKIM pass results; confirm the provider
   sees a successful delivery.

If the email does not arrive, inspect only the necessary logs:

```bash
sudo docker compose logs --tail=200 ggscale
```

Common causes are an unverified sender, wrong SMTP TLS mode or port, outbound
SMTP blocked by the VPS provider, bad credentials, or missing SPF/DKIM records.
Port 587 uses `starttls`; port 465 normally uses `implicit`.

The administrator row is created before the first verification delivery. If
that delivery fails, fix SMTP, sign in with the new email and password, and use
the verification screen to resend the code. Do not try to bootstrap a second
administrator.

Once the first admin is verified and can sign in, remove the no-longer-needed
token file:

```bash
sudo rm -- /opt/ggscale/state/bootstrap.token
```

Do not remove it until setup and sign-in succeed. Once an administrator exists,
gg-scale disables bootstrap setup and does not recreate the token on restart.

Continue with [Onboarding a New Game](onboarding): create a canary Account
Tenant, a test Game Project, and its API key. Run the
[Quickstart](Quickstart) from an external test client. This controlled canary
tests TLS, API-key resolution, PostgreSQL writes, player authentication, and
the client network path without using real player data.

Invite a test control-panel user to the canary tenant and exercise password
reset once. Those messages contain public links: confirm they use the configured
`https://api.example.com` origin, arrive successfully, and open the intended
control-panel page.

Before opening traffic to players, also test at least:

- signup, verification, login, token refresh, logout, and password reset;
- a WebSocket connection through the public HTTPS hostname;
- the exact browser origins, native builds, and server builds you will ship;
- one representative save/read, leaderboard, and matchmaking flow you use; and
- an alert generated by intentionally stopping the app during a maintenance
  window and then restoring it.

## 16. Back up and rehearse restore

PostgreSQL contains all tenant, project, player, session, and application data.
Take a logical backup now, before onboarding real users:

```bash
cd /opt/ggscale
backup_file="backups/ggscale-$(date -u +%Y%m%dT%H%M%SZ).dump"
sudo docker compose exec -T postgres pg_dump \
  --username ggscale_owner \
  --dbname ggscale \
  --format=custom > "$backup_file"
test -s "$backup_file"
sudo docker compose exec -T postgres pg_restore --list \
  < "$backup_file" | head
```

Immediately copy the dump to encrypted off-host storage with retention and
access controls. A backup left only in `/opt/ggscale/backups` does not protect
against VPS or disk loss.

Also back up these separately and encrypted:

- `/opt/ggscale/secrets/`;
- `/opt/ggscale/.env`;
- `/opt/ggscale/compose.yml` and `Caddyfile`; and
- the exact image names/digests used for the deployment.

Do not copy the live PostgreSQL volume directory as a substitute for a
database-aware backup.

Rehearse a restore into a disposable database on the same PostgreSQL instance:

```bash
cd /opt/ggscale
backup_file=backups/REPLACE_WITH_THE_BACKUP_TO_TEST.dump

sudo docker compose exec postgres dropdb \
  --username ggscale_owner \
  --if-exists ggscale_restore_test
sudo docker compose exec postgres createdb \
  --username ggscale_owner ggscale_restore_test
sudo docker compose exec -T postgres pg_restore \
  --username ggscale_owner \
  --dbname ggscale_restore_test \
  --no-owner < "$backup_file"
sudo docker compose exec postgres psql \
  --username ggscale_owner \
  --dbname ggscale_restore_test \
  --command "SELECT version, dirty FROM schema_migrations;"
```

Inspect row counts for several important tables and document the result. When
the rehearsal is complete, remove **only** the disposable database:

```bash
sudo docker compose exec postgres dropdb \
  --username ggscale_owner ggscale_restore_test
```

Automate backups on a schedule appropriate to the recovery-point objective,
monitor job success and backup age, and perform a restore rehearsal regularly.
A backup is not proven until it restores.

## 17. Monitor the live service

At minimum, alert on:

- external HTTPS failure or certificate expiry;
- the gg-scale container restarting or not running;
- PostgreSQL health and backup age;
- SMTP delivery failures;
- disk usage, inode usage, memory pressure, load, and clock synchronization;
- HTTP 5xx rate and latency; and
- application-specific canary failures.

Useful operator commands:

```bash
cd /opt/ggscale
sudo docker compose ps
sudo docker compose logs --since=15m ggscale
sudo docker compose logs --since=15m caddy
sudo docker compose logs --since=15m postgres
df -h
sudo docker system df
```

Container logs rotate at five 10 MB files per service. Ship logs off-host if
your incident-retention requirements exceed that local window. Do not enable
debug logging continuously on a live service unless you have reviewed its volume
and data exposure.

The public health endpoint intentionally requires no token. `/metrics` is on
the same listener but is protected by `METRICS_AUTH_TOKEN_FILE`.

## 18. Upgrade without using `latest`

Use a maintenance window for a single-host upgrade. gg-scale applies
forward-only database migrations as the new container starts, so review release
notes and backup first.

1. Verify the newest backup and off-host copy.
2. Record current image tags and digests.
3. Change only `GGSCALE_IMAGE` in `.env` to the reviewed release tag or digest.
4. Pull it without changing the running service.
5. Recreate gg-scale and watch migrations and startup.
6. Run the full acceptance checks before ending the window.

```bash
cd /opt/ggscale
sudo docker compose pull ggscale
sudo docker compose up -d --no-deps ggscale
sudo docker compose logs --tail=200 ggscale
curl -fsS https://api.example.com/v1/healthz
sudo docker compose exec postgres psql \
  --username ggscale_owner \
  --dbname ggscale \
  --command "SELECT version, dirty FROM schema_migrations;"
```

Do not assume an old app image can run safely after a new forward migration.
The reliable rollback for a migration-incompatible release is the documented
old stack plus a restore of the pre-upgrade database and matching secrets. Test
that procedure on an isolated test deployment.

Update Caddy and PostgreSQL patch releases separately, with the same backup,
review, and test steps. A PostgreSQL major-version change is a database
migration project, not an ordinary container tag change.

Never run this on a live stack unless permanent data deletion is the
explicit goal:

```text
docker compose down -v
```

Plain `docker compose down` preserves named volumes; `-v` deletes the database
and Caddy volumes.

## Troubleshooting

### Caddy returns 502

The app is unavailable on the frontend network. Check:

```bash
sudo docker compose ps
sudo docker compose logs --tail=200 ggscale
sudo docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

Fix the gg-scale startup error first. Caddy's active health check will return the
backend to service after `/v1/healthz` recovers.

### Certificate issuance fails

Confirm the hostname resolves publicly to this VPS, remove a broken `AAAA`
record, allow inbound TCP 80/443 in both firewalls, and make sure no CDN proxy is
enabled. Then inspect `docker compose logs caddy`. Preserve `caddy_data` while
troubleshooting.

### gg-scale reports a database role assertion error

The runtime URL is using the owner or another privileged login, or the role
initializer did not run because the volume was already initialized. Verify that
`DATABASE_URL_FILE` names `ggscale_runtime`, `DB_MIGRATE_URL_FILE` names
`ggscale_owner`, and the roles match the least-privilege query in step 11.

### gg-scale reports a dirty migration

Stop public traffic, preserve logs, and take a storage-level snapshot if your
provider supports one. Inspect the failed migration and current
`schema_migrations` row. The `ggscale-server migrate force <version>` command is
a repair tool, not a routine retry; use it only after identifying the last
successfully applied migration and understanding any partially applied SQL.

### SMTP authentication or TLS fails

Check the provider's exact hostname, port, username format, sender verification,
and IP restrictions. Use `starttls` for a relay that advertises STARTTLS,
normally on 587, and `implicit` for TLS-on-connect, normally on 465. Do not switch
to `off` to make an internet relay work.

### Every player appears to come from one IP

This guide assumes Caddy is the only public proxy and uses
`X-Forwarded-For` plus the private frontend CIDR. If a CDN or load balancer was
added in front of Caddy, configure its address ranges as Caddy trusted proxies
and re-evaluate the complete forwarded-header chain. Never broadly trust all
internet addresses to supply a client-IP header.

### Browser requests fail while native clients work

Compare the browser's exact `Origin` header with `CORS_ALLOWED_ORIGINS`. Add the
full scheme, hostname, and non-default port where applicable, separated by
commas. Do not use a wildcard on a live deployment.

## Final go-live checklist

- [ ] DNS `A` and any `AAAA` records resolve to working addresses.
- [ ] Provider firewall and UFW expose only intended ports.
- [ ] PostgreSQL 5432 and gg-scale 8080 are not public.
- [ ] Images use reviewed release tags or digests, not `latest`.
- [ ] `ENV=prod`; all startup hardening checks pass.
- [ ] Migration owner and runtime database identities are separate.
- [ ] HTTPS is valid, HTTP redirects, and renewal data is persistent.
- [ ] Metrics returns 401 without its bearer token.
- [ ] Allowed and denied CORS origins behave as expected.
- [ ] First-admin verification and another email flow succeed through SMTP.
- [ ] SPF and DKIM pass for delivered mail; DMARC is published deliberately.
- [ ] A canary project passes the API and WebSocket flows used by the game.
- [ ] Database and secret backups exist off-host and a restore was rehearsed.
- [ ] External health, functional canary, disk, container, database, SMTP, and
  backup-age alerts are active.
- [ ] App restart and VPS reboot recovery were tested in a maintenance window.

For every runtime setting named here, see [Configuration Reference](Configuration-Reference).
For ongoing security decisions, see [Security](Security).
