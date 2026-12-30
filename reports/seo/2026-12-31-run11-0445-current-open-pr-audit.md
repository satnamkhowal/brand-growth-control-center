# Jaipur Course SEO — 2026-12-31 04:45 IST

## Run outcome
No new article or image was committed to a website in this run. Current connected GitHub data shows a substantial, active article and technical backlog. This run refreshed open-PR inventories, checked actual content architecture paths, and refreshed public course evidence. No existing PR was merged or modified.

## Fresh open PR inventory
Queried GitHub REST `pulls?state=open&per_page=100` for each known repository:
- `satnamkhowal/jaipurengineers.com`: 100 returned (API page cap; at least 100 open PRs). Latest examples: #271 indexing/content repair, #270 Django static deployment audit, #269 Excel XLOOKUP reconciliation, #268 React optimistic rollback, #266 ML feature-importance stability, #265 Power Query folder combine, #264 SQL reconciliation exceptions, #263 Python API pagination/retry.
- `satnamkhowal/grootacademy.com`: 100 returned (page cap; at least 100 open PRs). Latest examples: #1039 course/article recovery, #1038 Search Console route recovery, #1035 internship project selection, #1032 robots/sitemap consistency, #1023 Python CSV import checkpoint.
- `satnamkhowal/forskcodingschool.com`: 20 returned. Latest examples: #393 stale course-card image references, #391 portrait QA fixtures, #390 credential fallback removal, #388 city sitemap/canonical audit, #364 Java JDBC transaction/rollback guide, #352 Java lessons and learning sitemap.
- `satnamkhowal/cleverapeacademy.com`: 27 returned. Latest examples: #67 learning-guide recovery, #66 sitemap repair, #65 Playwright visual regression, #62 Playwright accessibility, #61 flaky-test triage, #59 API pagination testing, #58 Google Ads location targeting.
- `satnamkhowal/mangoengineers.com`: 100 returned (page cap; at least 100 open PRs). Latest work includes Docker foundations content and QA (#1126, #1129, #1131), Data Analytics roadmap graphics/review (#1120–#1123), and tutorial-link integrity (#1119).
- `satnamkhowal/grootsoftware.com`: 22 returned. Includes internship and course guides (#56, #55, #50, #49, #48, #47, #46, #45) plus course-link and enquiry fixes.
- `satnamkhowal/forsktechnologies.com`: 19 returned. Includes course-link repairs (#59), Python data science/ML (#55), generative AI (#54), PHP/Django (#53), JPA/Hibernate (#39), and Python stock/returns analytics (#38).
- Talta Software: no repository identity confirmed in this run. Prior control-center audit records a 404 for the assumed `satnamkhowal/taltasoftware.com`; do not create or write to a guessed repo.

Counts are current query results, not exhaustive totals where the 100-result API page cap was reached. All listed PRs remain open as returned; no merge action was taken.

## Content architecture checks
- Jaipur Engineers main: `blogs/custom-posts.php` exists and is the registry. Its fetched contents contain many existing 2027 project guides; current article additions must check both this registry and the 100-result PR backlog for duplicate slug/search intent.
- Groot Academy: recursive tree shows `academy/articles.php`, `academy/interview-data/`, and `.github/workflows/blog-factory-qa.yml`. A `blogs/custom-posts.php` path does not exist at the root; do not apply Jaipur Engineers' PHP format to Groot.
- Clever Ape Academy: recursive tree did not show `blogs/custom-posts.php` or a `blogs/articles/` directory. It has a large `assets/blog-covers/` collection and existing learning-guide/SEO work. Determine the live content registry/template before creating an article.
- Forsk Coding School: recursive tree shows existing blog-cover assets and `REFERENCE-blog-details.php`; the article registration/render path needs to be inspected before writing.
- Mango Engineers, Groot Software and Forsk Technologies: existing open PRs include substantial content, asset and link work. Reconcile their existing article branches before adding overlapping topics.

## Fresh public course research
Search performed on 2026-12-31:
- Groot Academy MERN Stack course: https://grootacademy.com/courses/mern-stack-course-jaipur/ — seven modules; JavaScript/TypeScript, React, Redux, Node.js, Express, MongoDB/Mongoose and integrated deployment. Course page lists Mansarovar, Jaipur and asks learners to confirm current batch details.
- Forsk Coding School Full Stack course: https://forskcodingschool.com/full-stack-development-course-jaipur — HTML/CSS, JavaScript, React, Node.js, APIs, SQL/MongoDB, Git/GitHub and deployment. Current course page says online forms are temporarily unavailable and directs learners to contact the team.
- Forsk Coding School course catalogue: https://forskcodingschool.com/courses — lists 103 learning options and individual course information; fees vary and some are on request. Do not generalize a course's price across providers.
- Forsk Coding School official location: https://forskcodingschool.com/about — F1, Forsk Coding School, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019.
- Jaipur Engineers Java Full Stack: https://jaipurengineers.com/java-full-stack-course-jaipur — Core Java, Spring Boot, REST APIs, Hibernate and MySQL; course page lists Mansarovar, Jaipur.
- Jaipur Engineers Data Analytics: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Power BI, Python and data visualization.
- Clever Ape Academy Software Testing: https://cleverapeacademy.com/courses/software-testing-course-jaipur — foundations, test cases, defect lifecycle, manual testing, automation concepts, API/web testing and reporting.
- Clever Ape Academy course catalogue: https://cleverapeacademy.com/courses — includes Automation Testing, Java Testing, Manual Testing, Playwright, Selenium, Software Testing and API Testing.

## Image workflow
No image binary was generated or uploaded. Clever Ape's existing asset tree contains `assets/blog-covers/`; this is a confirmed existing image directory, but original logo and specific image composition still need validation. The exact blog asset directory and logo for each other brand were not verified in this run. Do not claim image completion or provide guessed image URLs.

## Publishing decision
No site article was added. The current PR backlog and differing content architectures make a safe, non-duplicative commit impossible without first reconciling the latest article branches and identifying the exact registry/render contract for each brand. Existing branches/PRs were left untouched. Do not count any drafts or PR-only content toward the Jaipur Engineers 500-publication goal.

## This run's verified counts
- New website articles committed: 0.
- New image assets committed: 0.
- New live article URLs verified: 0.
- Open PR results: Jaipur Engineers 100 (page cap), Groot Academy 100 (page cap), Forsk Coding School 20, Clever Ape Academy 27, Mango Engineers 100 (page cap), Groot Software 22, Forsk Technologies 19.
- Talta Software: repository unresolved.
- Next work: paginate the 100-result repositories; inspect latest PR diffs and branch heads for duplicates; resolve registry/render architecture per site; then publish a non-overlapping batch with image assets and run validation.
