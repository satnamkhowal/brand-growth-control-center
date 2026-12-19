# Jaipur Course SEO — automation run 12 (2026-12-19)

## Run outcome

No new site article was merged or published in this run. The highest-value action was release-gate triage of Jaipur Engineers PR #197 and a fresh open-PR inventory across all canonical repositories. Do not count this run as an increase toward any publication quota.

## Jaipur Engineers PR #197 — release hold

- PR: https://github.com/satnamkhowal/jaipurengineers.com/pull/197
- Article: `blogs/articles/java-spring-boot-inventory-reservation-locking-jaipur-2027.php`
- Registry: `blogs/custom-posts.php`
- Slug: `java-spring-boot-inventory-reservation-locking-jaipur-2027`
- Branch: `seo/java-spring-boot-inventory-reservation-2027`
- The branch registry was fetched and the slug/metadata entry was confirmed present.
- Article source was fetched successfully; content describes transactional stock reservation, conditional updates, optimistic locking, idempotency, conflict responses and concurrency integration tests.
- Existing course link is configured as `/java-full-stack-course-jaipur`.
- Duplicate check against main registry and the previous open-PR search was recorded in run 11.

### CI evidence

The commit associated with the PR's registry update had four completed failing workflow runs:
- Java path chooser QA, run 185; job `contract` failed.
- Blog PHP validation, run 103; job `php-render` failed.
- NPE lab validation, run 105; job `php-render` failed.
- Blog and NPE integration rehearsal, run 98; job `php-render` failed.

The workflow-job log endpoint returned BlobNotFound, so the failing assertions could not be identified. A hold comment was posted to PR #197: https://github.com/satnamkhowal/jaipurengineers.com/pull/197#issuecomment-7872206858

**Decision:** keep PR #197 draft; do not merge or count as published until current-head checks pass, the route/canonical/index/sitemap are validated, and the real hero image is present.

## Image production

Committed image brief from run 11 remains the only completed image-workflow artifact:
- Brief: `docs/blog-image-prompts/java-spring-boot-inventory-reservation-locking-jaipur-2027.md`
- Intended binary: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- Required headline: **Inventory Locking 2027**
- Required: landscape 16:9, concise readable headline, topic-specific concurrency/database visual, exact original Jaipur Engineers logo embedded unchanged, no AI people.
- **Not produced/verified:** WebP binary, exact logo embedding, live image URL. Do not represent the illustrative image as a finished asset.

## Fresh open-PR inventory

GitHub search was rerun on 2026-12-19 against canonical repositories. Returned counts are search results, not total backlog completion counts:

| Canonical repository | Open PRs returned | Inventory caveat |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 77 | Within returned 100-result cap |
| satnamkhowal/grootacademy.com | 100 | Capped; paginate |
| satnamkhowal/forsk-coding-school | 7 | Within returned cap |
| satnamkhowal/cleverapeacademy.com | 14 | Within returned cap |
| satnamkhowal/mangoengineers.com | 100 | Capped; paginate |
| satnamkhowal/grootsoftware.com | 19 | Within returned cap |
| satnamkhowal/forsktechnologies.com | 31 | Within returned cap |

Talta Software repository discovery returned no repository for the query “talta software”. The authoritative `data/brand-repository-locks.json` does not contain Talta Software. Do not guess a repository or write to one until its canonical identity is authorized and recorded.

## Priority PRs to reconcile (not newly completed)

- Jaipur Engineers: #197 inventory reservation; #196 ML training-serving skew; #195 incident timeline; #194 secure file upload; #193 lead-form release gates; #192 Python log parser; #191 SQL reconciliation; #190 Power BI incremental refresh; #189 model card; #188 Django retries; #187 Java idempotency; #186 data dictionary; #185 hero renderer. Inventory also includes #147, which is an older open draft and should be reviewed for overlap.
- Groot Academy: #978 Full Stack institute comparison; #976 Full Stack article batch; #994 internship pathway; #990 Flutter audit; #988 C programming lab. Search returned 100 open PRs and requires pagination before claiming full inventory.
- Forsk Coding School: #329 Spring Boot RBAC project guide; #331 contact enquiry; #330 security release gates; #328 consent audit; #327/#325 consent/privacy work.
- Clever Ape Academy: #49 GenAI; #44 paid ads/web design; #43 UI/UX; #42 Figma/graphic design; #40 Google Ads/social media; #39 email/content marketing; #38 SEO course comparison.
- Mango Engineers: #910 image catalogue/accessibility audit; #909 route-aware internal links; #908 original course-selection SVG QA; #905 earlier image QA. Search returned 100 open PRs and requires pagination.
- Groot Software: #56 course and 45/60-day internship pathways; #55 related staged pathways; #50 Linux/Docker; #49 Excel/Power BI; #48 SQL/testing; #47 frontend/backend; #46 DS/ML; #45 Python internship guides.
- Forsk Technologies: #55 Python/data science/ML; #54 GenAI; #53 PHP/Django; #52 Next/Node; #51 Angular/Vue; #50 mobile; #49 Kotlin/iOS; #48–#46 marketing; #45 design; #44 communication; #43 C/C++/DSA; #42 cloud; #41 analytics; #40 Spring; #39 JPA/Hibernate.

## Architecture and local verification limitations

The Jaipur Engineers canonical registry path `blogs/custom-posts.php` was confirmed on the PR branch. The same guessed path returned 404 in the other site repositories; this is not evidence that those sites lack blog systems. Their actual blog index/registry paths must be discovered from each repository tree before writing or editing. A GitHub code search across multiple repositories did not return usable path matches.

Live article route, live image route, deployment and browser rendering were not verified in this run. Direct URL probes through the available web reader were inaccessible; do not report them as HTTP failures or successes.

## Verified counts this run

- New substantive article drafts created: 0
- New site commits: 0
- New merged/published articles: 0
- New branded WebP binaries: 0
- Verified new live article URLs: 0
- Verified new live image URLs: 0
- Verified increase toward Jaipur Engineers' 500 new 2027 article target: **0**
- Verified new publications toward the four-site 40-per-run target: **0**

## Next actions

1. Obtain the precise failing assertions for PR #197 (the job log blob was unavailable); rerun all four workflows against the latest branch head.
2. Finish the exact-logo-backed WebP and verify its path and rendered preview.
3. Reconcile Jaipur Engineers PR #197 against main and overlapping #147; inspect current open branches before creating further articles.
4. Discover each priority site's actual blog index/registry and article format from its tree before authoring new batches.
5. Paginate the 100-result open-PR searches for Groot Academy and Mango Engineers.
6. Keep the 2027 title rule for Jaipur Engineers and the four priority sites; preserve distinct search intent and actual course links.
7. Resolve Talta only after its canonical repository is explicitly authorized and added to the lock registry.
