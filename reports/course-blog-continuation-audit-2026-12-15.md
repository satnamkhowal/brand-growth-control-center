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
