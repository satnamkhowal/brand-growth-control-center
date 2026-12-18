# SEO Prompt Registry

Run prompts one at a time against the brand and repository named in the prompt. Use the model guidance as a routing preference, not as a claim that a specific model is available.

## Prompt 01 — Repository and deployment audit
**Model:** reasoning-capable coding model  
**Use:** first run for every verified brand.

> Inspect the canonical repository for [BRAND], domain [DOMAIN], repository [OWNER/REPO]. Determine the default branch, latest commit, framework, SEO entry points, CI checks, hosting/deployment configuration and latest successful deployment. Do not modify files. Return evidence links and a prioritized P0/P1/P2 backlog.

## Prompt 02 — Technical SEO implementation
**Model:** coding model  
**Use:** after Prompt 01 and only on an approved branch.

> Implement the approved technical SEO backlog for [BRAND] in [OWNER/REPO]. Inspect existing conventions first. Add or correct title/meta, canonical URLs, robots.txt, sitemap, Open Graph/Twitter metadata, structured data, image alt text and internal links as applicable. Preserve routing and design. Run the project checks/build. Return changed files, test output, PR/commit and preview/deployment evidence.

## Prompt 03 — Local SEO and entity consistency
**Model:** research + reasoning model  
**Use:** after technical baseline.

> Audit [BRAND] for local SEO in [CITY/REGION]. Compare only verified website facts and owner-provided business data. Produce NAP/entity inconsistencies, location/service page gaps, LocalBusiness/Organization schema recommendations, GBP actions and a prioritized implementation list. Do not invent addresses, ratings, ownership or reviews.

## Prompt 04 — AEO/GEO content
**Model:** research + writing model  
**Use:** after entity facts are verified.

> Create an AEO/GEO content plan for [BRAND] covering user questions, concise answer blocks, FAQs, entity definitions, supporting pages, schema opportunities and internal links. Avoid keyword stuffing, duplicate pages, unsupported claims and copied text. Provide publish-ready drafts only after the canonical facts are confirmed.

## Prompt 05 — Conversion and measurement
**Model:** coding + analytics model  
**Use:** after technical SEO.

> Audit [BRAND] conversion paths and measurement. Verify CTAs, forms, phone/WhatsApp links, thank-you states, consent, analytics events, Search Console readiness and lead attribution. Propose minimal safe changes, then implement only approved changes in the canonical repository with tests and evidence.

## Prompt 06 — Validation and release gate
**Model:** coding/reasoning model  
**Use:** before merge/deploy.

> Validate the SEO change for [BRAND] in [OWNER/REPO]. Review diff, run tests/build, inspect generated HTML/routes, check metadata/schema/sitemap/robots, confirm no secrets or unrelated changes, and verify preview/live deployment. Return PASS, CONDITIONAL or BLOCKED with evidence and exact next action.

## Prompt 07 — Hourly controller report
**Model:** fast reasoning model  
**Use:** every hour.

> Read the central controller registry and latest execution evidence for all verified brands. Report only meaningful changes since the previous report: completed work, new commits/PRs, CI/deploy changes, blockers, failures, risks and next actions. Include timestamp in Asia/Kolkata and brand/repository evidence. If nothing changed, say “No material change” and list the next scheduled/queued action. Never claim a deploy, ranking gain or SEO result without evidence.
