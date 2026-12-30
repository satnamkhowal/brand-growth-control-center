# Jaipur Course SEO — Run 12 Reconciliation
Date: 2026-12-30

## Verified work in this run

- Re-checked current public course pages and local branch details before selecting a topic.
- Created one original Forsk Coding School Java article on a dedicated branch and registered it in the native generated blog index.
- Added a separate hero-image brief. The generated image binary is not present; the index record is deliberately `indexable: false` pending exact-logo verification, image production, PHP/JSON validation and live route checks.
- Created draft PR #364: https://github.com/satnamkhowal/forskcodingschool.com/pull/364
- Article path: `blog/java-jdbc-transaction-rollback-project-jaipur-2027/index.php`
- Index path: `blog/generated-blog-index.json`
- Image brief: `docs/blog-image-prompts/java-jdbc-transaction-rollback-project-jaipur-2027.md`
- Branch: `content/java-jdbc-transaction-rollback-jaipur-2027-run12`
- Latest branch commit: `bda3c4a7fdf0416665c30bfd9328740dbd600084`
- The branch contains three files and was read back from GitHub. PR #364 is open, draft, and not mergeable at the time of inspection. It is not a publication.

## Current public course facts checked

- Jaipur Engineers: https://jaipurengineers.com/courses — Full Stack Development, Java Programming, Python Programming, Data Science & AI, Digital Marketing.
- Groot Academy: https://grootacademy.com/courses/ — Full Stack, MERN, Python, Java and other course catalogue groups.
- Forsk Coding School: https://forskcodingschool.com/java-programming-course-jaipur — Java curriculum includes JDBC connectivity, CRUD, transactions and prepared statements.
- Forsk Shyam Nagar location: F1, Forsk Coding School, New Sanganer Rd, F Block, Shyam Nagar, Jaipur, Rajasthan 302019. Confirm batch/visit details before travel.
- Clever Ape Academy: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, test cases, defect lifecycle, manual testing and automation concepts.
- Mango Engineers: https://mangoengineers.com/ — Full Stack, Python, Java, Data Science, MERN, Data Analytics and AI.
- Groot Software: https://grootsoftware.com/internship-registration-form/ — course-aligned internship directions; availability, eligibility and scope confirmed individually.
- Talta Software repository search returned no matching repository.

## Open PR search results (GitHub search, sorted by updated)

Counts below are returned results, not necessarily exhaustive totals. Search was capped at 100 for three repositories.

| Repository | Open PR results returned | Examples |
|---|---:|---|
| jaipurengineers.com | 100 (cap) | #270, #269, #268, #266, #265, #264, #263 |
| grootacademy.com | 100 (cap) | #1032, #1031, #1030, #1029, #1028, #1023 |
| forskcodingschool.com | 10 | #364, #352, #351, #349, #348, #347, #346, #339, #338 |
| cleverapeacademy.com | 28 | #67, #66, #65, #63, #62, #61, #59, #58 |
| mangoengineers.com | 100 (cap) | #1111, #1110, #1109, #1108, #1107, #1106 |
| grootsoftware.com | 23 | #61, #60, #59, #58, #57, #56, #50, #49 |
| forsktechnologies.com | 19 | #59, #55, #54, #53, #39, #38, #37, #36 |

Direct current PR queues:
- Jaipur Engineers: https://github.com/satnamkhowal/jaipurengineers.com/pulls
- Groot Academy: https://github.com/satnamkhowal/grootacademy.com/pulls
- Forsk Coding School: https://github.com/satnamkhowal/forskcodingschool.com/pulls
- Clever Ape Academy: https://github.com/satnamkhowal/cleverapeacademy.com/pulls
- Mango Engineers: https://github.com/satnamkhowal/mangoengineers.com/pulls
- Groot Software: https://github.com/satnamkhowal/grootsoftware.com/pulls
- Forsk Technologies: https://github.com/satnamkhowal/forsktechnologies.com/pulls

## 2027 branch search

First 2027 branch-search page returned:
- Jaipur Engineers: 73 branches
- Groot Academy: 9 branches
- Forsk Coding School: 18 branches
- Clever Ape Academy: 9 branches

The branch search returned no additional page after the supplied cursor on the follow-up calls. The Jaipur queue is heavily populated with distinct project guides already in flight; avoid adding overlapping topics before reconciling those branches and PRs.

## Architecture findings

- Forsk native blog architecture is verified: `blog/index.php` merges `blog/generated-blog-index.json` with `blog/blog-index.json`, then filters by route file and indexability. Its article layout is `blog/<slug>/index.php`.
- Groot Academy has native `blogs/<slug>/index.php` article pages and multiple parallel migration/content branches; inspect the current index/router before edits.
- Clever Ape code search did not return a blog registry path in this run. Do not assume a PHP registry path.
- The other repositories require per-repo route/index inspection before writes; no guessed registry path was edited.

## Publishing and image accounting

- New article PRs created: 1 (Forsk #364).
- New articles merged to main: 0.
- New live-verified article URLs: 0.
- New image binaries uploaded: 0.
- New image prompts: 1.
- New index entries: 1, intentionally non-indexable until image and QA gates pass.
- Jaipur Engineers 500 target increment: 0. Existing PR #270 remains open/draft; it is not counted.
- Four priority sites were all included in the current review. New article PR count this run: Jaipur Engineers 0, Groot Academy 0, Forsk Coding School 1, Clever Ape Academy 0. Throughput shortfall versus the 40-article aspiration: 39, not silently treated as complete.

## Remaining work / blockers

1. Reconcile and prioritize the existing Jaipur 2027 project branches and PRs before adding overlapping articles.
2. Verify exact original brand logo files and finish WebP production/inspection. Do not fabricate or redraw logos.
3. Run PHP lint, JSON validation, indexability checks and public HTTP/canonical/sitemap verification before making a new Forsk article indexable.
4. Inspect the remaining repositories' exact blog registries and sitemap mechanisms; use their native formats rather than guessing.
5. Locate Talta Software's canonical GitHub repository; no matching repo was returned by the current connected-account search.
6. Maintain separate merged/live counters; drafts and non-indexable entries do not count toward the Jaipur Engineers 500 target.

