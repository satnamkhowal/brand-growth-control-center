# Course SEO publishing checkpoint — 15 December 2026

## Run outcome

- New articles published to brand main branches in this run: **0**.
- New hero assets committed: **0**.
- New verified live article/image URLs: **0**.
- Reason: the priority repositories already contain substantial open article batches and overlapping course-intent work. Publishing another batch before reconciling those branches would create duplicate or cannibalizing pages. The exact original logos and an image asset upload path were not verified in this run, so the mandatory branded-hero gate was not met.
- No draft, open PR, template seed, or unverified deployment is counted as published.

## Canonical repositories

The authoritative mapping is `data/brand-repository-locks.json` (last_verified field: 2026-12-03):
- Jaipur Engineers — `satnamkhowal/jaipurengineers.com`
- Groot Academy — `satnamkhowal/grootacademy.com`
- Forsk Coding School — `satnamkhowal/forsk-coding-school`
- Clever Ape Academy — `satnamkhowal/cleverapeacademy.com`
- Mango Engineers — `satnamkhowal/mangoengineers.com`
- Groot Software — `satnamkhowal/grootsoftware.com`
- Forsk Technologies — `satnamkhowal/forsktechnologies.com`

Talta Software is not present in the canonical lock registry. Do not publish to an inferred repository; resolve ownership/repository identity first.

## Open PR inventory sampled

GitHub open-PR search returned:
- Jaipur Engineers: 60 open PRs in the first result page. Relevant course/article work includes #167–173, #180, #132, #119, #122, #124–126, #133–146. There is substantial overlap across full stack, Python, SQL, Power BI, React/Node, Java, AI/data, DevOps and internships. Inspect exact changed files and CI before deciding whether to merge or replace.
- Groot Academy: 100 open PRs in the first result page. Recent course/blog work includes #980–995, #978, #976, #971, #967, #964, #957, #956, #955, #953, #952, #951, #950, #949, #948, #946 and #938. Existing 2027 study-guide batches and image/renderer coordination work must be reconciled before new articles.
- Forsk Coding School: 100 open PRs in the first result page. Relevant current content includes #299–311, #293, #318 and internship guidance #312. **Do not touch Forsk image queue PR #315** until its separate image audit owner completes coordination.
- Clever Ape Academy: 14 open PRs. Relevant content includes #38–44, #49 and internship draft #29.
- Mango Engineers: many open learning-resource and graphic QA PRs, including #851 Linux/Docker course guides, #863 image performance inventory, and draft image/QA chains #844–860. Coordinate with those chains; do not duplicate or bypass them.
- Groot Software: open course/internship PRs #45–50 and editorial draft #40.
- Control Center itself has open supervisor and audit PRs #44–50; keep this checkpoint additive and do not merge automation/supervisor changes blindly.

Search results are a first-page inventory, not a complete branch audit. PR titles alone are not proof of file content, CI health, mergeability, or publication.

## Jaipur Engineers architecture verified

- `blogs/custom-posts.php` is the custom article registry.
- `blogs/blog-data.php` merges custom posts and contains non-indexable template seeds.
- `blogs/post.php` loads each registered content file, uses the meta description and canonical URL, and only index-enables a custom article when a substantive content file exists (unless explicitly overridden).
- `blogs/index.php` registers the normal blog listing.
- Existing registry already contains multiple 2027 articles, including Python CSV validation, MERN photo approval/gallery ordering/missing uploads, JavaScript utilities, and full-stack project/career guides. These are not counted toward the 500 target unless their live deployment is individually verified.
- A sample content file was checked: `blogs/articles/python-csv-data-validation-jaipur-2027.php`. Its structure includes intro, substantive HTML body and FAQ data.

## Next safe actions

1. Reconcile current-main and changed-file lists for the existing Jaipur Engineers 2027 article PRs first; check for duplicate slugs, registry entries, content files, canonical/meta, course links, image paths, CI and merge conflicts.
2. Count only unique substantive articles merged to main and verified live; establish the 500-target baseline from main rather than PR counts or template seeds.
3. Repeat the same dedupe/review process for Groot Academy, Forsk Coding School and Clever Ape Academy; maintain separate per-brand counts.
4. Verify original logo asset paths and each site's blog-image directory before creating graphics. Keep the original logo as a placed source asset; do not redraw it.
5. Resume publishing only after the image and editorial gates can be met. For every new hero, record a specific filename, intended path, alt text, 16:9 headline and topic-specific image prompt. A prompt is not an uploaded image.
6. Confirm Talta's canonical repository and review Forsk Technologies' live site/domain identity before assigning further publishing work.

## This run's image prompt queue (not generated or uploaded)

- Jaipur Engineers — `full-stack-roadmap-2027-jaipur-engineers.webp`; intended path: `assets/images/blog/`; headline: “Full Stack Roadmap 2027”. Prompt: 16:9 editorial technology workspace with a clear visual roadmap from HTML/CSS and JavaScript through frontend, API, database, Git and deployment; no people or characters; orange/black brand palette; place the verified original Jaipur Engineers logo unchanged; crisp short headline, generous negative space.
- Groot Academy — `python-course-projects-2027-groot-academy.webp`; intended path: existing verified blog-image directory pending inspection; headline: “Python Projects 2027”. Prompt: 16:9 clean programming workspace showing a Python editor, CSV validation table and test checklist; no people or characters; blue/green palette; place the verified original Groot Academy logo unchanged.
- Forsk Coding School — `mern-course-roadmap-2027-forsk.webp`; intended path: existing verified blog-image directory pending inspection; headline: “MERN Roadmap 2027”. Prompt: 16:9 structured frontend/API/database/deployment visual with indigo/yellow palette; no people or characters; place the verified original Forsk Coding School logo and tagline unchanged.
- Clever Ape Academy — `digital-marketing-analytics-2027-clever-ape.webp`; intended path: existing verified blog-image directory pending inspection; headline: “Marketing Analytics 2027”. Prompt: 16:9 analytics dashboard concept with campaign funnel, search, paid and social channel panels; no people or characters; green/white palette; place the verified original Clever Ape Academy logo unchanged.

These prompts are planning notes only; no image generation, repository asset commit, article commit, sitemap change or live rendering verification occurred in this run.
