# Jaipur Course SEO — Run 11 repository reconciliation

Audit date: 2026-12-15

## Verified repository identities

| Brand | Repository | Default branch | Status |
|---|---|---|---|
| Jaipur Engineers | satnamkhowal/jaipurengineers.com | main | Confirmed |
| Groot Academy | satnamkhowal/grootacademy.com | main | Confirmed |
| Forsk Coding School | satnamkhowal/forsk-coding-school | main | Confirmed |
| Clever Ape Academy | satnamkhowal/cleverapeacademy.com | main | Confirmed |
| Mango Engineers | satnamkhowal/mangoengineers.com | main | Confirmed |
| Groot Software | satnamkhowal/grootsoftware.com | main | Confirmed |
| Forsk Technologies | satnamkhowal/forsktechnologies.com | main | Domain repository not found; only forsk-technologies-internship-certificates found |
| Talta Software | — | — | No matching installed repository found |

## Open pull-request inventory (GitHub search, state=open)

Search results are capped at 100 per repository; 100 means at least 100 results were returned, not an exact total.

- Jaipur Engineers: 60 open PR search results returned. High-priority existing article/content work includes #167 (Full Stack institute guide), #169 (Power BI), #170 (SQL/Excel), #171 (React/Node), #172 (Python), #173 (Core Java/JavaScript), #180 (C/C++ project guides), #132 (Data Analytics internship draft), and #166 (recommendations draft). Several additional course SEO PRs #116–146 remain open.
- Groot Academy: 100 results (search cap reached). Course/blog work includes #979–982, #985–986, #988–989, #991–994, plus existing topic audits and drafts #957–990. PR #978 is a draft Top 5 Full Stack institutes article; #976 is a staged Full Stack batch draft.
- Forsk Coding School: 100 results (search cap reached). Course refreshes #299–311 cover SQL, Core Java, Python, JavaScript, React, Node, Angular, PHP, C/C++, DSA, MERN, Linux and Docker. Existing internship/content items include #268, #282, #293, #297, #298 and #318. Image queue coordination exists in #315.
- Clever Ape Academy: 14 open PR results. Existing content includes SEO course comparison #38, email/content marketing #39, Google Ads/social media #40, Figma/graphic design #42, UI/UX #43, paid ads/web design #44, and generative AI #49.
- Mango Engineers: 100 results (search cap reached). Large active QA/image pipeline includes #823, #846–870; course work includes #851 and earlier data analytics/DevOps drafts. Avoid adding assets while the current image QA pipeline is unresolved.
- Groot Software: repository identity confirmed, but this run did not complete PR/content inventory.
- Forsk Technologies: only the certificates repository was found; do not treat it as the corporate website without confirmation from repository evidence.
- Talta Software: no installed repository result; do not guess a repository name.

## Jaipur Engineers publishing architecture inspected

- `blogs/custom-posts.php` defines custom index entries and article file paths.
- `blogs/blog-data.php` merges custom entries with generated course/angle seeds.
- Generated seed pages carry `indexable => false` and `quality_state => template-seed`; they must never count toward the 500 substantive article target.
- Existing custom entries include multiple 2027 project guides, including Python API pagination, Python attendance correction, Python cohort retention, SQL payment ageing, Java JDBC batch import and Excel inventory reconciliation.
- The repository already has substantial open article PRs. Reconcile their changed files and merged state against main before creating overlapping slugs or duplicating their search intent.

## New work completed in this audit

No new article was published or committed to a website in this run. No new hero image was generated or uploaded. This is intentional: the existing pending PR queue and missing original-asset verification make a fresh article/image claim unsafe. The 500-article published baseline remains unverified; do not count template seeds, drafts, PRs or unverified URLs.

## Hero image workflow queue (prompts only; not image assets)

For the first approved sample per priority brand, use a 16:9 editorial workspace composition, no human characters, exact repository logo asset overlaid without redraw/recolor, one readable article-specific headline, and minimal supporting copy. Export WebP to the repository's existing blog-image directory only after verifying the logo and asset path.

- Jaipur Engineers: `full-stack-roadmap-2027.webp` — headline “Full Stack Roadmap 2027”; visual: structured frontend/API/database roadmap with project milestones.
- Groot Academy: `full-stack-after-bca-jaipur-2027.webp` — headline “Full Stack After BCA 2027”; visual: degree-to-project pathway with code editor and portfolio milestones.
- Forsk Coding School: `mern-stock-transfer-project-2027.webp` — headline “MERN Stock Transfer 2027”; visual: inventory movement workflow across React, Express and MongoDB.
- Clever Ape Academy: `google-ads-campaign-measurement-2027.webp` — headline “Google Ads Measurement 2027”; visual: campaign funnel and conversion measurement dashboard.

## Next safe actions

1. Inspect changed-file lists and merge status for the named open article PRs; merge only when checks, duplicate checks and review state permit.
2. Fetch each priority site's current blog registry and article files to calculate genuinely indexable unique articles.
3. Finish Forsk image audit coordination before writing into its shared image queue.
4. Establish original logo paths and existing image directories for all four priority sites.
5. Add new article batches only for uncovered search intents, with substantive PHP article files, matching registry entries, verified course links, metadata, canonical URL and actual hero assets.
6. Verify sitemap and live article/image HTTP responses after deployment.
7. Maintain the 500 target count using only new, substantive, indexable articles confirmed on main and live.

