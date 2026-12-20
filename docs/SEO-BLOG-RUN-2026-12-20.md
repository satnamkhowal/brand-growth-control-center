# Jaipur Course SEO execution checkpoint — 20 December 2026

## Scope and repository identity

The canonical mapping was read from `data/brand-repository-locks.json` (last_verified: 2026-12-03). Canonical source repositories:

- Jaipur Engineers — `satnamkhowal/jaipurengineers.com`
- Groot Academy — `satnamkhowal/grootacademy.com`
- Forsk Coding School — `satnamkhowal/forsk-coding-school`
- Clever Ape Academy — `satnamkhowal/cleverapeacademy.com`
- Mango Engineers — `satnamkhowal/mangoengineers.com`
- Groot Software — `satnamkhowal/grootsoftware.com`
- Forsk Technologies — `satnamkhowal/forsktechnologies.com`

Talta Software is not among the nine locked brands in the current control registry. Do not guess its repository; resolve owner-authorized identity before writing.

## Open-PR inventory snapshot

GitHub open-PR search, checked 20 December 2026. Counts are returned result counts, not necessarily exhaustive when the search result reaches its 100-item cap.

| Canonical repository | Open PR search results | Coverage note |
|---|---:|---|
| jaipurengineers.com | 77 | Below cap |
| grootacademy.com | 100 | Search cap reached; further pages/queries needed |
| forsk-coding-school | 7 | Below cap |
| cleverapeacademy.com | 14 | Below cap |
| mangoengineers.com | 100 | Search cap reached; further pages/queries needed |
| grootsoftware.com | 19 | Below cap |
| forsktechnologies.com | 31 | Below cap |

Do not equate open PRs with publishable articles. Many are draft, technical, image-dependent, superseded, or awaiting validation.

## Jaipur Engineers priority article

Existing draft: [PR #197 — Java Spring Boot inventory reservation project guide for Jaipur 2027](https://github.com/satnamkhowal/jaipurengineers.com/pull/197)

Changed files:
- `blogs/articles/java-spring-boot-inventory-reservation-locking-jaipur-2027.php`
- `blogs/custom-posts.php`
- `docs/blog-image-prompts/java-spring-boot-inventory-reservation-locking-jaipur-2027.md`

The article body is substantive and covers atomic conditional updates, optimistic locking, idempotency, API conflict handling, concurrency tests, and portfolio documentation. Its intended course destination is `/java-full-stack-course-jaipur`.

The current main `blogs/custom-posts.php` does **not** contain the slug `java-spring-boot-inventory-reservation-locking-jaipur-2027`. It is therefore not counted as a main-branch publication.

Release blockers recorded in the PR:
- Actual branded WebP is absent.
- Exact original Jaipur Engineers logo has not been verified for this image.
- PHP lint, blog renderer/registry contract, sitemap, live route and deployment are not verified.

Image brief already exists at `docs/blog-image-prompts/java-spring-boot-inventory-reservation-locking-jaipur-2027.md`:
- Intended asset: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`
- Headline: “Inventory Locking 2027”
- Alt text: “Java Spring Boot inventory reservation diagram showing concurrent requests and an atomic stock update for the Inventory Locking 2027 project”

Do not merge or count PR #197 as published until the binary asset and required checks are complete.

## Other identifiable course backlog

- Groot Academy: open work includes Full Stack core-course batch PR #976, Flutter SEO audit #990, and course-specific audits for Spring Boot #983, JPA #987, CCNA #715, CEH #974, AWS/cloud #971, Figma #967, Docker #964, React Native #962, Angular #959, C++ #958, AI #956, C #955, Generative AI #952, Java Microservices #951, Next.js #950, Email Marketing #949, Android/Kotlin #948 and Digital Marketing #938. These are a mix of audits and drafts, not all ready-to-publish articles.
- Clever Ape Academy: open course/article work includes generative AI #49, UI/UX #43, paid ads/web design #44, Google Ads/social media #40, email/content marketing #39; full-stack comparison #24 and internship editorial #29 remain drafts.
- Forsk Technologies: course guide PRs #54–#32 cover generative AI, PHP/Django, Next.js/Node, Angular/Vue, React Native, Android/Kotlin/iOS, SEO/paid ads, Google Ads/social, content/email marketing, spoken English, C/C++/DSA, Kubernetes/AWS, Excel/Power BI, Spring Boot, JPA/Hibernate, Python analytics, Figma/UI/UX, JavaScript/React, DevOps/SQL, Docker/Linux, frontend/backend and testing. Several PRs are open and must be checked for actual merge/CI/image state before counting.
- Groot Software: course/internship and project-guide work includes PRs #56, #50–#44; #55 is a draft duplicate pathway and must be reconciled rather than copied.
- Mango Engineers: search reached the 100-PR cap; active image-audit and image-integrity work (including #863, #867 and #855 in the returned snapshot) means image changes require coordination. Do not overlap the image audit.
- Forsk Coding School: seven open PRs were returned, but this checkpoint did not yet classify all seven by content and readiness.

## Verified output this run

- New main-branch article commits: **0**
- New live article URLs: **0**
- New live image URLs: **0**
- Articles credited toward Jaipur Engineers' 500 target: **0**
- New image binaries verified: **0**

This is an audit checkpoint, not a publication batch. No draft, prompt, or unverified deployment is counted as a completed article.

## Next actions

1. Resolve PR #197's exact logo asset and produce/verify its actual WebP before release checks.
2. Reconcile Jaipur Engineers' article PRs against current main, registry and sitemap; keep technical/security PRs out of the article count.
3. Continue each priority site's distinct course backlog, starting with existing non-duplicate course articles and their validation state.
4. Page beyond 100 open PR results for Groot Academy and Mango Engineers.
5. Coordinate with Mango Engineers' image audit and avoid duplicate Forsk image work.
6. Resolve Talta Software repository identity through the canonical owner before touching it.
