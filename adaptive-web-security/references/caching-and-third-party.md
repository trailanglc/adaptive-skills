# Caching and third-party browser code

## Private and shared caching

Classify each response as public, private to a user or tenant, or non-cacheable. Define cache keys from every value that changes authorization or representation. Do not place personalized or sensitive responses in a shared cache unless isolation is explicit and tested.

For authenticated or sensitive responses, choose `Cache-Control` directives intentionally and understand browser, Next.js, reverse-proxy, and CDN layers. `no-store` prevents storage; `private` permits a private cache and is not equivalent. Avoid caching session setup, authorization decisions, password reset, payment responses, or secrets unless a specific safe design requires it.

In Next.js, inspect the installed version and rendering mode before relying on fetch, route, page, or data-cache defaults. Keep user-specific data out of static generation and shared revalidation paths. After a mutation, ensure invalidation or revalidation cannot expose another user's representation.

Prevent cache poisoning and cache deception by controlling the host and forwarding headers trusted by the application, normalizing cache-relevant URLs, rejecting ambiguous paths, and ensuring the cache and origin agree on which headers and query values affect a response. Test two users through the actual shared layer, not only direct origin requests.

## Analytics, tags, and external scripts

Third-party JavaScript runs with the page's browser authority and may read rendered data, storage, form input, and network-accessible content. Inventory each script, owner, purpose, loaded origin, data received, and removal path. Do not add analytics, tag managers, chat widgets, or experimentation code without the product's data and consent decision.

Prefer server-side integration, self-hosting, sandboxed frames, or narrowly scoped APIs when they reduce privilege without breaking the requirement. Use Content Security Policy to constrain allowed sources and capabilities. Use integrity metadata for stable third-party resources when the delivery model supports it; it does not control what an intentionally updated script may collect.

Pin or review versions according to the provider's supported model, monitor compromise and ownership changes, minimize exposed globals and personal data, and define behavior when the third party is unavailable. Tag managers deserve the same review as direct code because they can load additional scripts.

Sandbox embedded third-party frames with only required capabilities and define cross-origin messaging with exact origin and schema checks. Never use wildcard message origins for privileged data.

## Verification

Inspect the built client and browser network behavior. Confirm that secrets and server-only modules are absent, private data is not sent to unapproved parties, CSP matches actual sources, shared caches do not cross users or tenants, and third-party failure does not break critical product actions.
