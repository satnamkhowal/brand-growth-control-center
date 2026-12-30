# Jaipur Course SEO — scheduled run reconciliation

**Run time:** 2026-12-30 17:48 IST  
**Scope:** connected GitHub repositories, live course pages and current open-PR inventory.

## Fresh public course research

Checked official pages on 30 December 2026:

- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses
- Jaipur Engineers Java Full Stack course: https://jaipurengineers.com/java-full-stack-course-jaipur
- Jaipur Engineers course brochure index: https://jaipurengineers.com/assets/brochures/course-catalog/index.html
- Groot Academy course catalogue: https://www.grootacademy.com/courses/
- Groot Academy MERN course: https://www.grootacademy.com/courses/mern-stack-course-jaipur/
- Forsk Coding School course catalogue: https://forskcodingschool.com/courses
- Forsk Coding School verified Shyam Nagar location and programme areas: https://forskcodingschool.com/about
- Clever Ape Academy Software Testing course: https://cleverapeacademy.com/courses/software-testing-course-jaipur

Verified curriculum themes include Jaipur Engineers' React/Node full stack, Python, Python Full Stack, Data Science, AI, Java Full Stack, Cloud and Cyber Security; Groot Academy's Full Stack, MERN, Python, Java/JDBC and DSA; Forsk's Java/Spring Boot, MERN, Python, data/AI, cloud/DevOps and cybersecurity; and Clever Ape's testing foundations, test cases, defect lifecycle, manual testing and automation concepts.

## Current GitHub open pull-request inventory

Fetched each repository's `/pulls?state=open&per_page=100` endpoint on this run. Counts below are returned rows, not necessarily totals where the 100-row API page cap was reached.

| Repository | Returned open PR rows | Interpretation |
|---|---:|---|
| jaipurengineers.com | 100 | Page cap reached; more may exist |
| grootacademy.com | 100 | Page cap reached; more may exist |
| forskcodingschool.com | 10 | Below page cap |
| cleverapeacademy.com | 27 | Below page cap |
| mangoengineers.com | 100 | Page cap reached; more may exist |
| grootsoftware.com | 22 | Below page cap |
| forsktechnologies.com | 19 | Below page cap |
| Talta Software | Not resolved | No matching repository returned by connected repository search |

### Jaipur Engineers release blockers and backlog

PR #271 remains open: https://github.com/satnamkhowal/jaipurengineers.com/pull/271

It proposes replacing 90 generic blog entries with practical study exercises and canonical URLs. The PR body says the 90 entries each receive an exercise, subject-specific check and reusable review rubric, and that PHP checks/content review are still required. Its current diff also changes metadata derivation and adds query-string blog URLs to the sitemap. This is a high-priority review item; it was not merged because the content/indexability and canonical-route implications require validation.

Other recent Jaipur Engineers PRs include #270 Django static-file deployment audit, #269 Excel XLOOKUP reconciliation, #268 React optimistic UI rollback, #266 ML feature-importance stability, #265 Power Query folder combine, #264 SQL reconciliation exception report, #263 Python API pagination/retry, #262 timezone-aware event deduplication, #261 structured log redaction, #260 CSV schema drift validation, #259 metric dictionary, and #258 Spring Boot correlation-ID observability.

### Other brand PR examples

- Groot Academy: #1035 internship project-selection guide; #1032 robots/sitemap consistency; #1031–#1028 PHP syntax/course-registry fixes; #1023 Python CSV import checkpoint guide.
- Forsk Coding School: #368 credential-removal/security example; #364 JDBC transaction/rollback guide; #352 Java learning sitemap pilot; #348 AWS IAM least-privilege guide; #347 Java collection duplicate detection; #339 React form/API error handling.
- Clever Ape Academy: #67 education guide restoration; #66 sitemap repair; #65 Playwright visual regression; #62 Playwright accessibility; #61 flaky-test triage; #59 API pagination testing; #58 Google Ads location targeting.
- Mango Engineers: #1118 C/C++ course release verification; #1116 Linux tutorial graphics review; #1114 independent graphics QA; #1113 responsive Linux graphic integration; #1112 learning progression; #1111 DevOps live/repository gap audit.
- Groot Software: #61 legacy training-tag consolidation; #59 internship enquiry response; #57 full-stack guide handoffs; #56/#55 internship pathway work; #50 Linux/Docker handover guides.
- Forsk Technologies: #59 training-link repair; #55 Python/data/ML guides; #54 generative-AI guides; #53 PHP/Django guides; #39 JPA/Hibernate guides.

## Jaipur Engineers registry and article integrity

Fetched `blogs/custom-posts.php` from main. Current blob SHA: `c0626dc66528e21c4a1f5a1d776c4cc2608bcffd`. The registry is 183,752 characters and contains the 30 December Spring Boot API error-contract entry. The new candidate `python-pandas-memory-profiling-jaipur-2027` is not present in the registry. No article or registry mutation was made in this run.

The existing article source for the Spring Boot API error-contract guide was fetched and inspected. It includes original explanation, illustrative JSON, validation/exception-handling guidance, test checklist, React client guidance and four FAQs. The main-branch registry currently records an empty image field for that entry; therefore it is not counted as image-complete or live-verified. The 500-new-article target must count only distinct, substantive, published and live-verified articles, not registry rows, drafts or PRs.

## Image workflow and validation

The existing `assets/images/blog-image/` directory exists on Jaipur Engineers and contains topic-specific JPG/WebP pairs. No new binary image was uploaded in this run. Original logo placement and a distinct hero image for each new article remain required. Do not treat an image prompt or existing unrelated image as a completed hero asset. Forsk's separate image-audit automation is paused; coordinate before overlapping Forsk asset edits.

No PHP lint, sitemap fetch, article HTTP/render test, or image HTTP test was completed in this run. Do not report these as passed.

## Verified output for this run

- New site articles published: **0**
- New site commits: **0**
- New image binaries: **0**
- Open-PR inventories refreshed: **7 repositories**
- Fresh official course pages checked: **8**
- Control-center reconciliation report: this file

## Next work

1. Review PR #271's actual changed files and route/canonical behavior before any merge.
2. Reconcile the remaining open-PR pages for repositories whose first page reached 100.
3. Select new topics only after checking registry, article files, existing branches and PRs.
4. For each new article, add a distinct branded image using the exact repository logo, register the article, validate PHP/sitemap/live URL, then count it.
5. Continue all four priority brands and preserve the other four brands' separate queues.
6. Resolve the exact Talta Software repository identity before modifying any similarly named project.
