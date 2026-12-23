# Jaipur Course SEO — Run 12 Backlog Reconciliation Addendum
Date: 2026-12-24 01:42 IST

A second GitHub pull-request search was run with repository and open-state filters. Search results are capped at 100 and should not be treated as complete counts where that cap was reached.

## Open PR search results (query: is:open)
- jaipurengineers.com: 100 results returned (cap reached); recent content PRs include #221 Java Spring Boot idempotency keys (draft), #220 React Native offline-first sync (draft), #219 Power BI what-if capacity (draft), #218 SQL SCD Type 2 (draft), #217 Python ML evaluation (draft), #216/#215 Power BI refresh (draft), #214 Python missing-data audit (draft), #213 Power Query cleaning (draft), #211 Java JPA inventory (draft), #210 Java API integration testing (draft), #209 Java approval workflow (draft), #208 Python pipeline reproducibility (not draft), #206 MERN audit trail (draft). #147 is an unrelated secure enquiry/calendar workstream.
- grootacademy.com: 100 results returned (cap reached); relevant items include #978 Full Stack Institutes Jaipur 2027 (draft), #990 Flutter course SEO audit (draft), #989 accessible form-error guide (draft), #930/#904 2027 study-guide/navigation work and multiple site/graphics/internship items. A distinct repository satnamkhowal/grootacademy (without .com) also exists; do not treat it as canonical without checking its purpose.
- forsk-coding-school: 2 open PRs: #339 React form validation/API error handling (draft), #338 Power BI month-end reconciliation (draft).
- cleverapeacademy.com: 20 open PRs; relevant content: #58 Google Ads location targeting, #56 local SEO citations, #55 offline conversion readiness, #54 search-term intent clustering, #53 lead event deduplication. #38 SEO course comparison and #49 generative AI course exercises are existing non-draft PRs.
- mangoengineers.com: 100 results returned (cap reached); current work includes course-link/internal-link audits #924/#948/#969, Linux/DevOps content and graphics QA #967–971, plus older News Factory drafts.
- grootsoftware.com: 19 open PRs; course/blog work includes #56 academy course and internship pathways, #55 related draft, #50 Linux/Docker, #49 Advanced Excel/Power BI, #48 SQL/software testing, #47 frontend/backend internship preparation, #46 data science/ML internship preparation.
- forsktechnologies.com: 18 open PRs; course content includes #55 Python/data science/ML (draft), #54 Generative AI, #53 PHP/Django, #39 JPA/Hibernate, #38 Python analytics, #37 Figma/UI/UX, #36 JavaScript/React, #35 DevOps/SQL, #34 Docker/Linux, #33 frontend/backend.
- Talta: not present in the authenticated repository listing; repository-scoped search returned validation failure. No repository identity confirmed.

## Corrections and cautions
- The authenticated account includes both grootacademy.com and a separate grootacademy repository. Existing SEO PRs use grootacademy.com; establish ownership/purpose before consolidation.
- Forsk Coding School's main content registry is seo-controller/CONTENT-REGISTRY.csv, not blogs/custom-posts.php. Its native archive reads blog/blog-index.json and blog/generated-blog-index.json and only lists entries with an on-disk /blog/{slug}/index.php that passes indexability checks.
- Forsk's registry and archive were read from main. Reconcile PRs #338/#339 before adding adjacent project topics.
- Jaipur Engineers PR #221 remains open/draft in the latest search. No merge or live deployment is claimed.

## Work and counts this run
- New article PRs: 0
- Merged or production-verified new articles: 0
- New image binaries: 0
- Jaipur Engineers live publications added toward 500: 0
- Four-site target: 0/40
- Main-branch control-center report committed and read back: 0f3e9aed7a524d61d2016d09897ec5102d7c7b8d; report docs/seo-runs/2026-12-24-run12-0142.md.

## Next actions
1. Prioritise validation/image completion for Jaipur Engineers #221 and reconcile other 2027 PRs before new writing.
2. Use Forsk's native blog architecture and inspect generated/index JSON plus content registry before inserting an article.
3. Continue brand-specific PR reconciliation for Groot Academy, Clever Ape, Mango Engineers, Groot Software and Forsk Technologies.
4. Verify which Groot Academy repository is authoritative and obtain a verifiable Talta repository identity.