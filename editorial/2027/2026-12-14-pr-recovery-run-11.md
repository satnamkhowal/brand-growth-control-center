# Course SEO recovery — 14 December 2026

## Run outcome

This run resumed from the editorial backlog by querying open pull requests in the connected repositories. No article was merged or newly published in this run: the candidate PRs below are not yet validated for the current requirement that every new 2027 campaign title include 2027, and several require live rendering or image QA. Existing open PRs must not be counted as new publications.

## Open PR inventory

Search results are capped at 100 per repository in this pass; repositories returning 100 are truncated and need pagination/refinement before the inventory can be called exhaustive.

| Repository | Open PRs returned | Notable course/content PRs |
|---|---:|---|
| satnamkhowal/jaipurengineers.com | 63 | #180 C/C++; #178/#177/#176 internship guidance; #173 Core Java/JavaScript; #172 Python; #171 React/Node; #170 SQL/Excel; #169 Power BI; #167 full stack |
| satnamkhowal/grootacademy.com | 100 (capped) | #995 Java full stack; #994 internship pathways; #993 AWS/DevOps; #992 Generative AI; #991 Data Science; #990 Flutter; #986 Python/Core Java; #985 SQL/Power BI; #984 Excel; #982 salary guides; #981 learner-segment guides; #979 after BCA |
| satnamkhowal/forsk-coding-school | 100 (capped) | #311 Linux/Docker; #309 MERN; #308 DSA; #307 C/C++; #305 PHP; #304 Angular; #303 React/Node; #302 Python/JavaScript; #300 Core Java; #299 SQL; #298 industrial training |
| satnamkhowal/cleverapeacademy.com | 14 | #49 Generative AI/productivity; #44 paid ads/web design; #43 UI/UX; #42 Figma/graphic design; #40 Google Ads/social; #39 email/content; #38 SEO; #29 analytics internship |
| satnamkhowal/mangoengineers.com | 100 (capped) | #851 Linux/Docker course guides (mergeable); #858 internal-link audit; #857 course-route audit; multiple responsive-image QA and audit PRs (#862–#868) |
| satnamkhowal/grootsoftware.com | 16 | #50 Linux/Docker guides (mergeable); #49 Excel/Power BI; #48 SQL/software testing; #47 frontend/backend internship; #46 data science/ML internship; #45 Python internship; #44 UI/UX internship |

## PR spot-checks

Fetched diffs for Jaipur Engineers #172, Groot Academy #982, Forsk #309, Clever Ape #49, Mango Engineers #851 and Groot Software #50. They contain substantive exercises or guide changes. Mergeability reported false for the first four and true for the last two. A mergeable flag alone is not QA approval. Jaipur Engineers #172's title does not include 2027; several fetched titles similarly predate the 2027 title rule. Rework titles and metadata only after checking route/canonical compatibility and avoiding duplicate indexed URLs.

## Next actions

1. Complete a diff and test review for the selected open PRs; do not merge merely because GitHub reports mergeable.
2. Add 2027 to titles only where the article genuinely targets 2027, preserving existing canonical paths unless redirects are explicitly tested.
3. Finish Mango image QA dependencies before replacing shared image infrastructure.
4. Confirm the canonical repository names/access for Forsk Technologies and Talta Software; neither was available in the connected repo list used in this run.
5. For Jaipur Engineers, reconcile the article registry and sitemap against merged/live pages before incrementing the verified 500-article count.
6. For every new image, verify exact logo asset, rendered 16:9 output, alt text, article mapping and production HTTP response. No new image was generated or uploaded in this run.

## Verified progress

New article commits in this run: **0**. New live articles verified in this run: **0**. Existing PR counts above are backlog inventory only, not publication totals.
