# Jaipur course SEO workflow — 14 Dec 2026, 16:40 IST

## Run outcome
No new articles or hero images were published in this run. The repository audit shows extensive existing course-guide PR work; creating overlapping articles before reconciling those PRs would risk duplication and keyword cannibalization. No draft or PR is counted as a publication.

## Verified repository and PR inventory
Live GitHub searches on 2026-12-14 returned:
- `satnamkhowal/jaipurengineers.com`: 63 open PRs.
- `satnamkhowal/grootacademy.com`: 100 returned (search cap; actual total may be higher).
- `satnamkhowal/forsk-coding-school`: 100 returned (search cap; actual total may be higher).
- `satnamkhowal/cleverapeacademy.com`: 14 open PRs.
- `satnamkhowal/mangoengineers.com`: 100 returned (search cap; actual total may be higher).
- `satnamkhowal/grootsoftware.com`: 16 open PRs.
- `satnamkhowal/forsktechnologies.com`: 31 open PRs.
- Talta Software: repository search for "talta" returned no accessible matching repository. Do not assume a repo name.

## Jaipur Engineers registry baseline
Fetched `blogs/custom-posts.php` from `main`. It contains 96 occurrences of the registry's `'slug'` field. This is a raw registry-entry count, not a verified count of new 2027 articles and not a count toward the 500 target. Registry entries must be reconciled against article files, sitemap, duplicates, and the agreed baseline before reporting cumulative progress.

## Priority existing course-guide PRs — avoid duplicate drafts
### Jaipur Engineers
- [#172 Python course comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/172)
- [#171 React frontend and Node.js backend comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/171)
- [#170 SQL and Advanced Excel comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/170)
- [#169 Power BI guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/169)
- [#180 C/C++ project guides](https://github.com/satnamkhowal/jaipurengineers.com/pull/180)
- [#173 Core Java and JavaScript workshop guides](https://github.com/satnamkhowal/jaipurengineers.com/pull/173)

### Groot Academy
- [#991 Data Science](https://github.com/satnamkhowal/grootacademy.com/pull/991)
- [#992 Generative AI](https://github.com/satnamkhowal/grootacademy.com/pull/992)
- [#993 AWS/DevOps](https://github.com/satnamkhowal/grootacademy.com/pull/993)
- [#986 Python/Core Java](https://github.com/satnamkhowal/grootacademy.com/pull/986)
- [#985 SQL/Power BI](https://github.com/satnamkhowal/grootacademy.com/pull/985)

### Forsk Coding School
- [#309 MERN](https://github.com/satnamkhowal/forsk-coding-school/pull/309)
- [#308 DSA](https://github.com/satnamkhowal/forsk-coding-school/pull/308)
- [#307 C/C++](https://github.com/satnamkhowal/forsk-coding-school/pull/307)
- [#305 PHP](https://github.com/satnamkhowal/forsk-coding-school/pull/305)
- [#304 Angular](https://github.com/satnamkhowal/forsk-coding-school/pull/304)
- [#303 React/Node](https://github.com/satnamkhowal/forsk-coding-school/pull/303)
- [#302 Python/JavaScript](https://github.com/satnamkhowal/forsk-coding-school/pull/302)

### Clever Ape Academy
- [#49 Generative AI/AI productivity](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49)
- [#44 Paid ads/web design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44)
- [#43 UI/UX](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43)
- [#42 Figma/graphic design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42)
- [#40 Google Ads/social media](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40)
- [#39 Email/content marketing](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39)
- [#38 SEO](https://github.com/satnamkhowal/cleverapeacademy.com/pull/38)

### Forsk Technologies
Repository confirmed as `satnamkhowal/forsktechnologies.com`, with 31 open PRs. Priority guides include:
- [#55 Python/Data Science/ML](https://github.com/satnamkhowal/forsktechnologies.com/pull/55)
- [#54 Generative AI](https://github.com/satnamkhowal/forsktechnologies.com/pull/54)
- [#53 PHP/Django](https://github.com/satnamkhowal/forsktechnologies.com/pull/53)
- [#52 Next.js/Node](https://github.com/satnamkhowal/forsktechnologies.com/pull/52)
- [#51 Angular/Vue](https://github.com/satnamkhowal/forsktechnologies.com/pull/51)
- [#50 React Native](https://github.com/satnamkhowal/forsktechnologies.com/pull/50)

## Architecture checks
- Jaipur Engineers: `blogs/custom-posts.php` exists on `main`; 96 raw slug registry entries.
- Groot Academy: `blogs/index.php` exists; earlier assumed `blogs/custom-posts.php` path is not established.
- Clever Ape Academy: `blogs/index.php` exists.
- Forsk Coding School: `blogs/index.php` returned 404; discover the real blog architecture before publishing.
- Groot Software: `blogs/index.php` returned 404; discover the real blog architecture before publishing.
- Mango Engineers: active image/figure integration and QA work exists. Relevant PRs include [#866 responsive journal figures](https://github.com/satnamkhowal/mangoengineers.com/pull/866), [#865 integration request](https://github.com/satnamkhowal/mangoengineers.com/pull/865), [#863 image inventory](https://github.com/satnamkhowal/mangoengineers.com/pull/863), [#852 Linux/Docker diagram QA](https://github.com/satnamkhowal/mangoengineers.com/pull/852). Avoid overlapping shared image-path changes.
- Talta: no repository found in installed-repository search.

## Image workflow
No new image asset was generated or uploaded in this run. Existing hero-image requirement remains: landscape 16:9, distinct topic-matched visual, short readable article-specific headline, exact original logo asset (never redrawn), no AI human characters, optimized WebP, verified path and accurate alt text. Forsk/Mango image QA work must be coordinated before shared asset changes.

## Next batch plan
1. Reconcile the 2027 Jaipur Engineers article baseline: registry entries, article files, sitemap URLs, duplicates, and merged PRs. Do not equate the 96 registry rows with the 500-new-article target.
2. Review and validate the existing Jaipur PR batch (#172, #171, #170, #169, #180, #173) before writing overlapping new topics.
3. Inspect Groot and Clever native index structures and their existing PR diffs; prioritize distinct topics not already covered.
4. Discover Forsk's actual blog listing/registry path; do not assume a path that returned 404.
5. Coordinate Mango image QA; process Groot Software's existing course PRs after discovering its blog architecture.
6. Use `satnamkhowal/forsktechnologies.com` for Forsk Technologies. Keep Talta blocked pending an accessible repository identity.

## Publication and live verification
New articles committed: 0. New images committed: 0. Live articles verified: 0. No new direct article/image URLs are claimed. No count has been added toward Jaipur Engineers' 500 target.
