# Output shapes and examples

## Ordinary delivery

After writing files, send at most a few short sentences: what was produced, where it lives, the visual direction, and one assumption if needed. Do not paste the full HTML or large component trees into chat.

Example:

> Wrote `index.html` — SaaS landing for a warehouse tool, calm minimal direction, navy accent used on eyebrow and primary CTA. Assumed desktop-first with reflow at 920px from the seed.

## Prototype checklist summary

When a template has `references/checklist.md`, confirm remaining P0 items silently or with a short pass/fail note. Skip P0 items that require `DESIGN.md`, `<artifact>` tags, or `data-od-id`. Do not dump the whole checklist into the user reply.

## Implementation summary

For repository work, name the changed routes or components, the reused design tokens or components, and any follow-up that belongs to architecture or security skills.

Example:

> Updated `app/(dashboard)/orders/page.tsx` and the shared `StatCard` to match the denser dashboard direction. Empty and loading states added. Authz for order rows still needs `adaptive-web-security` if not already covered.

## Learning reply

Explain the chosen direction, one alternative, and a small experiment. Keep it tied to the user's product.

## What not to include

- Full HTML source in chat after the file is written
- `<artifact>` wrappers or Open Design comment-mode markup
- Every craft rule that was applied
- Claims that the UI is secure or scalable without evidence
- Acceptance-scenario checklists from skill maintenance
