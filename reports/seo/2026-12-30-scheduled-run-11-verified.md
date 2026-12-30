# Jaipur Course SEO — scheduled run 11 verified reconciliation

Date: 2026-12-30 (Asia/Kolkata)

## Outcome

This run performed a fresh public search and used the connected GitHub account to verify the canonical repository lock registry, the Jaipur Engineers main blog registry, 2027 branches, and selected open PR metadata. No new article was created or published in this run: the existing work queue already contains many unmerged, overlapping course-specific drafts, and publishing another article before deduplication would increase collision risk.

## Canonical repositories

The authoritative mapping is `data/brand-repository-locks.json`. Seven of the eight requested websites have canonical repositories:
- Jaipur Engineers: `satnamkhowal/jaipurengineers.com`
- Groot Academy: `satnamkhowal/grootacademy.com`
- Forsk Coding School: `satnamkhowal/forskcodingschool.com`
- Clever Ape Academy: `satnamkhowal/cleverapeacademy.com`
- Mango Engineers: `satnamkhowal/mangoengineers.com`
- Groot Software: `satnamkhowal/grootsoftware.com`
- Forsk Technologies: `satnamkhowal/forsktechnologies.com`

Talta Software has no canonical repository entry in the lock registry and no `taltasoftware.com` repository was found in the connected account's repository inventory. Do not write to a guessed repository.

## Jaipur Engineers target and registry

Fetched `blogs/custom-posts.php` from `main`. It contains 147 slug entries. This is the current registry size, not a verified cumulative count toward the separate 500-new-article goal.

Open PR #270 is the existing Django static-file deployment guide:
https://github.com/satnamkhowal/jaipurengineers.com/pull/270

- Head: `seo/python-django-static-files-deployment-audit-jaipur-2027-run15`
- Base: `main`
- Draft: yes
- Mergeable: true
- Changed files: article PHP, registry PHP, image prompt Markdown
- Actual WebP: not included
- PHP/site-level validation: not evidenced as passed
- Therefore: do not merge or count as published.

Other 2027 Jaipur PRs returned in the current open-PR search include #269, #268, #266, #265, #264, #263, #262, #261, #260, #259, #258, #257, #255, #253, #252, #251, #249, #247, #246, #245, #244, #243, #242, #241, #240, #239, #238 and #237. The query was capped at 30 results; this is not an exhaustive PR count.

The first 2027 branch page returned 74 Jaipur branch names (cursor present), mostly SEO project guides spanning Java/Spring, MERN, Python, SQL, Power BI, Power Query and analytics. The continuation request did not return additional names. Branch count is not a publication count.

## Other priority PRs

### Groot Academy
Current open-PR search returned #1023 (Python CSV import checkpoint), #978 (draft institute comparison), #930, #904 (draft 2027 study-guide work), plus existing sitemap, registry and image repair work such as #817, #786, #875, #842, #829 and #828. Do not treat these as merged/published.

### Forsk Coding School
- PR #364 — Java JDBC transaction/rollback guide; draft, mergeable, 3 files (article, JSON blog index, image prompt). Actual image binary is absent and the entry is held non-indexable pending logo/image and validation.
- Other current 2027 work includes #348 (AWS IAM), #347 (Java HashMap/HashSet), #346 (Figma design tokens), #339 (React form validation), and #338 (Power BI reconciliation).
- The repository's `docs/FORSK-IMAGE-AUDIT.md` explicitly says the 10,000-row prompt CSV is not a mass-generation instruction. It identifies 12 P0 pages whose existing references point to missing Forsk-specific WebP files. Verify destination pages and existing references before image production.

### Clever Ape Academy
- PR #65 — Playwright visual regression; draft, mergeable, 3 files (article, `blogs/_blog-data.php`, image prompt); image binary absent and QA pending.
- Other open guides include #62 (Playwright accessibility), #61 (flaky-test triage), #59 (API pagination), and #58/#56/#55/#54/#53 (marketing/SEO topics).

### Mango Engineers
Current open-PR search shows a mixture of SEO/link audits, course-page/graphics work and news drafts. Examples include #1006 (draft course enrolment decision map), #909/#651 (draft internal-link audits), #858 (internal links), #226 (JavaScript course page/graphic), and #151 (course catalogue/internal-link audit). Reconcile these before adding course articles.

### Groot Software and Forsk Technologies
The 2027 open-PR query returned no matches for these two repositories. This does not mean there are no open PRs: a separate unfiltered open-PR audit is still required. Forsk Technologies has no 2027 branch result in the first branch search.

## Fresh public course research

Search results on 2026-12-30 confirmed:
- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — Full Stack, Python, Python Full Stack, Data Science, AI, Data Analytics, Java, Power BI and other listed tracks.
- Groot Academy programming catalogue: https://www.grootacademy.com/courses/coding/ — Python Programming, Java Programming & Backend Development, C++ and DSA; main catalogue also lists Full Stack and MERN.
- Forsk Coding School catalogue: https://forskcodingschool.com/courses — Core/Advanced Java, Java Full Stack, MERN, Python, React, Node.js, Data Analytics and other options.
- Clever Ape Software Testing course: https://cleverapeacademy.com/courses/software-testing-course-jaipur — testing foundations, test cases/scenarios, defect lifecycle, manual testing and automation concepts.
- Forsk full-stack curriculum: https://forskcodingschool.com/full-stack-development-course-jaipur — HTML/CSS, JavaScript, React, Node/Express, databases, APIs and deployment.

Verified Forsk Shyam Nagar address from its public about page: F1, Forsk Coding School, New Sanganer Road, F Block, Shyam Nagar, Jaipur, Rajasthan 302019. Use current course pages for topic links and reconfirm time-sensitive fees/batch information before publishing.

## Image and validation gates

No image binary was generated or uploaded in this run. The original logo files have not yet been verified in each canonical repository. Do not fabricate or redraw logos. For each image, verify the exact logo asset, existing image directory, topic-specific headline, alt text, 16:9 rendering and article/social metadata before making an indexable release.

No PHP/JSON CI result was produced in this run. Existing draft PRs remain blocked from merge under the central merge policy until current-main reconciliation, exact file review, PHP/JSON/sitemap checks, image verification and live-route verification pass.

## Run accounting

- New substantive article files: 0
- New PRs: 0
- New main publications: 0
- New image binaries: 0
- Jaipur Engineers main registry entries observed: 147
- Verified increment toward Jaipur Engineers 500 target: 0
- Canonical requested repositories found: 7 of 8
- Central report: this file

## Next actions

1. Reconcile Jaipur Engineers open PRs/branches against current main, beginning with #270 and adjacent unique course topics; inspect changed files and CI rather than merging drafts.
2. Resolve image/logo and PHP validation gates on the existing priority PRs (#270, Forsk #364, Clever Ape #65).
3. Audit all open PRs (not only those whose title contains 2027) for the four priority sites.
4. Continue distinct batches only after duplicate checks; preserve per-brand article counts and live verification separately.
5. Resolve Talta's canonical repository identity before any write.
