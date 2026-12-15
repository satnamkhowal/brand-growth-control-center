# SEO publishing run 12 — repository backlog checkpoint

Date: 2026-12-15

## Scope and result

Re-queried the connected GitHub repositories for open pull requests. This is an inventory checkpoint only; no content was merged or published in this run. GitHub's PR-list endpoint was requested with `per_page=100`; results at 100 are capped and must not be treated as exhaustive totals.

| Repository | Open PRs returned | Course/content/SEO-related in returned page | Notes |
|---|---:|---:|---|
| satnamkhowal/jaipurengineers.com | 62 | Not counted in this pass | Main is the publishing target; `blogs/custom-posts.php` registry inspected. Existing 2027 entries already cover SQL cohort retention, Excel inventory reorder, Power BI funnel, Python CSV validation and multiple MERN/JavaScript project guides. |
| satnamkhowal/grootacademy.com | 100 (cap) | 75 | Large existing backlog; includes #995 Java full-stack retrospective, #994 internship pathways, #990 Flutter audit, #989 accessible forms draft, #988 C lab roadmap, #987 JPA audit, #983 Spring Boot audit, #978 Full Stack institute draft, #976 staged Full Stack batch. |
| satnamkhowal/forsk-coding-school | 100 (cap) | 36 | Correct connected repository name confirmed. Relevant work includes #311 Docker/Linux, #309 MERN, #308 DSA, #307 C/C++, #305 PHP and #304 Angular. |
| satnamkhowal/cleverapeacademy.com | 14 | 11 | Existing coverage includes #49 Generative AI, #44 paid ads/web design, #43 UI/UX, #42 Figma/graphic design, #40 Google Ads/social media, #39 email/content marketing, #38 SEO course comparison. |
| satnamkhowal/mangoengineers.com | 100 (cap) | 14 | Image QA and asset work is active (#875, #874, #873, #869, #867, #866, #863, #862); avoid overlapping those changes. |
| satnamkhowal/grootsoftware.com | 16 | 11 | Existing course/internship batches include #50 Linux/Docker, #49 Excel/Power BI, #48 SQL/testing, #47 frontend/backend internships, #46 DS/ML internships, #45 Python internships. |
| satnamkhowal/forsktechnologies.com | 31 | 22 | Existing batches #55–#44 cover Python/DS/ML, GenAI, PHP/Django, Next/Node, Angular/Vue, mobile, SEO/ads, web/graphic design and soft skills. |
| Talta Software | unresolved | — | No repository identity confirmed in this run; do not guess a repository. |

## Jaipur Engineers registry checkpoint

Fetched `blogs/custom-posts.php` from `main` (blob SHA: `a43187c2574c05f255dba3a5b9254b8ff24fddbc`). The registry already contains multiple 2027 posts and associated content-file paths. Continue duplicate checks against the live main registry before adding any new slug. Existing article entries with blank image fields must not be counted as image-complete.

## Publication and verification counts

- New articles committed to website repositories: **0**
- New hero image binaries committed: **0**
- PRs merged: **0**
- Live article URLs newly verified: **0**
- Live image URLs newly verified: **0**
- Jaipur Engineers verified additions toward the 500 target in this run: **0**

The 40-article-per-run target remains an aspiration constrained by quality and actual repository state; no drafts, open PRs, or template records count as published.

## Next safe actions

1. Reconcile the existing Jaipur Engineers content PRs against the current main registry; prioritize distinct uncovered full-stack/MERN, data analytics, AI/DS, Java, Python and internship intents.
2. Work through the existing priority-site batches before generating replacement topics; keep 2027 in each new priority-site title.
3. Validate article PHP, native registry/index, canonical URL, sitemap inclusion and internal course links before commit.
4. For hero assets, use each repository's exact logo file and existing image QA conventions. Do not claim branded images until binary assets and live paths are verified.
5. Resolve Talta Software's exact repository identity before any changes.
