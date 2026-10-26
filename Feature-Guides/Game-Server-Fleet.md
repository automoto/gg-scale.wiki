# Game Server Fleet (beta)

The fleet gives you dedicated game servers when a match needs one. This feature is beta. It is not part of the GA feature set, and it can change.

## Turn it on

The fleet is off by default. The operator sets `FEATURE_FLEET_ENABLED=true` and selects a backend with `FLEET_BACKEND`:

- `agones` runs game servers on Kubernetes. [Agones](https://agones.dev/site/docs/) controls their lifecycle and autoscaling.
- `plugin:<name>` sends allocation to an out-of-tree gRPC plugin for your own infrastructure. The server finds the plugin binary in `FLEET_PLUGIN_DIR`.

There is no Docker backend. For a single-host allocator, use a fleet plugin. The `DOCKER_*` and `GAME_SERVER_PUBLIC_IP` settings do not exist.

See [Configuration Reference](Configuration-Reference#fleet-beta) for all fleet settings.

## Access control

| Requirement | Without it |
| --- | --- |
| The Account Tenant or Game Project has the `dedicated_servers` feature grant ("Dedicated game-server fleets"). | `403`. |
| The API key has the `fleet` scope. | `403`. |
| The server has a fleet backend. | `503 fleet backend not configured`. |

An Account Tenant can ask for the grant with a change request. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements).

## Create a fleet template

A fleet template connects a fleet name in GG Scale to your backend. Each Game Project has its own templates.

1. In the control panel, open the Game Project and select **Fleets**.
2. Select **New fleet**.
3. Type a **Name**. Matchmaking tickets use this name in the `fleet` field.
4. Select the backend and fill in its settings:
   - Agones: `fleet_name` is the name of the Agones `Fleet` resource. `namespace` is optional. The default is `AGONES_NAMESPACE`. You can add selector labels.
   - Plugin: add the key and value pairs that your plugin reads.

To create a template, you need the `dedicated_servers` grant. You also need the grant for the backend: `fleet_agones_backend` or `fleet_plugin_backend`.

A ticket with a `fleet` name that has no template gets `400 unknown fleet`.

## Allocate through matchmaking

The usual way to get a server is the `fleet_allocation` matchmaking mode. The matched group gets the address of a new server in the ticket result. See [Matchmaking](Matchmaking#result-modes).

## Agones lifecycle

On the Agones backend, your server binary must use the [Agones SDK](https://agones.dev/site/docs/guides/client-sdks/). It calls `Ready()` when it starts, sends `Health()` pings, and calls `Shutdown()` when the match ends. You describe the deployment in an [Agones Fleet](https://agones.dev/site/docs/reference/fleet/) resource.

## Related

- [Server Browser](Server-Browser) lists dedicated servers that stay up between matches. It uses the same feature grant.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/fleets/*` operations.
