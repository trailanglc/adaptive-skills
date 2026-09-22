# Go and React UI delivery

This skill prefers the same stack as `adaptive-system-design`: Go backends and React-based clients. UI work still has two common delivery paths.

## Path A — Standalone HTML prototype

Use when the user asks for a mockup, preview, stakeholder review, or a file they can open without running the app.

- Start from the selected template seed when available (`assets/template.html`).
- Write one self-contained HTML file, normally `index.html`.
- Inline CSS unless the template already structures assets differently.
- Keep sample data honest and labeled.
- Do not invent a Go API or React project only to show a visual idea.

## Path B — Implement in the repository

Use when the user asks to build or change the real product UI.

- Prefer existing Next.js or React conventions, components, tokens, and styling.
- Change the minimum screens and shared components needed.
- Keep authoritative business rules and writes in Go when Go owns them.
- Next.js may own rendering, routing, and thin BFF behavior; do not duplicate domain operations on both sides.
- TypeScript is the suggested client default when adding new client files in a TypeScript project.
- Map template regions onto existing files using [react-delivery.md](react-delivery.md). Apply [template-overrides.md](template-overrides.md) so missing `DESIGN.md` does not block the work.

## Decision rules

1. If the user names a file like `design.html` or `index.html`, use Path A.
2. If the task is inside an existing client app and no separate prototype was requested, use Path B.
3. If both review and implementation are needed, produce the HTML prototype only when it reduces ambiguity; otherwise implement directly.
4. Login and payment screens in Path B still need `adaptive-web-security` for enforcing controls; this skill covers layout, copy placement, and interaction states.

## What not to do

- Do not create a second design system package when the repo already has tokens and components.
- Do not migrate the client stack only because this skill prefers React/Next.js.
- Do not claim backend readiness from a visual prototype.
- Do not stop the task to request a `DESIGN.md`, wrap output in `<artifact>` tags, or add Open Design comment-mode attributes.
