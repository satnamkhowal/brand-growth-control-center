# Jaipur Course SEO — Run 16

**Audit date:** 2026-12-20  
**Scope:** Reconcile Run 15 claims against live connected GitHub results; inspect Jaipur Engineers #197 diff and main registry; correct Forsk Coding School repository identity.

## Verified repository identities and open PR search

| Brand | Repository | Open PR search results | Notes |
|---|---|---:|---|
| Jaipur Engineers | [jaipurengineers.com](https://github.com/satnamkhowal/jaipurengineers.com) | 77 | Search returned 77; includes content, performance, security and unrelated work. |
| Groot Academy | [grootacademy.com](https://github.com/satnamkhowal/grootacademy.com) | 100 | Search cap reached; not an exhaustive total. |
| Forsk Coding School | [forsk-coding-school](https://github.com/satnamkhowal/forsk-coding-school) | 7 | Correct repository is **forsk-coding-school**, not forskcodingschool.com. |
| Clever Ape Academy | [cleverapeacademy.com](https://github.com/satnamkhowal/cleverapeacademy.com) | 14 | Includes course drafts and site/security work. |
| Mango Engineers | [mangoengineers.com](https://github.com/satnamkhowal/mangoengineers.com) | 100 | Search cap reached; active image audit/restack work. |
| Groot Software | [grootsoftware.com](https://github.com/satnamkhowal/grootsoftware.com) | 19 | Existing course and internship content queue. |
| Forsk Technologies | [forsktechnologies.com](https://github.com/satnamkhowal/forsktechnologies.com) | 31 | Existing course guide batches. |
| Talta Software | Not established | — | Search for the assumed repository identity failed; no write attempted. |

Counts are GitHub open-PR search results, not counts of article PRs or published blogs. Groot Academy and Mango Engineers reached the 100-result query cap.

## Corrected Forsk Coding School backlog

The prior report linked Forsk Coding School PR #329 under an incorrect repository identity. The live PR is:
- [#329 — Java Spring Boot role-based access control project guide for Jaipur 2027](https://github.com/satnamkhowal/forsk-coding-school/pull/329)

Other currently open items include:
- [#331 — secure public contact enquiry](https://github.com/satnamkhowal/forsk-coding-school/pull/331)
- [#330 — public contact form release gates](https://github.com/satnamkhowal/forsk-coding-school/pull/330)
- [#325 — single enquiry consent control](https://github.com/satnamkhowal/forsk-coding-school/pull/325)
- [#328 — consent audit output test](https://github.com/satnamkhowal/forsk-coding-school/pull/328)
- [#327 — enquiry security audit test](https://github.com/satnamkhowal/forsk-coding-school/pull/327)
- [#323 — owner-authorized timetable checkpoint](https://github.com/satnamkhowal/forsk-coding-school/pull/323)

Do not create another Spring Boot RBAC guide until #329 is reconciled.

## Jaipur Engineers: main registry and #197 inspection

Fetched `blogs/custom-posts.php` from default branch:
- Blob SHA: `11fd13b9537fe3328158b4f37270eb39eb325bf3`
- Content length: 174,454 characters
- Count of literal slug-field occurrences: 139. This is only a registry syntax indicator, **not** a verified count of 2027 articles or the 500-target progress.
- Exact inventory-reservation slug is absent from main registry.

Inspected [PR #197](https://github.com/satnamkhowal/jaipurengineers.com/pull/197) diff:
- Adds `blogs/articles/java-spring-boot-inventory-reservation-locking-jaipur-2027.php`.
- Adds a matching entry to `blogs/custom-posts.php`.
- Adds a Markdown hero brief at `docs/blog-image-prompts/java-spring-boot-inventory-reservation-locking-jaipur-2027.md`.
- The article discusses atomic conditional stock updates, optimistic locking, idempotency keys, conflict handling, transaction tests and a Java Full Stack internal link.
- Registry image field is empty; it only sets `hero_image_filename` and alt text. No image binary is included in this diff.
- The prompt specifies the exact original logo must be used unchanged; it does not provide the logo binary.

The PR has no review submissions or inline review threads returned by the connector. This does not prove CI or live deployment passed. The PR is open and not counted as published. No merge or branch write was attempted because no verified PHP lint, rendered-route, sitemap, exact-logo asset or live HTTP evidence was obtained in this run.

### Image workflow brief — existing #197 article

- Filename: `java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- Intended path: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- 16:9 landscape; headline: **Inventory Locking 2027**
- Visual: abstract inventory reservation workflow with one remaining stock unit, two concurrent requests, an atomic database decision and accepted/conflict outcomes; no people.
- Use the exact original Jaipur Engineers logo file from the repository unchanged. Do not fabricate or redraw it.
- Alt: `Java Spring Boot inventory reservation diagram showing concurrent requests and an atomic stock update for the Inventory Locking 2027 project`.

This is a production brief, not an uploaded asset or live image URL.

## Existing course backlog — highest-priority duplicate guards

### Jaipur Engineers
- [#197 Spring Boot inventory reservation](https://github.com/satnamkhowal/jaipurengineers.com/pull/197)
- [#196 Python ML training-serving skew](https://github.com/satnamkhowal/jaipurengineers.com/pull/196)
- [#195 cybersecurity incident timeline](https://github.com/satnamkhowal/jaipurengineers.com/pull/195)
- [#194 Java Full Stack secure upload](https://github.com/satnamkhowal/jaipurengineers.com/pull/194)
- [#192 Python log parser](https://github.com/satnamkhowal/jaipurengineers.com/pull/192)
- [#191 SQL payment reconciliation](https://github.com/satnamkhowal/jaipurengineers.com/pull/191)
- [#190 Power BI incremental refresh](https://github.com/satnamkhowal/jaipurengineers.com/pull/190)
- [#189 Data Science model card](https://github.com/satnamkhowal/jaipurengineers.com/pull/189)
- [#188 Django background job retry](https://github.com/satnamkhowal/jaipurengineers.com/pull/188)
- [#187 Java REST API idempotency](https://github.com/satnamkhowal/jaipurengineers.com/pull/187)
- [#186 Data Analytics data dictionary](https://github.com/satnamkhowal/jaipurengineers.com/pull/186)

### Groot Academy
- [#978 Top 5 Full Stack Development Institutes in Jaipur — 2027](https://github.com/satnamkhowal/grootacademy.com/pull/978)
- [#976 Full Stack core-course SEO batch](https://github.com/satnamkhowal/grootacademy.com/pull/976)
- [#990 Flutter course SEO audit](https://github.com/satnamkhowal/grootacademy.com/pull/990)
- [#983 Spring Boot SEO audit](https://github.com/satnamkhowal/grootacademy.com/pull/983)
- [#987 JPA course audit](https://github.com/satnamkhowal/grootacademy.com/pull/987)
- Search cap means additional course PRs remain to be classified.

### Clever Ape Academy
- [#49 Generative AI and AI productivity exercises](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49)
- [#44 paid ads and web design comparisons](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44)
- [#43 UI/UX course guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43)
- [#42 Figma and graphic design guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42)
- [#40 Google Ads and social media comparisons](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40)
- [#39 email and content marketing guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39)
- [#38 SEO course comparison](https://github.com/satnamkhowal/cleverapeacademy.com/pull/38)

### Mango Engineers
Top open queue includes active catalogue-image audit/restack and SVG QA PRs (#910, #912, #911, #908, #905, #906, #899). Coordinate with that work; do not alter shared image directories without reconciling exact heads.

### Groot Software
Course/internship guide queue includes [#56](https://github.com/satnamkhowal/grootsoftware.com/pull/56), [#55](https://github.com/satnamkhowal/grootsoftware.com/pull/55), [#50](https://github.com/satnamkhowal/grootsoftware.com/pull/50), [#49](https://github.com/satnamkhowal/grootsoftware.com/pull/49), [#48](https://github.com/satnamkhowal/grootsoftware.com/pull/48), [#47](https://github.com/satnamkhowal/grootsoftware.com/pull/47), [#46](https://github.com/satnamkhowal/grootsoftware.com/pull/46), [#45](https://github.com/satnamkhowal/grootsoftware.com/pull/45) and [#44](https://github.com/satnamkhowal/grootsoftware.com/pull/44).

### Forsk Technologies
Existing course batches include [#55 Python/Data Science/ML](https://github.com/satnamkhowal/forsktechnologies.com/pull/55), [#54 Generative AI](https://github.com/satnamkhowal/forsktechnologies.com/pull/54), [#53 PHP/Django](https://github.com/satnamkhowal/forsktechnologies.com/pull/53), [#52 Next.js/Node.js](https://github.com/satnamkhowal/forsktechnologies.com/pull/52), [#51 Angular/Vue](https://github.com/satnamkhowal/forsktechnologies.com/pull/51), [#50 mobile development](https://github.com/satnamkhowal/forsktechnologies.com/pull/50), [#49 Android/Kotlin/iOS](https://github.com/satnamkhowal/forsktechnologies.com/pull/49), and [#48–#41 marketing, design, language, cloud and analytics guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/48).

## Actual work completed in this run

- Reconciled the Forsk Coding School repository identity and corrected its open-PR inventory.
- Re-fetched Jaipur Engineers main blog registry and verified its blob SHA.
- Inspected the full #197 diff and confirmed the article/registry entry/image brief are present on the PR branch, not main.
- No site article was merged or published.
- No image binary was generated or uploaded.
- No direct live article/image URL was verified.
- New Jaipur Engineers articles credited toward 500: **0**.
- Verified cumulative count toward 500: **not established**. Do not substitute 139 registry slug occurrences.

## Next safe work order

1. Reconcile #197 branch checks and exact head; locate the exact logo and create/attach the WebP; run PHP lint, route/render, sitemap and live HTTP checks before merge.
2. Review Jaipur #196/#195/#194/#192–#186 for content completeness, duplicate intent and image readiness; do not count drafts as published.
3. Reconcile Groot #976/#978 and related course audits before starting new Full Stack content.
4. Reconcile Forsk #329 and its contact/security dependencies.
5. Resolve Clever Ape #49 mergeability and review #38–#44.
6. Coordinate Mango image QA before adding blog assets.
7. Reconcile existing course PRs on Groot Software and Forsk Technologies before adding new topics.
8. Resolve Talta Software repository identity before any writes.

**Publication gate:** distinct original article, correct brand course link, truthful local details, 2027 title for Jaipur Engineers, metadata/canonical, normal blog registry, sitemap inclusion, PHP validation, actual branded hero image using exact logo, main commit and live HTTP verification. Only then count it as published.
