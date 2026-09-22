# Go, Next.js, and React stack notes

Check the installed framework version and current official documentation before relying on a named API. Do not treat this file as a package pin list.

## Next.js and React

Keep secrets, privileged fetches, and signing keys in server-only modules. Treat `NEXT_PUBLIC_` values as public. Confirm server-only code is absent from the client bundle.

For Server Actions and mutating route handlers, follow current Next.js origin and CSRF guidance. Do not add a second CSRF library when the framework already rejects cross-site action calls. Still authorize the signed-in user for the specific object; an authenticated action is not an authorized one.

Cookie and session work belongs in server code. Do not store long-lived access tokens in `localStorage` or other script-readable browser storage.

Inspect the installed rendering and cache mode before placing user-specific data on a shared path. After mutations, revalidate without leaking another user's representation.

## Go

Serve HTML with `html/template`, not `text/template`. Bind query values with `database/sql` or a query builder; never assemble SQL structure with `fmt` or string concatenation.

Wire authentication, security headers, body limits, and CSRF at the HTTP entrypoint so routes inherit them. Keep object-level authorization next to the use case and data access, not only in a global role check.

Compare secret bytes, API keys, and token values with `crypto/subtle`; do not use `==` on secret material.

## Shared

The service that performs the effect authorizes that effect. Do not trust a user, role, or tenant value merely because it arrived from the Next.js server, a BFF, or an internal header.
