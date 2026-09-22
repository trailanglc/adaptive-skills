# Selecting security libraries and services

Use this when a control would require non-trivial security code, protocol handling, cryptography, policy evaluation, parsing, or a new dependency. The objective is to reduce custom security logic while avoiding dependency-by-popularity.

## Inspect before searching

Identify the exact missing control and the stack already in use: Go version and modules, Next.js/React version, router, runtime, package manager, database layer, deployment platform, identity provider, existing middleware, and license constraints. Determine whether the standard library, framework, platform, or an already-installed dependency correctly provides the control.

Do not add a second session, CSRF, CORS, validation, ORM, authorization, or header library when the existing mechanism can be configured and tested. Do not introduce a large authentication platform to solve a small encoding or rate-limit need.

## Find candidates from primary sources

Search current official sources: language or framework documentation, official package registries such as `pkg.go.dev` or npm, the project's canonical repository, security advisories, release notes, and provider documentation. Do not rely on a generated package name, an abandoned blog post, download count, or a single recommendation list.

For each serious candidate, verify:

- It implements the needed control and fits the current runtime and framework version.
- Recent releases, issue handling, security policy or advisory process, and identifiable maintainers show credible maintenance.
- License and deployment model fit the project.
- The dependency and transitive dependency cost is proportionate.
- Its API makes the secure path practical and exposes required configuration, rotation, revocation, storage, or failure behavior.
- Known advisories, migration status, deprecation, archived status, and unresolved security limitations are understood.
- Official documentation includes a production integration path and meaningful tests.

Popularity, stars, age, corporate backing, or a clean vulnerability scan can support evaluation but none proves suitability alone. Prefer widely reviewed protocol implementations and framework integrations over custom cryptography, password hashing, OAuth/OIDC, JWT verification, sessions, CSRF, WebAuthn, sanitization, or policy engines.

## Decide and communicate

Use a short comparison when multiple choices are genuinely viable. Recommend one default and explain:

- The risk or requirement it addresses.
- Why built-in behavior is insufficient, or why it is sufficient and no package is needed.
- Compatibility with the repository and deployment model.
- Maintenance and security evidence checked at the current date.
- Storage, infrastructure, licensing, bundle-size, latency, or operational trade-offs.
- Migration and removal cost.

For a design or review request, present the recommendation without installing it. For an implementation request that already authorizes the change, integrate the best-supported option and report the same evidence; ask only when the choice changes product behavior, external service, recurring cost, license posture, data location, or migration scope.

## Integrate the real control

Use the official module path and a compatible current version. Update the real manifest and lockfile. Wire the library at the enforcing entrypoint and configure secure behavior explicitly rather than assuming defaults. Remove superseded or unused packages.

Test the failure and bypass paths that motivated the dependency. Run stack-appropriate dependency or vulnerability checks and review relevant advisories. Record important configuration and upgrade constraints near the project's existing documentation or tests, not only in the chat response.

Do not wrap a library in a large custom abstraction without a project need. Small boundary adapters are useful for testability and migration; copying or reimplementing the security algorithm is not.
