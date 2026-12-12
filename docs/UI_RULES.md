# Nytel UI Rules

Settled UI rules from Vadim Sokolov. Follow them for every UI change in this repo, including `demo/etmf`.
See also [PRODUCT_AND_QA_RULES.md](PRODUCT_AND_QA_RULES.md).

## Standalone UI

- Use Nytel's own minimalistic standalone UI. Do not build a Chrome side panel next to Florence.

## Navigation

- Support navigation by clicks and by VS Code-style quick search.
- `Cmd+P` opens file search. `Cmd+Shift+P` opens commands.

## Review layout

- Show the PDF and the QC panel side by side, like in the EDC build app.
- Every review item has Approve, Reject, and a free-text box where the reviewer can type anything.

## Authentication

- Nytel needs authentication, but users should not need additional accounts. Use Google login.

## Action controls

- Keep undecided action icons (check, X, snooze) hollow or outlined so nothing looks pre-selected. Fill them solid only once chosen.
- Tuck compact inline action icons beside inputs, with touch targets of at least 44px on mobile.
- Place a compact undo icon inside an existing bar. Do not add a separate Last/Undo row.

## Mobile layout and minimalism

- Respect vertical and horizontal space with tight margins so primary actions sit above the fold.
- Keep top chrome to one compact row.
- Hide redundant PDF headers and zoom buttons where native pinch-to-zoom works.
- Auto-close mobile dropdowns when an item is selected.
- Support left/right swipe between queue items.
- Avoid repeated boilerplate pills and labels.
- Use the real maroon `NYTEL` wordmark from nytel.ai.

## Visual QA

- Before publishing or reporting any UI or web change as done, visually inspect rendered Playwright screenshots of every affected view on both mobile (390x844) and desktop (1280x800) to catch layout breaks, overlaps, or clipping.
