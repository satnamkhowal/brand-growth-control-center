# Jaipur Course SEO — Connected Repository Run 11 Audit
Date: 2026-12-30 (Asia/Kolkata)

## Executive result
Fresh public-web research and connected GitHub reads were completed in this run. No new article was created or published in this run: the four priority repositories already contain large active editorial/SEO queues, and the current article pipeline includes drafts that need release gates rather than more overlapping seeds. Do not increment any publication target from this audit.

## Fresh public course/source checks
- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — Full Stack Developer (React/Node), Python, Python Full Stack (Django/Flask/REST), Data Science, AI, Digital Marketing and diploma paths were visible.
- Groot Academy catalogue: https://www.grootacademy.com/courses/ — Full Stack Web Development, MERN, Python and Java learning paths; current catalogue page shows Jaipur contact at 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — 103 learning options shown, including Python, Java, React, Node, Java Full Stack, MERN and Data Analytics. About page confirms F1, Forsk Coding School, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019; admissions should confirm current batch terms.
- Clever Ape Academy Software Testing: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, test cases/scenarios, defect lifecycle, manual testing and automation concepts; course page lists Jaipur enquiries.
- Mango Engineers: https://mangoengineers.com/ — Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI and AWS visible; homepage says two Jaipur campuses and online classes.
- Groot Software internship pathways: https://grootsoftware.com/internship-registration-form/ — 77 course-aligned directions; availability, eligibility, project scope and terms are individually confirmed, not guaranteed vacancies.
- Forsk Technologies: public repository is present; existing course-guide PR work needs to be reconciled before adding further similar guides.

## Current open PR snapshot (GitHub API, state=open, per_page=100)
| Repository | Returned open PRs | Notable current work |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 100 (API page cap) | #270 Django static deployment audit; #269 XLOOKUP reconciliation; #268 React optimistic UI; #266 ML feature-importance stability; #265 Power Query folder combine; #264 SQL reconciliation; #263 Python API pagination. Many more PRs exist beyond this page. |
| satnamkhowal/grootacademy.com | 100 (API page cap) | #1032 robots/sitemap response consistency; #1031–#1028 PHP/course registry repairs; #1023 Python CSV import checkpoint; #978 institute comparison; #976 full-stack batch. |
| satnamkhowal/forskcodingschool.com | 11 | #365 technical English discovery; #364 JDBC transactions; #352 eight Java lessons; #348 AWS IAM review; #347 Java collections; #346 Figma; #339 React form validation; #338 Power BI reconciliation. |
| satnamkhowal/cleverapeacademy.com | 28 | #67 education guide/canonical; #66 sitemap repair; #65 Playwright visual regression; #62 accessibility; #61 flaky-test triage; #59 API pagination testing; #58 Google Ads location targeting. |
| satnamkhowal/mangoengineers.com | 100 (API page cap) | Current MG-02–MG-06 editorial/media/QA chain for Linux tutorial and course graphics; #1111 DevOps live/repository gap audit; #1107–#1110 course guidance graphic chain. Do not race these coordinated edits. |
| satnamkhowal/grootsoftware.com | 23 | #61 legacy training tags; #60 sitemap redirects; #59 internship enquiry confirmation; #56 academy course and internship pathways; #50 Linux/Docker guides; #49 Excel/Power BI guides; #48 SQL/testing guides. |
| satnamkhowal/forsktechnologies.com | 19 | #59 repairs training links in 27 course guides; #55 Python data/ML guides; #54 generative AI; #53 PHP/Django; #39 JPA/Hibernate; #38 Python stock/returns analytics. |
| satnamkhowal/taltasoftware.com | 404 NOT_FOUND | No canonical repository at this exact name. No substitute repository assumed. |

The API page caps mean the 100 results are lower bounds, not exhaustive totals.

## Existing architecture and duplicate protection
- Jaipur Engineers main tree contains the native `blogs/articles/` PHP directory and `assets/images/blog-image/` with many existing topic assets. Existing PR #270 already covers a Django static-files deployment audit. Do not create a second article for that intent.
- Forsk main tree contains `blog/<slug>/index.php`, `blog/images/`, a 10,000-blog deployment README, and CSV manifests including `blog/new-10000-blog-links.csv`, `blog/new-10000-blog-seo-manifest.csv`, `blog/new-10000-blog-image-prompts.csv`, `blog/course-internal-link-map.csv`. The site already has a large generated content inventory; validate manifests/uniqueness before expanding it.
- Forsk #364 already stages a Java JDBC transactions/rollback guide. Its image and release validation must be completed before it becomes indexable.
- Clever Ape has a large `assets/blog-covers/` inventory and active Playwright/software-testing guides; avoid repeating those topics.
- Mango Engineers has coordinated MG-02 content, MG-03 graphics, MG-05 QA and MG-06 review PRs; avoid concurrent changes until the chain finishes.

## 2027 Jaipur Engineers target
The previously reported main-branch registry size was 147 entries, but this run did not re-read the specific registry file, so that number is not restated as a newly verified count. Current main tree confirms many existing `blogs/articles/*.php` files. The 500-new-publication target increment for this run is **0**. Drafts, branches, registry seeds and unverified live URLs must not count.

## Image workflow
- Jaipur Engineers already has `assets/images/blog-image/` and a range of original logo assets; select the exact official file only after visual identity verification.
- Forsk uses `blog/images/`; #364's hero remains a prompt/spec until an actual WebP is generated, checked and uploaded.
- Clever Ape uses `assets/blog-covers/`; do not substitute a fabricated logo.
- Mango's MG-03/MG-05/MG-06 chain is actively coordinating graphics, QA and release review.
No image binary was generated or uploaded in this run. Therefore there are no new live image URLs to report.

## Actual run accounting
- New article files: 0
- New article PRs: 0
- New main publications: 0
- New image binaries: 0
- Connected GitHub repositories located: 7 of 8
- Priority repositories with open-PR audit: 4 of 4
- Other accessible repositories with open-PR audit: 3 of 3
- Talta exact-name repository: unresolved (404)
- Verified new Jaipur Engineers publications toward 500: 0

## Next release-safe actions
1. Process the current Jaipur PR queue in topic clusters and close duplicate intents before adding further content; first-page API cap means paginate open PRs.
2. Verify the current main blog registry and sitemap, then prioritize a small number of genuinely uncovered course intents rather than broad template variants.
3. Finish the Forsk #364 JDBC article's original-logo hero asset, metadata, PHP/HTTP/sitemap validation and indexability gates.
4. Reconcile Groot Academy PHP/robots/sitemap PRs (#1032 and #1028–#1031) before adding course-index content.
5. Complete Clever Ape's existing Playwright testing cluster (#61/#62/#65) and its sitemap/canonical repair (#66).
6. Let Mango's MG-02→MG-03→MG-05→MG-06 graphics chain finish before editing overlapping assets.
7. Verify exact Talta repository identity before any write.
