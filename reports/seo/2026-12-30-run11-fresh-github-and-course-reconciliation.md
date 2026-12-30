# Jaipur Course SEO — Scheduled Run 11 (fresh execution)
Date: 2026-12-30

## Executive result
Fresh public-web research and connected GitHub checks completed. No new article was created in this run: the priority repositories already contain overlapping active article PRs/branches, and Jaipur Engineers' Django article is present in its existing PR branch. Creating another article now would increase duplication and merge conflicts. This run corrected a material accounting discrepancy: the current main-branch `blogs/custom-posts.php` contains **76 slug entries**, not 147. This is the registry-entry count only; it is not a count of new publications toward the 500 target.

## Fresh public course verification
- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — Core Java/Spring Boot, React/Node full stack, Python, Python Full Stack with Django/Flask/REST, Data Science, AI and Digital Marketing.
- Jaipur Engineers Data Analytics: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Python, Power BI and visualization.
- Jaipur Engineers Python Full Stack: https://jaipurengineers.com/python-full-stack-course-jaipur — Python, Django, Flask, REST APIs, SQL, ORM, tests and deployment.
- Groot Academy programming catalogue: https://grootacademy.com/courses/coding/ — Python, Java/JDBC/Servlets/JSP, C++ and DSA; address shown as 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020.
- Groot Academy MERN: https://grootacademy.com/courses/mern-stack-development-jaipur/ — MongoDB, Express, React, Node, Mongoose, REST APIs and JWT.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — 103 options shown, including Java Full Stack, MERN, Python, Java, React and Node. The live catalogue shows fees on several course cards; always recheck before using fee copy.
- Forsk Java Full Stack: https://forskcodingschool.com/java-full-stack-course-jaipur.php — practical lessons and project-based learning.
- Clever Ape Software Testing: https://cleverapeacademy.com/courses/software-testing-course-jaipur — foundations, test cases/scenarios, defect lifecycle, manual testing and automation concepts.
- Mango Engineers: https://mangoengineers.com/ — Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI and AWS; contact page lists Tonk Phatak and Shri Kishanpura campuses.
- Groot Software internship pathways: https://grootsoftware.com/internship-registration-form/ — 77 course-aligned pathways; openings, eligibility, project scope, duration and terms are confirmed individually, not guaranteed.

## GitHub current-state snapshot
Open PR searches (top 100 returned where capped):
| Repository | Open PRs returned | Current notable content/risks |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 100 (cap) | #270 Django static deployment audit; #269 XLOOKUP reconciliation; #268 React optimistic UI; #266 ML feature-importance; #265 Power Query; #264 SQL; #263 Python pagination; #262 timezone dedup; #261 log redaction; #260 CSV schema drift; #259 metric dictionary; #258 Spring Boot correlation IDs; #257 Data Analytics after BA; #255 DAX debugging; #253 Java migrations; #252 React dropdown; #251 Python after BCA. |
| satnamkhowal/grootacademy.com | 100 (cap) | #1032 robots/sitemap; #1031–#1028 PHP/course registry fixes; #1023 Python CSV import; #978 full-stack institute comparison; additional older blog and course work. |
| satnamkhowal/forskcodingschool.com | 11 | #365 Technical English links; #364 JDBC transactions; #352 Java lessons; #348 AWS IAM; #347 Java collections; #346 Figma; #339 React validation; #338 Power BI reconciliation. |
| satnamkhowal/cleverapeacademy.com | 28 | #67 canonical/learning guide; #66 sitemap; #65 Playwright visual regression; #62 accessibility; #61 flaky tests; #59 API pagination; #58 Google Ads targeting and related marketing guides. |
| satnamkhowal/mangoengineers.com | 100 (cap) | MG-02–MG-06 Linux/course graphics/QA sequence #1112–#1116; #1107–#1110 course guidance graphics chain; #1111 DevOps live/repo gap audit. Avoid concurrent edits. |
| satnamkhowal/grootsoftware.com | 23 | #61 training tags; #60 sitemap redirects; #59 internship enquiry expectations; #56/#55 academy pathways; #50 Linux/Docker; #49 Excel/Power BI; #48 SQL/testing; #47 frontend/backend internships; #46 data science/ML; #45 Python internship guides. |
| satnamkhowal/forsktechnologies.com | 19 | #59 training links in 27 guides; #55 Python/data science; #54 AI; #53 PHP/Django; #39 JPA/Hibernate; #38 stock reservation analytics; #37 Figma; #36 JS/React; #35 DevOps/SQL; #34 Docker/Linux. |
| Talta Software | Not found | Installed-repository search for “Talta Software” returned no repositories. No write attempted. |

Branch search for Jaipur Engineers returned 74 matching 2027 branches on the first page (cursor indicated more). Continuation from the returned cursor yielded no further branches. The first page already contains topics for Java/Spring Boot, Power BI, MERN, Python ETL/API/ML, Django, React, SQL, Excel and analytics. Branch names are not proof of merged/published articles.

## Jaipur Engineers registry and 500 target
- Fetched current main `blogs/custom-posts.php`.
- Counted **76** slug-key entries using the registry's actual slug-key pattern.
- The existing Django static-files article is present in branch `seo/python-django-static-files-deployment-audit-jaipur-2027-run15` as `blogs/articles/python-django-static-files-deployment-audit-jaipur-2027.php`, with a corresponding registry change in that branch. The earlier assumed `index.php` path was wrong; actual architecture uses flat PHP article files.
- PR #270 is already the relevant open PR. Do not create another copy.
- New verified publications added toward 500 in this run: **0**. Existing registry entries and unmerged PRs are not counted as new publications.

## Image and release workflow
- Jaipur Engineers already has `assets/images/blog-image/`; use the topic-specific image mapping in the registry and verify each binary before publication.
- The exact original brand-logo files and binary hero assets were not validated/uploaded in this run.
- No new image prompts or binaries were committed.
- No PHP lint, sitemap, production HTTP or browser-render verification was run in this turn. Do not claim these gates passed.
- Forsk image audit coordination remains required before changing its image directory.
- Do not merge draft article PRs merely to meet a numeric target; require content, registry, image, canonical, sitemap and deployment checks.

## This run's delivery
| Deliverable | Actual |
|---|---:|
| New substantive articles | 0 |
| New article PRs | 0 |
| New main publications | 0 |
| New image binaries | 0 |
| Connected repositories checked | 7 known repositories |
| Talta repository found | No |
| Jaipur main registry entries | 76 |
| Jaipur 500-target increment | 0 |

## Next actions
1. Reconcile the existing Jaipur PR/branch queue and identify which article branches are still unique, complete and mergeable.
2. Complete #270 only after validating its actual flat PHP article path, registry, hero asset and CI.
3. Complete Forsk #364 and its image/validation requirements; coordinate with the image audit.
4. Resolve Groot #1032 and PHP/course-registry fixes before more course content.
5. Let Mango's MG-02/03/05/06 sequence finish before touching the same content.
6. Process Clever Ape's existing Playwright/testing and marketing guide PRs.
7. Continue Groot Software and Forsk Technologies existing course/internship guide queues.
8. Obtain/locate the canonical Talta repository before any writes.

No draft, branch, prompt, registry seed or unverified URL has been counted as a published article.
