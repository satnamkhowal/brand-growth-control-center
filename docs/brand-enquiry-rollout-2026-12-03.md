# Cross-brand enquiry rollout — 2026-12-03
Priority: P0 | Owner: Central Controller | Status: in progress

Canonical scope: data/brand-repository-locks.json. No changes to repository identities. Reference: Mango Engineers PR #712 (coverage CI) and current source; its runtime delivery and universal coverage are not independently verified.

Standard: four visible fields (name, email, phone, message), preserve existing optional/required semantics in first batch; page-specific context retained as hidden data; existing brand theme and privacy notice, no extra consent checkbox unless legally required. Keep separate brand routing/storage; confirm recipient configuration with owner-approved routing before cross-brand copies. Admin notifications should include source URL/title and enquiry; user confirmation should be branded and only follow accepted submission. Do not claim delivery from mail attempt alone.

| Brand | Status | Evidence / next action |
|---|---|---|
| Mango Engineers | Reference / existing workstream | https://github.com/satnamkhowal/mangoengineers.com/pull/712 — coverage check on main; confirm remaining form coverage and runtime delivery |
| Forsk Coding School | PR open | https://github.com/satnamkhowal/forsk-coding-school/pull/287 — contact.php reduces extra visible fields; existing mail handler retained; no workflow runs found on new head at check |
| CadMate India | PR open | https://github.com/satnamkhowal/cadmateindia.com/pull/7 — shared enquiry-form.php, hidden interest, compact message, unique input IDs; CI in progress |
| Groot Academy | PR open | https://github.com/satnamkhowal/grootacademy.com/pull/970 — shared lead-system.php, hidden course, privacy/CSRF unchanged; markdown parity passed, other CI in progress |
| Jaipur Engineers | PR open | https://github.com/satnamkhowal/jaipurengineers.com/pull/164 — shared general-page-quick.php, visible message, hidden course; existing handler supports message; no workflow runs found on new head at check |
| Clever Ape Academy | Discovery pending | Canonical repo confirmed; contact.php/contact-us.php not found, code search no hits. Identify actual routes and backend before editing |
| Groot Software | Architecture audit | README documents lead.php production handler, but contact.php contains static-demo GET form. Reconcile deployed route, form contract, and existing internship checks; no blind migration of archived/static pages |
| Forsk Technologies | Backend blocker | README describes static downloadable forms, not email delivery. Establish authorized production backend, recipient and hosting before enabling live submission |

Release gates: inspect exact-head diff and overlapping PRs; PHP lint, mobile rendering, accessibility, valid/invalid and spam submission, existing CRM/storage compatibility, admin and user mailbox receipt, coverage checks, independent review and passing CI. No application PR merged or production deployment claimed. Do not bypass canonical merge policy. Next batch: homepage/course/blog coverage, validated page metadata, and brand-specific mail routing. 

## Continuation checkpoint — 2026-12-03

User authorized continuing implementation and merging validated PRs without another permission request. Source diff reviewed; no separate independent reviewer approval obtained. No live mailbox/CRM tests performed. All four original UI PRs merged after their available CI succeeded:

- CadMate India #7: c5869a9e19d82ef0d959ffad74dcc096ef51b591 (PHP, browser and enquiry contract CI passed).
- Groot Academy #970: 7e1b0c471b4f7a372c84f95bf0868565e439e553 (all three reported workflows passed).
- Forsk Coding School #287: ae07ea110157274cf8f3d891ae06893921c956d4 (added targeted PHP syntax and four-field source contract CI; passed).
- Jaipur Engineers #164: 8bd6cafceb33e07a513773ba714fc3f5d26f63cb (same targeted CI; passed).
- Groot Software: https://github.com/satnamkhowal/grootsoftware.com/pull/41 — canonical HTML/PHP contact forms use POST, validated contact-specific fields and source URL/title. Pending CI and actual mail validation.
- Clever Ape Academy: https://github.com/satnamkhowal/cleverapeacademy.com/pull/34 — contact/index.php gains four-field form, CSRF, honeypot, session/IP rate limiting and configured brand mail routing. Pending checks, mock-mail test, hosting configuration; no durable storage or user welcome email yet. Do not merge until those release gates are reconciled.
- Forsk Technologies: still static backend; identify approved sender/hosting before implementation.

Next: verify existing homepage/course/blog templates, brand-specific delivery and CRM persistence; no production deployment inferred from merges. Do not duplicate active PRs or force-push.
