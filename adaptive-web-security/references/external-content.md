# Files, webhooks, redirects, and external URLs

## File upload and download

Allow only file types the product needs. Check declared type, extension, size, and file signature where useful; none is sufficient alone. Generate storage names rather than trusting the submitted filename. Normalize paths and keep user input from selecting arbitrary filesystem locations.

Store untrusted files outside executable or public application paths. Serve them through controlled authorization or isolated object storage as required. Set a safe download content type and disposition. Define quotas, retention, deletion, and malware or content scanning when the impact justifies it.

Archive and document formats can expand dramatically or contain active content. Apply extraction limits and avoid rendering untrusted active formats in a privileged same-origin context.

## Webhooks

Authenticate the sender using the provider's current signature scheme over the exact bytes and required metadata. Enforce timestamp or replay windows where supported. Keep signing secrets server-side and support rotation.

Return promptly when the provider requires it and move durable work to a recoverable job. Treat delivery as repeatable: use a stable event identity, idempotent processing, legal state transitions, retry limits, and reconciliation. Do not trust the webhook's user, amount, or status without applying provider and domain validation.

## Server-side URL fetching and SSRF

Avoid fetching arbitrary user-supplied URLs when a narrower identifier or provider integration can satisfy the feature. When fetching is required, restrict schemes, ports, destination hosts or networks, redirects, DNS changes, response size, content type, and timeouts according to the use case.

Block loopback, private, link-local, metadata, multicast, and otherwise forbidden destinations for both initial and redirected targets. Resolve and connect in a way that resists DNS rebinding and alternate IP representations. Apply egress controls as defense in depth. Do not return internal response bodies or detailed connection errors to the user.

## External redirect and callback targets

Use registered or explicit callback URLs for OAuth and other sensitive flows. For ordinary navigation, prefer relative redirects or a strict host allowlist. Normalize before comparison and reject confusing user-info, subdomain, encoded, and scheme-relative forms.
