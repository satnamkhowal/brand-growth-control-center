# Jaipur Course SEO — Run 11 audit and next-batch handoff

**Checked:** 2026-12-31 07:50 IST  
**Scope:** eight requested brands; priority publishing sites are Jaipur Engineers, Groot Academy, Forsk Coding School and Clever Ape Academy.  
**Result:** public course research and fresh GitHub PR/branch searches completed. No new site article was committed in this audit. No draft or open PR is counted as published.

## Current public course facts checked

- Jaipur Engineers course catalogue currently presents 84 courses, including Java Full Stack, Full Stack Developer, Python Programming, Python Full Stack, Data Science, Artificial Intelligence, Cloud Computing, Cyber Security and Diploma programs. Course comparison currently exposes a 16-course selection and public fees; use only the live course-specific page when an article needs a price.
- Groot Academy catalogue lists Full Stack Web Development, MERN Stack Development, Python Programming and Java Programming. Its Data & AI catalogue includes Data Science & Machine Learning, Data Analytics with Python & Power BI, Power BI & Business Intelligence, and Generative AI & AI Tools.
- Forsk Coding School's current Full Stack Development page describes HTML/CSS, JavaScript, React, Node.js, REST APIs, SQL, MongoDB, Git/GitHub, testing basics and deployment. It explicitly asks visitors to confirm current fees and batch details with the team.
- Clever Ape Academy's current catalogue includes Manual Testing, Automation Testing, Playwright, Selenium, API Testing, Digital Marketing, SEO, Google Ads, Social Media Marketing, Performance Marketing and AI for Digital Marketing.

Public sources:
- https://jaipurengineers.com/courses
- https://jaipurengineers.com/brochure/courses
- https://grootacademy.com/courses/
- https://grootacademy.com/courses/data/
- https://forskcodingschool.com/full-stack-development-course-jaipur
- https://forskcodingschool.com/courses
- https://cleverapeacademy.com/courses
- https://cleverapeacademy.com/courses/software-testing-course-jaipur

## Fresh GitHub PR/branch search snapshot

Search used open PR query `course blog` (up to 20 returned per repository) and branch query `2027` (page size 50). These are search snapshots, not exhaustive totals. Branch cursors indicate additional pages for Jaipur Engineers, Groot Academy, Forsk Coding School, Clever Ape Academy, Mango Engineers and Groot Software.

### Jaipur Engineers — satnamkhowal/jaipurengineers.com
Open PRs surfaced:
- #271 Replace 90 generic blog entries with practical study exercises and include canonical URLs
- #265 Power Query folder-combine project guide
- #263 Python API pagination and retry project guide
- #262 Python timezone-aware event deduplication project guide
- #260 Python CSV schema drift validation project guide
- #259 Data Analytics metric dictionary project guide
- #257 Data Analytics course after BA guide
- #253 Java database migration project guide
- #252 React dependent dropdown project guide
- #251 Python Programming after BCA guide
- #249 Digital campaign attribution with UTM tags
- #247 Python data lineage audit
- #246 Power BI dashboard accessibility audit
- #245 Python CSV locale-safe date parsing
- #244 SQL query-plan and index-selectivity guide
- #240 ASP.NET Core inventory API
- #238 Power Query source schema drift
- #237 SQL Type 2 slowly changing dimensions
- #236 Python datetime/timezone audit

The 2027 branch search returned 50 branches and a continuation cursor. Existing topics already include many Java Spring Boot, MERN, Power BI, Python data quality, API and analytics project guides. Avoid writing adjacent variants until the complete branch/PR backlog is reconciled. Main registry is `blogs/custom-posts.php`; it already contains the Python group-aware cross-validation article from the previous run. Its image field is currently empty, so it is not counted as image-complete or live-verified.

### Groot Academy — satnamkhowal/grootacademy.com
Open PRs surfaced:
- #1018 Restore existing English Speaking course route
- #978 Top 5 Full Stack Development Institutes in Jaipur — 2027 draft
- #988 C programming lab roadmap draft (GA-B00030)
- #976 staged Full Stack core-course SEO article batch
- #974 CEH course SEO audit
- #971 Cloud Computing/AWS SEO audit draft
- #967 Figma course SEO audit draft
- #962 React Native course page and Jaipur mobile guide
- #959 Angular course audit
- #956 Artificial Intelligence course audit
- #955 C Programming course audit
- #930 / #904 2027 study-guide batches
- #851 mobile-app SEO
- #898 / #897 / #894 course hero-image repair drafts
- #892 blog-factory reconciliation

Branch search returned 10 branches and a cursor. Existing full-stack institute comparison and staged full-stack core-course drafts mean those exact intents are not fresh topics.

### Forsk Coding School — satnamkhowal/forskcodingschool.com
Open PRs surfaced:
- #364 Java JDBC transaction and rollback project guide (draft)
- #348 AWS IAM least-privilege review
- #347 Java HashMap/HashSet duplicate-detection guide (draft)
- #346 Figma design-token audit
- #339 React form validation/API error handling
- #338 Power BI month-end reconciliation

Branch search returned 18 branches and a cursor. Current image production rules are in `docs/IMAGE-PRODUCTION-WORKFLOW.md`; post-to-blog synchronization rules are in `seo-controller/POST-TO-BLOG-SYNC.md`. Do not edit the image queue concurrently with the dedicated Forsk image audit task.

### Clever Ape Academy — satnamkhowal/cleverapeacademy.com
Open PRs surfaced:
- #65 Playwright visual regression testing
- #61 flaky-test triage
- #59 API pagination testing
- #55 Google Ads offline conversion readiness
- #53 Google Ads lead-event deduplication
- #44 paid ads/web-design comparisons
- #43 UI/UX delivery-address choice guide
- #39 email/content marketing comparisons
- #22 content readability improvements

Branch search returned 9 branches and a cursor. Existing Playwright, flaky-test, API pagination and Google Ads measurement intents must be excluded from the next batch unless the new article clearly addresses a different reader question.

### Mango Engineers — satnamkhowal/mangoengineers.com
Open PRs surfaced:
- #1118 C/C++ course release verification mapping
- #1095 restore six public topic guides and crawl discovery
- #1038 Node.js runtime security guidance and diagram
- #909 internal-link audit intake draft
- #851 Linux file comparison and Docker configuration guides
- #841, #831, #827, #807, #789, #765, #733, #693, #678, #663 daily GBP packs/article drafts
- #808 / #809 React swatch-picker diagram and SVG tests
- #645 image audit continuation draft
- #651 internal-link/orphan-page audit draft
- #26 homepage/course SEO improvements

Branch search returned one 2027 news-factory branch and a cursor. Inspect article registries before new copy; many article drafts are bundled into older GBP PRs.

### Groot Software — satnamkhowal/grootsoftware.com
Open PRs surfaced:
- #50 Linux and Docker report-handover course guides
- #35 content readability improvements

Branch search returned one branch: `automation/academy-77-current-20261106-2027ist`, with continuation cursor.

### Forsk Technologies — satnamkhowal/forsktechnologies.com
Open PRs surfaced:
- #55 Python Data Science and Machine Learning guides
- #54 Generative AI and AI productivity course guides
- #25 content readability improvements

No 2027 branch result returned in this search.

### Talta Software
GitHub PR search returned HTTP 422 (repository unavailable or inaccessible to the connected installation); branch search failed. Repository identity is unresolved. Do not guess an alternate repository.

## Duplicate-aware next topic shortlist (research queue, not articles)

Priority sites — candidates require another registry/branch check before writing:
1. Jaipur Engineers: practical comparison guide for choosing a first data-analytics portfolio question, with an explicit decision tree between Excel, SQL, Python and Power BI. Avoid generic “best course” copy and avoid overlap with existing DAX/Power BI/SQL projects.
2. Groot Academy: a project brief on designing a small MERN application data model before coding; must be distinct from existing full-stack roadmap and implementation drafts.
3. Forsk Coding School: beginner full-stack debugging workflow tracing a browser form submission through API validation and database response; ensure it does not duplicate PR #339 React validation/API errors.
4. Clever Ape Academy: manual test-case design for role/permission matrices, provided the registry does not already cover RBAC testing.

Secondary brands:
- Mango Engineers: Linux service log triage exercise, only after confirming no overlap with Linux/Docker report guides.
- Groot Software: practical internship project handover checklist with reproducible setup, README, demo data and acceptance evidence; distinguish from PR #50.
- Forsk Technologies: model evaluation report reproducibility checklist, only after comparing PR #55 and #54.
- Talta Software: blocked until the correct repository is identified.

## Image prompts for the separate asset workflow

These are prompts only, not generated/uploaded images. Each image requires exact approved logo asset verification before use. 16:9 landscape, 1200×675 WebP, professional editorial/vector style, no AI human characters, concise readable headline, no fabricated code or claims.

- Jaipur Engineers — filename `data-analytics-project-question-framework-jaipur-2027.webp`; intended path `assets/images/blog-image/data-analytics-project-question-framework-jaipur-2027.webp`; headline “Choose the Right Data Question 2027”; visual: four connected steps labelled Excel, SQL, Python, Power BI around a central business question; orange/charcoal/off-white palette; use the original Jaipur Engineers logo unchanged.
- Groot Academy — filename `mern-data-model-planning-jaipur-2027.webp`; intended path to be confirmed against existing blog image directory; headline “Plan Your MERN Data Model 2027”; visual: clean entity-relationship diagram flowing into a React/API/database architecture; blue/green brand palette; exact original logo only.
- Forsk Coding School — filename `full-stack-request-debugging-jaipur-2027.webp`; intended path to be selected from existing blog asset directory after the dedicated image audit; headline “Trace a Full Stack Request 2027”; visual: browser form → API validation → database → response flow; indigo/yellow palette; exact original logo only.
- Clever Ape Academy — filename `manual-testing-role-matrix-jaipur-2027.webp`; intended path to be confirmed against existing cover directory; headline “Test Every User Role 2027”; visual: permissions matrix with clear pass/fail states and test-case cards; green/white brand palette; exact original logo only.

## Verified output and blockers

- Fresh public course research: complete for four priority sites and relevant course families.
- GitHub PR/branch search: completed for all eight names; Talta unresolved; paginated branch results remain for six repositories.
- Jaipur Engineers registry: fetched from main. Previous run's article is registered, but its image field is empty.
- Previous article live route: web open attempt failed with an internal inaccessible response. This is not proof of a live deployment.
- No new website articles committed in this audit; no new images generated or uploaded; no new live article/image URLs.
- Do not increment the 500-article Jaipur Engineers counter from this audit.
- Image binary workflow blocker: GitHub connector text-file writes cannot upload generated image bytes by themselves. Exact original logo assets and an image-byte upload path must be available before claiming branded images integrated.
- PHP lint / sitemap URL not yet verified in this run.

## Next execution
1. Continue branch pagination and inspect exact files in open PRs to classify existing drafts vs published.
2. Finish duplicate checks in each priority site's actual blog registry.
3. Publish only truly distinct, fully validated articles using each site's native architecture.
4. Coordinate Forsk images with the dedicated image-audit task.
5. Resolve Talta repository identity from a verified installed-repository search.
6. Keep separate counters for main-committed, image-complete, and live-verified articles.
