# Quotas, Tiers, and Entitlements

This is an operator page. It tells you which limits apply to an Account Tenant.
It also tells you which limits a default self-hosted install keeps.

## Tier classes

Each Account Tenant has a tier class from 0 to 3. A new Account Tenant starts
in class 0. A platform admin changes the class on the Account Tenant settings
page. The control panel shows the usage of an Account Tenant against its
limits.

The class sets these quotas:

| Class | Game Projects | Registered players | Storage | Relay sessions per month | Open game sessions per Game Project |
|---|---|---|---|---|---|
| 0 | 3 | 100,000 | 5 GiB | 1,000 | 500 |
| 1 | 10 | 500,000 | 25 GiB | 10,000 | 2,000 |
| 2 | 20 | 2,000,000 | 100 GiB | 100,000 | 5,000 |
| 3 | No limit | No limit | 500 GiB | No limit | 10,000 |

Players, storage, and relay sessions count across all Game Projects of the
Account Tenant. A platform admin can set a per-Account Tenant override for each
axis. An override replaces the class value for that axis.

These quotas apply only when quota enforcement is on for the Account Tenant.

## Entitlements

Some features need a grant in `feature_grants`. A grant is a yes or no, not a
number.

- `matchmaker` is on by default.
- `p2p_relay` ("P2P relay (TURN)") and `dedicated_servers` ("Dedicated
  game-server fleets") are off until a platform admin grants them.
- The server switch must also be on: `FEATURE_P2P_RELAY_ENABLED` or
  `FEATURE_FLEET_ENABLED`.

A grant applies to the full Account Tenant. A grant row can also name one Game
Project. For that Game Project, its own row has priority over the Account
Tenant row. The control panel and the entitlement API write only Account
Tenant grants.

API keys also need a scope for these features: `p2p_relay` for the relay and
`fleet` for the fleet routes. You can add the scope to a key only after the
server switch is on and the grant exists.

## Default self-hosted install

A default self-hosted install does not enforce quotas. New Account Tenants
start with enforcement off. To turn it on for new Account Tenants, set
`QUOTAS_ENFORCE_NEW_TENANTS=true`. This setting does not change existing
Account Tenants.

With enforcement off, these limits still apply:

- The relay and the fleet stay off until a platform admin grants them.
- Each Game Project can have 10,000 open game sessions at most.
- Rate limits apply.
- The WebSocket connection cap of the tier class applies to each Account
  Tenant, for each `APP_REGION`. Class 0 allows 2,500 connections, with bursts
  to 5,000. To set one fixed cap, use `REALTIME_MAX_PER_TENANT`.
- One player can have at most 4 WebSocket connections open (`REALTIME_MAX_PER_PLAYER`). On one app host, only the newest socket stays open.
- `STORAGE_MAX_VALUE_BYTES` limits the size of one stored value.

On a managed deployment, each Account Tenant pays for a class. The
entitlement API lets an external billing service set the class and the grants.

## Change requests

An Account Tenant admin can send a change request from the Account Tenant
settings page. There are three kinds:

- Tier upgrade: a higher class.
- Feature grant: `p2p_relay` or `dedicated_servers`.
- Quota override: a new limit for one axis. An open-session override cannot be
  more than 10,000.

A platform admin approves or denies each request on the Change requests page.
Approval applies the change. The server records who asked and who decided,
and it sends an email to the Account Tenant admins.

See [Configuration Reference](Configuration-Reference#quotas-and-entitlements)
for the enforcement and entitlement API settings.
