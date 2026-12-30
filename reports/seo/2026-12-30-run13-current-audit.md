# Jaipur Course SEO — Run 13 Current Audit
Date: 2026-12-30 (Asia/Kolkata)

## Work performed
- Fresh public search completed for all requested course brands before selecting work.
- Connected GitHub account inventory checked: 84 repositories returned; seven of the eight requested brand repositories were found. No `taltasoftware.com` repository appeared in the returned 84. This is an access/account search finding, not proof that no repository exists elsewhere.
- Re-read Jaipur Engineers main `blogs/custom-posts.php` (blob `1b8375bf16a1bbffed26129451dfbab4aa0ed87f`). It contains a large existing slug registry; first entries include Power BI filter validation, Python API pagination, Python CSV data quality, MERN concurrency, webhook retry, model drift, forecast backtesting and SQL cohort retention. Do not select these topics again without full-registry dedupe.
- Confirmed Forsk Coding School PR #364 changed exactly three paths: `blog/generated-blog-index.json`, the Java JDBC article PHP route and its image-prompt Markdown file. The branch and all three files were fetched from GitHub for read-back.

## Forsk PR #364 — precise state
- PR: https://github.com/satnamkhowal/forskcodingschool.com/pull/364
- Branch: `content/java-jdbc-transaction-rollback-jaipur-2027-run12`
- Article: `blog/java-jdbc-transaction-rollback-project-jaipur-2027/index.php`
- Registry: `blog/generated-blog-index.json`
- Image brief: `docs/blog-image-prompts/java-jdbc-transaction-rollback-project-jaipur-2027.md`
- The branch registry record is `indexable: false`; this correctly prevents premature indexing.
- The article currently sets Open Graph image to the generic `assets/images/logos/forsk-icon.png`, not the requested topic-specific hero. Its image brief specifies a future asset at `blog/images/java-jdbc-transaction-rollback-project-jaipur-2027-forsk-coding-school.webp`.
- No WebP binary was present among the three changed paths. Therefore no direct live image URL can be reported.
- The article's schema dates are 2026-12-30, and its canonical is built through `blog_url($slug)`. Runtime HTTP, PHP lint, structured-data validation and canonical response have not been independently established in this run.
- Do not mark this article indexable or count it as published until the topic image, OG/schema mapping, PHP/JSON validation, human editorial check and live route verification pass.

## Fresh 2027 branch inventory
Branch search was run against the connected GitHub account for the four priority repositories and the other accessible brand repositories. Search query: `2027`; first page only where a continuation cursor was returned.

| Repository | Returned 2027 branch names (first page) | More pages |
|---|---:|---|
| jaipurengineers.com | 30 | Yes |
| grootacademy.com | 9 | Yes |
| forskcodingschool.com | 18 | Yes |
| cleverapeacademy.com | 9 | Yes |
| mangoengineers.com | 1 | Yes |
| grootsoftware.com | 1 | Yes |
| forsktechnologies.com | 0 | No |

Notable Jaipur Engineers branches already cover Spring Boot approval workflow, Data Analytics by degree (BA/BCA/BCom/BSc), metric/data dictionaries, model-card reproducibility, Django background-job retries, Docker provenance, Power Query folder combining, Java JPA inventory, secure upload, REST idempotency, correlation IDs, outbox, WireMock integration tests, zero-downtime migrations, MERN cursor pagination and role-based audit trails. This is a partial first page, not an exhaustive backlog.
Groot Academy already has branches for Java/Spring compatibility, top full-stack institutes, full-stack release readiness, Python CSV checkpoints, canonical parity and graphics. Forsk has the JDBC transaction branch plus Java HashMap/HashSet, Spring Boot RBAC, AWS IAM, Figma, Power BI reconciliation, Python JSON API contracts and React form validation. Clever Ape has Playwright keyboard accessibility, visual regression, flaky-test triage, API pagination and multiple Google Ads/citation topics. Avoid creating overlapping content.
Mango, Groot Software and Forsk Technologies have few or no matching 2027 branches on the first page; this does not prove their entire backlog is empty.

## Current public course facts checked
- Jaipur Engineers official catalogue: https://jaipurengineers.com/courses — Diploma in Data Science & AI, Digital Marketing, Full Stack Development, Java Programming and Python Programming are shown.
- Groot Academy catalogue: https://www.grootacademy.com/courses/ — Full Stack Web Development, MERN Stack, Python Programming and Java Programming are shown. Public contact block lists 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — Java Full Stack, Hibernate, React.js, Node.js and related tracks are shown. Java Full Stack public page describes practical exercises, projects and troubleshooting.
- Clever Ape Academy Software Testing page: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, test cases/scenarios, defect lifecycle, manual testing and automation concepts are shown.
- Mango Engineers current course directory: https://mangoengineers.com/courses.html — Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI, cloud, security, design and marketing tracks are shown.
- Groot Software internship pathways: https://grootsoftware.com/internship-registration-form/ — 77 pathways link to courses in the live Groot Academy directory; the page explicitly says availability, eligibility and project scope are confirmed individually.
- Forsk Technologies: no new independently confirmed local course catalogue surfaced in this search; treat it as a software-services brand until current training offerings are verified.

## Open-work and coordination observations
- Current PR queues remain directly accessible:
  - https://github.com/satnamkhowal/jaipurengineers.com/pulls
  - https://github.com/satnamkhowal/grootacademy.com/pulls
  - https://github.com/satnamkhowal/forskcodingschool.com/pulls
  - https://github.com/satnamkhowal/cleverapeacademy.com/pulls
  - https://github.com/satnamkhowal/mangoengineers.com/pulls
  - https://github.com/satnamkhowal/grootsoftware.com/pulls
  - https://github.com/satnamkhowal/forsktechnologies.com/pulls
- Search for open 2027 issues/PRs can return non-PR issues as well; issue-search result counts must not be described as exact PR counts.
- The Forsk image-audit automation is disabled according to the connected automation inventory. Do not claim it is actively coordinating or processing assets.
- The saved Jaipur Course SEO automation is enabled. Other independent Jaipur Engineers performance and internship automations are also enabled; avoid conflicting edits to shared files.

## Delivery accounting for this run
- New article PRs created: 0.
- New article files committed: 0.
- Existing Forsk PR #364 read-back verified: yes (not newly created in this run).
- New articles merged to main: 0.
- New live article URLs verified: 0.
- New image binaries uploaded: 0.
- New image prompts committed: 0.
- Jaipur Engineers 500-target increment: 0.
- All four priority sites included in fresh search and branch audit: yes.
- All seven accessible brand repositories included in branch audit: yes.
- Talta canonical repository found: no.

## Next safe actions
1. Paginate all 2027 branch searches and reconcile branch → PR → article slug → registry → sitemap/live URL for each brand. The first page is not the complete backlog.
2. For Jaipur Engineers, finish full main registry and sitemap deduplication before choosing another article; the first 30 branches already show extensive 2027 topic coverage.
3. For Forsk #364, verify the exact original logo and add the actual topic WebP; correct OG/schema image mapping, then run PHP lint, JSON parse, sitemap/canonical and browser checks. Keep `indexable:false` until all gates pass.
4. Discover each repository's native blog architecture from actual tree/index files. Do not infer paths from another brand.
5. Resolve Talta by locating its canonical repository through the owner or a connected account with access; do not invent a repository name.
6. Track draft, reviewed, merged, live-verified and indexed-observed as separate states. A PR or registry row is not a publication.

No new article was created in this run because current branch/registry evidence shows substantial overlapping work already in flight. This is intentional duplicate prevention, not a claim that the content backlog is exhausted.
