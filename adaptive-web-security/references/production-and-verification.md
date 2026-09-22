# Production controls and verification

## Abuse and resource limits

Apply request body, header, upload, query, concurrency, and timeout limits appropriate to the endpoint. Rate-limit by a key and scope connected to the abuse case, such as account plus IP for login or tenant plus operation for costly work. Define burst behavior, distributed consistency needs, failure behavior, and the response presented to legitimate users.

Protect expensive work behind admission control and bounded concurrency. A rate limiter does not repair an unbounded query or parser. Preserve enough capacity for recovery and administrative operations where relevant.

## Production configuration

Disable development servers, debug pages, verbose errors, test accounts, seed credentials, source maps containing sensitive source when prohibited, and permissive development origins in production. Configure trusted proxies explicitly before using forwarded client IP, host, or scheme headers.

Run workloads and database users with least privilege. Keep administrative endpoints off public paths when architecture allows, while still enforcing authentication and authorization. Ensure health endpoints disclose minimal information and readiness reflects required dependencies without causing avoidable restart loops.

## Dependencies and build chain

Use supported runtime and dependency versions. Run stack-appropriate vulnerability checks such as `govulncheck` and the package manager's audit tooling, preferring lockfile-aware and reachability-aware evidence when available. Review direct and transitive findings for applicability; do not dismiss a reachable critical issue merely because a scanner has false positives elsewhere.

Pin and protect CI dependencies according to platform guidance, limit workflow permissions, and keep untrusted pull-request code away from deployment credentials. Produce reproducible dependency state through the actual manifest and lockfile.

## Verification and observation

Test controls through the deployed middleware and handler path, including negative cases. Verify actual response headers, cookie attributes, origin behavior, body limits, production error shape, and protected object access. A configuration file or imported library is not evidence that the control runs.

Log authentication events, authorization failures, privilege changes, secret-management actions, administrative changes, and relevant abuse signals without logging credentials or unnecessary personal data. Alerts need an owner and response action.

Report scanner name and version where available, commands actually run, scope, results, and untested areas. Do not label the application secure or compliant solely because checks pass.
