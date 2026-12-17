# Jaipur Course SEO — execution run 11

Date: 17 December 2026

## Verified execution outcome
- New articles committed to main in this run: 0.
- New production-live articles verified in this run: 0.
- Jaipur Engineers 2027 target: 500; this run adds 0 verified publications.
- The previously committed Java Spring Boot API rate-limiting article is registered on Jaipur Engineers main, but its configured hero asset is absent. Open PR #185 documents the renderer regression and required QA; do not count it as newly published in this run or claim its image is live.

## Jaipur Engineers backlog and blockers
- PR #180: C sensor log and C++ library loan guides; open.
- PR #185: optional hero-image renderer guard; open draft. Evidence says the Java rate-limiting article's hero file is absent and registry image is empty.
- PR #147: large current-main reconciliation; open draft and owns shared tracker coordination. Avoid editing files claimed by that branch until reconciled.
- Other open work includes #177/#178 internship content, #182 course FAQ correction, and separate enquiry/security/performance work. These are not all blog articles and must not be counted as publications.

## Other repositories — open content PRs discovered
- Groot Academy: #978 Top 5 Full Stack Development Institutes in Jaipur 2027; #994 internship guidance; #990 Flutter SEO audit; #988 C programming lab roadmap; #989 accessible form error guide; plus English Speaking route work. Pending until reviewed/merged and production verified.
- Forsk Coding School: latest open PR search returned #323, an operations/timetable checkpoint; no course-blog PR surfaced in this limited query.
- Clever Ape Academy: #49 Generative AI / AI productivity; #44 paid ads and web design; #43 UI/UX; #42 Figma / graphic design; #40 Google Ads / social media; #39 email/content marketing; #38 SEO course comparison; #41 winter internship; #24/#29 drafts. Inspect diffs before new topics.
- Mango Engineers: open drafts include Data Analytics roadmap (#793/#806), Git/GitHub collaboration (#835), and diploma graphics/FAQ QA (#882, #890, #891, #894).
- Groot Software: #50 Linux/Docker, #49 Advanced Excel/Power BI, #48 SQL/software testing, #47 frontend/backend internship, #46 data science/ML internship, #45 Python internship, #44 UI/UX internship.
- Forsk Technologies: #55 Python/data science/ML, #54 generative AI, #53 PHP/Django, #52 Next.js/Node.js, #51 Angular/Vue, #50 React Native, #49 Android/iOS, #48 SEO/paid ads, #47 Google Ads/social, #46 content/email, #45 web/graphic design, #44 spoken English/personality development.
- Talta Software: exact repository was not found in connected repository search; identity unresolved.

## Image workflow
- No hero image assets were generated or uploaded in this run.
- Jaipur Engineers PR #185 records the missing asset: assets/images/blog-image/java-spring-boot-api-rate-limiting-jaipur-2027.webp.
- Do not expose a guessed image URL. Verify original logo files and image pipeline before creating branded assets.

## Next actions
1. Review PR diffs and merge readiness before creating overlapping topics, especially Jaipur Engineers #180 and the course-guide batches on other sites.
2. Resolve Jaipur Engineers #185 with PHP lint, rendered-route test and exact-head CI before adding further empty-image registry entries.
3. Identify Talta Software's exact connected repository.
4. Inspect each priority site's real blog registry and architecture before writing; do not assume all use blogs/custom-posts.php.
5. Count only unique articles merged to main and confirmed live by HTTP/render checks. Keep source commits, merged status and production-live status separate.