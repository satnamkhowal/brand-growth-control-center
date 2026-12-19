# Jaipur Course SEO — Automation Run 13
**Audit date:** 2026-12-20  
**Scope:** Connected repository inventory and course-article backlog reconciliation.

## Verified open pull-request inventory

GitHub open-PR search results were retrieved for the following repositories:

| Repository | Open PRs returned | Notes |
|---|---:|---|
| [jaipurengineers.com](https://github.com/satnamkhowal/jaipurengineers.com) | 77 | Current result set fully returned. |
| [grootacademy.com](https://github.com/satnamkhowal/grootacademy.com) | 100 | Search capped at 100; actual total may be higher. |
| [forsk-coding-school](https://github.com/satnamkhowal/forsk-coding-school) | 7 | Correct repository slug is hyphenated; earlier `forskcodingschool.com` lookup was invalid. |
| [cleverapeacademy.com](https://github.com/satnamkhowal/cleverapeacademy.com) | 14 | Current result set fully returned. |
| [mangoengineers.com](https://github.com/satnamkhowal/mangoengineers.com) | 100 | Search capped at 100; actual total may be higher. |
| [grootsoftware.com](https://github.com/satnamkhowal/grootsoftware.com) | 19 | Current result set fully returned. |
| [forsktechnologies.com](https://github.com/satnamkhowal/forsktechnologies.com) | 31 | Current result set fully returned. |
| Talta Software | Not verified | Repository identity not established; no count asserted. |

## Priority article backlog already represented by open PRs

### Jaipur Engineers
- [PR #197 — Java Spring Boot inventory reservation project guide for Jaipur 2027](https://github.com/satnamkhowal/jaipurengineers.com/pull/197)
- [PR #196 — Python ML training-serving skew project guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/196)
- [PR #195 — Cybersecurity incident timeline project guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/195)
- [PR #194 — Java Full Stack secure file upload project](https://github.com/satnamkhowal/jaipurengineers.com/pull/194)
- [PR #192 — Python log parser project guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/192)
- [PR #191 — SQL payment and invoice reconciliation guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/191)
- [PR #190 — Power BI incremental refresh validation project](https://github.com/satnamkhowal/jaipurengineers.com/pull/190)
- [PR #189 — Data Science model card project](https://github.com/satnamkhowal/jaipurengineers.com/pull/189)
- [PR #188 — Django background job retry project](https://github.com/satnamkhowal/jaipurengineers.com/pull/188)
- [PR #186 — Data Analytics data dictionary project](https://github.com/satnamkhowal/jaipurengineers.com/pull/186)
- [PR #187 — Java REST API idempotency project](https://github.com/satnamkhowal/jaipurengineers.com/pull/187)

PR #197 remains open in the search result. Do not count it as published. Prior run notes reported failing PHP/path/NPE checks and unavailable hosted logs; no successful rerun evidence was available in this audit. Keep it blocked until its exact CI checks are green.

### Groot Academy
- [PR #978 — Top 5 Full Stack Development Institutes in Jaipur – 2027](https://github.com/satnamkhowal/grootacademy.com/pull/978) (draft)
- [PR #976 — staged Full Stack core-course SEO batch](https://github.com/satnamkhowal/grootacademy.com/pull/976) (draft)
- [PR #990 — Flutter App Development Course in Jaipur SEO audit](https://github.com/satnamkhowal/grootacademy.com/pull/990)
- [PR #983 — Spring Boot course competitor audit](https://github.com/satnamkhowal/grootacademy.com/pull/983) (draft)
- [PR #921 — MERN Stack course page SEO](https://github.com/satnamkhowal/grootacademy.com/pull/921)
- Additional open course audits include JPA, CEH, AWS/cloud, Figma, Docker, React Native, Angular, C/C++, AI, UI/UX, Generative AI, Java Microservices, Next.js, Email Marketing, Android/Kotlin, Digital Marketing, Google Ads, SQL and Salesforce.

### Forsk Coding School
- [PR #329 — Java Spring Boot role-based access control project guide for Jaipur 2027](https://github.com/satnamkhowal/forsk-coding-school/pull/329) (draft)
- Other open PRs #327, #328, #330, #331 concern enquiry security/consent and audit work; do not treat them as article publications.

### Clever Ape Academy
- [PR #49 — Generative AI and AI productivity course exercises](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49)
- [PR #44 — Paid ads and web design course comparison guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44)
- [PR #43 — UI/UX course guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43)
- [PR #42 — Figma component and graphic design print-proof guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42)
- [PR #40 — Google Ads and social media course comparison guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40)
- [PR #39 — Email and content marketing course comparison guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39)

### Other brands
- Groot Software has open course-guide PRs #44–#50 covering UI/UX, Python, data science/ML, frontend/backend, SQL/testing, Excel/Power BI, Linux/Docker, plus academy-course pathway PRs #55–#56.
- Forsk Technologies has open course-guide PRs #32–#55 across testing, Docker/Linux, DevOps/SQL, Java/Spring, Python, JavaScript/React, Figma/UI/UX, mobile, web design, digital marketing, AI/ML and related paths.
- Mango Engineers has a large open queue (100 returned, capped), including course image audits, responsive diagrams, JavaScript/React, DevOps, Linux/Docker, Kotlin and course-enrolment content. Coordinate with its image audit PRs before changing image paths.

## Publishing and image status for this run

- New articles merged to main: **0**
- New articles verified live: **0**
- New image binaries uploaded: **0**
- New 2027 Jaipur Engineers publications counted toward 500: **0**
- New article prompts: none added; existing open PRs already contain overlapping course topics and must be reconciled before drafting duplicates.

No new article PRs were opened because the active queues contain overlapping topics and unresolved QA/image coordination. This avoids adding duplicate drafts and increasing the review backlog. No PR was merged.

## Next safe batch

1. Reconcile Jaipur Engineers PRs #186–#197 against the current main registry and verify individual CI failures before creating another article.
2. Reconcile Groot Academy's full-stack batch (#976/#978) and existing course audit PRs before selecting unrepresented topics.
3. Continue with Forsk Coding School PR #329 only after its security/audit PR dependencies are clear.
4. Review Clever Ape course-guide PRs #39–#49 for duplicate slug/keyword intent before adding more.
5. Respect Mango Engineers' image audit queue; do not change shared assets concurrently.
6. Locate and verify the Talta Software repository before claiming coverage.
7. For any new article, generate an original brand-specific hero image with exact repository logo asset; do not claim a prompt or missing binary as an uploaded image.

**Accounting rule:** only merged, registry-indexed, validated and live-verified articles count toward publication totals. Draft PRs, template seeds, prompts and unverified URLs do not count.
