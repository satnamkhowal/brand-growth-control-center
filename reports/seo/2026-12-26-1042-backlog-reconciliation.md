# Jaipur Course SEO — execution audit, 26 December 2026, 10:42 IST

## Result this run

No new production article was committed in this pass. This was a duplicate-avoidance and backlog-reconciliation run: the four priority repositories already contain active 2027 SEO PRs/branches for the next obvious course topics, and the connected search results are capped/paginated. Publishing a parallel article without resolving those branch owners would risk duplicate URLs, conflicting registry edits or duplicate keyword intent.

## Fresh public course verification

- Jaipur Engineers catalogue: https://jaipurengineers.com/courses — current catalogue includes Java Full Stack, Full Stack Developer, Python, Python Full Stack, Data Science, Artificial Intelligence, Cloud, Cyber Security, Data Analytics and Digital Marketing. Data Analytics: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Power BI, Python and visualization.
- Groot Academy Java: https://grootacademy.com/courses/java-programming-course-jaipur/ — six modules/two projects; Java foundations, Servlets/JSP, JDBC, Spring Boot, JPA and application quality.
- Groot Academy Python: https://grootacademy.com/courses/python-programming-course-jaipur/ — six modules/two projects; programming foundations, collections, functions, OOP, files, debugging and practical applications.
- Groot Academy MERN: https://www.grootacademy.com/courses/mern-stack-course-jaipur/ — seven modules/two projects, React, Redux, Node, Express, MongoDB/Mongoose and integrated deployment.
- Forsk Coding School: https://forskcodingschool.com/courses — catalogue currently states 103 learning options and lists Core Java, Java Full Stack, React, Node, Python, Data Analytics, AI/ML, internships and diplomas. Some fees are marked Fees on Request; do not infer fees or batch dates.
- Forsk verified location: https://forskcodingschool.com/about — F1, Forsk Coding School, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019.
- Clever Ape catalogue: https://cleverapeacademy.com/courses — Software Testing track includes Automation Testing, Java Testing, Manual Testing and Playwright.
- Clever Ape Playwright: https://cleverapeacademy.com/courses/playwright-course-jaipur — eight-stage roadmap from foundations and test scenarios through API/web testing, reporting and a project.
- Clever Ape Google Ads: https://cleverapeacademy.com/courses/google-ads-course-jaipur — six-week beginner-to-intermediate outline covering PPC, campaign goals, intent/match types, conversion measurement and optimization.

## Connected GitHub queue snapshot

Open PR search returned these bounded counts:
- Jaipur Engineers: 100 returned (cap reached; not exhaustive).
- Groot Academy: 100 returned (cap reached; not exhaustive).
- Forsk Coding School: 3 returned.
- Clever Ape Academy: 26 returned.
- Mango Engineers: 100 returned (cap reached; not exhaustive).
- Groot Software: 20 returned.
- Forsk Technologies: 14 returned in the earlier bounded snapshot.
- Talta Software: no canonical repository identified.

Current priority PR examples:
- Jaipur Engineers: #236 Python timezone, #235 pytest fixtures, #231 incremental ETL, #229 Power BI RLS, #228 Spring transactional outbox, #227 SQL query plan, #226 Power BI cohort funnel, #225 Data Analytics after BCA, #224 Python retry/backoff, #222 Excel reconciliation, #221 Java idempotency, #217 ML evaluation, #214 pandas missing data, #213 Power Query cleaning, #211 JPA inventory API, #210 Spring integration tests, #209 approval workflow, #208 pipeline reproducibility, #202 Python API contract testing, #200 React search race conditions, #199 MERN cursor pagination, #198 Analytics after B.Com, #197 inventory reservation, #195 cybersecurity timeline and #188 Django job retries.
- Forsk Coding School: #343 internship fallback self-link detection, #339 React form validation/API errors, #338 Power BI month-end reconciliation.
- Clever Ape Academy: #65 Playwright visual regression, #62 Playwright accessibility, #61 flaky-test triage, #59 API pagination, #58 Google Ads location targeting, #57 Digital Marketing module descriptions, #56 local citation consistency, #55 offline conversion readiness and #54 search-term intent clusters.

2027 branch search:
- Jaipur Engineers: at least 44 matching branch names in first page; cursor NDQ means more pages remain. Current branches include Java/Spring, MERN, Power BI, Python, SQL, Docker, React Native and data-science project topics.
- Groot Academy: 9 matching branch names in first page; cursor OQ means more pages remain.
- Forsk Coding School: 14 matching branch names in first page; cursor MTQ means more pages remain. Includes Java Spring Boot RBAC, Power BI reconciliation, Python JSON API contract testing and React form validation.
- Clever Ape Academy: 9 matching branch names in first page; cursor OQ means more pages remain. Includes Playwright accessibility/visual regression, API pagination, Google Ads conversion readiness, search intent and local citations.

Do not duplicate a topic already represented by an open PR/branch. Review stacked PR bases, CI, content diffs and registry conflicts before merging. The Forsk Java RBAC branch must remain distinct from the already committed Jaipur Engineers RBAC article.

## Workflow controls

Groot Academy contains a blog-factory pilot with explicit task scoping. R1 instructions require inspection of master handoff, current state, backlog, decisions, registry, sitemap and queue, and only processing queue items explicitly marked APPROVED_FOR_PUBLISH_PR. Do not bypass that approval state or write a speculative batch into the production blog tree. Isolate article work from active shared theme/course migration files.

## Talta

A fresh GitHub repository search for Talta Software returned no repository. The canonical lock registry also has no Talta entry. No writes were attempted.

## Current run accounting

- New articles committed to main this run: 0.
- New image binaries committed: 0.
- New image prompts committed: 0.
- New live-verified article URLs: 0.
- New main commits for the four priority sites: 0.
- The previous Jaipur Engineers RBAC article remains a prior-run source commit, not a production-live-verified publication.
- Jaipur Engineers cumulative count toward 500 remains unverified; do not infer from open PRs or draft articles.
- Four-site 40-article target: 0/40 this run; carry the full shortfall forward.

## Next safe execution steps

1. Exhaust branch-search cursors for each priority repository and inspect the full blog-factory queue/handoff before selecting topics.
2. Review each site's exact blog registry, article renderer, sitemap generation and current main HEAD once before writing.
3. Prioritize reviewing existing substantive course articles only after exact-head, duplicate, CI and editorial checks; do not merge drafts or stacked PRs blindly.
4. After the current Forsk image audit and Clever Ape/Groot Academy queue ownership is clear, batch distinct approved topics and write brand-specific original content.
5. Locate exact original logo files before generating image binaries. A Markdown prompt is not an image asset.
6. Resolve Talta's canonical GitHub repository identity before making any change.
7. Verify production article and image URLs separately from GitHub commits; only live HTTP/render-confirmed pages count as published.