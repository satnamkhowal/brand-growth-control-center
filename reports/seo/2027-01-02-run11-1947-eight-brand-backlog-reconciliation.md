# Jaipur Course SEO — 2027-01-02 19:47 IST run audit

## Execution outcome
- New articles created in this run: **0**.
- New article PRs created: **0**.
- New main-branch article commits: **0**.
- New live article URLs verified: **0**.
- New live image assets verified: **0**.
- Do not increment the Jaipur Engineers 500-article published counter from this run.
- Reason: current repositories already contain a large, overlapping open-PR and 2027-branch backlog. Adding another batch before reconciling those drafts risks duplicate intent and compounding release blockers. This run records the verified current state and next safe work queue rather than misreporting drafts as publications.

## Fresh public course evidence checked 2027-01-02
- Jaipur Engineers public course directory: https://jaipurengineers.com/courses — currently advertises 84 courses, including Java Full Stack, Full Stack, Python, Python Full Stack, Data Science, AI, Data Analytics, Power BI, ASP.NET Full Stack, Docker and Digital Marketing.
- Jaipur Engineers brochure directory: https://jaipurengineers.com/assets/brochures/course-catalog/ — 110 brochures; confirms Java, MERN/Node, Python Full Stack, .NET, React, SQL, Data Analytics, AI/ML and Power BI.
- Groot Academy Java Full Stack: https://grootacademy.com/courses/java-full-stack-development-jaipur/ — React, Core/Advanced Java, JDBC, Servlets/JSP, Spring Boot, Hibernate, MySQL, REST APIs and Maven/Git.
- Groot Academy Power BI: https://grootacademy.com/courses/power-bi-course-jaipur/ — 15 modules and 7 projects.
- Forsk Coding School course directory: https://forskcodingschool.com/courses — 103 learning options including Python, Java, MERN, AI/ML and digital marketing.
- Forsk Data Analytics: https://forskcodingschool.com/data-analytics-course-jaipur — Excel, SQL, Python, Power BI; published contact details and Jaipur branch attribution.
- Clever Ape Selenium: https://cleverapeacademy.com/courses/selenium-course-jaipur — testing foundations, test cases, defect lifecycle, manual and automation testing, API/web testing and reporting.
- Mango Engineers directory: https://mangoengineers.com/courses.html — Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI and AWS Cloud.

## Verified GitHub open PR snapshot
Search: `is:open`, sorted by updated time, up to 30 results per repository. This is a bounded snapshot, not a complete all-time PR inventory.

### Jaipur Engineers — 30 results returned
Relevant SEO/content PRs:
- #280 ASP.NET Core API versioning 2027 — https://github.com/satnamkhowal/jaipurengineers.com/pull/280
- #279 BCom data analytics heredoc fix — https://github.com/satnamkhowal/jaipurengineers.com/pull/279
- #278 Power BI incremental refresh validation — https://github.com/satnamkhowal/jaipurengineers.com/pull/278
- #277 Django ORM query optimization — https://github.com/satnamkhowal/jaipurengineers.com/pull/277
- #276 Spring Boot webhook idempotency — https://github.com/satnamkhowal/jaipurengineers.com/pull/276
- #275 Python pandas data-quality validation — https://github.com/satnamkhowal/jaipurengineers.com/pull/275
- #273 Django multi-step form validation — https://github.com/satnamkhowal/jaipurengineers.com/pull/273
- #271 replace 90 generic entries with practical study exercises — https://github.com/satnamkhowal/jaipurengineers.com/pull/271
- #270 Django static-files deployment audit; #269 Excel XLOOKUP reconciliation; #268 React optimistic rollback; #266 ML feature-importance stability; #265 Power Query folder combine; #264 SQL reconciliation; #263 Python API pagination; #262 timezone event dedup; #261 log redaction; #260 CSV schema drift; #259 metric dictionary; #257 post-BA analytics; #255 DAX debugging; #253 Java migrations; #252 React dependent dropdown; #251 Python after BCA; #249 UTM attribution.

The current main registry `blogs/custom-posts.php` was fetched. Blob SHA: `511df3f7243a5205b10a645a454f23cacd694f25`. It contains 174 slug entries by a simple literal `'slug'=>` count; **174 is not a verified count of new 2027 articles or published additions toward the 500 target**. Several entries have blank image fields. Registry must be reconciled against actual article files, publication dates, canonical/indexability and main-branch history before a cumulative count is certified.

### Groot Academy — 30 results returned
- #1041 Power BI DAX filter-context guide (draft) — https://github.com/satnamkhowal/grootacademy.com/pull/1041
- #1039 recover hidden course content and 26 historical articles — https://github.com/satnamkhowal/grootacademy.com/pull/1039
- #1038 recover 471 verified Search Console routes — https://github.com/satnamkhowal/grootacademy.com/pull/1038
- #1035 internship project selection guide (draft) — https://github.com/satnamkhowal/grootacademy.com/pull/1035
- #1029 PHP parse error in academy course registry — https://github.com/satnamkhowal/grootacademy.com/pull/1029
- #1028 PHP parse error in pages.php — https://github.com/satnamkhowal/grootacademy.com/pull/1028
- #1023 Python CSV import checkpoint; #1013 Java roadmap retrospective; #978 top full-stack institutes (draft); #976 staged full-stack batch (draft); #989 accessible form-error draft; #988 C programming lab roadmap draft.
- Attempt to fetch `blogs/custom-posts.php` on main returned 404; registry path/architecture not yet identified. Do not assume Jaipur's PHP registry convention applies.

### Forsk Coding School — 23 results returned
- #401 service-area reconciliation (replaces #400) — https://github.com/satnamkhowal/forskcodingschool.com/pull/401
- #396 separate general and seasonal internship intent — https://github.com/satnamkhowal/forskcodingschool.com/pull/396
- #393 repair stale course-card images — https://github.com/satnamkhowal/forskcodingschool.com/pull/393
- #390 credential fallback remediation — https://github.com/satnamkhowal/forskcodingschool.com/pull/390
- #376 centralize DB/SMTP/notification settings — https://github.com/satnamkhowal/forskcodingschool.com/pull/376
- #364 Java JDBC transaction/rollback (draft) — https://github.com/satnamkhowal/forskcodingschool.com/pull/364
- #348 AWS IAM least privilege; #347 Java collections duplicate detection (draft); #346 Figma tokens; #339 React form validation; #338 Power BI month-end reconciliation; #352 Java lessons.
- Forsk image audit #393 must be coordinated before any overlapping image-directory writes.
- Attempt to fetch `blogs/custom-posts.php` on main returned 404; identify actual blog registry before authoring/index changes.

### Clever Ape Academy — 27 results returned
- #70 Selenium explicit waits 2027 — https://github.com/satnamkhowal/cleverapeacademy.com/pull/70
- #65 Playwright visual regression; #62 Playwright accessibility; #61 flaky-test triage; #59 API pagination testing.
- #58 Google Ads location targeting; #57 digital marketing modules; #56 local SEO citation consistency; #55 offline conversion readiness; #54 search-term clustering; #53 lead-event deduplication.
- Main blog data file `blogs/_blog-data.php` fetched successfully (blob SHA `e68eee674d5fc6c3eaee2301f27bd9efc13710c3`, 45,752 bytes). Existing #70 is already open, so do not duplicate Selenium explicit-wait intent.

### Mango Engineers — 30 results returned
- #1163 FAQ/enrolment graphics QA; #1162 independent graphics QA; #1161 responsive graphics restack; #1160 FAQ/enrolment guide restack; #1159 C++ route verifier; #1158 privacy source audit; #1157 Cloud & DevOps internal-link audit; #1156 graphics dependency review; #1154 responsive course-enrolment decision map; #1153 FAQ/enrolment placeholders.
- Current backlog is dependency-heavy (MG-02 → MG-03 → MG-05 → MG-06). Avoid overlapping edits until restack/QA chain is reconciled.
- Course catalogue supports programming, Full Stack/MERN, Data Analytics, Power BI, Data Science, ML, AI, GenAI, cloud and DevOps.

### Groot Software — 22 results returned
- Open work includes consolidating obsolete training tags, internship enquiry response clarification, academy course/internship pathways, broken Academy links, Linux/Docker handover guides, Advanced Excel/Power BI, SQL/testing and Python internship guides.
- Preserve distinction between Groot Software and Groot Academy; avoid copying Academy course content into Software brand pages.

### Forsk Technologies — 19 results returned
- Open work includes repair of training links in 27 course guides, Python/Data Science/ML, GenAI, PHP/Django, JPA/Hibernate, Figma/UI/UX, JavaScript/React, DevOps/SQL and Docker/Linux guides.
- Separate technical consulting/technology-services intent from Forsk Coding School's training-institute intent.

### Talta Software
- Repository-scoped GitHub PR search returned HTTP 422 validation error for `satnamkhowal/taltasoftware.com`.
- Repository search for `taltasoftware` returned no matching repository. No repository or URL should be invented. Needs a confirmed repository name/access grant.

## 2027 branch search
Branch search was run for the four priority repositories and the other accessible brands. Results show a sizeable existing 2027 branch inventory:
- Jaipur Engineers first 50 results included branches for Data Analytics after BA/BCA/BCom/BSc, Java Spring Boot, MERN, Python, Power BI, SQL, React, Docker, C# and ASP.NET; a second page added more Python/SQL/React topics. Search returned a further cursor, so branch enumeration is not complete.
- Groot Academy returned 11 2027-named branches: Java/Spring compatibility, top institutes, internship project selection, Python CSV checkpoint, Power BI DAX and release/roadmap work.
- Forsk Coding School returned 18 2027-named branches: Java JDBC, AWS IAM, Java collections, Figma, React forms, Power BI reconciliation and Python API tests.
- Clever Ape Academy returned 10 2027-named branches: Selenium, Playwright, API pagination, Google Ads and local SEO.
- Mango Engineers returned 26 branches in first page, including MG-02/03/05/06 dependency chain and Cloud/DevOps internal-link audit.
- Groot Software returned one 2027 branch.
- Forsk Technologies returned no 2027-matching branch in this search.
Branch results are search matches, not exhaustive repository branch totals.

## Immediate work queue
1. Jaipur Engineers: reconcile existing PRs #275–#280 and #271 against the 174-entry registry and actual article files; verify PHP lint, canonical, sitemap, image binary, alt text and deployment. Do not create overlapping articles for existing branch topics (Power BI incremental refresh, Django ORM, ASP.NET API versioning, Java webhook, Python data quality).
2. Groot Academy: identify actual blog registry and resolve PHP parse-error/recovery dependencies (#1028–#1031, #1038–#1039) before another large blog batch. Review #1041 and #1035 as drafts.
3. Forsk: resolve security PR #390/#376 and coordinate asset audit #393 before image writes; then validate #364/#348/#347 and actual blog architecture.
4. Clever Ape: complete #70's section-link/render QA and actual image workflow; avoid duplicate Selenium article.
5. Mango: complete the MG-02 → MG-03 → MG-05 → MG-06 restack/QA chain before adding overlapping graphics or FAQ edits.
6. Groot Software and Forsk Technologies: reconcile their existing course-guide PRs and source URLs; keep brand intent distinct.
7. Talta: identify correct repository/access.
8. Only count an article toward Jaipur Engineers' 500 after it is a substantive, non-template article merged to main, indexed/canonicalized and live-verified. Keep live image verification separate.

## Image workflow gate
No new hero images were generated or uploaded in this run. For every new published article, use an original topic-matched 16:9 image, optimized WebP, headline 3–7 words, exact unmodified brand logo as a real asset, no AI people, accurate alt text and verified direct live image URL. Current exact image workflow directory/logo path was not established for all four priority repositories. Do not substitute prompts or visual mockups for uploaded images.

## Run conclusion
This run completed fresh public course research and connected GitHub PR/branch/registry checks. It did **not** create articles, images or new publications. The 40-article hourly target remains 0/40 for this run; cumulative verified Jaipur Engineers publication count is unchanged and not certified by the 174 registry-entry count. Next run should resume the existing PR backlog rather than duplicate it.
