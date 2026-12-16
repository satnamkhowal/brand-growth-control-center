# Jaipur Course SEO — backlog reconciliation (16 December 2026, 21:44 IST)

## Execution result

This run resumed from the previous execution record and re-read live GitHub state. No new article was committed in this run: the priority repositories already contain several open course-content PRs with overlapping article registries and image work. Publishing another article without first reconciling those PRs would risk duplicate slugs, registry conflicts and keyword cannibalisation. No open PR was merged or modified.

- New article files committed this run: **0**
- New registry entries committed this run: **0**
- New hero image binaries committed: **0**
- Production-live article URLs newly verified: **0**
- Production-live image URLs newly verified: **0**
- Hourly priority target: **40**; actual **0/40**, carry-forward shortfall **40**.
- Jaipur Engineers 500-article target: no increment this run. Previously committed but not production-verified content remains excluded from the live-verified counter.

## Live PR and backlog findings

The following are current open PRs returned by GitHub during this run. They are candidates for reconciliation, not approvals to merge.

### Jaipur Engineers — `satnamkhowal/jaipurengineers.com`

Open PR inventory returned 63 items. Highest-priority content overlap:
- [#180 C/C++ lab guides](https://github.com/satnamkhowal/jaipurengineers.com/pull/180) changes `blogs/articles/c-course-jaipur-sensor-readings.php`, `blogs/articles/cpp-course-jaipur-library-loans.php`, `blogs/custom-posts.php`, plus two hero prompt files.
- [#173 Core Java / JavaScript projects](https://github.com/satnamkhowal/jaipurengineers.com/pull/173) changes two article files, `blogs/custom-posts.php` and a shared hero prompt.
- [#172 Python parcel-weight comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/172), [#171 React/Node comparisons](https://github.com/satnamkhowal/jaipurengineers.com/pull/171), [#170 SQL/Excel comparisons](https://github.com/satnamkhowal/jaipurengineers.com/pull/170), and [#167 Full Stack institute guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/167) remain relevant course coverage.
- [#178 summer internship](https://github.com/satnamkhowal/jaipurengineers.com/pull/178), [#177 internship enquiry guidance](https://github.com/satnamkhowal/jaipurengineers.com/pull/177), and [#176 winter internship](https://github.com/satnamkhowal/jaipurengineers.com/pull/176) should be checked for distinct intent before adding internship articles.
- Current registry `blogs/custom-posts.php` was fetched successfully. It already contains the previous run's Python model-drift and forecast-backtesting guides and several other 2027 project guides; duplicate checks must use this registry, not only the sitemap.

### Groot Academy — `satnamkhowal/grootacademy.com`

The API returned 100 open PRs (page limit; not a total). The repository uses `blogs/_shared/blog-registry.php`, per-article `blogs/{slug}/index.php` folders and `blogs/sitemap.xml`, not `blogs/custom-posts.php`.
- [#978 Full Stack institutes in Jaipur 2027](https://github.com/satnamkhowal/grootacademy.com/pull/978) includes a complete article folder and WebP hero image.
- [#988 C programming lab roadmap](https://github.com/satnamkhowal/grootacademy.com/pull/988) currently contains marketing draft/metadata files, not a published article folder.
- [#989 accessible form errors](https://github.com/satnamkhowal/grootacademy.com/pull/989) is another draft candidate.
- [#1013 Java Full Stack roadmap retrospective](https://github.com/satnamkhowal/grootacademy.com/pull/1013) and [#994 internship course pathways](https://github.com/satnamkhowal/grootacademy.com/pull/994) are current content candidates.
- Current shared registry and sitemap were fetched. Existing registry already covers many full-stack audience segments, Python projects, Java/Spring and other course guides; new work must select an unserved search intent.

### Forsk Coding School — `satnamkhowal/forsk-coding-school`

The API returned at least 20 recent open PRs in this run; prior run's larger inventory was page-limited. Repository blog structure is the `blog/{slug}/index.php` layout with `blog-index.json`, not the Jaipur Engineers PHP registry.
- [#311 Dockerfile and Linux guides](https://github.com/satnamkhowal/forsk-coding-school/pull/311) changes two live-style blog folders and two hero prompts.
- [#309 MERN stock-transfer guide](https://github.com/satnamkhowal/forsk-coding-school/pull/309) changes a MERN article and `blog/blog-index.json`.
- [#308 DSA queue guide](https://github.com/satnamkhowal/forsk-coding-school/pull/308), [#307 C/C++ projects](https://github.com/satnamkhowal/forsk-coding-school/pull/307), [#305 PHP quote calculator](https://github.com/satnamkhowal/forsk-coding-school/pull/305), [#304 Angular booking form](https://github.com/satnamkhowal/forsk-coding-school/pull/304), [#303 React/Node projects](https://github.com/satnamkhowal/forsk-coding-school/pull/303), [#302 Python/JavaScript demos](https://github.com/satnamkhowal/forsk-coding-school/pull/302), and [#299 SQL demo](https://github.com/satnamkhowal/forsk-coding-school/pull/299) are overlapping course topics.
- Image work must coordinate with [#315 image queue deduplication](https://github.com/satnamkhowal/forsk-coding-school/pull/315); no image assets were touched.

### Clever Ape Academy — `satnamkhowal/cleverapeacademy.com`

14 open PRs returned.
- [#49 Generative AI / AI productivity](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49) changes `blogs/_blog-data.php`, two article files, two hero prompts and `sitemap.xml`.
- [#44 paid ads / web design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44) changes `blogs/_blog-data.php`, two article files, hero prompts and `sitemap.xml`.
- [#43 UI/UX](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43), [#42 Figma/graphic design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42), [#40 Google Ads/social](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40), [#39 email/content marketing](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39), and [#38 SEO course comparison](https://github.com/satnamkhowal/cleverapeacademy.com/pull/38) are additional course-specific candidates.

### Other brands

- Mango Engineers: recent open PR inventory includes a large active diploma-image/QA chain (#877–#891), plus [#870 internship claim correction](https://github.com/satnamkhowal/mangoengineers.com/pull/870), [#868 Linux/Docker release hold](https://github.com/satnamkhowal/mangoengineers.com/pull/868), and internal-link/catalogue audits #857/#858. Do not stage blog graphics against this active asset chain without coordination.
- Groot Software: 17 open PRs returned. Course-content candidates include [#50 Linux/Docker](https://github.com/satnamkhowal/grootsoftware.com/pull/50), [#49 Excel/Power BI](https://github.com/satnamkhowal/grootsoftware.com/pull/49), [#48 SQL/testing](https://github.com/satnamkhowal/grootsoftware.com/pull/48), [#47 frontend/backend internship](https://github.com/satnamkhowal/grootsoftware.com/pull/47), [#46 data science/ML internship](https://github.com/satnamkhowal/grootsoftware.com/pull/46), and [#45 Python internship](https://github.com/satnamkhowal/grootsoftware.com/pull/45).
- Forsk Technologies: exact website repository remains unresolved. Search found the private repository `satnamkhowal/forsk-technologies-internship-certificates`, which is not evidence of a website/blog repository. No write attempted.
- Talta Software: no matching installed repository was found for the supplied name. No write attempted.

## Image workflow

No image binary was generated or uploaded in this run. Exact original logo files and per-site image folders still need verification in each target repository. Do not report prompt files or existing image assets as newly generated images. Forsk image queue PR #315 and Mango's active image QA chain require coordination before asset commits.

## Production verification

This run did not execute PHP lint, sitemap validation, HTTP status/render checks or deployment checks. GitHub source and PR metadata are verified; production deployment is not. Do not count any new live article or image from this run.

## Next batch order

1. Reconcile/resolve the existing course-content PRs on Jaipur Engineers, Groot Academy, Forsk Coding School and Clever Ape Academy; inspect each changed article, registry/index, sitemap and hero asset before creating new slugs.
2. Resume new 2027 articles only for search intents not already covered by main or a ready/open PR.
3. Follow each repository's native architecture: Jaipur Engineers `blogs/custom-posts.php`; Groot Academy `blogs/_shared/blog-registry.php`; Forsk `blog/blog-index.json`; Clever Ape `blogs/_blog-data.php`.
4. Verify exact logos and image directories, then generate/upload topic-specific 16:9 hero assets; do not claim images from Markdown prompts.
5. Validate source, index and sitemap; then verify live HTTP rendering before increasing production-verified counters.
6. Resolve the exact Forsk Technologies and Talta Software website repository identities before attempting those brands.

