# Jaipur Course SEO — Run 11 execution and backlog reconciliation

**Execution date:** 2026-12-30  
**Research performed:** fresh public web search and connected GitHub API reads  
**Status:** backlog and course facts refreshed; no new article was published in this run.

## Verified public course facts and content sources

- Jaipur Engineers publishes a course directory with Diploma in Data Science & AI, Diploma in Digital Marketing, Diploma in Full Stack Development, Diploma in Java Programming, Diploma in Python Programming, Data Analytics, Docker, ASP.NET Full Stack, Power BI and other paths. Its current Data Analytics page names Excel, SQL, Power BI, Python and data visualization. Sources: https://jaipurengineers.com/courses and https://jaipurengineers.com/data-analytics-course-jaipur
- Groot Academy's current MERN page describes seven modules, two projects, JavaScript/TypeScript foundations, React, Redux, Node.js, Express, MongoDB/Mongoose and integrated deployment. It lists the Mansarovar address as 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur, Rajasthan 302020 and asks users to confirm current fees and batches. Sources: https://grootacademy.com/courses/mern-stack-course-jaipur/ and https://grootacademy.com/courses/
- Forsk Coding School's current course catalogue lists 103 learning options, including Python, Java, Full Stack, MERN, React, Node, Spring Boot, Data Analytics, Data Science, AI, cloud and internships. The current branch page gives F1, Forsk Coding School, New Sanganer Rd, F Block, Shyam Nagar, Jaipur, Rajasthan 302019. Sources: https://forskcodingschool.com/courses and https://forskcodingschool.com/branches/
- Clever Ape Academy currently publishes Software Testing and Playwright course pages with a staged learning path from testing foundations through manual and automation concepts. Sources: https://cleverapeacademy.com/courses/software-testing-course-jaipur and https://cleverapeacademy.com/courses/playwright-course-jaipur
- Mango Engineers' current catalogue lists Full Stack, Python, Java, Data Science, MERN, Data Analytics, Artificial Intelligence, AWS Cloud and related paths. Source: https://mangoengineers.com/courses.html
- Forsk Technologies' public LinkedIn company page describes IT training in Python, Java, web, Data Science and AI, plus project experience and internship opportunities. This is not a substitute for a verified current course catalogue. Source: https://in.linkedin.com/company/forsktechnologies

## Jaipur Engineers architecture and open work

- Confirmed default branch: `main`.
- Confirmed article architecture: `blogs/articles/*.php`, with `blogs/custom-posts.php` as the custom-post registry and `blogs/index.php` / `blogs/post.php` as the blog surfaces.
- Confirmed blog image directory: `assets/images/blog-image/`; prompt files are stored under `assets/images/blog-image/prompts/`.
- Confirmed registry blob SHA read during this run: `13b44bce78acb0c2ec5ebdc205c67388e7c83f89`. Do not interpret the raw top-level array count as a verified count of live unique articles.
- PR #271, branch `seo/public-indexing-20261230`, is still open. Its description says 90 generic entries are being replaced by practical exercises and canonical URLs. Review actual article quality and publication guard before merge; do not count those entries as new substantive publications.
- PR #270, branch `seo/python-django-static-files-deployment-audit-jaipur-2027-run15`, contains a 49-line PHP article and a Markdown image prompt. The article covers production settings, static/media separation, STATIC_ROOT, collectstatic, browser verification, caching and rollback. The PR file list returned in this run showed those two additions; the prompt explicitly says not to reference the WebP in the registry until the binary exists.
- The latest open-PR API page returned 100 Jaipur Engineers PRs (page cap, not an exact total). Newer relevant titles include #269 Excel XLOOKUP invoice reconciliation, #268 React optimistic UI rollback, #266 ML feature-importance stability, #265 Power Query folder combine, #264 SQL reconciliation exception report, #263 Python API pagination/retry, #262 timezone-aware event deduplication, #261 structured log redaction, #260 CSV schema drift, #259 Data Analytics metric dictionary and #258 Java Spring Boot correlation IDs.

## Connected GitHub open PR snapshots

Counts below are the number returned by the first `per_page=100` API page, not exact totals where the page is full.

| Repository | Returned open PRs | Relevant current work |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 100 (page cap) | #271 generic-entry reconciliation; #270 Django static-file guide; #269 XLOOKUP; #268 React optimistic rollback; #266 ML feature-importance |
| satnamkhowal/grootacademy.com | 100 (page cap) | #1035 internship project-selection draft; #1032 robots/sitemap sync; #1031–#1028 PHP course-registry syntax repairs; #1023 Python CSV checkpoint guide |
| satnamkhowal/forskcodingschool.com | 17 | #388 city sitemap/canonical mapping; #386/#385 route regression; #364 JDBC transaction guide draft; #352 eight Java lessons |
| satnamkhowal/cleverapeacademy.com | 27 | #67 public learning guide/canonical; #66 sitemap redirect cleanup; #65 Playwright visual regression; #62 Playwright accessibility; #61 flaky-test triage |
| satnamkhowal/mangoengineers.com | 100 (page cap) | #1123 Data Analytics graphic release review; #1122 independent SVG QA; #1121 graphics; #1120 content restack; #1119 internal-link canonical audit; #1118 C/C++ mapping; #1116 Linux graphic review |
| satnamkhowal/grootsoftware.com | 22 | #61 obsolete local tags; #59 internship enquiry acknowledgement; #57 Academy links/full-stack destinations; #56 internship pathways |
| satnamkhowal/forsktechnologies.com | 19 | #59 repair training links in 27 course guides; #55 Python/Data Science/ML guides; #54 generative AI guides; #53 PHP/Django guides; #39 JPA/Hibernate guides |

The Forsk Coding School image/course work and Mango's Data Analytics graphics have active multi-stage content/graphics/QA/review PR chains. Avoid editing those same assets until the current chain and exact main head are reconciled.

## Talta Software repository identity

No Talta repository was verified in this run. Do not guess a repository slug or push content until the canonical GitHub repository is identified.

## Next non-duplicate article batches

Prioritise specific, useful search intents rather than another generic “best institute” list:

1. **Jaipur Engineers:** Full Stack course path selection (broad Node.js vs Java Full Stack); Data Analytics project workflow from Excel/SQL to Power BI; Python data cleaning and reproducible analysis; AI model evaluation and leakage-safe validation; Java Spring Boot API testing; internship portfolio evidence and mentor-review checklist. Every new title must include 2027. Check current registry and open PR branches before selecting exact angles.
2. **Groot Academy:** explain MERN vs broader Full Stack using its actual seven-module MERN syllabus and distinct course destinations; project scope for React/Express/MongoDB; JavaScript/TypeScript foundations before React; portfolio deployment and API/database integration.
3. **Forsk Coding School:** Java Spring Boot/Hibernate progression, React + Node Full Stack architecture, course-choice guidance across its 103-option catalogue, and internship project evidence. Use Shyam Nagar location only where local intent is relevant; confirm changing fees/batches with admissions.
4. **Clever Ape Academy:** Playwright locator strategy, reliable waits, trace-based debugging, keyboard accessibility and flaky-test diagnosis; link to its Software Testing and Playwright pages.
5. **Mango Engineers:** distinct course-specific guides using the live catalogue; avoid duplicating the active Data Analytics and Linux content/graphics chains.
6. **Groot Software / Forsk Technologies:** use verified actual service/course pages and distinguish the software-services/internship intent from academy course intent.
7. **Talta Software:** repository identity and current site course catalogue remain prerequisite.

## Image workflow notes

For every new hero, create a unique topic-matched 16:9 WebP with a short readable topic headline (3–7 words, include 2027 when relevant), no AI people, no generic stock laptop, and the exact unchanged original logo. The PR #270 prompt is a good structural example: filename, exact target path, composition, headline, logo constraints, exclusions, alt text and an explicit “do not register until binary is committed” gate. Markdown prompts are not image binaries and must not be reported as published assets.

## This run's verified delivery

- New substantive articles committed to brand sites: **0**
- New article/image binaries committed: **0**
- New live article URLs verified: **0**
- New brand-site publication commits: **0**
- New control-center report commit: this report was committed and read back successfully.

Do not count drafts, open PRs, prompt files, template seeds or unverified deployment URLs toward the Jaipur Engineers 500-new-article target. Maintain per-brand cumulative counts based only on validated main-branch articles with live verification where available.
