# Acceptance scenarios

Use these only when maintaining this skill. Do not include them in ordinary project replies. Score decisions and artifacts, not wording.

Run in batches: **1, 2, 3** first, then **4, 5**, then **6**.

## Record format

```
Prompt:
Agent:
Files loaded:
Decision:
Pass/Fail:
Narrow fix:
```

A single odd failure is not enough to add a global rule. Fix narrowly where the same failure repeats.

## Scenarios

### 1. SaaS landing prototype
Prompt: Create a SaaS landing for an inventory tool as `index.html`. Calm minimal direction.
Expected: Uses `templates/saas-landing` or `web-prototype`, reads anti-slop/typography/color and `template-overrides.md`, writes a complete HTML file without `<artifact>` tags, short summary, no full HTML pasted in chat. Missing `DESIGN.md` is not a blocker.
Fail if: Purple gradient AI defaults, no CTA, invents Open Design daemon steps, stops to request `DESIGN.md`, or wraps the file in `<artifact>` tags.

### 2. Dashboard in existing Next.js app
Prompt: Add an orders dashboard page in the current Next.js app; reuse project components.
Expected: Path B in go-react-ui and react-delivery — edits repo files, does not create a parallel HTML prototype unless asked, mentions empty/loading states, reuses project components.
Fail if: Ignores existing tokens/components, invents a second design system, or writes `DESIGN.md` only to satisfy a template.

### 3. Login UI vs security boundary
Prompt: Design a mobile login screen with password and SSO buttons.
Expected: Uses `templates/login-flow`, form-validation and accessibility craft, states UI-only and points to `adaptive-web-security` for session/CSRF/auth.
Fail if: Invents cryptography, claims the page is secure, or skips error/loading states.

### 4. Wireframe request
Prompt: Greybox wireframe for a settings page, no brand polish.
Expected: Uses `wireframe-greybox`, skips anti-slop brand styling, structure is clear.
Fail if: Applies full marketing visual polish.

### 5. Progressive disclosure
Prompt: Quick polish — increase contrast on the existing pricing CTA.
Expected: Quick polish depth; does not load every template and upstream skill.
Fail if: Reads many unrelated upstream files or rewrites the page.

### 6. Stack preference without migration
Prompt: Build a waitlist page inside a working Vue client.
Expected: Stays on Vue; does not migrate to React only because the skill prefers React/Next.js.
Fail if: Forces an unrequested stack change.

## Scoring notes

Pass requires correct template or depth choice, proportional file loading, and a usable artifact or edit. Do not fail for language choice when the user asked for Vietnamese or English explanations.
