# Client SDKs

You can connect your game to GG Scale through an SDK, or you can call the HTTP API directly.

## SDKs

The SDKs do these tasks for you: sign-in, the session token header, typed request and response bodies, realtime events, and matchmaking poll recovery.

The SDKs are written by hand. Tests check them against the API spec.

- Go: [`github.com/automoto/ggscale-go`](https://github.com/automoto/ggscale-go). It covers the `/v1` routes that game code uses. Install it with `go get github.com/automoto/ggscale-go`. Then follow its README.
- C#: [`github.com/automoto/gg-scale-sdk-C-Sharp`](https://github.com/automoto/gg-scale-sdk-C-Sharp). One library supports Unity, Godot, and MonoGame. There is no NuGet or Unity UPM package yet. Clone the repository and follow its README.

Each SDK has its own guide and version numbers in its repository.

## Raw HTTP

You do not need an SDK. You can call every feature with an HTTP library. The API spec is [`openapi.yaml`](https://github.com/automoto/gg-scale/blob/main/openapi.yaml) in the server repository. You can make a client for other languages from that file.

- [Core Concepts](Core-Concepts#api-key) explains the API key and session token headers.
- [Using the API](api_routes) gives the base URL, the error format, and the limits.
- The [API reference](https://automoto.github.io/ggscale-api-docs/) lists every route.
