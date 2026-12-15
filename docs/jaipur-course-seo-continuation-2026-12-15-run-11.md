# Jaipur course SEO continuation — 15 December 2026

## Verified repository identity
The canonical lock registry at `data/brand-repository-locks.json` was read from main (blob `f0a82d8ae28cea3d3c0f16ad62fd35f0a9b549fb`). It identifies:
- Jaipur Engineers: `satnamkhowal/jaipurengineers.com`
- Mango Engineers: `satnamkhowal/mangoengineers.com`
- Forsk Coding School: `satnamkhowal/forsk-coding-school`
- Groot Academy: `satnamkhowal/grootacademy.com`
- Clever Ape Academy: `satnamkhowal/cleverapeacademy.com`
- Groot Software: `satnamkhowal/grootsoftware.com`
- Forsk Technologies: `satnamkhowal/forsktechnologies.com`

Talta Software is not present in the canonical lock registry. Do not modify a guessed repository; identify and authorize its canonical repo first.

## Jaipur Engineers main-branch inspection
- `blogs/custom-posts.php` was fetched from main (blob `8f9439c006c64f4823878bdde453d058adf84c29`).
- The registry already contains a growing 2027 batch, including Python API pagination, Python cohort retention, Python attendance correction audit, Java JDBC batch import, SQL payment ageing, Excel inventory reconciliation, and several MERN project guides.
- `blogs/index.php` loads `blogs/blog-data.php` and renders registered posts. Cards use the registry's image field and route to `blogs/post?slug=...`.
- A sample article file (`blogs/articles/python-csv-data-validation-jaipur-2027.php`) confirms the expected return-array structure: intro, body_html heredoc and FAQ entries.
- The registry's references and the number of published/live pages must be reconciled against actual article files, sitemap and HTTP responses before stating a cumulative count toward 500. No cumulative published count is asserted in this audit.

## Current open PR sample (GitHub search, sorted by recently updated)
Search returned these relevant open work items:
- Jaipur Engineers: [#167 Full Stack institute guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/167); [#168 Python course URL](https://github.com/satnamkhowal/jaipurengineers.com/pull/168); [#132 Data Analytics internship editorial draft](https://github.com/satnamkhowal/jaipurengineers.com/pull/132); [#139 Python Full Stack vs Python Programming intent](https://github.com/satnamkhowal/jaipurengineers.com/pull/139); [#145 DevOps learning path links](https://github.com/satnamkhowal/jaipurengineers.com/pull/145).
- Groot Academy: [#995 Java full stack retrospective](https://github.com/satnamkhowal/grootacademy.com/pull/995); [#994 internship guidance](https://github.com/satnamkhowal/grootacademy.com/pull/994); [#993 AWS/DevOps guides](https://github.com/satnamkhowal/grootacademy.com/pull/993); [#992 Generative AI guide](https://github.com/satnamkhowal/grootacademy.com/pull/992); [#985 SQL/Power BI guides](https://github.com/satnamkhowal/grootacademy.com/pull/985).
- Forsk Coding School: [#318 internship expectations](https://github.com/satnamkhowal/forsk-coding-school/pull/318); [#311 Docker/Linux guides](https://github.com/satnamkhowal/forsk-coding-school/pull/311); [#309 MERN guide](https://github.com/satnamkhowal/forsk-coding-school/pull/309); [#308 DSA guide](https://github.com/satnamkhowal/forsk-coding-school/pull/308); [#302 Python/JavaScript guides](https://github.com/satnamkhowal/forsk-coding-school/pull/302).
- Clever Ape Academy: [#49 Generative AI guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49); [#44 paid ads/web design guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44); [#43 UI/UX guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43); [#42 Figma/graphic design guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42); [#40 Google Ads/social media guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40).
- Mango Engineers: [#851 Linux/Docker course guides](https://github.com/satnamkhowal/mangoengineers.com/pull/851); [#857 course-route catalogue audit](https://github.com/satnamkhowal/mangoengineers.com/pull/857); [#858 internal-link audit](https://github.com/satnamkhowal/mangoengineers.com/pull/858). Numerous unrelated draft QA and image-audit PRs remain; do not merge drafts or bypass their owners.
- Groot Software: [#50 Linux/Docker guides](https://github.com/satnamkhowal/grootsoftware.com/pull/50); [#49 Excel/Power BI guides](https://github.com/satnamkhowal/grootsoftware.com/pull/49); [#48 SQL/testing guides](https://github.com/satnamkhowal/grootsoftware.com/pull/48); [#47 frontend/backend internship guides](https://github.com/satnamkhowal/grootsoftware.com/pull/47); [#46 data science/ML internship guides](https://github.com/satnamkhowal/grootsoftware.com/pull/46).
- Forsk Technologies search was denied by GitHub (422 for the supplied repo selector); canonical identity is known from the lock file, but PR inventory could not be retrieved this run.

These are a sample of the search results, not a complete open-PR inventory. Search results include draft and non-blog work. Review each diff, CI, merge base and ownership before merging. The central policy requires review before merge and blocks draft, failed/missing-CI and unreconciled branches.

## Work completed in this run
- Read canonical repository lock file.
- Read Jaipur Engineers custom-post registry, blog index and a representative article source.
- Queried open PRs for the seven canonical repositories (Forsk Technologies query failed with 422).
- No article or image was added or published in this run. No new article commit or live article/image URL is claimed.

## Next actions
1. Reconcile registered Jaipur Engineers entries with actual `blogs/articles/*.php` files, sitemap entries and live HTTP checks; calculate the true published 2027 count.
2. Audit and classify existing article PRs before writing overlapping topics.
3. Verify exact original logo assets and image directories before generating or publishing branded hero images.
4. Continue one reviewed, validated article batch per brand; register articles through each site's existing architecture.
5. Resolve Forsk Technologies access and identify Talta Software's canonical repository before changes.
6. Report article commits, image commits, direct live URLs and deployment checks separately. Never count drafts, templates or unverified pages toward the Jaipur Engineers 500 target.
