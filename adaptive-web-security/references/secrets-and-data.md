# Secrets and sensitive data

## Secret handling

Keep credentials out of source, committed `.env` files, logs, error messages, generated client bundles, images, and build artifacts. Environment variables are a delivery mechanism, not automatically a complete secrets-management system. Prefer the deployment platform's secret facility when it supplies appropriate access control, rotation, and auditability.

Inspect names, references, and configuration paths without printing values. Do not dump the environment or configuration object during review. Grant each workload only the secrets and database privileges it requires. Compare presented secrets with a timing-safe primitive.

Define ownership, rotation, expiration, revocation, and emergency replacement for important secrets. Avoid shared long-lived credentials where workload identity or short-lived credentials fit.

## Suspected exposure

If a secret appears in source, logs, an artifact, or Git history, treat it as potentially compromised. First identify scope and contain or rotate it through the authorized owner. Removing the visible file or commit does not make the credential safe.

Do not rotate credentials, delete logs, or rewrite Git history without authorization for those external or disruptive actions. History cleanup requires coordination because it changes commit identities and other clones may retain the secret. Report the exact repository paths and commit references while redacting the value.

## Sensitive data

Classify the fields that need confidentiality, integrity, restricted access, retention limits, or auditability. Collect and retain only what the product requires. Scope database queries, caches, jobs, files, exports, and logs to the correct user or tenant.

Use transport encryption for network boundaries. For encryption at rest or application-layer field encryption, state the threat being reduced, key location, authorized decryptors, rotation, backup behavior, and query limitations. Do not add custom cryptography or claim encryption solves authorization.

Keep sensitive values out of URLs where they may enter history and logs. Redact tokens, passwords, session IDs, authorization headers, personal data, and payment material according to the application's needs. Security audit events should identify actor, action, target, result, and time without storing the secret itself.
