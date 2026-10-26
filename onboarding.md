# Onboarding a New Game

Do the [Quickstart](Quickstart) first. It starts the server, creates the first admin, an Account Tenant, a Game Project, and a publishable key.

This page continues from there. It adds your team and connects a game client. The steps use the local stack. For a hosted deployment, use its URL in place of `http://localhost:8080`.

## 1. Invite your team

Other people get access to the control panel through an invite.

1. Open the **Team** page of your Account Tenant. Click **+ Invite teammate**.
2. Type the email of your teammate and select a role. [Core Concepts](Core-Concepts#control-panel-user) explains the roles.
   - Tenant admin: manages Game Projects, API keys, players, the team, and settings.
   - Tenant member: can sign in, but cannot open the pages of the Account Tenant.
3. Click **Send invite**.

You cannot invite a person as `owner`. The person who creates the Account Tenant is its owner.

The invite email has a link that is valid for 3 days. On the local stack, the email goes to Mailpit at http://localhost:8025. A new teammate sets a password. A teammate who already has an account signs in.

## 2. Connect a game client

A game client calls the HTTP API directly or uses an SDK. See [Client SDKs](Client-SDKs). Use a publishable key in the client. [Core Concepts](Core-Concepts#api-key) explains the headers.

A typical player session has these steps:

1. Sign the player in. Start with `POST /v1/auth/anonymous`. Later, link an email or a Steam account. The player keeps their data. See [Account Linking](Account-Linking). Email and password, Steam, and custom-token sign-in are also available.
2. Call player features with the session token, for example cloud saves, scores, and friends.
3. To find a match, create a ticket with `POST /v1/matchmaker/tickets`. Get the result from the WebSocket, or poll the ticket. A group of players can queue together as a [party](Parties).
4. Connect the players with the match result.

Email sign-up sends a verification email. On the local stack, it goes to Mailpit.

## 3. Quotas

Each Account Tenant has a tier class. The class sets limits, for example open sessions and stored data. The control panel shows the usage and the limits. An Account Tenant admin can request a change from the same page.

On a self-hosted server, the class limits apply only to Account Tenants that have quota enforcement on. Some limits always apply. See [Quotas, Tiers, and Entitlements](Quotas-Tiers-and-Entitlements).

## 4. Game server hosting (optional)

P2P game modes do not need a dedicated game server. If your game uses an authoritative server, you have two options:

- Run the server yourself and list it in the [Server Browser](Server-Browser).
- Use the [Game Server Fleet](Game-Server-Fleet) to start servers when a match needs one.

Both are part of the fleet feature, which is beta. The server must have `FEATURE_FLEET_ENABLED=true`. The API key needs the `fleet` scope, and the Account Tenant needs the `dedicated_servers` grant.
