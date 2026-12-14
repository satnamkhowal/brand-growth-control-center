# Course-blog continuation audit — 15 December 2026

## Outcome

No new articles were published in this run. The canonical repositories contain substantial active SEO/content PR queues, including many course-guide batches and image-workflow work. Publishing another overlapping batch directly to `main` before those queues are reconciled would risk duplicate slugs, conflicting registry edits, and bypassing the repository's documented review policy.

## Canonical repository identities

The lock registry at `data/brand-repository-locks.json` was read and treated as authoritative.

| Brand | Canonical repository | Open PR search result |
|---|---|---:|
| Jaipur Engineers | `satnamkhowal/jaipurengineers.com` | 30 returned (search capped at 30) |
| Groot Academy | `satnamkhowal/grootacademy.com` | 30 returned (search capped at 30) |
| Forsk Coding School | `satnamkhowal/forsk-coding-school` | 30 returned (search capped at 30) |
| Mango Engineers | `satnamkhowal/mangoengineers.com` | 30 returned (search capped at 30) |
| Clever Ape Academy | `satnamkhowal/cleverapeacademy.com` | 14 returned |
| Groot Software | `satnamkhowal/grootsoftware.com` | 16 returned |
| Forsk Technologies | `satnamkhowal/forsktechnologies.com` | 30 returned (search capped at 30) |

Talta Software is not present in the canonical lock registry. No repository changes were made for a guessed Talta repository; add/confirm its canonical repository in the lock registry before implementation.

## Important queue evidence

- Jaipur Engineers: open PRs include #167 (Full Stack Development institute guide), #170 (SQL/Advanced Excel guides), #171 (React/Node guides), #172 (Python comparison), #173 (Core Java/JavaScript guides), #180 (C/C++ guides), #181–182 (course FAQ fixes), plus several internship and course SEO changes. Existing `blogs/custom-posts.php` already contains numerous 2027 entries, including Python CSV validation, MERN workflow/gallery/upload projects, and JavaScript utilities. The registry must be treated as the duplicate source of truth before adding more.
- Groot Academy: open PRs #978–982 contain the Top 5 institute draft, staged Full Stack core batch, and audience-specific Full Stack guides; #985–993 cover SQL, Power BI, Python, Java, JPA, data science, GenAI, AWS/DevOps and internship guides. PR #989 is an additional draft. Reconcile these before choosing overlapping topics.
- Forsk Coding School: open PRs #297–311 include a Full Stack draft and refreshes for MERN, DSA, C/C++, PHP, Angular, React/Node, Python/JavaScript, Core Java, SQL, Docker and Linux; #318 is current internship enquiry guidance. Image-queue coordination is also visible in #315.
- Mango Engineers: #851 is a live course-guide batch for Linux/Docker; many draft PRs #852–869 concern image assets, responsive diagrams and QA. Do not overlap with that asset audit.
- Clever Ape Academy: #38–44 cover SEO, email/content, Google Ads/social, UI/UX, Figma/graphic design and paid ads; #49 covers GenAI/AI productivity. Earlier full-stack and internship work remains in the queue.
- Groot Software: #45–50 cover Python, data science/ML, frontend/backend internships, SQL/testing, Excel/Power BI and Linux/Docker.
- Forsk Technologies: #32–55 cover testing, DevOps/SQL, Java/Spring/JPA, Excel/Power BI, C/C++/DSA, web/graphic design, marketing, mobile, frontend frameworks, PHP/Django, GenAI and Python/data science/ML.

The above are open-PR search snapshots, not proof of merge readiness. The search returned at most 30 items for several repositories, so those figures are lower bounds.

## Image and deployment status

No new featured-image assets were generated, uploaded, or verified live in this run. The Jaipur Engineers registry references existing `assets/images/blog/` assets, but that does not establish that the required exact-logo branded 16:9 images exist for every new article. No image URLs are reported as published.

No new PHP validation, sitemap test, deployment test, or live HTTP article verification was performed because no article changes were committed.

## Next actions

1. Review changed files, CI, mergeability and base/head status of the existing SEO PR queues; resolve duplicate/collision risk before starting overlapping topics.
2. Reconcile the Jaipur Engineers 2027 backlog against `blogs/custom-posts.php` and the article files, then count only unique validated live publications toward the 500 target.
3. For the other three priority sites, inventory each site's actual blog registry/index and current image directories before writing; preserve their native architecture.
4. Confirm the canonical Talta Software repository and add it to the lock registry before work.
5. Resume with a distinct, batch-sized set only after the relevant open PRs and image-audit ownership are understood. Keep drafts, PR-only work, commits and live-verified publications as separate counts.

**Verified output this run:** 0 new published articles; 0 new images; 0 new article commits; 7 canonical repositories audited for open PRs; no Talta repository mutation.


## Fresh continuation pass — 15 December 2026, 04:49 IST

### Updated open-PR inventory
A fresh repository-scoped open-PR search was run against the canonical lock registry. Search results are snapshots and several exceed the 100-result response cap; treat capped values as lower bounds.

| Canonical repository | Open PRs returned | Representative current course/content queue |
|---|---:|---|
| `satnamkhowal/jaipurengineers.com` | 63 | #167 Full Stack institute guide; #170 SQL/Excel; #171 React/Node; #172 Python; #173 Java/JavaScript; #180 C/C++; #181–182 FAQ; #147 draft enquiry/security reconciliation |
| `satnamkhowal/grootacademy.com` | 100 (capped) | #978–982 Full Stack guide batch; #985–993 SQL/Power BI/Python/Java/Data Science/GenAI/AWS/DevOps; #995 retrospective; #1010 navigation |
| `satnamkhowal/forsk-coding-school` | 100 (capped) | #297 Full Stack draft; #299–311 course-guide refreshes; #315 image-queue deduplication; #318 internship guidance; #310 consent |
| `satnamkhowal/cleverapeacademy.com` | 14 | #38–44 SEO/digital marketing/design guides; #49 GenAI; #41 internship guidance |
| `satnamkhowal/mangoengineers.com` | 100 (capped) | #851 Linux/Docker course guides; #852–869 responsive diagrams, image QA and release holds; #870 internship claims review |
| `satnamkhowal/grootsoftware.com` | 16 | #45–50 internship/course guides; #31–33 site and historical-pathway changes; #2 UAT/handover |
| `satnamkhowal/forsktechnologies.com` | 31 | #32–55 course-guide batches covering testing, DevOps, SQL, Java, design, marketing, mobile, frontend, PHP/Django, GenAI and Python/Data Science |

### Jaipur Engineers registry reconciliation signal
The current `blogs/custom-posts.php` was fetched from the default branch. A simple structural scan found 45 explicit keyed slug records but 103 `content_file` references. These counts do not agree and must not be interpreted as the number of live, unique, indexable articles. A proper PHP parse plus filesystem existence, sitemap and HTTP checks is required before reporting a cumulative count toward 500. Therefore the verified cumulative published count toward the 500 target remains **not established** in this pass.

### Canonical identity correction
The lock registry confirms Forsk Technologies is `satnamkhowal/forsktechnologies.com` (not the shortened `satnamkhowal/forsk-technologies` queried in the prior run). The corrected repository returned 31 open PRs. Talta Software did not appear in installed-repository search and is absent from `data/brand-repository-locks.json`; no repository was guessed or modified.

### Work performed and publication gate
- Refreshed open-PR inventory across all seven registered brand repositories.
- Re-read the canonical repository lock file and Jaipur Engineers blog registry.
- No new article, image, article registry entry, or publication commit was created.
- No live article/image URLs are claimed.
- Branded-image publishing remains blocked until the exact original logo assets and a safe image composition/upload workflow are available and verified. Existing image-workflow PRs (notably Forsk #315 and Mango #852–869) must be coordinated rather than overwritten.

### Next executable sequence
1. Inspect changed-file lists, branch heads, CI and mergeability for the course-blog PRs before selecting any overlapping topic.
2. Parse the Jaipur PHP registry with PHP itself; compare every entry to its article file, clean URL, sitemap and live response. Count only unique, validated live 2027 posts.
3. Inventory native blog indexes, article routes, exact logos and blog-image folders on Groot Academy, Forsk Coding School and Clever Ape Academy.
4. Resume new article batches only where both slug and search intent are absent from main and all relevant open PR branches.
5. Resolve Talta's canonical repository identity before adding it to the lock registry.

**Verified output for this continuation pass:** 0 new articles published; 0 new images published; 0 article commits; 7 canonical repositories checked for open PRs; Jaipur Engineers cumulative count toward 500 not yet verifiable.
