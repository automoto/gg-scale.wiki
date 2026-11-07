# GG Scale

GG Scale is an open-source backend for multiplayer games. It is one Go binary and one Postgres database.

It gives you these features:

- Player sign-in: anonymous, email and password, Steam, and custom token.
- Google sign-in for the player website and the control panel.
- Account linking and account recovery.
- Cloud saves, remote config, and leaderboards.
- Friends, presence, game sessions, and parties.
- Matchmaking and a P2P relay (TURN).
- A dedicated-server fleet and a server browser. Both are beta.
- An MCP endpoint for coding agents.

A deployment can run on one VPS. You can add more hosts and regions later. You do not need a message broker or a separate cache.

## Where to go next

- To connect your game, start with the [Quickstart](Quickstart). Then read [Core Concepts](Core-Concepts) and the [Feature Guides](Feature-Guides).
- To find a route, use the [API reference](https://automoto.github.io/ggscale-api-docs/). It lists every endpoint.
- To use the hosted service, sign up at [ggscale.com](https://ggscale.com).
- To run your own server, follow [How to Self-Host GG Scale on a VPS](How-to-Self-Host-gg-scale-on-a-VPS).
