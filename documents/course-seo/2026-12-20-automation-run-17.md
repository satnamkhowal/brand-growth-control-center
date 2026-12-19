# Jaipur Course SEO — Run 17

**Audit date:** 2026-12-20  
**Scope:** Fresh open-PR searches across the seven verified repositories, reconcile the latest Jaipur Engineers PR #197 status and inspect its GitHub Actions run records.

## Repository and open-PR inventory

Counts below are current GitHub `is:open` search results. They include non-article work; they are not article counts. Search results for Groot Academy and Mango Engineers hit the 100-result cap.

| Brand | Repository | Open PR results | Current course/content queue |
|---|---|---:|---|
| Jaipur Engineers | [satnamkhowal/jaipurengineers.com](https://github.com/satnamkhowal/jaipurengineers.com) | 77 | #197, #196, #195, #194, #192, #191, #190, #189, #188, #186; #185 is shared blog-renderer QA |
| Groot Academy | [satnamkhowal/grootacademy.com](https://github.com/satnamkhowal/grootacademy.com) | 100 (capped) | #978 Full Stack institutes 2027; #990 Flutter audit; #988 C programming lab; #987 JPA linking; #983 Spring Boot competitor audit; plus broader course backlog |
| Forsk Coding School | [satnamkhowal/forsk-coding-school](https://github.com/satnamkhowal/forsk-coding-school) | 7 | #329 Java Spring Boot RBAC guide; remaining open items are contact/security/timetable work |
| Clever Ape Academy | [satnamkhowal/cleverapeacademy.com](https://github.com/satnamkhowal/cleverapeacademy.com) | 14 | #49 generative AI exercises; #44 paid ads/web design; #43 UI/UX; #42 Figma/graphic design; #40 Google Ads/social; #39 email/content marketing; #38 SEO course comparison |
| Mango Engineers | [satnamkhowal/mangoengineers.com](https://github.com/satnamkhowal/mangoengineers.com) | 100 (capped) | #913 DevOps learning path; #910 image mapping/accessibility; #909 internal-link audit; #905 image QA; #897 Docker/Kubernetes links; #899 FAQ/enrolment guide |
| Groot Software | [satnamkhowal/grootsoftware.com](https://github.com/satnamkhowal/grootsoftware.com) | 19 | #56/#55 course and internship pathways; #50 Linux/Docker; #49 Excel/Power BI; #48 SQL/testing; #47 frontend/backend; #46 DS/ML; #45 Python internship; #44 UI/UX |
| Forsk Technologies | [satnamkhowal/forsktechnologies.com](https://github.com/satnamkhowal/forsktechnologies.com) | 31 | #55 Python/DS/ML; #54 GenAI; #53 PHP/Django; #52 Next/Node; #51 Angular/Vue; #50 React Native; #49 Android/iOS; #48–#46 SEO/ads/content; #45 design; #44 communication; #43 C/C++/DSA |
| Talta Software | Not established | — | No repository under the expected owner/name was verified; no write attempted |

## Jaipur Engineers PR #197 — release blocker confirmed

[PR #197 — Java Spring Boot Inventory Reservation Project in Jaipur 2027](https://github.com/satnamkhowal/jaipurengineers.com/pull/197) remains open and draft. Metadata confirms:
- Base: `main`
- Head: `seo/java-spring-boot-inventory-reservation-2027`
- Head SHA: `e97927ce58c8d525786c2ad3368105d7ba39deff`
- 3 commits; 3 changed files; 59 additions.
- Article PHP and `blogs/custom-posts.php` entry are on the PR branch.
- The registry image value is empty. Only the intended hero filename and alt text are set.
- The Markdown image brief exists; no WebP binary is included.
- The article's course link is `java-full-stack-course-jaipur`.

Four associated Actions runs are recorded as failed:
- Java path chooser QA — run 50515667100; job 155869447822.
- Blog PHP validation — run 50515667081; job 155869447500.
- NPE lab validation — run 50515667091; job 155869447752.
- Blog/NPE integration rehearsal — run 50515667153; job 155869448041.

The job-log endpoint returned BlobNotFound for all four previous jobs, and their records exposed no step summaries. To recover diagnostics safely, I successfully requested reruns of all four failed jobs (GitHub accepted all four rerun requests). The rerun results and fresh logs are pending; the exact failing assertions are therefore not yet known. Do not guess at a code fix or merge #197 until the reruns provide usable output.

## Jaipur Engineers main registry baseline

Fetched `blogs/custom-posts.php` from `main`:
- Blob SHA: `11fd13b9537fe3328158b4f37270eb39eb325bf3`.
- 174,454 characters.
- 139 literal `'slug' =>` occurrences. This is a syntax-level occurrence count, **not** a verified count of newly published 2027 articles and not the 500-target progress.
- The inventory-reservation slug is not present on main. It remains PR-only.

## Existing image requirement for #197

- Filename: `java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- Intended path: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- 16:9 landscape; headline **Inventory Locking 2027**.
- Visual: one remaining stock unit, two concurrent requests, atomic database decision and accepted/conflict outcomes; no people.
- Use the exact original Jaipur Engineers logo from the repository unchanged. No logo or image binary has been verified as added.
- Alt text: `Java Spring Boot inventory reservation diagram showing concurrent requests and an atomic stock update for the Inventory Locking 2027 project`.

## Run 17 delivery

| Metric | Verified result |
|---|---:|
| New article PRs created | 0 |
| New articles merged to main | 0 |
| New live article URLs verified | 0 |
| New branded image binaries | 0 |
| New articles credited toward Jaipur Engineers' 500 target | 0 |

No new article was created because the active queue already contains overlapping course guides and the shared renderer/QA failure is unresolved. Creating more articles before resolving those release gates would expand the draft backlog without producing indexable content. The four failed validation jobs were successfully queued for rerun to recover the missing diagnostics.

## Next execution order

1. Restore usable CI diagnostics or rerun the four failed workflows for #197; capture full job steps and logs.
2. Verify the original logo asset and complete the actual WebP; do not substitute a recreated logo.
3. Reconcile Jaipur Engineers #185 renderer work and the current course-project PR queue before adding distinct topics.
4. Process the existing Groot Academy, Forsk Coding School and Clever Ape Academy content PRs; then continue Mango Engineers, Groot Software and Forsk Technologies.
5. Verify the exact Talta Software repository identity before attempting any write.
6. For every candidate article, check main registry and open PRs, use brand-specific course links, validate PHP/render/sitemap, and count only merged plus live-verified pages toward the 500 target.

**No live publication or image upload is claimed in this run.**
