# Jaipur course SEO — execution run 13 (17 December 2026)

## Outcome

No new article was committed in this run. The repository audit uncovered a very large, actively maintained backlog and a Forsk Coding School publishing system that differs from the article-per-PHP-file registries used by some other brands. Writing into an assumed architecture would risk creating non-indexable or duplicate pages, so this run verified the native workflow and corrected the PR inventory instead.

## Repository and open-PR audit

GitHub open-PR search was run against the seven confirmed repositories. Search returns were capped at 100 results per repository; counts at the cap are lower bounds, not totals.

| Repository | Open PR results returned | Interpretation |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 65 | 65 returned; course-content PRs include #167–#173 and #180; additional technical/release PRs include #147, #178, #183–#185 |
| satnamkhowal/grootacademy.com | 100 | At least 100; course/blog backlog includes #978, #976, #990, #988, #987, #983 and many further topic audits |
| satnamkhowal/forsk-coding-school | 2 | #325 consent work and #323 timetable checkpoint; no course-blog PR in current open results |
| satnamkhowal/cleverapeacademy.com | 14 | Course/blog work includes #38–#44 and #49; some are non-draft, but remain PRs until merged |
| satnamkhowal/mangoengineers.com | 100 | At least 100; Data Analytics package #793 and related QA #794–#806 are draft/unfinished; further DevOps, Java/Node and diploma QA streams exist |
| satnamkhowal/grootsoftware.com | 17 | Course/internship guides #44–#50; #31 and #1 are separate site/SEO work |
| satnamkhowal/forsktechnologies.com | 31 | Course backlog #32–#55 covers programming, cloud, data, design and digital marketing |

Talta Software: installed-repository search for “Talta” returned no repository. No guessed repository was modified.

## Jaipur Engineers — priority 500 target

The current open queue is substantially larger than the prior report's sample. Course-content PRs requiring duplicate/diff review include:
- #167 Full Stack institute guide
- #169 Power BI portfolio guide
- #170 SQL and Advanced Excel
- #171 React and Node.js
- #172 Python comparison
- #173 Core Java / JavaScript
- #180 C and C++ guides

Important non-content release dependencies include #147 (large current-main reconciliation), #183–#185 (enquiry persistence and optional hero-image renderer), and internship guidance #177/#178. Do not merge or count these as published articles without their stated QA gates.

The 500 target remains 0 newly verified publications added by this run. The prior cumulative verified baseline must be read from the live tracker/registry before asserting a total; this report does not infer it.

## Forsk Coding School — native blog architecture verified

Repository: satnamkhowal/forsk-coding-school (confirmed actual repository name).

- Blog publishing rules: `seo-controller/POST-TO-BLOG-SYNC.md`
- Blog renderer/data helpers: `blog/blog-library.php`
- SEO/indexability layer: `blog/seo-quality.php` and `blog/quality-data.php`
- Current sitemap: `blog/blogs-sitemap.xml`
- Curated course-to-reading links: `includes/course-related-reading.json`
- Preferred image directory: `blog/images/` (not `assets/images/blog-image/`).
- Missing featured art can resolve through the generated cover-art route; a generated prompt is available in the blog helper.
- The sitemap currently contains a newly dated article URL: `https://forskcodingschool.com/blog/how-to-choose-a-coding-course-in-jaipur/` (lastmod 2026-12-17). Do not create a second generic “best coding course in Jaipur” article.
- The repo's SEO-quality audit records a large existing blog inventory (historical audit count 2,095); current sitemap and indexability must be checked at execution time, not assumed from that historical count.

Forsk publishing rules explicitly require checking inventory, improving an existing equivalent rather than duplicating it, contextual course links, original practical guidance and normal sitemap registration. The current architecture is data-driven; no `custom-posts.php` file was found. New content must follow its actual data/quality/sitemap pipeline rather than importing the Jaipur PHP pattern.

## Remaining image workflow

No image assets were generated or uploaded in this run. The Forsk repository confirms its own preferred `blog/images/` path and a generated cover-art fallback. The other three priority brands still require per-repository verification of exact original logo blobs, image directory, article-to-image mapping and actual upload before claiming branded image delivery.

## Run 13 verified totals

- New article source files committed: 0
- New article registry/index entries committed: 0
- New featured images committed: 0
- New production article URLs verified: 0
- Open PR inventory: refreshed for seven confirmed repositories (some search results capped at 100)
- Four-site target this run: 0/40
- Jaipur Engineers 500 target increment this run: 0
- Talta repository: unresolved

## Next execution order

1. Reconcile Jaipur Engineers course PRs against current `blogs/custom-posts.php`, article files, hero assets and exact branch heads. Keep unrelated security and release work separate.
2. Inspect the exact native registry/data files for Groot Academy and Clever Ape before creating new slugs; the current open PR queues already contain substantial overlapping topics.
3. For Forsk Coding School, use the data-driven `blog/quality-data.php` / helper / sitemap workflow and course-related-reading map; exclude the already-published coding-course selection intent.
4. For Mango Engineers, wait for the Data Analytics content/diagram QA package and verify current-main compatibility before release.
5. For Groot Software and Forsk Technologies, review each non-draft course PR diff and run native tests before merge; open PRs are not live publications.
6. Identify Talta Software's real repository before any write.
