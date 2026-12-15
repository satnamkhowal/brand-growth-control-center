# Jaipur Course SEO execution checkpoint — 15 December 2026

## Scope and integrity

This checkpoint records a live GitHub connector audit. It does not claim new article publications or image uploads. Open PRs, draft work, registry entries, and prompt files are not counted as published articles. No website source branch was modified in this run.

## Canonical repositories

- Jaipur Engineers: `satnamkhowal/jaipurengineers.com`
- Groot Academy: `satnamkhowal/grootacademy.com`
- Forsk Coding School: `satnamkhowal/forsk-coding-school`
- Clever Ape Academy: `satnamkhowal/cleverapeacademy.com`
- Mango Engineers: `satnamkhowal/mangoengineers.com`
- Groot Software: `satnamkhowal/grootsoftware.com`
- Forsk Technologies: `satnamkhowal/forsktechnologies.com`
- Talta Software: no matching repository found by repository search; do not write until canonical identity is established.

The canonical lock file is `data/brand-repository-locks.json` (last_verified 2026-12-03). It confirms the seven repositories above; Talta is not one of the locked brands.

## Open PR inventory

Live GitHub search returned 63 open PRs for Jaipur Engineers and 14 for Clever Ape Academy. The other searches were capped at 100 for Groot Academy, Forsk Coding School and Mango Engineers; exact totals are not established by this result. Groot Software returned 16 in the prior run, but this checkpoint's targeted changed-file audit focused on PR #50. Forsk Technologies PR inventory was not fully paginated in this run.

### Changed-file and branch audit

| Brand / PR | Branch → base | Draft | Mergeable | Changed files / purpose |
|---|---|---:|---:|---|
| Jaipur Engineers #172 | `seo/python-parcel-weight-jaipur` → `main` | no | no | Python article, `blogs/custom-posts.php`, hero prompt |
| Groot Academy #993 | `editorial/aws-devops-jaipur-recovery-labs` → `main` | no | yes | shared registry, AWS and DevOps article pages, two hero prompts |
| Forsk Coding School #309 | `seo/mern-jaipur-stock-transfer` → `main` | no | no | MERN article, `blog-index.json`, hero prompt |
| Clever Ape Academy #49 | `editorial/jaipur-ai-copy-and-brief-review` → `main` | no | no | blog registry, two AI article pages, sitemap, two hero prompts |
| Mango Engineers #870 | `seo/course-internship-clarity-20261214` → `main` | yes | yes | task board, work log, course page; not an article batch |
| Groot Software #50 | `editorial/linux-docker-report-handoff` → `main` | no | yes | blog index, Docker and Linux article pages, sitemap, hero prompt |
| Forsk Technologies #55 | `editorial/jaipur-python-data-projects` → `editorial/jaipur-ai-workflows` | no | yes | Python/Data Science and Python/ML articles, blog index, sitemap, hero prompts |

Mergeability alone is not a quality or CI approval. No PR was merged in this run. Forsk Technologies #55 targets a non-main editorial branch and must not be treated as published to the canonical site.

## Jaipur Engineers 500-article programme

The current `main` registry was fetched from `blogs/custom-posts.php`. The registry contains numerous prior 2027 project entries, including Excel inventory reorder point, Power BI cohort funnel, Python CSV validation, MERN workflow projects, JavaScript utilities, and Full Stack project/career guides. The historical count of new, substantive, indexable, live 2027 articles is not established by a registry declaration count. A complete reconciliation of registry entries, content files, indexability, sitemap and live HTTP responses is still required before stating a cumulative number toward 500.

The previously added Excel inventory article's source and registry are present in the fetched main registry. Its image fields are empty; it therefore does not meet the user's complete hero-image requirement and must not be reported as a fully image-complete publication.

## Remaining coverage / next actions

1. Jaipur Engineers: reconcile all open content PRs against current `main`; review actual article patches, image assets, CI and course URLs before merging. Prioritize genuinely uncovered Full Stack/MERN, Data Analytics, AI/ML, Java, Python and internship intents.
2. Groot Academy: review #993's AWS/DevOps guides and existing shared registry; separately reconcile #991 Data Science, #992 GenAI, #986 Python/Java, #985 SQL/Power BI and Full Stack guide PRs.
3. Forsk Coding School: reconcile #309 MERN, #311 Docker/Linux, #308 DSA, #307 C/C++, #305 PHP, #304 Angular, #303 React/Node, #302 Python/JavaScript and #299 SQL. Coordinate with the existing image queue; do not duplicate these topics.
4. Clever Ape Academy: review #49 GenAI/AI productivity, #44 paid ads/web design, #43 UI/UX, #42 Figma/graphic design, #40 Google Ads/social, #39 email/content and #38 SEO.
5. Mango Engineers: preserve image/diagram QA work; #870 is a draft clarification task, not an article. Review the active catalogue and learning-path branches before choosing new topics.
6. Groot Software: review #50 Linux/Docker, #49 Excel/Power BI, #48 SQL/testing, #47 frontend/backend internships, #46 Data Science/ML and #45 Python internships.
7. Forsk Technologies: review #55–#47 course batches, ensuring any PR is retargeted/reconciled to main only after explicit branch analysis and validation.
8. Talta Software: identify and verify the canonical repository before any write.

## This run's verified output

- New website article commits: 0
- New website image binaries: 0
- Website PRs merged: 0
- Changed-file/branch audits: 7 PRs across 7 repositories
- Jaipur Engineers cumulative count toward 500: not yet established
- Live article/image URLs newly verified: 0

Image prompts already present in PRs are editorial specifications, not uploaded image assets. All priority-site articles must have actual, topic-matched 16:9 assets using the exact original brand logo before being counted complete.
