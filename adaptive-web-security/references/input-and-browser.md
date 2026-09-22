# Input, database, and browser controls

## Validation and field control

Parse into explicit request types and reject malformed or oversized input. Validate types, ranges, lengths, formats, allowed values, and cross-field business rules. Unknown-field rejection is useful for sensitive operations when compatibility permits it.

Validation performed by a browser, gateway, frontend server, another service, queue producer, or earlier middleware does not transfer trust automatically. Revalidate the constraints owned by the current service and operation. Preserve authenticated provenance through an integrity-protected mechanism, then verify it locally rather than trusting ordinary forwarded headers.

Bind only fields the operation allows. Never map an arbitrary client object directly onto a persistence model containing ownership, tenant, role, price, balance, approval, or internal status fields. Recalculate trusted values on the server.

## Injection

Use parameterized SQL or a query builder/ORM that binds values. Never create SQL structure by interpolating user data. Parameters cannot safely represent table names, column names, or sort direction; map those choices through a fixed allowlist.

Use `html/template` rather than `text/template` for Go-generated HTML. Let React render text normally and avoid unsafe HTML injection. When the product must accept rich HTML, sanitize it with a maintained allowlist sanitizer and test allowed as well as blocked content. Encoding and sanitization depend on context; one helper does not make HTML, JavaScript, CSS, URLs, and headers interchangeable.

Apply similar sink-specific controls to shell commands, paths, LDAP, templates, and log fields. Prefer APIs that avoid constructing an interpreter command.

Data read from a database, cache, queue, or internal API may still be stale, maliciously stored, incorrectly authorized, or unsafe for a new output context. Apply authorization and output or sink-specific protection at the point of use.

## Browser requests

CORS controls which browser origins may read or send certain cross-origin requests; it is not authentication and does not by itself prevent CSRF. Use an explicit origin allowlist. Never combine credentialed requests with a wildcard origin.

When cookies or other automatically attached credentials authorize mutations, use the framework's maintained CSRF protection or a well-designed token/header and origin-check strategy. `SameSite` helps but may not cover every required browser flow. For Next.js Server Actions, follow current origin-check guidance in [stack-go-next.md](stack-go-next.md); do not add a second CSRF library when the framework already rejects cross-site action calls.

Set security headers at the real response entrypoint. Start Content Security Policy from the application's actual script, style, image, connection, and framing needs; avoid weakening it globally to solve a single integration. For administrative and payment pages, prefer `frame-ancestors 'none'` or an explicit allowlist; a CSP framing directive supersedes legacy `X-Frame-Options` when both apply. Prevent MIME sniffing. Include HTTPS and HSTS only where transport and domain rollout are correctly configured.

Redirect and callback policy lives in [external-content.md](external-content.md). Do not reflect arbitrary URLs into redirect responses.
