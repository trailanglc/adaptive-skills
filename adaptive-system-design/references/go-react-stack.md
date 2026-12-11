# Preferred Go and React stack

## Choose from product needs

These defaults personalize the general design workflow. They do not prescribe a database, router, ORM, hosting provider, state library, or repository layout.

- Prefer Go for a new backend that owns business operations, data access, and background processing.
- Consider Next.js for a React application that benefits from pre-rendered public pages, search discoverability, or integrated server rendering and routing. Next.js itself uses React; this is a choice between React application setups.
- Consider a React single-page application for a browser-focused interface backed by Go, especially when static client hosting and a separate API fit the deployment constraints. Account for routing, data fetching, loading states, and build tooling; React alone does not supply the entire application setup.
- Suggest TypeScript for new client code to make contracts easier to maintain. Preserve JavaScript in existing projects unless migration is requested or justified.

An internal dashboard can still use Next.js. A public site can use static rendering without a Go backend. Explain the specific deciding factor instead of applying a rigid SEO/dashboard rule. In a new project with unclear rendering needs, state a reversible assumption and consider hosting and team familiarity.

## Keep ownership clear

For the preferred Go backend, place domain rules, permissions for domain operations, transactions, and authoritative data writes in Go. Client validation improves feedback; Go still validates incoming data and authorization. The Next.js server is not automatically a second domain backend.

Choose a request path intentionally:
- Browser → Go API when direct access fits the session and deployment model.
- Browser → Next.js server → Go API when a frontend-specific server layer provides a concrete benefit, such as server rendering, response composition, or session mediation.

A server-rendered Next.js component can call Go directly from the server. Do not route it through its own HTTP endpoint without a reason. A frontend server layer adds a network hop and deployment responsibility; do not proxy every request by habit.

Define how the user identity reaches Go and how Go verifies it. Never trust an arbitrary forwarded user or tenant header. If cookies and browser mutations are involved, select an appropriate CSRF strategy; if origins differ, define the allowed cross-origin behavior. CORS does not replace authentication. Keep privileged credentials out of browser code.

## Contracts between Go and the client

Start with HTTP and JSON when suitable; use another protocol only for a stated need. Specify request/response shapes, status codes, errors, pagination, timestamps, nullability, and identifiers at the changed boundary.

Apply the contract rules in `api-contracts.md`, including how to choose a code-first export or a spec-first schema for the language and framework in use. For this Go backend, pick a generator that matches the router or framework already in the repository and the client language. The Go preference does not make a Go generator the default for other backends. TypeScript types do not validate network data at runtime. Avoid loss of precision when Go integers exceed JavaScript's safe integer range; encode such identifiers or values using an explicit compatible representation. Represent monetary values with an agreed exact format.

Keep client and API compatible during staged deployment. Validate at least one realistic client-to-Go flow and relevant error cases. Decide how updates become visible when multiple caching layers are involved.

## Go implementation concerns

Follow the repository's conventions. Prefer cohesive packages and explicit dependencies; do not mandate a deep folder hierarchy or an interface for every type. Choose third-party libraries for concrete needs.

Carry request cancellation and deadlines to database and external calls where supported. Bound concurrent work and define shutdown behavior for workers. A goroutine is not a durable job: important work that must survive process loss needs persistence and recovery.

Reuse database handles and understand their pooling behavior. For `database/sql`, the handle manages a connection pool; examine pool statistics and database limits when tuning. Budget connections across application instances rather than tuning each instance in isolation. [Go connection management](https://go.dev/doc/database/manage-connections)

Select formatting, package tests, integration tests, and static checks appropriate to the change. For shared-memory concurrency changes, consider race detection where supported; a passing run covers only executed paths. Report commands and outcomes actually observed.

## Next.js and React implementation concerns

For Next.js, inspect the installed version and router before choosing APIs or relying on caching defaults. In App Router, keep server-only data and credentials on the server and use client components where browser APIs or interaction require them. Do not mark the entire application as client code without a reason. [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

Choose data fetching and rendering per route. Define cache scope and freshness explicitly for private or changing data. Do not let one user's cached result leak to another. Ensure loading, error, empty, and mutation states match API behavior.

For a React application without a framework, explicitly choose the missing application pieces that the product needs rather than adding a large standard dependency list. [React application setup](https://react.dev/learn/build-a-react-app-from-scratch)

Use the existing package manager and test tools. Validate types, builds, and relevant user flows according to the change. A successful frontend build does not prove the Go integration works.

## Example decisions

- Internal stock tool, five staff: consider React + TypeScript with one Go backend. Enforce stock reservations in the database transaction owned by Go. No frontend server is needed unless the product or hosting model benefits from it.
- Public catalog with personalized checkout: consider Next.js + TypeScript for public rendering and interaction, with Go owning orders and stock. Explain session forwarding and cache behavior; do not duplicate checkout rules in server actions.
- Existing Next.js-only application: keep routine changes within its current architecture. A Go preference alone does not justify extracting its backend.

These are practical additions to the Primer-based workflow, not recommendations attributed to the Primer authors. Check current official documentation for installed-version behavior.
