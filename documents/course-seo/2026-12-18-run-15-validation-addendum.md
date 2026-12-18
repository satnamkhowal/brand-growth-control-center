# Run 15 — Validation and asset audit addendum

## New Jaipur Engineers article branch

PR #188: https://github.com/satnamkhowal/jaipurengineers.com/pull/188

- Current state: open draft; GitHub reports mergeable=true.
- Head commit: `118b9d1fb06d5124ef7d6dcc7462c061d837a8da`.
- Article source and registry were fetched back from the branch after writes; the registry contains the new slug.
- No live deployment is claimed.

## Automated validation result

Four GitHub Actions workflow runs were attached to the PR head. All four completed with failure and each returned a job with an empty `steps` array and `runner_id=0`, so no executable validation steps ran in the reported job payload:

- [Blog PHP validation](https://github.com/satnamkhowal/jaipurengineers.com/actions/runs/50255360425)
- [Java path chooser QA](https://github.com/satnamkhowal/jaipurengineers.com/actions/runs/50255360458)
- [NPE lab validation](https://github.com/satnamkhowal/jaipurengineers.com/actions/runs/50255360601)
- [Blog and NPE integration rehearsal](https://github.com/satnamkhowal/jaipurengineers.com/actions/runs/50255360611)

This is a runner/workflow execution blocker, not evidence that the article passed or failed PHP syntax. PHP lint and HTTP/browser tests remain unverified.

## Logo and image directory inventory

Recursive main-branch Git trees confirm existing image directories:

- Jaipur Engineers: `assets/images/blog-image/`; logo candidates include `assets/images/JaIpur Engineers logo on white background.jpg` and other named Jaipur Engineers logo files.
- Forsk Coding School: `assets/images/blog/`; original logo candidates include `assets/images/logos/forsk-logo-horizontal.png`, `assets/images/logos/forsk-supplied-logo.png`, and `assets/brochures/shared/logos/forsk-horizontal.png`.
- Groot Academy: `assets/images/blog/`; logo candidates include `assets/images/Groot-Logo-transparent.png` and white/black background variants.
- Clever Ape Academy: `assets/images/blogs/` and existing topic-specific WebP assets were found. The initial returned path sample did not establish which logo file should be used; inspect exact logo assets before image production.
- Mango Engineers: `assets/images/blog/` exists.
- Groot Software and Forsk Technologies: existing general image assets and logo files were found; exact blog-specific featured-image conventions still require per-repo audit.

No new image binary was generated or uploaded in this run. The Jaipur article's registry image field remains empty pending a real asset and renderer QA.

## Accounting

The only new article created this run is PR #188. It is a draft, so:
- merged articles: 0
- live article URLs verified: 0
- live image URLs verified: 0
- articles counted toward Jaipur Engineers' 500 new-live target: 0

The central Run 15 report remains the primary backlog summary: https://github.com/satnamkhowal/brand-growth-control-center/blob/main/documents/course-seo/2026-12-18-run-15.md
