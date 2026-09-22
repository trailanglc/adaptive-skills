# Sources and attribution

## Foundation

This skill packages selected materials from **Open Design** by **nexu-io and contributors**:

- Repository: https://github.com/nexu-io/open-design
- License: Apache License 2.0 — see [LICENSE](../LICENSE)
- Pinned commit and download scope: [SOURCE.md](../SOURCE.md)

Bundled without modification for progressive disclosure:

- `craft/` — brand-agnostic craft references
- `templates/` — UI design templates and seed assets (including `login-flow` from upstream `skills/`)
- `upstream/` — reference skill bodies used only when a deeper brief needs them

No endorsement by the upstream authors is implied. This package is not the Open Design desktop app, daemon, or plugin marketplace.

## Scope of the adaptation

The adaptive workflow in `SKILL.md`, the Vietnamese README, and the files under `references/` are practical additions for Cursor/Claude Code use alongside `adaptive-system-design` and `adaptive-web-security`. They route agents to the smallest useful upstream materials, keep Go/React stack preferences consistent with the user's other skills, and override Open Design host protocol (`DESIGN.md` hard stops, `<artifact>` tags, comment-mode attributes, daemon lint) without editing bundled `craft/`, `templates/`, or `upstream/` files.

Deck, video, image-generation, Figma, GSAP, and WebGL materials from the upstream repository are intentionally excluded.

## Related skills

- Architecture and operations: `adaptive-system-design`
- Application security: `adaptive-web-security`

## Maintenance

When refreshing upstream files, re-download from the same repository paths, update [SOURCE.md](../SOURCE.md) with the new commit, and keep local `references/` and `SKILL.md` changes clearly separate from unmodified upstream content.
