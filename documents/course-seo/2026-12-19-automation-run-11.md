# Jaipur Course SEO — automation run 11 (2026-12-19)

## Work completed

Created one new Jaipur Engineers article on a dedicated branch and opened a draft PR:

- **Title:** Java Spring Boot Inventory Reservation Project in Jaipur 2027: Prevent Double Booking with Database Locks
- **Slug:** `java-spring-boot-inventory-reservation-locking-jaipur-2027`
- **PR:** https://github.com/satnamkhowal/jaipurengineers.com/pull/197
- **Branch:** `seo/java-spring-boot-inventory-reservation-2027`
- **Article:** `blogs/articles/java-spring-boot-inventory-reservation-locking-jaipur-2027.php`
- **Registry:** `blogs/custom-posts.php`
- **Image brief:** `docs/blog-image-prompts/java-spring-boot-inventory-reservation-locking-jaipur-2027.md`

Commits:
- Article: https://github.com/satnamkhowal/jaipurengineers.com/commit/50b37b99d85ab577a15cba931ef4cf98dfcbbb72
- Image brief: https://github.com/satnamkhowal/jaipurengineers.com/commit/d657698c5f030ee7e16a645328eb0af25c8ff87c
- Registry: https://github.com/satnamkhowal/jaipurengineers.com/commit/e97927ce58c8d525786c2ad3368105d7ba39deff

The article covers transactional stock reservation, conditional updates, optimistic locking, idempotency keys, conflict responses, and concurrency-focused integration tests. It links the existing Java Full Stack course route `/java-full-stack-course-jaipur`. The slug was checked against the current main registry and an open-PR search before creation.

## Image production status

A topic-specific 16:9 image brief is committed. Intended asset:
`assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`

Headline: **Inventory Locking 2027**. The image should show two concurrent reservation attempts for one remaining stock unit and the atomic database outcome. The exact original Jaipur Engineers logo must be embedded unchanged. No WebP binary or logo placement has been committed yet; this is a release blocker, not a completed image.

## Current open PR inventory

Fresh GitHub search results (up to 100 per repository):

| Canonical repository | Open PRs returned | Inventory status |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 77 | Complete within 100-result cap |
| satnamkhowal/grootacademy.com | 100 | Capped; paginate |
| satnamkhowal/forsk-coding-school | 6 | Complete within cap |
| satnamkhowal/cleverapeacademy.com | 14 | Complete within cap |
| satnamkhowal/mangoengineers.com | 100 | Capped; paginate |
| satnamkhowal/grootsoftware.com | 19 | Complete within cap |
| satnamkhowal/forsktechnologies.com | 31 | Complete within cap |
| Talta Software | Not found | No canonical repository in lock registry; installed-repository search returned no Talta match |

Canonical identities were taken from `data/brand-repository-locks.json`. Forsk Coding School's canonical repo is `satnamkhowal/forsk-coding-school`. The attempted `satnamkhowal/taltasoftware.com` PR search returned GitHub 422 and must not be treated as an accessible canonical repository.

### Priority open work

- **Jaipur Engineers:** PR #197 new inventory reservation guide; existing #196 ML training-serving skew; #195 incident timeline; #194 secure file upload; #192 Python log parser; #191 SQL reconciliation; #190 Power BI incremental refresh; #189 model card; #188 Django retries; #187 Java idempotency; #186 data dictionary; #185 optional hero renderer.
- **Groot Academy:** #978 Full Stack institute comparison; #976 Full Stack article batch; #990 Flutter audit; #988 C programming lab; #983 Spring Boot audit; plus course-specific SEO audits and route repairs.
- **Forsk Coding School:** #329 Spring Boot RBAC guide plus enquiry/security test and consent work (#327, #328, #330, #325).
- **Clever Ape Academy:** #49 GenAI exercises; #44 paid ads/web design; #43 UI/UX; #42 Figma/graphic design; #40 Google Ads/social media; #39 email/content marketing; #38 SEO course comparison.
- **Mango Engineers:** image catalogue QA #905/#910, route-aware internal-link audit #909, and many staged course diagram/content QA branches; paginate before claiming full inventory.
- **Groot Software:** #56/#55 course and internship pathways; #50 Linux/Docker; #49 Excel/Power BI; #48 SQL/testing; #47 frontend/backend internships; #46 DS/ML internships; #45 Python internship guides.
- **Forsk Technologies:** #55 Python/DS/ML; #54 GenAI; #53 PHP/Django; #52 Next/Node; #51 Angular/Vue; #50 mobile; #49 Kotlin/iOS; #48–#46 marketing; #45 design; #44 communication; #43 C/C++/DSA; #42 cloud; #41 analytics; #40 Spring; #39 JPA/Hibernate.

## Validation and publication state

- PR #197 is **draft**, open, not merged.
- Duplicate check: passed for the new slug against main registry and open PR search.
- PHP lint: not run.
- Rendered route and canonical test: not run.
- Sitemap/indexability: not verified.
- Actual branded WebP: not uploaded.
- Live article and image URLs: none verified.
- Published increment toward Jaipur Engineers' 500 target: **0**.
- New substantive article drafts this run: **1** (PR #197).
- New article-related commits: **3**.
- New merged/published articles this run: **0**.

Do not merge until PHP/render/sitemap checks pass and the real logo-backed hero asset is supplied and verified. Continue the four priority-site workflow in later runs; the target is 10 quality-validated publications per priority site per run, but no quota is claimed here.

## Next actions

1. Reconcile PR #197 against current main and run PHP lint, rendered-route, canonical, sitemap, and browser checks.
2. Locate the exact original logo asset and produce/upload the WebP at the intended path; verify the rendered image.
3. Triage and safely validate the existing Jaipur Engineers article batch and renderer PR #185.
4. Continue distinct article batches for Groot Academy, Forsk Coding School, and Clever Ape Academy after reading each canonical repo's actual registry and architecture.
5. Paginate the capped Groot Academy and Mango Engineers PR inventories.
6. Resolve Talta Software only if a canonical repository is added to the lock registry or otherwise explicitly authorized.
