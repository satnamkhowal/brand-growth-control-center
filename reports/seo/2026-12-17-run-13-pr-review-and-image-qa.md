# Jaipur Course SEO — continuation run 13
Date: 2026-12-17

## Execution result
No article or image was merged/published in this run. Existing candidate PRs were inspected at file level and publication-blocking issues were posted as GitHub comments. This avoids promoting drafts with incorrect indexing or image claims.

## Current open-PR inventory
GitHub search query: `is:open`, sorted by updated time. Search returns at most 100 results, so 100 is a cap, not an exact total.

| Brand | Repository | Open PRs returned | Coverage note |
|---|---|---:|---|
| Jaipur Engineers | satnamkhowal/jaipurengineers.com | 63 | Existing course-guide batch and other site work |
| Groot Academy | satnamkhowal/grootacademy.com | 100 (cap) | Full Stack, programming, AI, cloud, marketing and course audits |
| Forsk Coding School | satnamkhowal/forsk-coding-school | 100 (cap) | Full Stack, SQL, Java, Python, JS, React, Node, PHP, DSA, MERN, Docker/Linux |
| Clever Ape Academy | satnamkhowal/cleverapeacademy.com | 14 | SEO, content/email, Ads, Figma, UI/UX and GenAI |
| Mango Engineers | satnamkhowal/mangoengineers.com | 100 (cap) | Existing content and image-QA queues need separation |
| Groot Software | satnamkhowal/grootsoftware.com | 17 | Python, data science/ML, internships, SQL/testing, Excel/Power BI, Linux/Docker |
| Forsk Technologies | satnamkhowal/forsktechnologies.com | 31 | Programming, cloud, marketing, mobile, frameworks, PHP/Django, AI/data science |
| Talta Software | unresolved | — | No verified repository identity; no write attempted |

## File-level QA performed
### Jaipur Engineers PR #180
Files confirmed:
- `blogs/articles/c-course-jaipur-sensor-readings.php`
- `blogs/articles/cpp-course-jaipur-library-loans.php`
- `blogs/custom-posts.php`
- two Markdown hero prompts under `marketing/jaipur-course-guides/`

Patch review found both article titles omit 2027 and both registry entries point to the same generic `assets/images/blog/5.jpg` with generic alt text. The article exercises are practical, but image uniqueness/accuracy and required title metadata need correction. QA comment posted:
https://github.com/satnamkhowal/jaipurengineers.com/pull/180#issuecomment-7792632568

### Groot Academy PR #978
File confirmed: `blogs/top-full-stack-development-training-institutes-jaipur/index.php` plus image path in the PR.
Patch review found `robots=noindex,follow`, which conflicts with indexable SEO publication. The article also lists named institute branches/locations and course pathways; these need source verification or qualification. QA comment:
https://github.com/satnamkhowal/grootacademy.com/pull/978#issuecomment-7792633042

### Forsk Coding School PR #309
Files confirmed:
- `blog/best-mern-stack-course-in-jaipur-for-aspiring-developers/index.php`
- `blog/blog-index.json`
- Markdown hero prompt under `marketing/jaipur-course-guides/`

Patch review found the article title/H1 omit 2027. The Markdown file is an image prompt, not a generated WebP asset. The prompt proposes `blog/images/best-mern-stack-course-in-jaipur-for-aspiring-developers.webp`; file existence and logo fidelity must be verified before reporting an image. QA comment:
https://github.com/satnamkhowal/forsk-coding-school/pull/309#issuecomment-7792633767

### Clever Ape Academy PR #38
Files confirmed:
- `blogs/compare-seo-courses-jaipur-search-intent-demo.php`
- `blogs/_blog-data.php`
- sitemap and Markdown hero prompt

Patch review found the title/meta omit 2027 and the article body asserts a precise street address. That address needs current official-source verification or removal. QA comment:
https://github.com/satnamkhowal/cleverapeacademy.com/pull/38#issuecomment-7792634335

## Branch search
A targeted branch search for blog/SEO/course terms returned no matching branches for the seven identified repositories. This does not establish that no other branches exist; the branch search query is not a complete branch inventory.

## Image workflow
No new image was generated or uploaded. Do not treat Markdown prompts as images.
- Jaipur C: `c-course-jaipur-sensor-readings-hero.md`; intended image should be a distinct 16:9 C sensor-log visual with exact original Jaipur Engineers logo and a readable “C Programming 2027” headline.
- Jaipur C++: `cpp-course-jaipur-library-loans-hero.md`; distinct 16:9 library-loan/object-model visual with exact original logo and “C++ Course 2027” headline.
- Forsk MERN: `best-mern-stack-course-in-jaipur-for-aspiring-developers-hero.md`; 16:9 stock-transfer visual, exact original Forsk logo and “MERN Stack 2027” headline. Prompt path is not proof of a real asset.
- Groot Full Stack: PR #978 proposes `blogs/top-full-stack-development-training-institutes-jaipur/images/top-full-stack-development-training-institutes-jaipur.webp`; verify image bytes and original logo before using.
- Clever Ape SEO: prompt exists in the PR; actual image and logo fidelity remain unverified.

## Publication accounting
- New articles merged to main: 0
- New image assets merged: 0
- New live-verified article URLs: 0
- New live-verified image URLs: 0
- Jaipur Engineers cumulative verified count toward 500: unchanged; this audit does not establish the baseline count.
- Priority batch target credit this run: Jaipur Engineers 0/10; Groot Academy 0/10; Forsk Coding School 0/10; Clever Ape Academy 0/10.
- No drafts, open PRs, prompts or template seeds counted as publications.

## Next queue
1. Reconcile and correct the four PRs above; verify CI, complete diff, exact logo assets, image bytes, index/sitemap/canonical and live route before merge.
2. Continue Jaipur Engineers with non-overlapping full-stack/MERN, data analytics, AI/data science, Java, Python and internship intents after registry-wide slug check.
3. Continue remaining Groot and Forsk course-by-course guides after comparing current main and all open PRs.
4. Resume Mango Engineers, Groot Software and Forsk Technologies backlog; identify Talta Software repository before any write.
