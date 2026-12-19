# Jaipur Course SEO — Run 15

**Audit date:** 2026-12-20  
**Scope:** Fresh connected-GitHub PR inventory, Jaipur Engineers main-branch registry inspection, duplicate/backlog reconciliation.

## Verified repository inventory

| Repository | Open PR search results | Interpretation |
|---|---:|---|
| [Jaipur Engineers](https://github.com/satnamkhowal/jaipurengineers.com) | 77 | Returned result set |
| [Groot Academy](https://github.com/satnamkhowal/grootacademy.com) | 100 | Search cap reached; total may be higher |
| [Forsk Coding School](https://github.com/satnamkhowal/forsk-coding-school) | 7 | Returned result set |
| [Clever Ape Academy](https://github.com/satnamkhowal/cleverapeacademy.com) | 14 | Returned result set |
| [Mango Engineers](https://github.com/satnamkhowal/mangoengineers.com) | 100 | Search cap reached; total may be higher |
| [Groot Software](https://github.com/satnamkhowal/grootsoftware.com) | 19 | Returned result set |
| [Forsk Technologies](https://github.com/satnamkhowal/forsktechnologies.com) | 31 | Returned result set |
| Talta Software | Not verified | No verified repository identity in current audit |

PR search results are open pull requests, not published articles. Some are drafts, audits, security work or unrelated site changes.

## Jaipur Engineers main-branch registry

- Read `blogs/custom-posts.php` from the default branch.
- Registry blob SHA: `11fd13b9537fe3328158b4f37270eb39eb325bf3`.
- File size: 174,454 characters.
- Parsed slug-field occurrences: 139 (a registry inventory indicator, **not** a count of newly published 2027 articles).
- Existing registry includes extensive 2027 project-guide coverage such as Python CSV validation, MERN concurrency and upload workflows, model drift, forecast backtesting, SQL cohort retention, Excel inventory reorder and Power BI funnel reporting.
- The Java Spring Boot inventory reservation article is not present in the fetched main registry; it remains an open PR, not a main publication.

## High-priority existing course PRs — do not duplicate

### Jaipur Engineers
- [#197 Java Spring Boot inventory reservation project, 2027](https://github.com/satnamkhowal/jaipurengineers.com/pull/197)
- [#196 Python ML training-serving skew](https://github.com/satnamkhowal/jaipurengineers.com/pull/196)
- [#195 Cybersecurity incident timeline](https://github.com/satnamkhowal/jaipurengineers.com/pull/195)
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
- [#976 staged Full Stack core-course SEO batch](https://github.com/satnamkhowal/grootacademy.com/pull/976)
- Other active course-specific queues include Flutter (#990), Spring Boot (#983), JPA (#987), CEH (#974), AWS/cloud (#971), Figma (#967), Docker (#964), React Native, Angular, C/C++, AI, UI/UX, Generative AI, Java Microservices, Next.js, marketing and Salesforce. Search returned 100 PRs, so this is not exhaustive.

### Forsk Coding School
- [#329 Java Spring Boot role-based access-control project guide — 2027](https://github.com/satnamkhowal/forsk-coding-school/pull/329) is already open as a draft.

### Clever Ape Academy
- [#49 Generative AI and AI productivity exercises](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49) is open; prior PR metadata says non-mergeable.
- Other queued course coverage: paid ads/web design (#44), UI/UX (#43), Figma/graphic design (#42), Google Ads/social media (#40), email/content marketing (#39), SEO comparison (#38).

### Mango Engineers
100-result cap reached. Current top of queue is dominated by image-integrity/restack audits, course-selection SVG QA, Docker/Kubernetes links, privacy/security fixes and catalogue image mapping. Coordinate with the image audit before modifying shared asset paths.

### Groot Software
19 open PRs. Course and internship guides already queued for UI/UX, Python, Data Science/ML, frontend/backend, SQL/testing, Excel/Power BI, Linux/Docker and internship pathways.

### Forsk Technologies
31 open PRs. Existing batch includes Python/Data Science/ML, Generative AI, PHP/Django, Next.js/Node.js, Angular/Vue, React Native, Android/Kotlin/iOS, SEO/paid ads, Google Ads/social, content/email marketing, web/graphic design, spoken English, C/C++/DSA, Kubernetes/AWS, Excel/Power BI, Spring Boot and JPA/Hibernate.

## Release and image blockers

- Jaipur Engineers #197 remains an open PR and its branch brief says PHP lint, rendered route, sitemap and live deployment have not been verified; hero WebP and exact original logo are still missing. Do not count it as published until checks and deployment are verified.
- Clever Ape #49 has a non-mergeable state in prior PR metadata.
- Forsk #329 is an existing draft and must be reconciled before writing similar Spring Boot content.
- Mango image QA/restack work is active; do not overwrite its assets.
- Talta's repository is unresolved; no publication claim is safe.

## Image prompts to carry into the separate asset workflow

These are briefs only; no image binaries were created or uploaded in this run.

1. **Jaipur Engineers — Spring Boot inventory reservation**  
   Filename: `java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`  
   Intended path: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`  
   Prompt: 16:9 premium technical workspace graphic; clear headline “Inventory Locking 2027”; illustrate a reservation queue, database transaction boundary and lock-state flow; no people; place the exact original Jaipur Engineers logo asset unchanged in a safe corner; restrained orange/black brand treatment; minimal supporting text.

2. **Forsk Coding School — Spring Boot RBAC**  
   Filename: `spring-boot-role-based-access-jaipur-2027.webp`  
   Intended path: verify the repository's existing blog-image directory before creating the asset.  
   Prompt: 16:9 indigo/yellow branded technical composition; headline “Spring Boot Access Control 2027”; show role-to-permission matrix and API route layers; no people; use the exact original logo asset unchanged.

3. **Clever Ape Academy — Generative AI exercises**  
   Filename: `generative-ai-productivity-exercises-jaipur-2027.webp`  
   Intended path: verify existing blog image directory first.  
   Prompt: 16:9 clean green/white editorial workspace; headline “Generative AI Practice 2027”; show prompt-to-review workflow and practical output cards; no people; exact original wordmark asset unchanged.

4. **Groot Academy — Full Stack institute comparison**  
   Filename: `full-stack-institutes-jaipur-comparison-2027.webp`  
   Intended path: verify existing blog image directory first.  
   Prompt: 16:9 clean blue/green editorial comparison workspace; headline “Full Stack Institutes 2027”; show a structured syllabus/portfolio comparison board; no people; exact original Groot Academy logo asset unchanged.

For each image, preserve the supplied logo file pixel-for-pixel; do not redraw it. These are not live image URLs and must not be presented as uploaded assets.

## This run's actual output

- New course articles merged to site `main`: **0**
- New article PRs opened: **0**
- New live article URLs verified: **0**
- New image binaries uploaded: **0**
- New Jaipur Engineers articles credited toward the 500 target: **0**
- Jaipur Engineers verified cumulative count toward 500: **not established by this run**; the 139 registry slug occurrences are not a valid substitute.

No article drafts or PRs have been counted as published. No source code was modified in the course-site repositories.

## Next safe execution order

1. Inspect the exact current #197 head, failing checks and changed files; repair only on its branch after confirming the head SHA. Verify PHP lint, route rendering, sitemap and image path.
2. Reconcile Jaipur #196/#195/#194/#192–#186 against main registry and open PRs; only then select genuinely uncovered course search intents.
3. Reconcile Groot #976/#978 and course-audit PRs before new Full Stack or course comparison content.
4. Resolve Forsk #329 and its consent/security dependencies.
5. Resolve Clever Ape #49 mergeability and review #38–#44.
6. Coordinate Mango image work with its current audit PRs.
7. Continue Groot Software and Forsk Technologies only on intents absent from both main and open PR queues.
8. Identify Talta's actual repository before attempting writes.

**Quality gate:** 2027 in each Jaipur Engineers title; original brand-specific content; verified course URL and local details; metadata/canonical; normal blog registry and sitemap; substantive FAQ where useful; PHP validation; distinct 16:9 branded hero with original logo; main commit; live HTTP verification. Count only after all required publication checks pass.
