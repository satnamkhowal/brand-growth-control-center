# Jaipur Course SEO — run 11 research and duplicate reconciliation

**Run date:** 2027-01-01  
**Status:** Ongoing; no new article was published in this run.

## Current public course research

- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — Full Stack, Python, Python Full Stack, Data Science, Artificial Intelligence, Cloud, Cyber Security, Digital Marketing, Java, Data Analytics, Docker and other listed pathways.
- Jaipur Engineers course brochure: https://jaipurengineers.com/brochure/courses — 16 compared courses and Jaipur campus address shown as 122/228, Indra Path, Sector 12, Mansarovar, Jaipur 302020. Fees are page-specific and must be rechecked before any article quotes them.
- Groot Academy: https://www.grootacademy.com/courses/ — Full Stack Web Development, MERN, Python and Java pathways.
- Forsk Coding School: https://forskcodingschool.com/courses — 103 learning options shown, including Python, Java, Full Stack, MERN, Java Full Stack and Python Full Stack.
- Clever Ape Academy: https://cleverapeacademy.com/courses/ — Digital Marketing, SEO, Google Ads and Social Media Marketing tracks.
- Mango Engineers: https://mangoengineers.com/courses.html — Full Stack, Python, Java, Data Science, MERN, Analytics, AI, AWS, Power BI, SQL, Excel, DevOps and related courses.
- Groot Software internship pathways: https://grootsoftware.com/internship-registration-form/ — 77 course-aligned pathways; page states availability, eligibility and project scope are confirmed individually.
- Forsk Technologies repository has existing open course-guide PRs; do not assume all proposed guides are merged.
- Talta Software: `satnamkhowal/taltasoftware.com` returned GitHub 404 and repository-name search returned no result. No substitute repository selected.

## Important correction: branch searches are paginated

The 2027 branch searches for Jaipur Engineers, Groot Academy, Forsk Coding School, Clever Ape Academy, Mango Engineers and Groot Software returned a continuation cursor. The names below are first-page samples only, not exhaustive counts:

- Jaipur Engineers: `seo/power-bi-incremental-refresh-validation-jaipur-2027-run11`, `seo/power-bi-incremental-refresh-jaipur-2027`, `seo/power-bi-row-level-security-validation-jaipur-2027-run11`, `seo/power-query-source-schema-drift-jaipur-2027`, `seo/python-incremental-etl-watermark-jaipur-2027-run11`.
- Groot Academy: `seo/python-csv-import-checkpoint-jaipur-2027-run11`, `seo/full-stack-release-readiness-jaipur-2027-run11`, `content/top-5-full-stack-institutes-jaipur-2027`.
- Forsk Coding School: `content/java-jdbc-transaction-rollback-jaipur-2027-run12`, `seo/aws-iam-least-privilege-access-review-jaipur-2027-run11`, `seo/power-bi-reconciliation-controls-jaipur-2027-run11`.
- Clever Ape Academy: `seo/playwright-visual-regression-jaipur-2027-run11`, `seo/playwright-keyboard-accessibility-audit-jaipur-2027-run12`, `seo/google-ads-event-deduplication-jaipur-2027-run11`.
- Mango Engineers: `seo/me-seo-link-001-catalogue-coverage-20270101`.
- Groot Software: `automation/academy-77-current-20261106-2027ist`.

## Open PR review samples

Search was performed against each repository's open PRs. Results are samples; search result limits and relevance ranking mean they are not guaranteed exhaustive.

- Jaipur Engineers: 100 returned (result cap). Key overlap PRs: #273 Django multi-step validation, #270 Django static files, #269 Excel XLOOKUP reconciliation, #268 React optimistic UI, #266 ML feature importance, #265 Power Query folder combine, #264 SQL reconciliation, #263 Python API pagination, #262 Python timezone deduplication, #261 structured log redaction, #260 CSV schema drift, #259 metric dictionary, #258 Java correlation IDs, #257 Data Analytics after BA, #255 Power BI DAX debugging.
- Groot Academy: 100 returned (result cap). Key PRs: #1039 recovery of historical articles/course content, #1038 route recovery, #1035 draft internship project selection, #1023 Python CSV import checkpoint, #1029 course registry parse fix, #1032 robots/sitemap consistency.
- Forsk Coding School: 23 returned. Key PRs: #399 internship exercise, #396 seasonal/general internship intent, #393 course-card image repair, #390 runtime credential cleanup, #364 draft Java JDBC transaction project, #352 Java lessons.
- Clever Ape Academy: 27 returned. Key PRs: #67 education guide recovery, #66 sitemap redirect cleanup, #65 Playwright visual regression, #62 Playwright accessibility, #61 flaky-test triage, #58 Google Ads location targeting.
- Mango Engineers: 100 returned (result cap). Key PRs: #1142 catalogue course-page links, #1141 graphics release HOLD, #1140 independent graphics QA, #1139 course decision-map graphics, #1136 DevOps lab progression, #1095 public topic-guide recovery.
- Groot Software: 22 returned. Key PRs: #61 course-tag consolidation, #59 internship enquiry wording, #56 Academy course and 45/60-day pathways, #58 privacy-safe AI consultation URLs, #57 broken Academy links.
- Forsk Technologies: 19 returned. Key PRs: #59 repair training links in 27 course guides, #55 Python data science/ML guides, #54 generative AI guides, #53 PHP/Django backend guides, #39 JPA/Hibernate guides.

## Duplicate prevention action

A candidate Jaipur Engineers article topic, Power BI incremental-refresh validation, was found to overlap an existing branch `seo/power-bi-incremental-refresh-validation-jaipur-2027-run11` and adjacent refresh work. The temporary main-branch article, registry entry, sitemap URL and image brief were removed. No duplicate article is counted or retained.

Cleanup commits:
- Registry cleanup: https://github.com/satnamkhowal/jaipurengineers.com/commit/a7b184bd7e030bc8652f1f0c8c616bf8ae68e9dd
- Sitemap cleanup: https://github.com/satnamkhowal/jaipurengineers.com/commit/134d639780f641dae2da42fca8574c5ef1b2b022
- Article deletion: https://github.com/satnamkhowal/jaipurengineers.com/commit/bdf6b2bb64f614ceefc83db69d92302b5c5e860b
- Prompt deletion: https://github.com/satnamkhowal/jaipurengineers.com/commit/a09d11a1887f1573d582747b7b7bf7aef037f89c

Read-back confirmed the slug is absent from `blogs/custom-posts.php` and `sitemap.xml`.

## Publication and image totals for this run

| Brand | New articles committed | Confirmed live | New image binaries |
|---|---:|---:|---:|
| Jaipur Engineers | 0 | 0 | 0 |
| Groot Academy | 0 | 0 | 0 |
| Forsk Coding School | 0 | 0 | 0 |
| Clever Ape Academy | 0 | 0 | 0 |
| Mango Engineers | 0 | 0 | 0 |
| Groot Software | 0 | 0 | 0 |
| Forsk Technologies | 0 | 0 | 0 |
| Talta Software | 0 | 0 | 0 |

No article was counted toward Jaipur Engineers' 500 target. No hero image was generated or uploaded. Original logo verification for the four priority brands and binary asset upload remain outstanding.

## Next steps

1. Continue branch pagination using the returned cursors; do not treat first-page results as exhaustive.
2. Compare branch file lists and PR diffs against each main blog registry before selecting new titles.
3. Prioritise non-overlapping topics from the live course catalogues; all four priority brands must be checked every run.
4. Verify each repository's own blog architecture and exact logo asset before creating branded media.
5. Validate PHP, sitemap, canonical and deployed URL before counting any article as published.
6. Reconcile the existing open PRs before creating parallel main-branch changes.
7. Resolve Talta Software repository identity before adding it to the publishing workflow.

