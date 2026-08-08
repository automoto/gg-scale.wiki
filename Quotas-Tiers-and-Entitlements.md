# Quotas, Tiers, and Entitlements

This is an operator page. It explains what limits an Account Tenant carries and how a
default self-hosted deployment stays out of their way.

## Tier classes

Every Account Tenant sits in a tier class. The class sets the Account Tenant's quotas, such as
the number of open sessions and the amount of stored data. Higher classes carry
larger limits. The control panel shows an Account Tenant's current usage against its
limits.

## Entitlements

Some features are gated by an entitlement rather than a numeric limit.
`feature_grants` records what an Account Tenant is entitled to, for example dedicated
game-server allocation. An Account Tenant without the grant cannot use the feature even
when the server has it enabled. This is how billing and plan level map to
feature access.

## Self-hosters are uncapped by default

A default self-hosted deployment does not enforce quotas. New Account Tenants are created
unenforced unless you set `QUOTAS_ENFORCE_NEW_TENANTS=true`, and existing Account Tenants
stay as they are. Run your own hardware, and the limits do not apply until you
choose to turn them on.

Enforcement matters mainly on a managed deployment, where each Account Tenant pays for a
tier and the entitlement API applies the tier and grants from an external billing
service.

## Change requests

An Account Tenant admin can request a quota change from the control panel. An operator
reviews and applies it. The request flow keeps a record of who asked for what,
so each raise is reviewed and logged.

See [Configuration Reference](Configuration-Reference) for the enforcement and
entitlement-API switches.
