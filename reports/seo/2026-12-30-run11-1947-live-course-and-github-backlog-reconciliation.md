# Jaipur Course SEO — 30 Dec 2026, 19:47 IST

## Run result

Fresh public web research and connected GitHub lookups were completed on this run. No new course article was committed to a brand website in this run. The existing image workflow and publication validation requirements were not satisfied for a new candidate, so no draft or image prompt is counted as published.

## Freshly verified course and local facts

- Jaipur Engineers course catalogue lists Data Analytics, Power BI, Java, Python, Data Science/AI, Full Stack, Docker and related paths: https://jaipurengineers.com/courses
- Jaipur Engineers Data Analytics page describes Excel, SQL, Power BI, Python and data visualisation, with a sequence from framing a question through preparation, segment comparison and reporting: https://jaipurengineers.com/data-analytics-course-jaipur
- Jaipur Engineers current contact page lists 122/228, Indra Path, Sector 12, Mansarovar, Jaipur, Rajasthan 302020: https://jaipurengineers.com/contact-us
- Jaipur Engineers Java Full Stack course page describes Core Java, Spring Boot, REST APIs, Hibernate and MySQL: https://jaipurengineers.com/java-full-stack-course-jaipur
- Groot Academy current programming catalogue lists Python, Java, C++ and DSA and gives its Mansarovar address: https://grootacademy.com/courses/coding/
- Groot Academy MERN course explains MongoDB, Express, React and Node.js and distinguishes MERN from broader full-stack training: https://www.grootacademy.com/courses/mern-stack-course-jaipur/
- Forsk Coding School current catalogue lists Java Full Stack, React, Node, Core/Advanced Java, JDBC, Spring Boot, Hibernate and related paths: https://forskcodingschool.com/courses
- Forsk Spring Boot course describes practical lessons, projects and assessments: https://forskcodingschool.com/spring-boot-course-jaipur.php
- Mango Engineers catalogue lists Full Stack, Python, Java, Data Science, MERN, Data Analytics, AI and AWS: https://mangoengineers.com/courses.html
- Groot Software internship directory shows 77 course-aligned pathways but explicitly says availability, eligibility and project scope are confirmed individually: https://grootsoftware.com/internship-registration-form/

## Connected GitHub inventory

Repositories successfully queried:
- satnamkhowal/jaipurengineers.com
- satnamkhowal/grootacademy.com
- satnamkhowal/forskcodingschool.com
- satnamkhowal/cleverapeacademy.com
- satnamkhowal/mangoengineers.com
- satnamkhowal/grootsoftware.com
- satnamkhowal/forsktechnologies.com

Talta repository check remains unresolved: satnamkhowal/taltasoftware.com was not verified. Do not substitute a similarly named repository without confirmation.

### Open pull requests — page results

- Jaipur Engineers: 100 on page 1 and 45 on page 2 (145 returned).
- Groot Academy: 100 on page 1 and 100 on page 2; at least 200, further pagination required.
- Forsk Coding School: 16 total returned (page 1); page 2 empty.
- Clever Ape Academy: 27 total returned (page 1); page 2 empty.
- Mango Engineers: 100 on page 1 and 100 on page 2; at least 200, further pagination required.
- Groot Software: 22 total returned (page 1); page 2 empty.
- Forsk Technologies: 19 total returned (page 1); page 2 empty.

The 100-item pages are caps, not repository totals.

### High-priority open PRs seen

- Jaipur Engineers #271: 90 generic blog-entry replacements and sitemap additions; #270 Django static-file guide; #269 Excel XLOOKUP reconciliation; #268 React optimistic rollback; #266 ML feature-importance stability; #265 Power Query folder combine; #264 SQL reconciliation; #263–261 Python API pagination, timezone deduplication and log redaction.
- Groot Academy #1035 internship selection guide; #1032 robots/sitemap consistency; #1031/#1030/#1029/#1028 course-registry PHP fixes; #1023 Python CSV import checkpoint.
- Forsk Coding School #386/#385 regional route regressions, #382 coordination snapshot validator, #381/#380 route audits, #376 integration config/security, #368 credential cleanup draft, #364 JDBC transaction guide draft, #352 Java learning pilot, #348 AWS IAM guide.
- Clever Ape Academy #67 learning guide/canonical recovery; #66 sitemap repair; #65 Playwright visual regression; #62 accessibility; #61 flaky-test triage; #59 API pagination testing; #58 Google Ads location targeting.
- Mango Engineers #1119 internal-link audit; #1118 C/C++ course mapping; #1116/#1114 Linux graphics QA; #1113 image integration; #1112 Linux content; #1111 DevOps live/repository gap; #1107 course guidance.
- Groot Software #61 legacy training tags; #59 internship enquiry wording; #58 privacy-safe AI URLs; #57 Academy link handoffs; #56/#55 internship pathway work; #50 Linux/Docker; #49 Excel/Power BI.
- Forsk Technologies #59 course-guide links; #55 Python/data science/ML; #54 generative AI; #53 PHP/Django; #39 JPA/Hibernate.

### Branch inventory pagination

The first and second branch pages were queried for all seven accessible repositories. Several repositories still have additional branch pages:
- Jaipur Engineers: at least 200 branches returned across first two pages.
- Groot Academy: at least 200.
- Forsk Coding School: at least 200.
- Clever Ape Academy: 70 across first page (70) and empty second page.
- Mango Engineers: at least 200.
- Groot Software: 67.
- Forsk Technologies: 69.

Visible 2027 branch names include Jaipur Engineers Java REST idempotency, Java JPA inventory, ASP.NET inventory API, C# LINQ reporting, Data Analytics degree-path guides, Docker provenance and Power Query folder-combine work; Groot Academy Java/Spring compatibility; Forsk JDBC transaction rollback and one 2027 news-factory branch; Clever Ape API pagination, Google Ads and Playwright/testing guides. Branches may be content, QA, graphics, news or operational work, not all article candidates.

## Jaipur Engineers main-branch content audit

- Current `blogs/custom-posts.php` blob SHA: `13b44bce78acb0c2ec5ebdc205c67388e7c83f89`.
- Repository tree contains 150 PHP files under `blogs/articles/`.
- Repository tree contains 718 image files under `assets/images/blog-image/` (including card variants and both JPG/WebP copies).
- The registry contains many inline entries; a simple indentation regex matched 229 array-like declarations and is not accepted as a verified count of independent articles.
- The previous Power BI DAX reconciliation article has its PHP source and registry entry on main, but its image fields are blank in the prior run report. It is not image-complete or production-verified.
- The current PR #271 proposes 90 generic topic exercises and adds sitemap URLs in `/blogs/post?slug=...` form. Its own description asks for content review and PHP checks before publishing. This needs canonical/indexability review before merge; query-string sitemap entries should not be accepted as clean canonical URLs without checking the site's router and canonical output.

## Image workflow

The Jaipur Engineers tree already has a large `assets/images/blog-image/` collection. The exact original brand logo still needs visual verification against the user-supplied reference. No image binary was created or uploaded in this run. Do not use a search thumbnail or a guessed logo as a branded featured image.

## Delivery scorecard

- New substantive articles committed to brand repositories: 0
- New brand registry entries: 0
- New branded image binaries: 0
- New production article URLs verified: 0
- Fresh official course pages researched: 10
- Connected repositories queried: 7
- Control-center report: this file

## Next execution priorities

1. Review PR #271's 90-entry content and query-string sitemap implications before merging.
2. Reconcile article files, registry entries, images and live URLs before counting the Jaipur Engineers 500 target.
3. Finish remaining branch/PR pagination for large repositories.
4. Select only unique, high-intent topics not already represented by open branches or articles.
5. Continue batch work for Jaipur Engineers, Groot Academy, Forsk Coding School and Clever Ape Academy; do not claim the 10-per-brand target unless completed.
6. Preserve Mango Engineers image QA and link-audit work; continue Groot Software and Forsk Technologies course backlog.
7. Resolve Talta's canonical repository before modifying it.

