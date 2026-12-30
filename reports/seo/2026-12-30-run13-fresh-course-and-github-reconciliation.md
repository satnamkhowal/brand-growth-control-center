# Jaipur Course SEO — Run 13 fresh execution audit

**Checked:** 30 December 2026, 12:45–12:52 IST  
**Scope:** eight requested brands; public course research, canonical repo lock, main-branch registry, open PR state and logo/image folder discovery.

## Outcome

No article or image was published in this run. The current Jaipur Engineers registry was read from main and contains **76 unique slug entries** (no duplicate slugs). The active Django static-files PR #270 is a draft, not a main-branch publication. It changes three files: the article PHP, custom-post registry, and a Markdown image brief; its own PR description says the image binary is not referenced pending original-logo verification and WebP generation. PHP/site validation is still required. Do not count it toward the 500 target.

## Fresh public source checks (30 Dec 2026)

- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — Full Stack, Python, Data Science & AI, Java, Data Analytics, Docker, ASP.NET, Email Marketing and Ethical Hacking are listed.
- Jaipur Engineers Full Stack Developer course: https://jaipurengineers.com/full-stack-development-course-jaipur — React, Node.js, REST APIs, SQL/MongoDB, Git and deployment; published batch information is date-sensitive.
- Jaipur Engineers Data Analytics course: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Power BI, Python and visualization.
- Jaipur Engineers course comparison: https://jaipurengineers.com/brochure/courses — current public comparison page lists 16 courses and published duration/fee data; verify again before quoting.
- Groot Academy catalogue: https://grootacademy.com/courses/ — Full Stack, MERN, Python and Java tracks.
- Groot Academy MERN course: https://www.grootacademy.com/courses/mern-stack-course-jaipur/ — seven modules, two projects, React/Redux, Node/Express and MongoDB/Mongoose; Mansarovar location.
- Groot Academy SEO course: https://grootacademy.com/courses/seo-course-jaipur/ — keyword research, on-page/technical/local SEO and analytics.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — 103 learning options displayed, including Python, Java, MERN, Java Full Stack, React, Node and data/AI tracks. Prices shown are dynamic; do not reuse without rechecking.
- Forsk verified Shyam Nagar location: https://forskcodingschool.com/about — F1, Forsk Coding School, New Sanganer Rd, F Block, Shyam Nagar, Jaipur, Rajasthan 302019.
- Clever Ape Software Testing course: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, test cases/scenarios, defect lifecycle, manual testing and automation concepts.
- Clever Ape catalogue: https://cleverapeacademy.com/courses — Automation Testing, Java Testing, Manual Testing and Playwright.

## Connected GitHub verification

Canonical lock file fetched from satnamkhowal/brand-growth-control-center at data/brand-repository-locks.json. It lists canonical repos for Jaipur Engineers, Groot Academy, Forsk Coding School, Clever Ape Academy, Mango Engineers, Groot Software and Forsk Technologies. Talta Software is not in the lock file and a connected pull-list request for satnamkhowal/taltasoftware.com returned 404; do not guess a repository.

Fresh open PR list API reads (100 per page; counts of 100 are capped, not totals):
- Jaipur Engineers: 100 returned (cap)
- Groot Academy: 100 returned (cap)
- Forsk Coding School: 11
- Clever Ape Academy: 28
- Mango Engineers: 100 returned (cap)
- Groot Software: 23
- Forsk Technologies: 19
- Talta Software: 404 / no canonical repository identified

Selected current PR facts:
- Jaipur Engineers #270 “Add Python Django Static Files Deployment Audit in Jaipur 2027”: OPEN, DRAFT, mergeable; base main; 3 changed files; branch seo/python-django-static-files-deployment-audit-jaipur-2027-run15. Changed paths: blogs/articles/python-django-static-files-deployment-audit-jaipur-2027.php, blogs/custom-posts.php, assets/images/blog-image/prompts/python-django-static-files-deployment-audit-jaipur-2027.md. The PR body explicitly says the actual image binary is not referenced yet and PHP/site validation remains required. https://github.com/satnamkhowal/jaipurengineers.com/pull/270
- Groot Academy #1035 internship project selection is open/draft; #1032 robots/sitemap consistency is open/non-draft; #1023 Python CSV import checkpoint is open/non-draft. https://github.com/satnamkhowal/grootacademy.com/pulls
- Forsk Coding School #365 links existing Technical English; #364 JDBC transaction guide is open/draft; #352 Java lessons is open/non-draft. https://github.com/satnamkhowal/forskcodingschool.com/pulls
- Clever Ape #67 recovers first-party education guide/homepage canonical (open, non-draft); #65 Playwright visual regression and #62 Playwright accessibility are open/draft. https://github.com/satnamkhowal/cleverapeacademy.com/pulls
- Mango #1116 is a Linux tutorial graphics QA review stacked on #1114; preserve the sequence and do not edit the same assets concurrently. https://github.com/satnamkhowal/mangoengineers.com/pulls
- Groot Software #61 consolidates obsolete local training tags into an existing course guide. https://github.com/satnamkhowal/grootsoftware.com/pulls
- Forsk Technologies #59 repairs training links in 27 Jaipur course guides. https://github.com/satnamkhowal/forsktechnologies.com/pulls

## Main registry and image-folder evidence

- blogs/custom-posts.php on Jaipur Engineers main contains **76 unique slug entries**; duplicate slug check returned none.
- Jaipur Engineers assets/images/blog-image/ exists and already contains WebP and JPG assets. assets/images/ contains multiple logo candidates including JaIpur Engineers logo on white background.jpg, Jaipur Engineer logo in white background.jpg, and jaipur-engieers-logo.png. Exact supplied-logo equivalence and image composition were not visually verified in this run.
- Groot Academy assets/images/ contains groot_new_logo_horizontal.png, groot_new_logo.png, groot-supplied-logo.png and other logo variants. Do not assume which file matches the user's supplied reference without visual comparison.
- Forsk Coding School assets/images/ contains forsk-coding-school-logo-transparent-black-text-horizontal.webp and logos/. The dedicated logo asset exists; visual comparison against the supplied logo still required.
- Clever Ape Academy has an assets/images/branding/ directory; inspect that directory and the exact original logo before creating branded assets.
- No new image binaries were created or uploaded. Existing image URLs must not be presented as newly published images.

## Delivery accounting

| Brand | New articles published this run | New image binaries |
|---|---:|---:|
| Jaipur Engineers | 0 | 0 |
| Groot Academy | 0 | 0 |
| Forsk Coding School | 0 | 0 |
| Clever Ape Academy | 0 | 0 |
| Mango Engineers | 0 | 0 |
| Groot Software | 0 | 0 |
| Forsk Technologies | 0 | 0 |
| Talta Software | 0 | 0 |

Jaipur Engineers' 500-new-article target: **0 new verified publications in this run**. The 76 main registry entries are existing entries and are not counted toward the new target. Draft PRs, branches and prompts are not publications.

## Next actions

1. Reconcile #270 against main and complete actual logo/image verification, PHP lint, registry and live route checks before any merge.
2. Continue batch duplicate reconciliation across the four priority brands; current open PR lists have large capped result sets for Jaipur Engineers, Groot Academy and Mango.
3. Preserve Forsk's image audit/QA sequence and Clever Ape's canonical/first-party recovery work.
4. Verify brand-specific existing logo and blog-image directories before generating any hero assets.
5. Resolve Talta's canonical repo through an authoritative lock update before writing there.
