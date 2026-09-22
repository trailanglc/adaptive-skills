# OAuth, service identity, and realtime connections

## OAuth and OpenID Connect

Use a maintained provider SDK or protocol library and the provider's current documentation. Prefer authorization code flow with PKCE for public clients and follow current OAuth security best practice. Do not implement OAuth or OpenID Connect message validation by hand.

Bind the authorization response to the initiating browser using strong, single-use state. For OpenID Connect, validate nonce where required and verify issuer, audience, signature, time claims, and the provider-specific subject identity. Use exact registered redirect URIs; do not accept arbitrary callback or post-login destinations.

Protect authorization codes and refresh tokens from replay and leakage. Keep provider client secrets and token exchange in server-only code when the client type requires a secret. Define refresh-token rotation, revocation, logout, provider outage, consent changes, and behavior when account attributes change.

Account linking is a privileged operation. Do not automatically merge accounts based only on an unverified or mutable email address. Require proof for both identities or a product-approved recovery flow, and prevent an attacker from pre-linking their identity to a victim's account.

## Machine-to-machine identity

Separate user sessions from service credentials. Give each workload an identity with minimal scopes, audience, environment, and lifetime. Prefer workload identity or short-lived credentials when the platform supports it; avoid one shared long-lived API key across services.

The receiving service verifies the credential and still authorizes the requested operation and tenant or resource. Define key or certificate rotation, overlap, revocation, clock skew, audit identity, and failure behavior. Never forward a powerful service credential to the browser.

## WebSocket and Server-Sent Events

Authenticate the initial connection and authorize each subscription, channel, room, or resource. A valid connection does not grant access to every message topic. Re-evaluate or close connections when sessions expire, accounts are disabled, or privileges change where the risk requires it.

For browser WebSockets, validate the `Origin` against an explicit allowlist and account for cross-site WebSocket hijacking when cookies authenticate the handshake. Do not place long-lived credentials in query strings that enter logs; use an appropriate handshake or short-lived connection credential.

Validate message type, schema, size, rate, and legal state. Bound connections, subscriptions, outbound buffers, and processing work. Apply backpressure and close abusive or idle connections. Avoid reflecting confidential error details.

For SSE, enforce authorization before starting the stream, set private/no-store caching where appropriate, handle reconnect credentials and event IDs safely, and stop work when the client disconnects. Test another user's channel, stale authorization, oversized messages, reconnect, and resource exhaustion.
