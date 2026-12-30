# SEO course-blog run — 30 December 2026, 15:45 IST

## Run result
Fresh public-web research and connected GitHub checks completed. This run corrected the Jaipur Engineers registry count, completed pagination for the 2027 branch searches across the four priority repositories, confirmed the connected repository inventory, and rechecked Talta repository discovery.

No new article, site image, site PR, or site-main publication was created in this run. Do not count this inventory report as article output.

## Jaipur Engineers registry correction
- Repository: `satnamkhowal/jaipurengineers.com`, default branch `main`.
- File: `blogs/custom-posts.php`.
- Current blob SHA: `1b8375bf16a1bbffed26129451dfbab4aa0ed87f`.
- Parsed top-level registry keys: **84 unique entries** (counted from top-level slug-array declarations; not the earlier reported 76).
- The prior regex that returned 147 also matched nested slug references and was not a valid top-level count. Correct the prior Run 12/13 statements: 76 and 147 were both inaccurate.
- The registry contains many specific 2027 technical guides; 39 entries have an empty `image` value in the current registry. These require image audit before treating their visual metadata as complete.
- Existing content includes API rate limiting, accessible MERN forms, Parquet schema evolution, Power BI row-level security, class-imbalance evaluation, Python file integrity, Spring Boot API versioning, CLI log analysis, RBAC and browser-storage migrations.
- Registry entries are not necessarily all live/deployed; do not equate registry count with verified publications or count them toward the 500 *new* article target without verifying each article file and live URL.

## Fully paginated 2027 branch search
Completed branch-search pagination (not PR inventory):
- Jaipur Engineers: 73 matching branches.
- Groot Academy: 10.
- Forsk Coding School: 18.
- Clever Ape Academy: 9.
- Mango Engineers: 1.
- Groot Software: 1.
- Forsk Technologies: 0.
- Talta: no canonical repository identified.
All seven searches reached end-of-results; no continuation cursor remained. Branches include article, news-factory, graphics, QA and other work, so these are not article counts.

## Connected repository inventory
The authenticated GitHub account returned these canonical requested repositories on `main`:
- `satnamkhowal/jaipurengineers.com`
- `satnamkhowal/grootacademy.com`
- `satnamkhowal/forskcodingschool.com`
- `satnamkhowal/cleverapeacademy.com`
- `satnamkhowal/mangoengineers.com`
- `satnamkhowal/grootsoftware.com`
- `satnamkhowal/forsktechnologies.com`
- `satnamkhowal/brand-growth-control-center`

No `satnamkhowal/taltasoftware.com` or other clearly canonical Talta Software repository appeared in the connected account. A public repository search for “Talta” returned unrelated owners/projects only. Do not write to any of those unrelated repositories.

## Fresh public evidence checked
- Jaipur Engineers current course catalogue: https://jaipurengineers.com/courses — lists Full Stack Developer, Python Programming, Python Full Stack, Data Science, AI, Data Science & AI diploma, Digital Marketing diploma, Full Stack diploma, Java diploma and Python diploma.
- Jaipur Engineers brochure catalogue: https://jaipurengineers.com/assets/brochures/course-catalog/index.html — includes MERN/Node, MEAN, Java Full Stack, Python Full Stack with React/Django, .NET Full Stack, React, Angular, Node and more.
- Groot Academy programming catalogue: https://www.grootacademy.com/courses/coding/ — Python, Java/JDBC/Servlets/JSP, C++, DSA; public contact address 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020.
- Groot Academy course catalogue and MERN course guidance: https://www.grootacademy.com/courses/ and https://www.grootacademy.com/courses/mern-stack-course-jaipur/ — distinguishes a stack-specific MERN path from broader Full Stack.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — Core Java, Advanced Java, JDBC, Servlets/JSP, Spring, Spring Boot, React, Node and .NET options.
- Forsk Coding School location: https://forskcodingschool.com/about — F1, Forsk Coding School, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019.
- Clever Ape Software Testing course: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, scenarios, defect lifecycle, manual testing and automation concepts.
- Groot Software internship directory: https://grootsoftware.com/internship-registration-form/ — displays 77 course-aligned directions; current availability, eligibility, duration, terms and project scope must be confirmed individually. Do not imply guaranteed placements or open vacancies.
- Mango Engineers catalogue: https://mangoengineers.com/courses.html — Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI, AWS and related learning paths.

## Existing backlog / release cautions
- Jaipur Engineers existing open work previously identified: PR #271 generic-entry reconciliation and #270 Django guide, plus drafts for Excel XLOOKUP, React optimistic rollback, ML feature importance, Power Query folder combine, SQL reconciliation exceptions, Python API pagination and timezone event deduplication. Recheck PR states/diffs before touching these topics.
- Groot Academy: existing sitemap/robots/canonical and PHP registry repair work, plus Python CSV and internship selection content.
- Forsk Coding School: JDBC transaction, Java lessons, AWS IAM and related technical articles; coordinate with the separately scheduled Forsk image audit before modifying shared image paths.
- Clever Ape: Playwright visual regression/accessibility, flaky-test triage and API pagination content already in branches.
- Mango: preserve the ongoing graphics and independent QA chain; do not make conflicting edits.
- Groot Software and Forsk Technologies: preserve their existing course/internship guide PR work and verify the exact target file before adding content.
- GitHub connector exposes branch search and file search/fetch, but this run did not obtain a trustworthy complete open-PR listing endpoint. Prior PR numbers are leads from earlier reports, not a freshly verified full PR inventory.

## Image workflow candidates (prompts only; no assets generated)
Use exact repository logo binaries as placed assets, not a redraw. Each finished image should be 16:9 WebP, no AI people, restrained professional workspace visual, and a readable topic-specific headline:
1. Jaipur Engineers — after existing article and branch reconciliation only: `power-bi-dashboard-filter-context-2027.webp`; headline “Power BI Filters 2027”; intended path `assets/images/blog-image/power-bi-dashboard-filter-context-2027.webp`; visual: clean report canvas with labelled slicers and a validation panel.
2. Groot Academy — after branch/registry duplicate check: `python-vs-java-project-choice-2027.webp`; headline “Python or Java 2027”; intended path under the existing blog-image directory; visual: side-by-side project workflow comparison, not a generic coding stock image.
3. Forsk Coding School — after #366/#364 and image-audit coordination: `spring-boot-api-validation-2027.webp`; headline “Spring Boot API 2027”; use the repo's established blog image directory; visual: request-validation pipeline and clear 400/422 response states.
4. Clever Ape Academy — after Playwright backlog check: `software-testing-defect-lifecycle-2027.webp`; headline “Defect Lifecycle 2027”; use the established blog image directory; visual: report → triage → reproduce → fix → retest workflow.
These are prompts only; no direct image URLs exist for them.

## Delivery counters
- New substantive articles committed to brand repositories: **0**.
- New article PRs: **0**.
- New brand-main commits: **0**.
- New hero image binaries: **0**.
- Verified new live article URLs: **0**.
- Verified new live image URLs: **0**.
- Jaipur Engineers 500-new-article target increment this run: **0**.
- Central control-center audit report: this file only.

## Next safe execution
1. Reconcile all 84 Jaipur registry entries against `blogs/articles/`, their metadata and live HTTP URLs; inspect the 39 empty-image entries.
2. Reconcile all 73 Jaipur 2027 branches and the existing PR diffs before selecting genuinely missing search intents.
3. Complete paginated branch-to-file and release mapping for Groot, Forsk and Clever Ape; then select distinct batch topics.
4. Use image binaries and exact original logos before counting image-complete publication.
5. Keep the four priority brands in every run; carry the 40-per-run target as an aspiration, never a quality or truthfulness override.
6. Resolve Talta's canonical repository through a known owner/repo reference before any write.
