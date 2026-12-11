# Replaceable implementation profile

Use this only for a new Go and React-based application or when the user asks for a concrete baseline. Existing project conventions and explicit requirements take precedence. Every default is replaceable when a documented constraint justifies it.

## Initial shape

- Start with one Go backend deployable organized into cohesive business modules. Split a service only when independent ownership, scaling, deployment, or fault isolation has a measured benefit.
- Prefer PostgreSQL when the core data has relationships, constraints, transactions, or evolving queries. Use another store for a concrete access pattern, deployment constraint, or measured limit.
- Start with HTTP and JSON for browser-facing operations. Maintain an OpenAPI description when it reduces contract drift or enables useful client generation. Choose that generator with `api-contracts.md`; this profile does not require a particular OpenAPI library.
- Use TypeScript for new client code. Choose Next.js when server rendering, pre-rendering, routing, or frontend server behavior helps the product; otherwise a React single-page application can call Go directly.
- Run durable background work from persisted jobs. It may share the codebase with the API at first while running as a separately controlled process when failure and scaling behavior require it.

## Go baseline

Prefer standard library behavior and small, maintained dependencies. Follow repository conventions when they exist.

- Keep transport parsing, application use cases, domain rules, and persistence concerns separable without forcing a layer or interface for every type.
- Pass `context.Context` from the request or job boundary. Apply deadlines to external calls and database work where supported.
- Reuse database handles, use transactions around business invariants, and make schema migrations explicit and repeatable.
- Load typed configuration at startup and fail clearly on invalid required values. Do not read configuration unpredictably throughout domain code.
- Emit structured logs with stable event names and request or operation correlation. Do not log credentials or sensitive payloads.
- Handle graceful shutdown: stop intake, allow bounded in-flight completion, and close resources.

Do not select a router, ORM, migration tool, logger, dependency-injection framework, or config package by habit. Use what the repository already uses; for a new project, compare the smallest maintained option with the standard library for the actual requirement.

## Client baseline

- Keep authoritative business validation in Go. Client validation exists for user feedback.
- Keep network types separate from view state when that makes error and loading behavior clearer.
- Define loading, empty, error, unauthorized, and success states for important flows.
- Keep server-only credentials and code outside the browser bundle. Inspect the installed Next.js router and version before choosing APIs or cache behavior.
- Generate TypeScript types from a maintained API contract when the added build step reduces meaningful drift. Generated types do not replace runtime validation of untrusted responses.

## Repository and delivery

A monorepo is a reasonable default for a small team when Go and client changes frequently share one product release. Separate repositories may fit independent ownership or release controls. Do not make either structure a universal rule.

Keep commands for format, test, build, migrations, and local startup discoverable. Add containers only when they simplify a real development or deployment boundary; a container is packaging, not an architecture requirement.

## Revisit conditions

Record evidence that would change the baseline: independently owned release cycles, incompatible scaling profiles, regulatory isolation, database limits, deployment duration, or repeated contract coordination failures. Future user-count claims alone are insufficient.
