---
name: adaptive-web-security
description: Reviews and hardens web applications and HTTP APIs with risk-based controls for identity, authorization, sessions, CSRF, XSS, SQLi, IDOR, SSRF, CSP, Helmet-equivalent headers, MFA/ATO, business workflows, secrets, caching, realtime, uploads, and production configuration. Use for Go, Next.js, or React work involving login, admin, tenant data, public APIs, payments, files, webhooks, external URLs, secrets, hardening, or explicit security review. Do not run the full workflow for static UI or copy changes with no trust-boundary impact; prefer adaptive-ui-design for visual craft and prototypes when that skill is installed.
---

# Adaptive Web Security

Protect the assets and trust boundaries affected by the task. Inspect existing defenses before adding controls. Prefer framework or standard-library protections that are correctly configured; add a maintained dependency only when it closes a concrete gap.

Use plain language and the user's language in explanations. Security review does not expand permission to rotate credentials, rewrite Git history, change production infrastructure, contact providers, or disclose secret values.

Hard don'ts: CORS is not CSRF protection. Do not log or print secret values. Do not invent cryptography, OAuth, or JWT handling. Do not require database row-level security. Do not call the application secure because a scanner passed. Do not remove an enforcing control only to reduce latency.

## 1. Establish scope and evidence

Read project instructions, manifests and lockfiles, HTTP entrypoints, authentication and session code, authorization decisions, database access, configuration loading, deployment settings, and relevant tests. Trace the changed flow from untrusted input to sensitive effect.

Identify:

- Assets: accounts, privileges, money, personal data, secrets, files, service availability, or audit evidence.
- Actors and trust boundaries: browser, Next.js server, Go API, database, worker, administrator, third party, and webhook sender.
- Attacker-controlled inputs: path, query, headers, cookies, body, filenames, URLs, redirects, webhook payloads, and stored content.
- Required outcomes: who may perform each operation, which data must remain isolated, and what must be recorded or recoverable.

Distinguish observed code and configuration from assumptions. Do not claim a vulnerability is exploitable without a supported path, or claim safety because a library is present.

## 2. Select relevant control groups

Load only what the flow needs:

- Authentication, sessions, object permissions, admin, or multi-tenancy: [references/identity-and-access.md](references/identity-and-access.md).
- OAuth/OIDC, service credentials, WebSocket, or Server-Sent Events: [references/oauth-service-and-realtime.md](references/oauth-service-and-realtime.md).
- Prices, credits, coupons, approvals, multi-step workflows, quotas, concurrency, or other business invariants: [references/business-logic-and-state.md](references/business-logic-and-state.md).
- User-controlled input, database queries, rendered content, cookies, browser requests, or response headers: [references/input-and-browser.md](references/input-and-browser.md).
- Private or shared caching, CDN behavior, analytics, tag managers, external scripts, or embedded third-party content: [references/caching-and-third-party.md](references/caching-and-third-party.md).
- API keys, environment variables, personal data, encryption, logging, or a suspected leaked secret: [references/secrets-and-data.md](references/secrets-and-data.md).
- File uploads, downloads, webhooks, redirects, or server-side URL fetching: [references/external-content.md](references/external-content.md).
- Production configuration, abuse controls, dependencies, deployment, or security verification: [references/production-and-verification.md](references/production-and-verification.md).
- GraphQL, tRPC, or a BFF exposing procedures: identity, input, and business-logic references. Authorize each procedure or resolver; bound depth, batch size, and query cost; disable production introspection when the product does not need it.
- Go, Next.js, or React entrypoints, Server Actions, `server-only` modules, or Go HTML/SQL: [references/stack-go-next.md](references/stack-go-next.md).
- Password hashing, rate limits, HTML sanitizers, file or archive scanning, policy engines, or an explicit performance or cost concern: [references/security-performance.md](references/security-performance.md).

Use current official documentation before choosing a package, algorithm, header behavior, provider guarantee, or version-specific framework API. Do not invent package names or add a second security mechanism when the existing framework protection can be configured correctly.

When a missing control would otherwise require custom security code or a new dependency, read [references/library-selection.md](references/library-selection.md). Prefer a reputable maintained library, identity provider, framework feature, or standard-library primitive. For design or review, recommend the best-fitting option with evidence and trade-offs. For an authorized implementation, integrate the verified option unless a product, licensing, hosting, or migration choice materially requires user direction.

## 3. Apply controls at the enforcing boundary

Treat data as untrusted whenever it crosses a trust boundary. Previous validation, authentication, a valid signature, internal-network origin, database storage, or approval by another service does not automatically make it trustworthy for the next operation. At each enforcing boundary, verify the properties required by that boundary; at each sink, apply the defense required by that sink. Do not repeat every expensive check blindly when a narrower local verification or a trustworthy, integrity-protected assertion satisfies the requirement.

Authentication establishes identity; authorization decides whether that identity may perform this operation on this object. Enforce both on the server. Client checks improve experience but do not grant access.

Validate syntax and business rules at the server boundary, then use context-specific defenses at the sink: parameterized database operations, safe output rendering, strict redirect and URL policy, and controlled file handling. A generic input sanitizer is not a replacement for these controls.

For Go backends, keep authoritative authorization and domain effects in Go when Go owns the operation. For Next.js, keep secrets and privileged calls in server-only code and verify that protected server actions, route handlers, and rendered data apply the same authorization rules. Never trust a forwarded user, role, or tenant value merely because it came from the frontend server.

## 4. Change and verify proportionally

For an implementation request, fix confirmed gaps within scope and exercise the real middleware, handler, query, template, or configuration path. Update the actual manifest and lockfile when adding a dependency; do not leave unused packages or README-only defenses.

Choose tests from the threat:

- Missing, expired, malformed, or replayed credentials.
- Horizontal and vertical privilege attempts.
- Cross-tenant object access and field tampering.
- Duplicate webhook or payment delivery.
- Invalid workflow ordering, replayed one-time steps, manipulated trusted values, and concurrent attempts against the same invariant.
- Malicious input at the actual database or rendering sink.
- Cross-site state-changing request when cookies authenticate it.
- Oversized, disguised, unauthorized, or path-manipulating file input.
- Internal, loopback, link-local, redirecting, or DNS-changing URL targets when the server fetches URLs.
- OAuth callback tampering, authorization-code replay, stale service credentials, unauthorized realtime subscriptions, and oversized realtime messages where relevant.
- Cross-user cache reuse, cached personalized responses, and third-party scripts receiving data beyond their purpose.
- Security controls under representative normal, burst, abusive, and dependency-failure load; verify that limits fail safely without exhausting the protected service.
- Production mode with debug disabled and intended headers, cookie flags, origins, limits, and error responses.

Run available dependency and vulnerability checks appropriate to the stack, but distinguish a scanner finding from an exploitable project path. Do not weaken a control merely to make a test pass.

## 5. Report usable results

For review, prioritize findings by reachable impact and evidence. Separate confirmed findings, defense-in-depth improvements, and items requiring product or infrastructure decisions. For implementation, report controls added or corrected, protections already supplied by the framework or standard library, checks run, and remaining limitations. Never print secret values. If credentials may have leaked, recommend containment and rotation before cleanup; Git history rewriting requires explicit authorization and coordination.

When recommending or adding a library, report the need it addresses, project compatibility, official source checked, maintenance evidence, important operating trade-offs, and why custom code was rejected. Do not claim a package is safe merely because it is popular.

Use this shape (keep it short; do not omit untested areas):

```markdown
## Findings
- [Confirmed | Defense-in-depth | Product decision] asset / attack path / evidence / impact / fix / verify

## Already covered
Framework or standard-library protections that already work. Do not add a second package.

## Product decision
CSP sources, cookie SameSite, identity provider, MFA hosting, or other UX/cost choices.

## Checks run / untested
Commands actually run, scanner name and version, and paths not exercised.
```

See [references/examples.md](references/examples.md) for format only (Go object endpoint, Go admin + SPA bearer); do not paste those samples into project output. See [references/sources.md](references/sources.md) for maintained primary guidance. When evaluating or updating this skill, use [references/acceptance-scenarios.md](references/acceptance-scenarios.md); do not include those scenarios in ordinary project output.
