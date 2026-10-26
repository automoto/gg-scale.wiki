# P2P Connectivity and TURN Relay

The peer-to-peer modes of GG Scale let players connect directly to each other. Some players cannot reach each other through NAT. For them, the optional TURN relay sends the traffic.

## The recommended handshake (`game_session`)

1. Each player queues a `game_session` matchmaking ticket.
2. The match gives `session_id`, `join_code`, `host_player_id`, and the roster.
3. The host joins the session and registers its endpoint through the normal join and heartbeat flow. Peers read the host endpoint from the session.
4. Peers connect directly.

For WebRTC, peers can exchange SDP through the session signals. See [Game Sessions and Invites](Game-Sessions-and-Invites#signaling).

## Bring your own signaling (`match_only`)

`match_only` gives you the same match and host with no session. Peers exchange connection data through the roster `attributes`, for example a platform lobby id. You can also use your own signaling. Each matched peer can see the attributes. The limit is 4 KiB for each ticket.

## TURN relay

When a direct connection fails, a relay sends the traffic between peers. To get short-lived credentials, call `POST /v1/relay/credentials`. You can add a `match_id` to limit the credentials to one match. The response contains:

- `username`, `password`, `ttl`, and `realm`.
- `urls` and `stun_urls` for your ICE configuration.
- `region`, the region of the listed relays.

To prefer relays in one region, add `?region=<name>`.

The relay is off by default. It needs all of these:

- The operator sets `FEATURE_P2P_RELAY_ENABLED=true` and `RELAY_SHARED_SECRET`. The operator also runs a relay in the API server or registers relay nodes. See [Relay Operations](Relay-Operations).
- A platform admin grants "P2P relay (TURN)" to the Account Tenant. An Account Tenant admin can request it as a change request. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements#entitlements).
- The API key has the `p2p_relay` scope.

Without the grant or the scope, the request returns `403`.

## Example

```bash
curl -s -X POST "http://localhost:8080/v1/relay/credentials?match_id=mm_5f3a9c1d2e4b6a70" \
  -H "Authorization: Bearer <api_key>" \
  -H "X-Session-Token: <access_token>"
```

[Full reference](https://automoto.github.io/ggscale-api-docs/): the `/v1/relay/credentials` operation. See also [Matchmaking](Matchmaking) and [Game Sessions and Invites](Game-Sessions-and-Invites).
