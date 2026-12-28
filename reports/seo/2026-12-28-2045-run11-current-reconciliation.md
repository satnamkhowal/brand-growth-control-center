# Jaipur Course SEO — execution checkpoint
Date: 2026-12-28 20:45 IST

## Outcome
This run completed fresh public-course research, connected GitHub repository discovery, current open-PR searches, branch searches with all cursors exhausted, and a main-branch architecture check for Jaipur Engineers. No new article was merged or published in this run. Drafts and open PRs are not counted toward the Jaipur Engineers 500-publication target.

## Verified public course facts
- Jaipur Engineers current catalogue lists 16 course entries in its comparison view, including Full Stack Web Development, Java Full Stack, Data Analytics with Python, and Data Science & Machine Learning. Current public contact/location: 122/228, Indra Path, Sector 12, Mansarovar, Jaipur, Rajasthan 302020. Sources: https://jaipurengineers.com/brochure/courses and https://jaipurengineers.com/courses
- Jaipur Engineers' Java Full Stack page describes Core Java, Spring Boot, REST APIs, Hibernate and MySQL. https://jaipurengineers.com/java-full-stack-course-jaipur
- Forsk Coding School catalogue currently states 103 learning options and shows programming, Java, full-stack, Python, data/AI and digital marketing tracks. Its about page lists F1, Forsk Coding School, New Sanganer Rd, F Block, Shyam Nagar, Jaipur, Rajasthan 302019. Sources: https://forskcodingschool.com/courses and https://forskcodingschool.com/about
- Groot Academy's public catalogue includes Full Stack, MERN, Python and Java. https://grootacademy.com/courses/
- Clever Ape Academy's catalogue includes Automation Testing, Java Testing, Manual Testing, Playwright, Selenium, Software Testing and API Testing. https://cleverapeacademy.com/courses

## Current 2027 open-PR search results
Search was scoped to query `2027`, state `open`, and the exact connected repository. These are matching open PRs, not the total number of all open PRs:
- jaipurengineers.com: 59 matches (search result set; inspect PRs before merge)
- grootacademy.com: 26
- forskcodingschool.com: 5
- cleverapeacademy.com: 9
- mangoengineers.com: 18
- grootsoftware.com: 0
- forsktechnologies.com: 0

Examples of existing work requiring reconciliation rather than duplicate creation:
- Jaipur Engineers #247 Python Data Lineage Audit: https://github.com/satnamkhowal/jaipurengineers.com/pull/247
- Jaipur Engineers #239 Data Analytics After BSc: https://github.com/satnamkhowal/jaipurengineers.com/pull/239
- Jaipur Engineers #225 Data Analytics After BCA: https://github.com/satnamkhowal/jaipurengineers.com/pull/225
- Jaipur Engineers #198 Data Analytics After B.Com: https://github.com/satnamkhowal/jaipurengineers.com/pull/198
- Groot Academy #1023 Python CSV Import Checkpoint: https://github.com/satnamkhowal/grootacademy.com/pull/1023
- Forsk #348 AWS IAM Least Privilege: https://github.com/satnamkhowal/forskcodingschool.com/pull/348
- Clever Ape #65 Playwright Visual Regression: https://github.com/satnamkhowal/cleverapeacademy.com/pull/65

## Exhausted 2027 branch searches
All cursors returned null after two pages:
- Jaipur Engineers: 56 matching branches
- Groot Academy: 9
- Forsk Coding School: 17
- Clever Ape Academy: 9

These counts are 2027-query matches, not all branches in each repository.

## Jaipur Engineers architecture and image audit
- Main branch registry: `blogs/custom-posts.php`; it already contains the `python-data-lineage-audit-jaipur-2027` entry.
- Existing article directory: `blogs/articles/`; matching article PHP is on PR #247, not yet merged.
- Existing image directory: `assets/images/blog-image/` is present on main.
- Original Jaipur Engineers logo assets are present under `assets/images/` (including `JaIpur Engineers logo on white background.jpg`).
- PR #247 is still a draft. Its description explicitly lists PHP lint, rendered-index/canonical, branded WebP upload, sitemap and live HTTP/render checks as pending. Its own image prompt requests `assets/images/blog-image/python-data-lineage-audit-jaipur-2027.webp`, headline “Trace Data Lineage 2027”. Do not merge or count it as published until those checks and the actual image binary are complete.
- No new image binary was generated or uploaded in this run; no image URL is claimed.

## Other repositories
Connected repository inventory confirms:
- satnamkhowal/jaipurengineers.com
- satnamkhowal/grootacademy.com
- satnamkhowal/forskcodingschool.com
- satnamkhowal/cleverapeacademy.com
- satnamkhowal/mangoengineers.com
- satnamkhowal/grootsoftware.com
- satnamkhowal/forsktechnologies.com

Talta Software repository search (queries `taltasoftware` and `talta software`) returned no repository. Do not infer or modify a similarly named repository.

## Publication accounting
- New substantive articles merged to main: 0
- New article PRs created: 0
- New image binaries uploaded: 0
- Live article URLs newly verified: 0
- Live image URLs newly verified: 0
- Verified 2027-branch matches (four priority sites): 91
- 2027 open-PR search matches across seven repos: 117
- Jaipur Engineers 500 target: cumulative verified count not recalculated here; no increment this run.

## Next batch
1. Finish PR #247 only after image generation/upload and PHP/index/sitemap/live validation.
2. Reconcile Jaipur Engineers' other open 2027 PRs against main registry and assets before selecting new slugs.
3. Include all four priority brands in each publishing batch; use existing distinct PR backlog first.
4. Coordinate Mango image QA and avoid overlapping edits.
5. Resolve Talta's canonical repository through the user-owned repository inventory before any changes.
