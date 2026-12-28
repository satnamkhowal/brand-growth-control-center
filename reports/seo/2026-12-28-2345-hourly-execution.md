# Jaipur Course SEO — Hourly Execution Record

**Run date:** 28 December 2026  
**Execution time:** 23:45–23:59 IST  
**Status:** Ongoing; backlog not exhausted.

## Work completed

- Reconnected to the installed GitHub integration and verified the default branch for seven target repositories plus the Brand Growth Control Center. All seven confirmed repositories use `main`.
- Checked the eight requested brand repository names. `satnamkhowal/taltasoftware.com` returned GitHub 404 and is not confirmed as an accessible repository. No replacement repository was guessed.
- Queried current public course catalogues for Jaipur Engineers, Groot Academy, Forsk Coding School, Clever Ape Academy, Mango Engineers and Groot Software. See the linked public sources in the run report.
- Re-read Jaipur Engineers' current `blogs/custom-posts.php` from main and checked its article directory. Main currently contains 147 custom registry entries (95 slugs containing 2027) and 148 PHP article files (96 filenames containing 2027). These are historical main-branch inventory figures, **not** the number of new articles delivered toward the new 500-article target.
- Checked open PRs and branch inventories across the priority repositories and supporting brands. Recent-PR endpoint returned up to 100 records for Jaipur Engineers, Groot Academy and Mango Engineers; those results are capped and are not exact totals. Forsk Coding School returned 7 open PRs, Clever Ape Academy 27, Groot Software 22 and Forsk Technologies 19.
- Jaipur Engineers has at least 55 open PR titles containing 2027 in the 100 recent PRs returned. Its current recent work is highly overlapping and mostly draft; reconcile rather than duplicate.
- Forsk Coding School's recent open work includes #348 AWS IAM least privilege, #347 Java HashMap/HashSet duplicate detection, #346 Figma design tokens, #339 React form validation, and #338 Power BI month-end reconciliation.
- Clever Ape Academy's open work includes #65 Playwright visual regression, #62 Playwright accessibility, #61 flaky-test triage, #59 API pagination, and #66 sitemap cleanup.
- Groot Academy's relevant open work includes #1023 Python CSV import checkpoint and #978 Full Stack institute comparison; the repo also has several course-registry and PHP syntax repair PRs that should be resolved before large content batches.
- Mango Engineers has a large open queue; recent PRs include #1075 SQL tutorial crosslink and #1006 enrolment decision-map review. Preserve its current graphics and internal-link audits.
- Groot Software has 22 recent open PRs, including #56 academy courses and internship pathways, #57 Academy link repairs, and #59 internship enquiry wording.
- Forsk Technologies has 19 recent open PRs, including #59 repair training links in 27 course guides, #55 Python data science/ML guides and #54 generative AI guides.

## New substantive article work — Jaipur Engineers

Created a new, distinct article on branch `seo/react-dependent-dropdown-abortable-search-jaipur-2027`.

**Title:** React.js Course in Jaipur 2027: Build Dependent Dropdowns with Safe Search  
**Slug:** `react-dependent-dropdown-abortable-search-jaipur-2027`  
**Primary keyword:** React dependent dropdowns  
**Meta description:** Build a React dependent-dropdown project with linked category and course choices, debounced search, request cancellation, loading states and accessible validation.

The article covers category/course relationships, stable IDs, clearing stale selections, AbortController cancellation, debounced search, loading/empty/error/retry states, server-side validation, accessibility, test cases, a portfolio README and FAQs. It links to the existing React.js course page and course catalogue.

**Pull request:** https://github.com/satnamkhowal/jaipurengineers.com/pull/252  
**Branch:** https://github.com/satnamkhowal/jaipurengineers.com/tree/seo/react-dependent-dropdown-abortable-search-jaipur-2027

**Commits:**
- Article PHP: `2ff1f589e062150b8c32ce70cc1a07cc0877a2ed`
- Hero prompt Markdown: `f8a2426eac7b8853a6d5ea42faf0f4d3bf5d6c06`
- Blog registry update: `7abb6de066b49e4270a248c41994c0739630049b`

The registry slug was checked against main before branch creation. The PR contains three changed files: the PHP article, `blogs/custom-posts.php` registry entry and `docs/blog-image-prompts/react-dependent-dropdown-abortable-search-jaipur-2027.md`.

The registry image field is intentionally blank until the actual logo-integrated WebP exists. Prompt specifies `assets/images/blog-image/react-dependent-dropdown-abortable-search-jaipur-2027.webp`, landscape 16:9, headline “React Dropdowns 2027”, exact original logo layer and no people/AI characters.

## Validation and release status

PR #252 is intentionally a draft. GitHub reported four checks completed with failure: three `php-render` checks and one `contract` check. Their detailed job output was not exposed by the connected fetch endpoint during this run; do not infer the failure cause. The checks must be diagnosed and rerun before release.

Not completed: actual WebP production/upload, PHP/application QA sign-off, sitemap/canonical verification, deployment and live rendering. Therefore the article is **not published** and no live article/image URL is claimed.

## Per-brand delivery accounting

| Brand | New substantive articles this run | New PRs | Main publications |
|---|---:|---:|---:|
| Jaipur Engineers | 1 | 1 (#252 draft) | 0 |
| Groot Academy | 0 | 0 | 0 |
| Forsk Coding School | 0 | 0 | 0 |
| Clever Ape Academy | 0 | 0 | 0 |
| Mango Engineers | 0 | 0 | 0 |
| Groot Software | 0 | 0 | 0 |
| Forsk Technologies | 0 | 0 | 0 |
| Talta Software | 0 | 0 | 0 |

The 40-per-run aspiration was not met. No brand is silently counted as complete. Shortfall is carried forward.

## Jaipur Engineers 500-article target

**Verified new publications this run: 0 / 500.**  
One new article is on a draft PR and is not counted. The 147 main registry entries and 148 main article files are existing inventory and are not credited to the new target.

## Next work

1. Diagnose the four failing checks on PR #252; keep it draft until green.
2. Produce and visually inspect the exact-logo WebP, then add the binary and image metadata.
3. Reconcile the Jaipur Engineers open article PR queue against main registry and sitemap before adding further overlapping topics.
4. Continue distinct batches on Groot Academy, Forsk Coding School and Clever Ape Academy after reading their current registry and course-link architecture.
5. Preserve Mango graphics QA and process Groot Software/Forsk Technologies existing guide PRs.
6. Resolve the canonical Talta repository identity; current candidate returned 404.

## Current public source references

- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses
- Jaipur Engineers course comparison/brochure: https://jaipurengineers.com/brochure/courses
- Groot Academy course catalogue: https://grootacademy.com/courses/
- Forsk Coding School course catalogue: https://forskcodingschool.com/courses
- Clever Ape Academy Software Testing course: https://cleverapeacademy.com/courses/software-testing-course-jaipur
- Mango Engineers course directory: https://mangoengineers.com/courses.html
- Groot Software internship pathways: https://grootsoftware.com/internship-registration-form/

---
This report records only actions and results verified through the connected GitHub integration and current public pages in this run.
