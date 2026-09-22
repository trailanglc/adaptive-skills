# Identity and access

## Authentication and account lifecycle

Prefer a mature identity provider or established authentication library over custom protocols. Define registration, verification, login, logout, credential change, account recovery, suspension, and deletion behavior relevant to the product. Avoid revealing whether an account exists through response text or materially different timing where enumeration matters.

If the application stores passwords, use a maintained password-hashing implementation with a currently recommended password hashing algorithm and parameters. Store hashes, not reversible passwords. Support gradual rehashing when parameters change. Never implement password hashing or token signing primitives directly.

Apply stricter throttling and monitoring to login, recovery, verification, and MFA operations. Rate limits complement strong authentication and do not replace it. Recovery, backup codes, and email or SMS reset must not be weaker than primary login. Prefer the identity provider's authenticator or a maintained TOTP/WebAuthn library; do not implement attestation or OTP checking by hand. Require step-up authentication before password, MFA factor, or privilege changes.

Compare passwords, recovery tokens, API keys, and other secret bytes with the language's timing-safe primitive. Do not use ordinary equality on secret material.

## Sessions and tokens

Choose sessions or tokens from deployment and revocation needs. Do not default to long-lived bearer tokens in browser storage. Define issuance, expiry, renewal, logout, revocation, device or session visibility where needed, and behavior after password or privilege changes.

For cookie sessions, use `HttpOnly`, `Secure`, an appropriate `SameSite` policy, narrow domain/path scope, and server-side CSRF protection when the browser automatically sends credentials on state-changing requests. Regenerate or replace the session identifier after login and material privilege changes.

For JWTs, verify algorithm, signature, issuer, audience, time claims, and key selection with a maintained library. Keep claims minimal and account for revocation or stale privileges. Decoding a token is not verification.

## Authorization

Deny by default and validate permission on every protected server request. Check the operation against the specific object and tenant, not only a general role. Treat identifiers, tenant IDs, roles, prices, ownership fields, and approval state from the client as untrusted.

A gateway or upstream service may authenticate a caller, but the service performing the operation still verifies the integrity, issuer, audience, expiry, and relevant scope of the assertion it accepts, then authorizes the current object and action. Do not trust plain user, role, or tenant headers merely because traffic is internal.

Central middleware can establish identity and broad route policy, but object-level authorization usually belongs close to the use case and data access. Administrative interfaces require the same server-side controls as APIs. Hiding a route or button, and client-side feature flags or experiments, are not authorization.

Use database row-level security only when the database and tenant model support it well. Treat it as an enforcing layer or defense in depth with explicit connection identity and policy tests, not as a universal requirement or substitute for correct application authorization.

Test anonymous access, wrong-role access, same-role access to another user's object, cross-tenant access, disabled accounts, stale sessions after privilege changes, and authorization failure without partial side effects. Log security-relevant access failures without credentials or sensitive payloads.
