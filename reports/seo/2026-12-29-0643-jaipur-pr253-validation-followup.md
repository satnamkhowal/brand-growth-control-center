# Jaipur Engineers PR #253 — validation follow-up
Date: 2026-12-29 06:43 IST

## PR state verified
- PR: https://github.com/satnamkhowal/jaipurengineers.com/pull/253
- Title: Add Java database migration project guide for Jaipur 2027
- State: open; draft=true; mergeable=true; base=main.
- Head branch: seo/java-spring-boot-zero-downtime-migrations-jaipur-2027-run11
- Head SHA: 631c1e42aa0ef2a13afd845dfbb55813bce1742c
- Changed files: blogs/articles/java-spring-boot-zero-downtime-migrations-jaipur-2027.php; blogs/custom-posts.php; docs/blog-image-prompts/java-spring-boot-zero-downtime-migrations-jaipur-2027.md.
- Article already contains substantial expand-and-contract migration guidance, restartable bounded backfill, compatibility, validation, rollback, test plan and FAQ. It is not a new article for this run and remains unmerged.

## Failed validation workflows on exact PR head
Four workflow runs attached to the PR head were queried:
- Java path chooser QA, run 240 / run id 52377665102: failed; job contract, id 162009768934.
- Blog and NPE integration rehearsal, run 155 / run id 52377665059: failed; job php-render, id 162009769176.
- Blog PHP validation, run 160 / run id 52377665031: failed; job php-render, id 162009769809.
- NPE lab validation, run 162 / run id 52377665040: failed; job php-render, id 162009769217.
- Attempt to retrieve job logs returned Azure BlobNotFound (HTTP 404) on 2026-12-29T01:15:03Z. Exact failing log lines are therefore unavailable in this run. Do not infer a PHP syntax cause or change files blindly.

## Logo/image verification
- Repository assets/images directory contains multiple similarly named Jaipur Engineers logo files, including several white/black background variants and logo-dark/lite variants. The connector cannot visually render those binary assets in this run, and there is no unambiguous approved source selection from filenames alone.
- PR #253 image prompt exists, but featured-image field is empty. Do not fabricate or redraw the logo. Image binary, optimized WebP, visual logo check, alt text mapping and live image URL remain pending.

## Current disposition
- Keep PR #253 as draft. Do not merge or count it among 500 published Jaipur articles.
- Next attempt should inspect workflow YAML and the failing job steps; retry log retrieval only after a fresh run generates a new log blob. Validate PHP locally/CI and render the article route before changing draft status.
- No new article, image or live URL was created by this follow-up.

Evidence: connected GitHub PR metadata, changed-file list, commit workflow-run collection, workflow job collection and repository assets directory.