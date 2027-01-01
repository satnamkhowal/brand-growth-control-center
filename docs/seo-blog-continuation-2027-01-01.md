# SEO blog continuation checkpoint — 1 January 2027

## Run outcome

No new articles were merged or counted as published in this pass. The canonical repository audit exposed a large, overlapping set of open branches and PRs, many explicitly marked draft or blocked on image binaries, PHP/route validation, sitemap checks, or current-main reconciliation. Publishing another batch without first reconciling those branches would risk duplicate slugs and conflicting edits.

## Canonical repository identities

The authoritative lock file is `data/brand-repository-locks.json` (last verified 2026-12-28). It confirms:
- Jaipur Engineers — `satnamkhowal/jaipurengineers.com`
- Groot Academy — `satnamkhowal/grootacademy.com`
- Forsk Coding School — `satnamkhowal/forskcodingschool.com`
- Clever Ape Academy — `satnamkhowal/cleverapeacademy.com`
- Mango Engineers — `satnamkhowal/mangoengineers.com`
- Groot Software — `satnamkhowal/grootsoftware.com`
- Forsk Technologies — `satnamkhowal/forsktechnologies.com`

The requested Talta Software repository was not found in the installed-repository search and is not present in the canonical lock registry. Do not guess a repository name or push to an unverified target.

## Jaipur Engineers — P0 / 500-article target

Current-main `blogs/custom-posts.php` was read successfully. It already contains numerous 2027 project-led articles across Python, SQL, Java/Spring Boot, Power BI, MERN, Excel and interview preparation. Examples include:
- `python-invoice-pdf-extraction-review-jaipur-2027`
- `sql-slowly-changing-dimension-type-two-jaipur-2027`
- `java-spring-boot-order-checkout-transaction-jaipur-2027`
- `power-bi-filter-context-validation-jaipur-2027`
- `python-api-pagination-contract-testing-jaipur-2027`
- `mern-optimistic-concurrency-jaipur-2027`

These are existing registry entries, not new output from this run. Do not count them toward the 500-new-article target without auditing their source and publication status.

Open PR queue includes:
- [#273 Django multi-step form validation](https://github.com/satnamkhowal/jaipurengineers.com/pull/273) — draft; hero binary and validation pending.
- [#271 Replace 90 generic blog entries with practical exercises](https://github.com/satnamkhowal/jaipurengineers.com/pull/271) — non-draft; mergeability/current-main reconciliation and QA required.
- [#270 Django static-files deployment audit](https://github.com/satnamkhowal/jaipurengineers.com/pull/270) — draft.
- [#269 Excel XLOOKUP invoice reconciliation](https://github.com/satnamkhowal/jaipurengineers.com/pull/269) — draft.
- [#268 React optimistic UI rollback](https://github.com/satnamkhowal/jaipurengineers.com/pull/268) — draft.
- [#266 ML feature-importance stability](https://github.com/satnamkhowal/jaipurengineers.com/pull/266) — draft.
- [#265 Power Query folder combine](https://github.com/satnamkhowal/jaipurengineers.com/pull/265) — draft.
- [#264 SQL reconciliation exception report](https://github.com/satnamkhowal/jaipurengineers.com/pull/264) — draft.
- [#263 Python API pagination and retry](https://github.com/satnamkhowal/jaipurengineers.com/pull/263) — draft.
- [#262 Python timezone-aware event deduplication](https://github.com/satnamkhowal/jaipurengineers.com/pull/262) — draft.
- [#261 Python structured-log redaction](https://github.com/satnamkhowal/jaipurengineers.com/pull/261) — draft.
- [#260 Python CSV schema drift validation](https://github.com/satnamkhowal/jaipurengineers.com/pull/260) — draft.
- [#259 Data Analytics metric dictionary](https://github.com/satnamkhowal/jaipurengineers.com/pull/259) — draft.
- [#258 Java Spring Boot correlation IDs](https://github.com/satnamkhowal/jaipurengineers.com/pull/258) — draft.
- [#257 Data Analytics after BA](https://github.com/satnamkhowal/jaipurengineers.com/pull/257) — draft.
- [#256 QA for ten reviewed seed URLs](https://github.com/satnamkhowal/jaipurengineers.com/pull/256) — draft QA branch; not an article.
- [#255 Power BI DAX debugging](https://github.com/satnamkhowal/jaipurengineers.com/pull/255) — draft.
- [#253 Java zero-downtime migrations](https://github.com/satnamkhowal/jaipurengineers.com/pull/253) — draft.

The branch search also surfaced older overlapping SEO work (course comparisons, Java, Python, Data Analytics, internships, security and full-stack paths). The complete branch list must be matched to PRs and current-main content before choosing new slugs.

## Other priority brands

### Groot Academy
Open PR review found active route/content recovery and technical fixes alongside SEO content. In particular:
- [#1039 redesign content continuity recovery](https://github.com/satnamkhowal/grootacademy.com/pull/1039) — draft.
- [#1038 recover 471 Search Console routes and batch calendar](https://github.com/satnamkhowal/grootacademy.com/pull/1038) — non-draft; not mergeable at audit time.
- [#1035 internship project selection guide](https://github.com/satnamkhowal/grootacademy.com/pull/1035) — draft.
- [#1023 Python CSV import checkpoint guide](https://github.com/satnamkhowal/grootacademy.com/pull/1023) — non-draft, not mergeable at audit time.
- [#1032 robots/sitemap declarations](https://github.com/satnamkhowal/grootacademy.com/pull/1032) — non-draft; reconcile before merging.

The course/page PHP registry also had recent syntax-fix PRs (#1028–#1031); resolve these before broad publishing.

### Forsk Coding School
Canonical repo is the renamed `forskcodingschool.com` repository (not the historical hyphenated name). Open work includes operational/security and SEO queues. Examples:
- [#364 Java JDBC transaction/rollback guide](https://github.com/satnamkhowal/forskcodingschool.com/pull/364) — draft; image and validation gates.
- [#352 eight Java lessons and learning sitemap](https://github.com/satnamkhowal/forskcodingschool.com/pull/352) — non-draft, not mergeable at audit time.
- [#348 AWS IAM least-privilege guide](https://github.com/satnamkhowal/forskcodingschool.com/pull/348) — draft.
- [#396 separate general/seasonal internship intent](https://github.com/satnamkhowal/forskcodingschool.com/pull/396) — draft.
- [#390 remove tracked credential fallbacks](https://github.com/satnamkhowal/forskcodingschool.com/pull/390) — draft security work; do not bypass.

Forsk's existing image-audit/asset work must be coordinated before touching shared image paths.

### Clever Ape Academy
Open content and SEO work includes:
- [#65 Playwright visual regression guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/65) — draft.
- [#62 Playwright accessibility guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/62) — draft.
- [#61 flaky-test triage guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/61) — draft.
- [#59 API pagination contract guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/59) — draft.
- [#58 Google Ads location targeting guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/58) — image binary and production checks pending.
- [#67 education learning-guide recovery](https://github.com/satnamkhowal/cleverapeacademy.com/pull/67) — non-draft but not mergeable at audit time.

Earlier open course-comparison/design/marketing PRs (#39–#49) also need changed-file and duplicate review before creating overlapping topics.

### Mango Engineers
Branch search confirms a substantial existing SEO backlog, including `seo/mango-500-editorial-batch-001`, `seo/mango-technical-blog-factory`, catalogue-link audits, internal-link audits, Data Analytics SQL tutorial work, DevOps course depth and internship/course clarity. Do not add another generic 500-blog batch until the editorial batch branch and its article inventory are inspected.

### Groot Software and Forsk Technologies
Canonical repositories are confirmed by the lock registry, but PR/branch and blog-registry inventories were not completed in this pass. No article count or publication claim is made.

## Image and publication status

No new hero image binaries were created or uploaded in this pass. A Markdown prompt is not an image. For each article, the next worker must verify the exact original logo file, create a distinct 16:9 topic-specific WebP with a short readable headline, inspect the result, and then update featured-image/alt metadata. Do not claim a direct live image URL until the asset is committed and HTTP/render checked.

No PHP lint, full-site route tests, sitemap validation, production HTTP checks, or live rendering checks were run in this pass. Consequently, this checkpoint records repository/PR evidence only; it does not claim publication.

## Next execution order

1. Reconcile Jaipur Engineers PR #271 and its noindex/indexing safeguards first; inspect #273 and the next draft batch against current main before writing new slugs.
2. For each priority brand, map every open SEO PR/branch to actual article files and registry entries; distinguish drafts, duplicate topics and unrelated technical fixes.
3. Resume new batch writing only for uncovered search intents, with 2027 in every Jaipur Engineers title.
4. Complete exact-logo hero assets and validate PHP, route canonical, blog index and sitemap before merging.
5. Verify production article and image URLs independently after deployment; update cumulative counts only for verified live articles.
6. Continue Mango Engineers' existing 500-editorial batch rather than creating a duplicate plan.
7. Resolve Talta Software's canonical repository identity through an explicit repository-lock update before any write.

## Verified output this run

- New articles merged/published: **0**
- New image binaries committed: **0**
- Live URLs verified: **0**
- Jaipur Engineers 500-target increment: **0**
- Control-center checkpoint: this document


## Latest scheduled run — 1 January 2027, 20:08 IST

- Clever Ape Academy: one new Performance Marketing lead-quality workflow article, blog-hub entry, sitemap route, SVG hero referencing the original logo, and WebP image prompt committed atomically to main.
- Commit: https://github.com/satnamkhowal/cleverapeacademy.com/commit/47a53ffb84e31507fe31b67f90ed87c51946b54e
- Production HTTP/render, PHP lint and CI remain unverified; see [run report](../reports/seo/2027-01-01-run11-2008-clever-ape-performance-marketing-lead-quality.md).
- New production-live verified articles this run: 0. Jaipur Engineers 500-target increment: 0. Four-site target shortfall: 40.
- Talta repository still returns 404; Forsk Technologies site identity and release gates remain unresolved.


## Latest execution — 1 January 2027, 20:48 IST

- Added one original Jaipur Engineers Java Full Stack portfolio article to main: [article commit](https://github.com/satnamkhowal/jaipurengineers.com/commit/9e0d80e6ed70da03ca2c209b3fe6ae0a5b3c377b).
- Registered in `blogs/custom-posts.php`: [registry commit](https://github.com/satnamkhowal/jaipurengineers.com/commit/3a117e2216b4495df7ce86c4ce1085b1b10f560d).
- Added sitemap URL: [sitemap commit](https://github.com/satnamkhowal/jaipurengineers.com/commit/701bb47647906bd10fce87207b040b2925bd4bc6).
- Added hero image brief: [prompt commit](https://github.com/satnamkhowal/jaipurengineers.com/commit/ea64b67b396efe6f8bbd6824dc1f041bac200a3d). No binary image created.
- Article, registry and sitemap were read back successfully. PHP lint/CI not run. Production article and sitemap were attempted but inaccessible to the web reader; live state remains unverified.
- Full run report: [8-brand audit and execution](../reports/seo/2027-01-01-run11-2048-jaipur-java-full-stack-portfolio.md).
- New production-live verified publications: 0. Jaipur Engineers 500-target verified-live increment: 0. Four-site validated/live target shortfall: 40.


## Run 11 — 1 January 2027, 22:42 IST

One new Forsk Coding School article was committed to main: [Java Spring Boot API Versioning in Jaipur 2027](https://github.com/satnamkhowal/forskcodingschool.com/blob/main/blog/java-spring-boot-api-versioning-jaipur-2027/index.php). It is a practical v1/v2 API contract, validation, compatibility and consumer-test project. The page uses the existing folder-based restored-content renderer, has an explicit index override, and is listed in the blog sitemap. Article commit [8e617d4](https://github.com/satnamkhowal/forskcodingschool.com/commit/8e617d478621769ef904ac44119ee2a97be71098); image-prompt commit [80d2dbb](https://github.com/satnamkhowal/forskcodingschool.com/commit/80d2dbb38d4cf895588ae58bfda40a1acb787f9d); index override [977a3db](https://github.com/satnamkhowal/forskcodingschool.com/commit/977a3db3ea9b330b92abdd4c4128599af35d3c0c); sitemap [f479070](https://github.com/satnamkhowal/forskcodingschool.com/commit/f479070fa474c8d937785901cef674b9ffb38f86). Image binary and image-manifest row remain pending; the manifest write encountered a transient connection error. PHP lint, CI and production HTTP/render checks were not completed, so live-verified publication count remains zero.

Fresh open-PR snapshot: Jaipur Engineers at least 100 (API page cap), Groot Academy at least 100 (cap), Forsk Coding School 23, Clever Ape Academy 27, Mango Engineers at least 100 (cap), Groot Software 22, Forsk Technologies 19. Talta Software `satnamkhowal/taltasoftware.com` returned 404; do not guess a repository. Current leading PR titles and branch names are recorded in [the run report](../reports/seo/2027-01-01-run11-2242-forsk-spring-boot-api-versioning.md). Existing queues contain extensive duplicate/overlapping content, especially Jaipur Engineers and Clever Ape Ads topics; do not add matching slugs. No PR was merged automatically.

Public research this run confirmed Jaipur Engineers' current 84-course catalogue and Java Full Stack curriculum, Forsk's Java/Spring Boot and REST API course options, and Clever Ape's digital marketing catalogue. The public article URL was attempted but the web reader returned an access error; no HTTP success or 404 is claimed. New source commits this run: Forsk Coding School 1; Jaipur Engineers 0; Groot Academy 0; Clever Ape Academy 0. Jaipur Engineers' 500-article verified-live counter is unchanged. Four-priority-site shortfall against the requested 40 source articles this run: 39, before validation and live gates.

Detailed report: [Run 11 — Forsk Spring Boot API versioning](../reports/seo/2027-01-01-run11-2242-forsk-spring-boot-api-versioning.md).

Run 11 editorial refinement: added verified Jaipur context to the Forsk article (public contact page identifies Shyam Nagar and says exact visit details should be confirmed by phone). Follow-up article commit: https://github.com/satnamkhowal/forskcodingschool.com/commit/cf30c5697ee086fac03f738fffc3c92a2dde090c. Detailed report addendum recorded in the run report.
