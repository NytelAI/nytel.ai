# Nytel Product and QA Rules

Settled product, email, and workflow rules from Vadim Sokolov.
See also [UI_RULES.md](UI_RULES.md).

## Product scope

- Focus on the site-to-sponsor regulatory document handoff: packet intake, splitting, SOP-driven QC, exception review, and batched site deficiency emails, before filing into whatever eTMF or folder the sponsor already trusts (Florence, Veeva, SharePoint, Box).
- Do not try to replace the eTMF up front.

## Site-facing deficiency emails

- Never include internal SOP codes or internal rule references in site-facing emails. Explain every issue in plain English.
- Batch all open or rejected QC errors and missing documents for a site into one combined email per review cycle. Do not send one email per item.

## Repository workflow

- Vadim is the only developer on `NytelAI/nytel.ai`. Push changes straight to `main` without pull requests.

## Visual QA

- Before publishing or reporting any UI or web change as done, visually inspect rendered Playwright screenshots of every affected view on both mobile (390x844) and desktop (1280x800) to catch layout breaks, overlaps, or clipping.
