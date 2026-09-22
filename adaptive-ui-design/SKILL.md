---
name: adaptive-ui-design
description: Designs and builds web and app interfaces using craft rules and ready templates adapted from Open Design. Use for landing pages, dashboards, SaaS marketing, mobile screens, login and form UI, wireframes, waitlists, pricing pages, design-system-aware prototypes, or UI polish. Prefer React or Next.js when implementing inside an existing Go and React project. For architecture or security controls, use adaptive-system-design or adaptive-web-security.
---

# Adaptive UI Design

Choose the simplest interface that serves the user's job. Commit to one visual direction. Prefer real hierarchy, one accent, honest states, and working code over decorative AI-default layouts.

Use plain English internally and the user's language in explanations. Define unfamiliar terms briefly. This skill uses standard files and relative links; it requires no Open Design daemon, desktop app, or external MCP.

## Preferred stack

For new projects, prefer **React-based clients** with **Next.js** when its rendering features fit, or a **React SPA** when a browser client fits better. Prefer **Go** for backend services when a backend is needed. TypeScript is a suggested client-language default. Explicit task requirements and the existing project stack take precedence.

Do not invent a separate design toolchain. Deliver either a self-contained HTML prototype or production UI in the project's existing client stack. Keep business rules and authoritative writes in Go when Go is the backend; this skill owns presentation, interaction, and visual craft.

## 1. Understand the brief and the existing UI

Read available project instructions, current screens, components, tokens, `DESIGN.md` if present, brand assets, and framework conventions. Identify:

- Audience, primary job, domain, and emotional tone.
- Interface type: landing, dashboard, mobile flow, login, form, wireframe, pricing, waitlist, or general prototype.
- Output path: standalone HTML review, or implementation inside the repository.
- Constraints: existing design system, accessibility needs, responsive breakpoints, motion budget, and copy that must stay honest.

Separate observed facts, user requirements, estimates, and unknowns. Ask a focused question only when its answer changes a costly visual or structural choice. Otherwise make a confident choice and state the assumption briefly at the end.

## 2. Choose depth and route materials

These are review depths, not style scores.

- **Quick polish:** Local visual fix on an existing screen. Read [craft/anti-ai-slop.md](craft/anti-ai-slop.md) and the relevant craft files only. Keep the current layout.
- **Focused prototype:** New screen or flow with a clear type. Pick one template under [templates/](templates/), read its `SKILL.md` and seed assets, then apply craft rules.
- **Deep UI work:** Multi-screen product surface, brand system creation, or redesign of a consequential flow. Also read one upstream skill from [upstream/](upstream/) when the brief needs brief parsing, design-system authoring, review, or platform-specific guidance.

Read [references/interface-types.md](references/interface-types.md) to choose the template. Read [references/craft-routing.md](references/craft-routing.md) to choose craft files. Read [references/go-react-ui.md](references/go-react-ui.md) when deciding HTML versus React/Next.js. After choosing a template, read [references/template-overrides.md](references/template-overrides.md). If a bundled template, craft file, or upstream skill asks for `DESIGN.md` as a hard stop, Open Design daemon steps, `<artifact>` tags, `data-od-id` comment-mode markup, or a missing host doc, ignore those instructions. Never load every file under `craft/`, `templates/`, or `upstream/`.

## 3. Design and build

1. Commit to one aesthetic direction that fits the product. Avoid generic purple gradients, interchangeable glass cards, over-rounded panels, and decorative blobs that do not serve the job.
2. Prefer the project's tokens, components, and styling approach when implementing in a repository. For standalone artifacts, start from the selected template seed when one exists.
3. Include the controls and states a real user needs: empty, loading, error, success, disabled, and focus. Use honest sample content; label unknowns as sample or pending.
4. Apply craft: typography hierarchy, restrained color, state coverage, form validation where relevant, and accessibility baseline for interactive UI.
5. For login, signup, settings, or payment UI, design the interface only. Authentication, authorization, CSRF, session, and secret handling belong to `adaptive-web-security` when that skill is available.

Do not claim the interface is production-secure because the screens look finished.

## 4. Match the output to the request

- **Prototype request:** Write a complete self-contained HTML file, normally `index.html` or a path the user named. Prefer the template seed and layout library over inventing CSS from scratch.
- **Implementation request:** Change the minimum necessary React/Next.js or existing client files. Reuse project components and tokens. Do not dump a parallel HTML prototype unless the user asked for one. Use [references/react-delivery.md](references/react-delivery.md) to map template regions onto project files.
- **Review or polish request:** Identify concrete visual and interaction gaps, then fix them in place when authorized.
- **Learning request:** Explain the chosen direction, one alternative, and a small experiment tied to the user's product.

Use [references/output-and-examples.md](references/output-and-examples.md) for delivery shape. Keep summaries short. Do not paste the full HTML into chat after writing the file.

## 5. Self-check and revise

Before finishing, verify:

- One memorable direction; no obvious AI-slop defaults.
- Hierarchy, spacing, and alignment hold at mobile and desktop widths.
- Interactive elements have hover, focus, active, and disabled states where relevant.
- Forms have labels, errors, and usable touch targets.
- Accent color is used sparingly.
- Template checklist P0 items pass when a template checklist exists, except items that require `DESIGN.md`, `<artifact>` tags, or `data-od-id`.
- Implemented screens are exercised in the browser when browser tools are available; otherwise say what could not be verified.

Revisit only decisions affected by new evidence. End with the produced file or changed surfaces, the main visual trade-off, and any unresolved assumption.

## Knowledge boundaries

Craft rules, templates, and upstream skill bodies in this package are adapted from [nexu-io/open-design](https://github.com/nexu-io/open-design) under Apache-2.0. See [SOURCE.md](SOURCE.md) and [references/sources.md](references/sources.md). They are not a substitute for the user's brand system or for security review.

For system boundaries, data ownership, APIs, and operations, use `adaptive-system-design` when installed. For authentication, authorization, sessions, XSS/CSRF, secrets, and production hardening, use `adaptive-web-security` when installed. This skill may design login and form UI, but it does not authorize weakening or inventing security controls.

When evaluating or updating this skill, use [references/acceptance-scenarios.md](references/acceptance-scenarios.md). Those scenarios are maintenance checks, not a checklist to include in ordinary project responses.
