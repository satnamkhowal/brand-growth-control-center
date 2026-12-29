# Jaipur course SEO continuation — 30 December 2026

## Outcome

This run performed a current GitHub and public-site reconciliation. **No new article was published or counted toward the Jaipur Engineers 500-article target in this run.** No existing draft PR was merged, and no article/image URL is represented as live from this run.

## Canonical repository and backlog checkpoint

The canonical source mapping is governed by `data/brand-repository-locks.json` on central main (verified 2026-12-28). The requested Talta Software repository is not present in that lock registry; the attempted `satnamkhowal/taltasoftware.com` lookup returned 404. Do not write to a guessed or unverified repository.

The open-learning candidate inventory on this branch (checkpoint 2026-12-29) is a **discovery list, not a verified course count**:

| Brand | Canonical source | Candidate paths | Existing publications recorded in inventory |
|---|---|---:|---:|
| Jaipur Engineers | `satnamkhowal/jaipurengineers.com` | 120 | 0 |
| Mango Engineers | `satnamkhowal/mangoengineers.com` | 40 | 0 |
| Forsk Coding School | `satnamkhowal/forskcodingschool.com` | 89 | 2 |
| Groot Academy | `satnamkhowal/grootacademy.com` | 35 | 0 |
| Clever Ape Academy | `satnamkhowal/cleverapeacademy.com` | 87 | 0 |
| Groot Software | `satnamkhowal/grootsoftware.com` | 20 | 0 |
| Forsk Technologies | `satnamkhowal/forsktechnologies.com` | 37 | 0 |

Candidate paths require current-course verification and deduplication. Groot Software and Forsk Technologies candidates are service/technical-guide candidates, not automatically confirmed training courses. The central inventory currently has no Talta row.

## Current source evidence

- Jaipur Engineers main: `blogs/custom-posts.php` was fetched at blob `1b8375bf16a1bbffed26129451dfbab4aa0ed87f`; it contains 147 registered entries. This is a registry-entry count, **not** a verified count toward the 500-new-article goal. Current open SEO work includes PRs #257–#269; newest examples include [#269 XLOOKUP invoice reconciliation](https://github.com/satnamkhowal/jaipurengineers.com/pull/269), [#268 React optimistic UI rollback](https://github.com/satnamkhowal/jaipurengineers.com/pull/268), [#266 ML feature-importance stability](https://github.com/satnamkhowal/jaipurengineers.com/pull/266), and [#265 Power Query folder combine](https://github.com/satnamkhowal/jaipurengineers.com/pull/265). These are drafts and must be deduplicated/reviewed before publication.
- Groot Academy: [PR #1023](https://github.com/satnamkhowal/grootacademy.com/pull/1023) is a non-draft Python CSV import checkpoint guide; [#1031](https://github.com/satnamkhowal/grootacademy.com/pull/1031), [#1030](https://github.com/satnamkhowal/grootacademy.com/pull/1030), [#1029](https://github.com/satnamkhowal/grootacademy.com/pull/1029), and [#1028](https://github.com/satnamkhowal/grootacademy.com/pull/1028) are draft PHP/course-registry repair work. Resolve the syntax/registry lane before adding overlapping blog content.
- Forsk Coding School: [PR #352](https://github.com/satnamkhowal/forskcodingschool.com/pull/352) is non-draft Java learning-sitemap work; [#348](https://github.com/satnamkhowal/forskcodingschool.com/pull/348), [#347](https://github.com/satnamkhowal/forskcodingschool.com/pull/347), and [#346](https://github.com/satnamkhowal/forskcodingschool.com/pull/346) are draft project guides.
- Clever Ape Academy: [PR #67](https://github.com/satnamkhowal/cleverapeacademy.com/pull/67) is non-draft education-guide/canonical recovery; [#65](https://github.com/satnamkhowal/cleverapeacademy.com/pull/65), [#62](https://github.com/satnamkhowal/cleverapeacademy.com/pull/62), and [#61](https://github.com/satnamkhowal/cleverapeacademy.com/pull/61) are draft testing guides.
- Mango Engineers: the latest open queue includes the coordinated MG-02/MG-03/MG-05/MG-06 content, graphics and QA stack [#1107–#1110](https://github.com/satnamkhowal/mangoengineers.com/pull/1110). Keep the stack ordered; do not add competing image edits.
- Groot Software: [PR #56](https://github.com/satnamkhowal/grootsoftware.com/pull/56) adds academy courses and internship pathways; [#50](https://github.com/satnamkhowal/grootsoftware.com/pull/50), [#49](https://github.com/satnamkhowal/grootsoftware.com/pull/49), and [#48](https://github.com/satnamkhowal/grootsoftware.com/pull/48) contain existing technical/course-guide batches.
- Forsk Technologies: [PR #59](https://github.com/satnamkhowal/forsktechnologies.com/pull/59) repairs training links across 27 guides; [#55](https://github.com/satnamkhowal/forsktechnologies.com/pull/55) and [#54](https://github.com/satnamkhowal/forsktechnologies.com/pull/54) are existing Python/data-science and AI guide work.

## Verified public course context

- Groot Academy's current course catalogue lists Full Stack Web Development, MERN, Python, Java, Data Science & Machine Learning, Data Analytics with Python & Power BI, Power BI, Generative AI and other tracks: https://grootacademy.com/courses/
- Groot Academy's full-stack course page describes HTML/CSS/JavaScript, React, Node.js/Express, APIs, SQL/MongoDB, Git and deployment, and gives its Mansarovar address as 122/66, 2nd Floor, Madhyam Marg, Mansarovar, Jaipur 302020: https://grootacademy.com/courses/full-stack-web-development-course-in-jaipur/
- Forsk Coding School's full-stack page confirms React, Node.js, APIs, SQL/MongoDB, Git/GitHub and deployment, and advises confirming current fees and batches with the team: https://forskcodingschool.com/full-stack-development-course-jaipur
- Forsk's about page lists its Shyam Nagar address and programming/full-stack and data/AI learning paths: https://forskcodingschool.com/about

No fees, durations, batch dates or placement guarantees should be added unless checked on the exact current course page or directly with the brand.

## Image workflow status

No new image asset was generated or uploaded in this run. Existing PRs and image workflows must be reconciled before creating competing assets. For the next approved article batch, use the repository's actual logo file, existing `assets/images/blog-image/` convention where present, 16:9 topic-specific composition, a short article-matched headline, exact-logo placement, descriptive WebP filename and accurate alt text. A prompt alone is not an uploaded or live image.

## Next safe actions

1. Review and deduplicate current open source PRs against each main registry before creating any new slug.
2. Resolve current syntax/registry and ordered image-QA stacks before touching those same paths.
3. For Jaipur Engineers, establish a separate verified cumulative ledger for the 500-new-article target; count only merged-to-main articles with validated registry entries and verified live URLs.
4. Verify the exact canonical Talta repository and add it to the lock registry only after owner confirmation/evidence; do not guess.
5. Publish in small validated batches using each site's existing architecture, then record commit, article URL, image URL, PHP/index/sitemap validation and live HTTP status separately.

## Run accounting

- New validated main publications this run: **0**
- New live-verified articles this run: **0**
- New image assets uploaded/live: **0**
- Jaipur Engineers 500-target increment: **0**
- Blockers: existing overlapping/unreviewed PR stacks; current source CI/validation and merge review not established in this run; Talta canonical repository unresolved; exact original logo assets and image-upload path not verified for a new batch.
