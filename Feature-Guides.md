# Feature Guides

GG Scale gives you the backend services that a multiplayer game needs. All data is in Postgres. Each Account Tenant and each Game Project has its own data. One game cannot see the records of a different game.

Each guide covers one feature. It tells what the feature does, the keys and settings it needs, one example, and the common errors. For all fields and status codes, see the [API reference](https://automoto.github.io/ggscale-api-docs/). The reference uses the same feature groups as this page.

[Core Concepts](Core-Concepts#api-key) explains the request headers. [Using the API](api_routes#error-shape) explains the error format.

## Players and sign-in

- [Authentication and Players](Authentication-and-Players) covers anonymous, email and password, Steam, and custom-token sign-in. It also covers email verification, password recovery, and the player lifecycle.
  - [Account Linking](Account-Linking) is the recommended flow. Start anonymous, then add an email or Steam later. The player keeps saves, scores, and friends.
  - [Player Disable and Data Deletion](Player-Data-Deletion) covers disable, deletion requests, cancellation, and the permanent purge after a grace period.
  - [Steam Sign-In](Steam-Sign-In) exchanges a Steamworks ticket for a session. You do not need your own backend.
  - [Custom Token Sign-In](Custom-Token-Sign-In) exchanges a JWT that your backend signs. Use it to connect an account system that you already have.
- [Player Accounts](Player-Accounts) covers the account website for global player accounts. A global account links one person across your games.
- [Player Profiles](Player-Profiles) covers the profile fields of a player in a Game Project, and public lookups for one or more players. The display name is on the global account. Friends lists and leaderboards show it.
- [Friends and Presence](Friends-and-Presence) covers friend codes, friend requests, blocks, and a presence string that the WebSocket pushes to friends.
- [Game Sessions and Invites](Game-Sessions-and-Invites) covers pre-game rooms with a 6-character join code, and short-lived invites.
- Remote addresses hold up to 4 connect addresses of a player. The types are `ip`, `dns`, and `iroh`. A player reads and replaces their own at `/v1/account/remote-addrs`. A player reads the addresses of an accepted friend at `/v1/friends/{player_id}/remote-addrs`. See [Friends and Presence](Friends-and-Presence#remote-addresses).

## Data storage

- [Cloud Saves](Cloud-Saves) gives each player a JSON store for saves and settings. `If-Match` stops a write that would replace newer data.
- [Leaderboards](Leaderboards) are ranked score tables. They are server-authoritative by default. A board can allow client submission. A board uses the `best`, `set`, or `incr` operator, and can reset on a schedule into periods. You can read the top scores, the scores around the player, or the scores of friends.

## Live configuration

- [Remote Config](Remote-Config) is one JSON object for each Game Project. Use it for kill switches, balance values, and the minimum client version. A client gets it with `GET /v1/config` before sign-in, and uses an ETag to check for changes.

## Multiplayer

- [Matchmaking](Matchmaking) groups players by mode, region, roster size, and property queries. A match result is a roster (`match_only`), a game session (`game_session`), or a dedicated server (`fleet_allocation`, beta). The result comes over the WebSocket, and you can also poll for it.
- [Parties](Parties) let a group of players queue for matchmaking as one unit.
- [Realtime WebSocket Events](Realtime-WebSocket-Events) push presence, invites, party changes, and match results. If a client misses an event, it can poll for the same data.
- [P2P Connectivity and TURN Relay](P2P-Connectivity-and-TURN-Relay) covers the direct connection between peers. A TURN relay can connect peers that NAT keeps apart.
- [Session Browser](Session-Browser) lists open, public game sessions. A player selects one and joins it.
- [Server Browser](Server-Browser) (beta) lists dedicated servers. Each server sends heartbeats to a registry. Players get the list and connect to a server directly. It is part of the fleet feature.

## Game server fleet (beta)

- [Game Server Fleet](Game-Server-Fleet) starts dedicated servers when a match needs one. It uses infrastructure that you already run. A setting selects the backend: Agones for Kubernetes, or a gRPC plugin for other infrastructure. It needs the `fleet` key scope and the `dedicated_servers` grant.

## Server-authoritative writes

- [Server-Tier API](Server-Tier-API) is the group of `/v1/server/...` routes. A dedicated server or backend calls them with a secret key. It names the player by `player_id`. It can submit scores and write cloud saves. A modified client cannot fake these writes. The routes refuse publishable keys.

## Coding agents

- [MCP Server](MCP-Server) lets a coding agent set up a Game Project and find why online play fails. The agent uses a token for one Game Project. A token can always read, and it needs a scope for each group of writes. The endpoint is off by default.
