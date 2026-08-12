# Feature Guides

ggscale bundles the backend services a multiplayer game needs, so you do not assemble them yourself. All data lives in Postgres and is isolated by Account Tenant and Game Project, so one game's records are never visible to another.

This page is the map. Each feature below links to its own guide, and every guide covers one thing: what it does, the auth and config it needs, one example of the common case, and the errors you will hit. The guides stay small on purpose. For exact request and response fields, every parameter, and every status code, read the [API reference](https://automoto.github.io/ggscale-api-docs/).

## Player and session management

Who a player is, and who they play with.

- [Authentication and Players](Authentication-and-Players) covers anonymous, email/password, Steam, and custom-token sign-in, plus verification, password recovery, and player lifecycle. A global player account links one person's identity across your games.
  - [Account Linking](Account-Linking) is the recommended flow: start anonymous, then attach email or Steam later without losing saves, scores, or friends.
  - [Player Disable and Data Deletion](Player-Data-Deletion) explains reversible deactivation, per-project deletion requests, cancellation, and the permanent purge after a grace period.
  - [Steam Sign-In](Steam-Sign-In) exchanges a Steamworks ticket for a session, with no developer backend.
  - [Custom Token Sign-In](Custom-Token-Sign-In) exchanges a JWT your backend signed, verified by public key, to bridge an existing account system.
- [Player Profiles](Player-Profiles) hold the per-Game Project identity fields and expose public single-player and batch lookups. The display name lives on the global account and shows in friends lists and leaderboards.
- [Friends and Presence](Friends-and-Presence) handle shareable friend codes, friend requests, blocks, online state, and short status updates pushed over WebSocket.
- [Game Sessions and Invites](Game-Sessions-and-Invites) let players open a pre-game room with a 6-character join code and send short-lived invites.
- Remote addresses store a player's opaque connect handles, such as a Steam ID. A player reads and replaces their own at `/v1/account/remote-addrs` and reads an accepted friend's at `/v1/friends/{player_id}/remote-addrs`. This one has no separate guide; see the [API reference](https://automoto.github.io/ggscale-api-docs/).

## Data storage

Saving player state, and ranking players against each other.

- [Cloud Saves](Cloud-Saves) give each player a JSON store for saves and settings, with `If-Match` optimistic concurrency so a stale write fails instead of overwriting newer data.
- [Leaderboards](Leaderboards) are ranked scoreboards, server-authoritative by default with opt-in client submission. They carry `best`/`set`/`incr` operators and scheduled resets into readable periods. A read returns the `top`, around-me, or friends view of the current period.

## Live configuration

Values you change without shipping a client build.

- [Remote Config](Remote-Config) is a per-Game Project JSON object for kill switches, balance parameters, and the minimum supported client version. It is fetched before login with `GET /v1/config` and revalidated with an ETag.

## Multiplayer connectivity

Getting players into the same match and keeping them connected.

- [Matchmaking](Matchmaking) pairs players by mode, region, roster size, and mutual property queries. A ticket returns a roster (`match_only`), a joinable game session (`game_session`), or a dedicated server (`fleet_allocation`, beta), with WebSocket delivery and polling recovery.
- [Realtime WebSocket Events](Realtime-WebSocket-Events) push presence, invites, and match results over one hub. A missed event is recoverable by polling.
- [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) cover the direct peer handshake, with an optional TURN relay for players that NAT keeps apart.
- [Session Browser](Session-Browser) lists open, public game-session lobbies so a player can pick one and join. It is the P2P server-browser flow, alongside matchmaking and join codes.
- [Server Browser](Server-Browser) suits persistent dedicated servers. A server heartbeats into a registry, and players list it and join directly.

## Game server fleet (beta)

- [Game Server Fleet](Game-Server-Fleet) allocates dedicated servers on demand against infrastructure you already run. The backend is a config switch: Agones for Kubernetes or a gRPC plugin for custom infrastructure. It is gated by the `fleet` key scope and the `dedicated_servers` entitlement. This feature is beta.

## Server-authoritative writes

Writes a trusted server makes on a player's behalf, so a modified client cannot forge them.

- [Server-Tier API](Server-Tier-API) is the set of `/v1/server/…` routes. A dedicated server or backend calls them with a secret key alone, naming the player by `player_id`, to submit scores and write cloud saves. Publishable keys are rejected.

## Common headers

Two headers cover almost every call. See [Core Concepts](Core-Concepts) for how they fit.

- `Authorization: Bearer <api_key>` on every request.
- `X-Session-Token: <access_token>` on calls that act for a signed-in player.

## Errors

Every error returns `application/problem+json` (RFC 7807) with a `status`, a `title`, and a `detail` string. The feature pages call out the ones you meet most. The complete list is in the API reference.

## API reference

The full [API reference](https://automoto.github.io/ggscale-api-docs/) documents every `/v1` endpoint: its path, parameters, request and response bodies, and status codes. It is grouped into the same feature sections as this page.

The reference is generated from `openapi.yaml` at the repository root, which is the source of truth. Run `make openapi` to regenerate it.
