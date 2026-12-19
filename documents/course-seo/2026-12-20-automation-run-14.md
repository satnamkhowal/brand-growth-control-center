# Jaipur Course SEO — Automation Run 14
**Audit date:** 2026-12-20  
**Scope:** Refresh connected-repository identity, open-PR inventory, article collision checks and current Jaipur Engineers release blockers.

## Repository identity and access (verified)
All six following repositories exist on `main` and the connected GitHub account has push permission:
- [Jaipur Engineers](https://github.com/satnamkhowal/jaipurengineers.com)
- [Groot Academy](https://github.com/satnamkhowal/grootacademy.com)
- [Forsk Coding School](https://github.com/satnamkhowal/forsk-coding-school) — canonical repository slug uses hyphens.
- [Clever Ape Academy](https://github.com/satnamkhowal/cleverapeacademy.com)
- [Mango Engineers](https://github.com/satnamkhowal/mangoengineers.com)
- [Groot Software](https://github.com/satnamkhowal/grootsoftware.com)

Forsk Technologies' actual repository is [satnamkhowal/forsktechnologies.com](https://github.com/satnamkhowal/forsktechnologies.com), not `satnamkhowal/forsk-technologies`. Talta Software repository remains unresolved: exact candidate `satnamkhowal/talta-software` returned 404 and owner-scoped repository search for “talta” returned no result. Do not write or claim a Talta publication until the correct repository is identified.

## Current open pull-request counts
Fresh GitHub PR searches scoped by exact repository returned:
| Repository | Open PR results | Interpretation |
|---|---:|---|
| Jaipur Engineers | 77 | Complete returned result set |
| Groot Academy | 100 | Search cap reached; actual total may be higher |
| Forsk Coding School | 7 | Complete returned result set |
| Clever Ape Academy | 14 | Complete returned result set |
| Mango Engineers | 100 | Search cap reached; actual total may be higher |
| Groot Software | 19 | Complete returned result set |
| Forsk Technologies | 31 | Correct repository slug; complete returned result set |
| Talta Software | — | Repository not found / not verified |

## Priority queue and release blockers

### Jaipur Engineers
- [PR #197 — Java Spring Boot Inventory Reservation Project in Jaipur 2027](https://github.com/satnamkhowal/jaipurengineers.com/pull/197): open, draft, mergeable flag true, 3 files changed. Its body explicitly says PHP lint, rendered route, sitemap and live deployment are not verified, and the hero WebP plus exact original logo are missing. The PR comment records four prior failed workflow runs (Java path chooser QA run 185, Blog PHP validation run 103, NPE lab validation run 105, Blog/NPE integration rehearsal run 98); workflow-job logs were unavailable. The current combined commit-status endpoint returned no status entries, which is not a green check.
- [PR #196 — Python ML training-serving skew project guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/196): open draft.
- [PR #195 — Cybersecurity incident timeline project guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/195): open.
- [PR #194 — Java Full Stack secure file upload project](https://github.com/satnamkhowal/jaipurengineers.com/pull/194): open draft.
- [PR #192 — Python log parser](https://github.com/satnamkhowal/jaipurengineers.com/pull/192), [#191 — SQL payment reconciliation](https://github.com/satnamkhowal/jaipurengineers.com/pull/191), [#190 — Power BI incremental refresh](https://github.com/satnamkhowal/jaipurengineers.com/pull/190), [#189 — Data Science model card](https://github.com/satnamkhowal/jaipurengineers.com/pull/189), [#188 — Django background job retry](https://github.com/satnamkhowal/jaipurengineers.com/pull/188), [#187 — Java REST API idempotency](https://github.com/satnamkhowal/jaipurengineers.com/pull/187), [#186 — Data Analytics data dictionary](https://github.com/satnamkhowal/jaipurengineers.com/pull/186): existing open course/project queue; exclude these topics from new drafting until reconciled against current main.
- Main `blogs/custom-posts.php` was read successfully. It already contains many 2027 project-guide slugs (including Python CSV validation, MERN concurrency/webhooks, model drift, forecast backtesting, SQL cohort retention, Excel reorder point and Power BI funnel). The new inventory reservation slug is present only on the PR branch, not credited as published.
- The #197 PR already includes a specific hero brief: `assets/images/blog-image/java-spring-boot-inventory-reservation-locking-jaipur-2027.webp`, 16:9, headline “Inventory Locking 2027”, original Jaipur Engineers logo required. No image binary was delivered.

### Groot Academy
- [PR #978 — Top 5 Full Stack Development Institutes in Jaipur – 2027](https://github.com/satnamkhowal/grootacademy.com/pull/978) and [PR #976 — staged Full Stack core-course SEO batch](https://github.com/satnamkhowal/grootacademy.com/pull/976) remain existing full-stack coverage; do not duplicate.
- Other live queue examples: [#990 Flutter SEO audit](https://github.com/satnamkhowal/grootacademy.com/pull/990), [#983 Spring Boot audit](https://github.com/satnamkhowal/grootacademy.com/pull/983), [#987 JPA audit](https://github.com/satnamkhowal/grootacademy.com/pull/987), [#974 CEH audit](https://github.com/satnamkhowal/grootacademy.com/pull/974), [#971 AWS/cloud audit](https://github.com/satnamkhowal/grootacademy.com/pull/971), [#967 Figma audit](https://github.com/satnamkhowal/grootacademy.com/pull/967), [#964 Docker audit](https://github.com/satnamkhowal/grootacademy.com/pull/964), plus React Native, Angular, C/C++, AI, UI/UX, Generative AI, Java Microservices, Next.js, marketing and Salesforce topics. 100 results is a capped sample, not a complete PR count.

### Forsk Coding School
- [PR #329 — Java Spring Boot role-based access control project guide for Jaipur 2027](https://github.com/satnamkhowal/forsk-coding-school/pull/329) remains an open draft and must be reconciled before a similar Java/Spring article.
- Other open PRs in this repository include security/consent and audit work; total open results: 7.

### Clever Ape Academy
- [#49 — Generative AI and AI productivity exercises](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49) is open and its PR metadata reports `mergeable=false`; do not treat as publish-ready.
- Existing content queue: [#44 paid ads/web design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44), [#43 UI/UX](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43), [#42 Figma/graphic design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42), [#40 Google Ads/social media](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40), [#39 email/content marketing](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39), [#38 SEO course comparison](https://github.com/satnamkhowal/cleverapeacademy.com/pull/38).

### Mango Engineers
The open-PR search returned its 100-result cap. Current queue includes many image-integrity audits and course diagram QA (notably PRs #863 and #855), Data Analytics/DevOps/Linux/Docker/Kotlin resources and restack/QA dependencies. Do not modify shared image paths or replace assets until the image-audit queue is reconciled.

### Groot Software
19 open PRs. Course guides already exist in PRs #44–#50 (UI/UX, Python, Data Science/ML, frontend/backend, SQL/testing, Excel/Power BI, Linux/Docker); academy course/internship pathway work exists in #55–#56. Avoid duplicate coverage.

### Forsk Technologies
31 open PRs in the correctly identified `forsktechnologies.com` repository. The newest course batch includes [#55 Python/Data Science/ML](https://github.com/satnamkhowal/forsktechnologies.com/pull/55), [#54 Generative AI](https://github.com/satnamkhowal/forsktechnologies.com/pull/54), [#53 PHP/Django](https://github.com/satnamkhowal/forsktechnologies.com/pull/53), [#52 Next.js/Node.js](https://github.com/satnamkhowal/forsktechnologies.com/pull/52), [#51 Angular/Vue](https://github.com/satnamkhowal/forsktechnologies.com/pull/51), [#50 React Native](https://github.com/satnamkhowal/forsktechnologies.com/pull/50), [#49 Android/Kotlin/iOS](https://github.com/satnamkhowal/forsktechnologies.com/pull/49), and #43–#48 covering programming, design and marketing. These are already queued, not new publications.

## This run's verified output
- New articles committed to any course-site `main`: **0**
- New article PRs opened: **0**
- New article URLs live-verified: **0**
- New image binaries uploaded: **0**
- New Jaipur Engineers 2027 articles credited toward the 500 target: **0**
- No article was counted from a draft PR, prompt, audit-only PR or unverified URL.

## Why no new articles were pushed
The requested batch-first publishing target cannot be safely met while the priority queues already contain overlapping article work and unresolved CI/image prerequisites. Jaipur Engineers #197 is a concrete example: source content and registry entry exist on the branch, but four previous workflow runs failed, no current status checks are reported, and the actual WebP/logo are absent. Clever Ape #49 is explicitly non-mergeable. The current run did not merge or push content without the required validation.

## Next execution order
1. Re-run and repair the failing Jaipur Engineers checks on current heads; inspect exact failing jobs/logs when available, beginning with #197 and then #196/#195/#194/#192–#186.
2. Reconcile Groot Academy #976/#978 and the existing course audit PRs; pick only course intents absent from both main and open PRs.
3. Resolve Forsk Coding School #329 and its security/consent dependencies.
4. Resolve Clever Ape #49 mergeability and review #39–#44 before adding more AI/marketing/design articles.
5. Coordinate Mango Engineers with the image-audit PRs before any image work.
6. Use the correct Forsk Technologies repository name and establish Talta's repository identity before claiming its coverage.
7. For each newly approved article, produce a distinct original 16:9 hero with the exact repository logo as an unchanged asset, topic-specific readable headline, accurate alt text and verified live image URL. Markdown prompts alone are not image delivery.

**Accounting rule:** only a substantive article merged to main, registered in the normal blog index, validated (PHP/render/metadata/sitemap) and verified live may count toward a site's cumulative total or Jaipur Engineers' 500 target.
