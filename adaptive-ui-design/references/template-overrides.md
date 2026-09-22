# Template overrides

This file wins over bundled template `SKILL.md` files, checklists, craft notes, and upstream skill bodies when they conflict. Bundled materials stay unmodified for attribution; Cursor and Claude Code follow this overlay.

## Precedence

1. The user's request and the repository's existing tokens, components, and stack.
2. The root [SKILL.md](../SKILL.md).
3. This file.
4. Template workflow, seed HTML, layouts, and craft rules that do not conflict.

## Ignore these bundled instructions

Treat the following as Open Design host protocol, not as required work:

- Stop and ask because `DESIGN.md` is missing, or assume it was injected into the prompt.
- Emit output inside `<artifact>` tags.
- Require `data-od-id` markup, comment mode, daemon `lint-artifact`, or the Open Design desktop app.
- Follow links such as `docs/skills-protocol.md` that are not in this package.
- Treat `od:` frontmatter inputs, sliders, or capability gates as a runtime the agent must satisfy.

Still apply the useful parts: section rhythm, seed HTML, layout library, state coverage, and visual anti-slop. Avoid default indigo and decorative purple gradients because they look generic, not because a daemon linter will run.

## Tokens when DESIGN.md is absent

1. Use the project's tokens, CSS variables, theme files, or component library.
2. If none exist, pick one direction from the brief, define a small `:root` or theme object in the delivered file, and state that assumption.
3. Do not create a second design-system package or a `DESIGN.md` unless the user asked for a design-system document.

## Delivery

- **Path A:** Write the named HTML file, usually `index.html`. No artifact wrapper. No full HTML dump in chat.
- **Path B:** See [react-delivery.md](react-delivery.md). Write project files, not a parallel HTML prototype.
- Template checklist P0 items that require `DESIGN.md`, `<artifact>` tags, or `data-od-id` are skipped. Remaining P0 items still apply.
