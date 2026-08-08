# Client SDKs

You can integrate with ggscale two ways: through a supported language SDK, or by calling the API directly.

The generated [API reference](https://automoto.github.io/ggscale-api-docs/) documents every feature and route.

## SDKs

The SDKs provide helpers for authentication, the session token header, typed request and response bodies, realtime events, and matchmaking polling recovery, so you do not hand-roll them.

- **Go**: [`github.com/automoto/ggscale-go`](https://github.com/automoto/ggscale-go). Full coverage of the `/v1` API. Install with `go get`, then follow the repo's README.
- **C#**: [`github.com/automoto/gg-scale-sdk-C-Sharp`](https://github.com/automoto/gg-scale-sdk-C-Sharp) a generic library that supports Unity, Godot, and MonoGame.

Each SDK keeps its own guide and versioning in its repository, so this wiki links out instead of duplicating them.

## Raw HTTP

You do not have to use an SDK. Every feature is reachable by making direct HTTP calls, and the API contract is described in `openapi.yaml` at the repository root. You can generate a client for any language from that spec, or call the endpoints with any HTTP library.

Two headers cover most calls: the API key on every request, and the session token for calls that act for a player. See [Core Concepts](Core-Concepts) for how they fit, and [Using the API](api_routes) for the authentication headers, the base URL, and where the rendered endpoint reference lives.
