# Game Server Fleet (beta)

The fleet allocates dedicated game servers on demand instead of asking you to run them yourself. It is **beta** and not part of the GA feature set, so expect it to change.

## Enabling it

The fleet is off by default. An operator turns it on with `FEATURE_FLEET_ENABLED` and picks a backend with `FLEET_BACKEND`:

- **Agones** runs game servers on Kubernetes with Agones for lifecycle and autoscaling.
- **Plugin** hands allocation to an out-of-tree gRPC plugin for custom infrastructure, selected with `FLEET_BACKEND=plugin:<name>` and discovered through `FLEET_PLUGIN_DIR`.

The former in-process Docker backend has been removed. For a single-host allocator, use a fleet plugin rather than `DOCKER_*` or `GAME_SERVER_PUBLIC_IP` settings.

See the [Configuration Reference](Configuration-Reference) for the full backend settings.

## Access control

Fleet allocation is gated twice. The API key needs the `fleet` scope, and the Account Tenant needs the `dedicated_servers` entitlement. A caller missing either gets `403`.

## Allocating through matchmaking

The usual way to get a server is the `fleet_allocation` matchmaking mode. A matched group is handed a provisioned server's address in the ticket result. See [Matchmaking](Matchmaking).

## Agones lifecycle

On the Agones backend, your server binary must follow the Agones SDK lifecycle: call `Ready()` on startup, answer `Health()` checks, and handle `Shutdown()`. Describe the deployment in a `Fleet` custom resource that sets the transport, health check delays, port policy, and the pinned image digest.

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/fleets/*` operations. The k3s and Agones test stack lives in the `bw-ops` repo under `dev/fleet-agones/`.
