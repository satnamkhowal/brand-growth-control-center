# Jaipur course SEO workflow — 14 December 2026, 18:42 IST

## Work completed
- Re-read `blogs/custom-posts.php` on `main` in `satnamkhowal/jaipurengineers.com`; current blob SHA: `6b2c24e7a0e75837dd886bb47f46c5a37317ad62`.
- Confirmed the native article format by fetching `blogs/articles/mern-photo-approval-workflow-jaipur-2027.php`. It returns an array with `intro`, `body_html`, and `faq`.
- Re-queried open PRs for seven known brand repositories and reviewed the latest course-guide queue. No PR was merged and no new article/image was published in this run.
- Searched repositories under `satnamkhowal` for Talta; no matching repository was returned. Do not substitute unrelated public repositories.

## Current open PR snapshot (selected recent results, not exhaustive counts)
- Jaipur Engineers: #182 course FAQ heading, #181 course-specific FAQ headings, #180 C/C++ guides, #178–#176 internship guidance, #173 Java/JavaScript guides, #172 Python comparison, #171 React/Node guides, #170 SQL/Excel guides, #169 Power BI guide, #167 full-stack institute guide.
- Groot Academy: #1007 curriculum navigation, #995 Java full stack, #994 internship pathways, #993 AWS/DevOps, #992 Generative AI, #991 Data Science, #990 Flutter SEO audit, #989 accessible form errors, #988 C lab roadmap, #987 JPA SEO, #986 Python/Core Java, #985 SQL/Power BI.
- Forsk Coding School: #318 internship expectations, #315 image-queue deduplication, #314 attribution privacy, #312 winter internship, #311 Docker/Linux, #310 enquiry consent, #309 MERN, #308 DSA, #307 C/C++, #305 PHP.
- Clever Ape Academy: #49 GenAI, #44 paid ads/web design, #43 UI/UX, #42 Figma/graphic design, #41 internship guidance, #40 Google Ads/social, #39 email/content marketing, #38 SEO.
- Mango Engineers: #869–#865 responsive journal-image QA/integration, #868 Linux/Docker QA hold, #858 internal-link audit, #857 catalogue route audit; avoid conflicting image edits.
- Groot Software: #50 Linux/Docker, #49 Excel/Power BI, #48 SQL/testing, #47 frontend/backend internship, #46 data science/ML internship, #45 Python internship.
- Forsk Technologies: #55 Python/Data Science/ML, #54 GenAI, #53 PHP/Django, #52 Next.js/Node, #51 Angular/Vue, #50 React Native, #49 Android/Kotlin/iOS, #48–#46 marketing guides.
- Talta Software: repository remains unresolved under the connected `satnamkhowal` owner search.

## Jaipur Engineers baseline and guardrails
- Registry: `blogs/custom-posts.php`; article format: `blogs/articles/*.php`; sitemap: `sitemap.xml`.
- Earlier audit recorded 96 raw registry slug entries. That is not a verified publication count and must be reconciled against files, sitemap, canonical URLs, and live HTTP before counting toward the 500-new-article target.
- The current registry already contains multiple 2027 full-stack, MERN, JavaScript, Data Analytics, SQL, and Excel project guides. Avoid adding near-duplicate project exercises.
- Verified course link in fetched sample: `/full-stack-development-course-jaipur`.
- Existing PRs are still pending review. No unreviewed merge was performed.
- Exact original logo assets and a per-article new image upload were not verified in this run; therefore no new hero image is claimed.

## Next actions
1. Review PR diffs and identify which existing course-guide articles are complete, distinct, correctly registered, and image-backed before merging.
2. Reconcile all 96 registry entries against article files and sitemap; establish a defensible new-article baseline.
3. Inspect the real blog architecture for Groot Academy, Forsk Coding School, and Clever Ape before modifying their indexes.
4. Continue Mango image QA only after the active responsive-image branch is reconciled.
5. Resolve Talta's canonical repository with the user-owned brand/site record rather than guessing.
6. For every new article: verify its actual course route, write original useful content, add metadata/FAQ as useful, create a distinct 16:9 branded image using the unchanged original logo, register it, validate PHP/index/sitemap, and separately verify live article and image URLs.

## This run's verified output
- New articles committed: 0
- New hero assets committed: 0
- Live URLs newly verified: 0
- New PR merges: 0
- Repository registry/article-format reads: 2 successful
- Open-PR searches: 7 known repositories
