# SEO continuation run — 31 December 2026, 12:42 IST

## Outcome

This run performed fresh public-site research and authenticated GitHub repository checks. No new article or hero image was published in this run. This is intentional: the priority repositories have overlapping open content PRs and 2027 branches, and the required exact original logo binaries plus image-render verification were not established. No draft, branch, prompt, or unverified URL is counted as a publication.

## Live public-site findings

- Jaipur Engineers homepage and course catalogue were crawled on 31 Dec 2026. The site advertises 84 courses, a Mansarovar address (122/228, Indra Path, Sector 12, Mansarovar, Jaipur, Rajasthan 302020), and course-specific batch information. Current catalogue: https://jaipurengineers.com/courses
- Jaipur Engineers Python Full Stack and Java Full Stack landing pages were indexed and crawled today:
  - https://jaipurengineers.com/python-full-stack-course-jaipur
  - https://jaipurengineers.com/java-full-stack-course-jaipur
- Forsk Coding School blog was crawled yesterday and showed 11,521 index-ready and legacy guides across 385 pages, including numerous existing 2027 articles. https://forskcodingschool.com/blog/
- Forsk course catalogue currently describes Python/Java foundations, React/Node/full-stack and SQL/Data Analytics/AI learning routes. https://forskcodingschool.com/courses
- Forsk contact page says its classroom is in Shyam Nagar, Jaipur and asks visitors to confirm exact visit details with the team. Do not invent a street address. https://forskcodingschool.com/contact
- Groot Academy's indexed blog page showed 30 curated practical guides. https://grootacademy.com/blogs/
- Clever Ape Academy homepage lists Digital Marketing, SEO, Google Ads, Social Media Marketing, programming, Full Stack, Data Science & AI, Cloud & DevOps, Cyber Security and Software Testing; address shown: 122/66 Vijay Path, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020. https://cleverapeacademy.com/

## Authenticated GitHub inventory

All seven existing repositories below were accessible with push permission. Default branch is main.

| Repository | Open PRs returned | 2027 branches returned (first page) | Notes |
|---|---:|---:|---|
| jaipurengineers.com | 100 (limit reached; not total) | 73, continuation cursor present | Dense 2027 backlog; many existing project-guide branches |
| grootacademy.com | 100 (limit reached; not total) | 10, continuation cursor present | Content recovery, internship and full-stack work overlaps |
| forskcodingschool.com | 22 | 18, continuation cursor present | Existing Java, Python, React, Power BI and internship work |
| mangoengineers.com | 100 (limit reached; not total) | 1, continuation cursor present | Extensive course graphics, internal-link and DevOps work |
| cleverapeacademy.com | 27 | 9, continuation cursor present | Existing Google Ads, Playwright, API and local SEO topics |
| grootsoftware.com | 22 | 1, continuation cursor present | Large course/internship expansion PRs |
| forsktechnologies.com | 19 | 0 | Main identity/service-page blockers precede content scaling |
| taltasoftware.com | Not found | Not found | GitHub API returned 422 for this owner/repository pair; repository listing did not show this repo |

### Representative 2027 branches observed

- Jaipur Engineers: `seo/mern-cursor-pagination-jaipur-2027-run12`, `seo/data-analytics-after-bca-jaipur-2027-run12`, `seo/power-bi-cohort-retention-funnel-jaipur-2027-run13`, `seo/python-django-static-files-deployment-audit-jaipur-2027-run15`, `seo/java-spring-boot-idempotency-key-jaipur-2027-run11`.
- Groot Academy: `seo/full-stack-release-readiness-jaipur-2027-run11`, `seo/python-csv-import-checkpoint-jaipur-2027-run11`, `content/java27-spring-boot-compatibility-roadmap-2027`.
- Forsk Coding School: `seo/java-hashmap-hashset-duplicate-detection-jaipur-2027`, `seo/python-json-api-contract-testing-jaipur-2027`, `seo/power-bi-reconciliation-controls-jaipur-2027-run11`.
- Clever Ape Academy: `seo/playwright-keyboard-accessibility-audit-jaipur-2027-run12`, `seo/google-ads-location-targeting-jaipur-2027-run13`, `seo/api-pagination-contract-testing-jaipur-2027-run11`.
- Mango Engineers: one 2027 branch appeared in the first-page query: `news-factory/icts-sn-bhatt-fellowship-2027-20261115-1837`.
- Groot Software: `automation/academy-77-current-20261106-2027ist`.
- Forsk Technologies: no 2027 branch appeared in the branch query.

Branch search pages with cursors are partial inventories; continue with the returned cursors before declaring branch coverage exhaustive.

## Highest-value existing PRs and overlap

- Jaipur Engineers PR #271, “Replace 90 generic blog entries with practical study exercises and include their canonical URLs,” changes only `blogs/blog-data.php`, `blogs/reviewed-seed-content.php`, and `sitemap.xml`. Its own coordination comments report it is diverged from current main (1 ahead / 36 behind at the latest comment), so do not merge as-is. It requires current-main restacking and duplicate/canonical/sitemap/PHP/live-route checks. https://github.com/satnamkhowal/jaipurengineers.com/pull/271
- Jaipur Engineers has many existing content PRs, including #270, #269, #268, #266, #265, #264, #263, #262, #261, #260, #259, #258, #257, #251, #249, #247, #246, #245, #244, #243, #242, #241, #240, #239, #238 and #237. Their titles cover Django static assets, Excel reconciliation, React optimistic UI, ML feature importance, Power Query, SQL reconciliation, Python API/timezone/logging/schema/data-lineage, Power BI, Java, MERN and course-after-degree intent. These must be reconciled against current registry before choosing new keywords.
- Groot Academy PR #1039 is recovery of hidden course content, 26 historical articles and architecture masterclass (13 changed paths); #1038 restores 471 verified Search Console routes and batch calendar; #1035 is a 2027 internship project-selection draft. https://github.com/satnamkhowal/grootacademy.com/pull/1039
- Forsk Coding School PR #396 changes only `internship-programs-jaipur.php` and separates general/seasonal internship intent. Existing #352 adds eight Java lessons. Security issues #389 and #363 concern exposed credentials and should be treated as release blockers. https://github.com/satnamkhowal/forskcodingschool.com/pull/396
- Clever Ape Academy PR #56 adds a 2027 local-citation guide plus its image prompt; #55 covers Google Ads offline-conversion readiness; #49 covers generative AI exercises. https://github.com/satnamkhowal/cleverapeacademy.com/pull/56
- Mango Engineers PR #1136 deepens DevOps lab progression; #1133 and #1119 cover course/tutorial internal links; #1120–#1123 concern Data Analytics roadmap diagrams and QA. https://github.com/satnamkhowal/mangoengineers.com/pull/1136
- Groot Software PR #56 is a very large course and 45/60-day internship-pathway expansion; #61 consolidates obsolete local-training tags. https://github.com/satnamkhowal/grootsoftware.com/pull/56
- Forsk Technologies PR #59 repairs training links across 27 Jaipur course guides; #63 and #62 address the P0 legacy Techco identity/services mismatch. Do not scale local SEO claims until verified brand identity is fixed. https://github.com/satnamkhowal/forsktechnologies.com/pull/59

Note: the authenticated PR-listing tool returned 100 results for Jaipur Engineers, Groot Academy and Mango Engineers (its limit), so those figures are lower bounds. Other counts are the returned list sizes. PR listings are not issue-search counts.

## Jaipur Engineers current-main source check

Fetched `blogs/custom-posts.php` from main. It already contains many 2027 project guides, including SQL SCD Type 2, Java Spring Boot checkout transactions, Power BI filter-context validation, Python API pagination, Python CSV validation, MERN optimistic concurrency, webhook retry, model drift, forecast backtesting and cohort retention. The prior SQL SCD2 item is therefore not a new opportunity. Do not count template/seed records toward the 500 substantive-publication target.

The sample article format was fetched from `blogs/articles/java-spring-boot-order-checkout-transaction-jaipur-2027.php`: PHP returns an intro, HTML body and FAQ array. Course links should point to verified live course routes, such as `/java-full-stack-course-jaipur` and `/python-full-stack-course-jaipur`.

## Image workflow blocker

The image directory lookup for `assets/images/blog-image/` did not resolve through the connected GitHub file endpoint. The exact four original logo binaries were not located/verified in this run. Therefore no hero image was generated, optimized, uploaded or claimed live. For the next asset batch:
1. Locate exact original logo paths and inspect their bytes.
2. Confirm the existing image directory and renderer's featured-image field.
3. Generate each topic-specific 16:9 hero with a readable 3–7-word headline; composite the exact original logo unchanged.
4. Commit real WebP assets and accurate alt text; verify HTTP and rendered output.

## Run scorecard

| Brand | New article commits | New image commits | Confirmed live article/image URLs |
|---|---:|---:|---:|
| Jaipur Engineers | 0 | 0 | 0 |
| Groot Academy | 0 | 0 | 0 |
| Forsk Coding School | 0 | 0 | 0 |
| Clever Ape Academy | 0 | 0 | 0 |
| Mango Engineers | 0 | 0 | 0 |
| Groot Software | 0 | 0 | 0 |
| Forsk Technologies | 0 | 0 | 0 |
| Talta Software | 0 | 0 | 0 |

Jaipur Engineers' target remains 500 new substantive 2027 articles. This run does not change the verified publication count. No new article URLs, image URLs, PHP validation, deployment or browser-render result are claimed.

## Next run order

1. Reconcile Jaipur Engineers #271 against exact current main and inventory all open PRs/branches; retain only distinct, reviewed article intents.
2. Work through the highest-value Jaipur Engineers course-by-course backlog without duplicating existing registry entries or branches.
3. Include Groot Academy, Forsk Coding School and Clever Ape Academy in the same batch review; resolve content recovery, security, canonical and image blockers before publishing.
4. Continue Mango Engineers' DevOps/internal-link/graphics work.
5. Resolve Forsk Technologies' P0 identity issue before local SEO expansion.
6. Locate the actual Talta Software repository rather than guessing its name.
7. Report only actual main commits and separately verified live article/image URLs.
