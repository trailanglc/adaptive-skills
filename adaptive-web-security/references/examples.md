# Report format examples

Use these only as shape references. Do not paste them into ordinary project output.

## Good — Go object endpoint

```markdown
## Findings
- [Confirmed] Invoice access / `GET /invoices/{id}` has no owner check / handler loads by id only / another tenant reads amounts / authorize `invoice.TenantID == session.TenantID` then 404 / test a second tenant id

## Already covered
`html/template` for the invoice page. `database/sql` bound `id` parameter. Cookie `HttpOnly` + `Secure` already set on the session.

## Product decision
None. SameSite=Lax is acceptable for this first-party form.

## Checks run / untested
`go test ./internal/invoices` with a foreign invoice id. Did not run `govulncheck`. Production header set not inspected.
```

## Good — Go admin API + React/Vite SPA bearer

```markdown
## Findings
- [Confirmed] Operator session / XSS reads script-readable storage / SPA keeps access+refresh in sessionStorage / dashboard script can replay the session / prefer Go cookie HttpOnly+Secure+SameSite, or accept local-only risk / test refresh after storage clear
- [Confirmed] Login lockout / ClientIP trusts X-Real-IP with no proxy allowlist / caller picks the rate-limit key / honor X-Real-IP only behind a configured proxy; else RemoteAddr / test spoofed header does not change limiter
- [Confirmed] Node identity / GET /api/health is unauthenticated and returns node_id / anyone who can reach the admin port learns topology / auth the route or return status only / request /api/health without a bearer
- [Defense-in-depth] SSE / RequireAuth runs once on GET /api/events / ticker does not re-validate / expired or revoked session keeps streaming / re-check bearer on interval or close / long-lived stream not tested

## Already covered
Maintained TOTP library. Opaque hashed sessions, not JWT. crypto/subtle on login proof. RequireAuth on mutating admin routes. Login limiter. MaxBytesReader on login/join/chat. Bearer header (not cookie) so CORS is not CSRF protection. Vite /api proxy avoids wildcard CORS+credentials.

## Product decision
Cookie session versus sessionStorage for a local operator UI. Whether join-time admin_url may target private/loopback hosts.

## Checks run / untested
`go test ./internal/admin/...` passed. govulncheck not installed. XSS, post-expiry SSE, and join URL fetch not exercised.
```

## Bad — do not imitate

```markdown
Added helmet, csrf-csrf, and a sanitizer. CORS is configured so CSRF is fine. npm audit passed, so the app is secure.
```

Why it fails: unused or duplicate packages, CORS treated as CSRF protection, scanner output equated with safety, no asset/path/evidence, no untested scope.
