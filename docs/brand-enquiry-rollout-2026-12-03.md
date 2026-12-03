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
