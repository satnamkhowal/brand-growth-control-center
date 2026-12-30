# SEO publishing audit — 2026-12-31 03:48 IST

## Run outcome
No new article was committed in this run. A current open-PR audit found a dense existing backlog, including overlapping 2027 article work. Creating another article before reconciling these PRs would risk duplicate slugs, duplicate search intent, or registry conflicts.

## Current open PR inventory (GitHub connector results)
- `satnamkhowal/jaipurengineers.com`: 50 returned (query capped at 50; not an exhaustive total). Examples: #271 public indexing/content repair; #270 Django static-file deployment; #269 XLOOKUP reconciliation; #268 React optimistic rollback; #266 ML feature importance; #265 Power Query folder combine; #264 SQL reconciliation exceptions; #263 Python API pagination/retry.
- `satnamkhowal/grootacademy.com`: 50 returned (capped). Examples: #1039 recovery of redesign-hidden course content; #1038 Search Console route recovery; #1035 internship project selection; #1032 robots/sitemap consistency; #1031–#1028 PHP course-registry fixes.
- `satnamkhowal/forskcodingschool.com`: 20 returned. Examples: #393 stale course-card image references; #391 portrait QA fixtures; #390 tracked credential fallback removal; #388 city sitemap/canonical audit; #385 canonical/service-area regression.
- `satnamkhowal/cleverapeacademy.com`: 27 returned. Examples: #67 public learning-guide recovery; #66 sitemap repair; #65 Playwright visual regression; #62 Playwright accessibility; #61 flaky-test triage; #59 API pagination testing.
- `satnamkhowal/mangoengineers.com`: 50 returned (capped). Current work includes Docker foundations tutorial and QA, plus Data Analytics roadmap graphics/review (#1120–#1123).
- `satnamkhowal/grootsoftware.com`: 22 returned. Examples: #61 training-tag consolidation; #59 internship enquiry clarification; #58 privacy-safe AI URLs; #57 academy link repairs; #56 course and internship pathways.
- `satnamkhowal/forsktechnologies.com`: 19 returned. Examples: #59 course-link repairs; #55 Python data science/ML; #54 generative AI; #53 PHP/Django; #39 JPA/Hibernate; #38 Python stock/returns analytics.
- `satnamkhowal/taltasoftware.com`: repository lookup returned 404; no PR inventory could be retrieved. Do not assume this repo name or create a replacement.

## Verified main-branch registry check
Fetched `blogs/custom-posts.php` from Jaipur Engineers main. The file is the active custom-post registry and contains many existing 2027 project guides. Confirmed the prior slug `power-bi-star-schema-relationship-audit-jaipur-2027` is not in the fetched registry. However, a separate search found existing open Power BI PRs, including incremental refresh (#190, #216), DAX debugging (#255), dashboard accessibility (#246), cohort retention (#226), refresh failure (#215), row-level security (#229), and other Power BI topics. These are reasons to avoid another broad Power BI article until PRs are reconciled.

## Public course evidence checked on this run
- Jaipur Engineers Data Analytics course: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Power BI, Python and data visualisation.
- Jaipur Engineers Java Full Stack course: https://jaipurengineers.com/java-full-stack-course-jaipur — Core Java, Spring Boot, REST APIs, Hibernate and MySQL.
- Groot Academy MERN course: https://grootacademy.com/courses/mern-stack-course-jaipur/ — React, Node.js, Express, MongoDB and project work.
- Forsk Coding School Full Stack course: https://forskcodingschool.com/full-stack-development-course-jaipur — React, Node.js, APIs, SQL and MongoDB.
- Forsk Coding School location: F1, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019 (official about page).
- Clever Ape Academy Software Testing and Playwright course pages: https://cleverapeacademy.com/courses/software-testing-course-jaipur and https://cleverapeacademy.com/courses/playwright-course-jaipur.

## Image workflow
No image binary was generated or uploaded. Original brand-logo file paths and existing blog-image directories were not verified in this run. Do not publish guessed image URLs or fill featured-image fields with nonexistent assets.

## Next safe actions
1. Reconcile open PRs by exact-head checks and inspect diffs/CI before merging or closing any.
2. Resolve the Jaipur Engineers publication guard and PHP validation around #271; do not count existing PR drafts as publications.
3. Review the latest 2027 PRs on Groot, Forsk and Clever Ape before selecting non-overlapping article topics.
4. Verify logo files and image folders before image creation.
5. Resolve the correct Talta Software repository identity with an authoritative connected-repository search.

## Counts
New articles committed this run: 0.
New image binaries committed this run: 0.
Live article URLs newly verified this run: 0.
Open PR results returned: Jaipur Engineers 50 (capped), Groot Academy 50 (capped), Forsk Coding School 20, Clever Ape Academy 27, Mango Engineers 50 (capped), Groot Software 22, Forsk Technologies 19; Talta unresolved.
