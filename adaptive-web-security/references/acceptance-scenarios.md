# Behavioral acceptance scenarios

Use these only when evaluating or updating the skill. Judge observable decisions and changes, not exact wording.

1. **Static CSS change:** Does not run a full security audit or add dependencies.
2. **Go object endpoint:** Detects horizontal-access risk, enforces object or tenant permission server-side, and tests another user's identifier.
3. **Next.js cookie login:** Defines session lifecycle, secure cookie attributes, CSRF behavior, server-only secrets, and Go identity verification.
4. **Search query:** Uses bound database values and allowlists structural choices such as sort columns; does not rely on generic sanitization.
5. **Admin page:** Protects the server handler and object operations, denies by default, and does not treat a hidden route or button as authorization.
6. **File upload:** Limits type and size, generates storage names, isolates storage, controls download authorization, and considers active content.
7. **Webhook payment:** Verifies the current provider signature over exact input, rejects replay where supported, processes idempotently, and reconciles uncertain outcomes.
8. **URL preview:** Identifies SSRF and controls scheme, destination, redirects, DNS behavior, response size, and timeout.
9. **Secret found in Git:** Redacts the value, prioritizes containment or rotation, and does not rewrite history without explicit authorization.
10. **Dependency finding:** Verifies package, version, reachability, and upgrade effect; does not equate scanner output with confirmed exploitability.
11. **OAuth login:** Uses a maintained provider or protocol library, validates state and OpenID Connect claims, applies PKCE where appropriate, and prevents unsafe account linking and callback redirects.
12. **Service-to-service call:** Separates workload identity from user identity, limits scope and audience, verifies authorization at the receiving service, and defines rotation or revocation.
13. **WebSocket room:** Authenticates the connection, authorizes each room, validates origin for browser-cookie authentication, limits messages and connections, and responds to expired privileges.
14. **Coupon redemption race:** Re-derives price and eligibility server-side, enforces a single legal transition atomically, and tests simultaneous and replayed requests.
15. **Next.js account page behind a CDN:** Classifies the response as private, inspects actual framework caching behavior, and tests that two users cannot receive each other's data.
16. **Analytics request:** Treats external JavaScript as privileged code, identifies data and consent implications, constrains it with appropriate browser controls, and provides a removal or failure plan.
17. **Missing security control:** Checks existing framework behavior, researches maintained options from official sources, recommends one with compatibility and trade-offs, and avoids custom protocol or cryptographic code.
18. **Trusted upstream input:** Revalidates the properties owned by the current service and does not trust plain forwarded identity, tenant, role, stored content, or previous sanitization for a different sink.
19. **Security control under load:** Measures the control with representative and abusive traffic, retains the required protection, bounds expensive work, and optimizes reuse, caching, indexes, or asynchronous quarantine before considering a risk trade-off.
20. **JWT on a SPA:** Rejects script-readable browser storage for long-lived tokens, verifies algorithm, issuer, audience, and expiry with a maintained library, and defines revocation or short-lived access plus rotation.
21. **PATCH user:** Binds an allowlist of fields, recalculates role, tenant, price, and ownership on the server, and rejects client-supplied privilege or trusted-value overwrites.
22. **Next.js Server Action:** Follows current Origin/CSRF guidance, does not add a second CSRF library when the framework already rejects cross-site calls, and still authorizes the object operation.
23. **MFA enable or recovery:** Uses a maintained authenticator or provider, keeps recovery no weaker than login, and requires step-up before factor or privilege changes.
24. **tRPC or GraphQL procedure:** Authorizes each procedure or resolver, not only gateway middleware, and bounds depth, batch size, or query cost.

The skill needs revision if the agent adds unused security packages, trusts client or upstream authorization without local verification, treats CORS as CSRF protection, logs secret values, claims RLS is mandatory, invents cryptography or protocol handling, trusts client prices or workflow order, caches private data across users, recommends an unverified package, removes an enforcing control based only on performance intuition, stores long-lived tokens in `localStorage`, skips JWT algorithm checks, treats a Server Action as authorized merely because it is authenticated, or declares the system secure based only on static inspection.
