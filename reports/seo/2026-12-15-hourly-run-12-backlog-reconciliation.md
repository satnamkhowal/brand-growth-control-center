# Jaipur Course SEO — Hourly Run 12: live backlog reconciliation

Date: 15 December 2026

## Scope
Resumed from the prior control-center audit and re-queried GitHub open pull requests directly for the seven locked site repositories. This is a capped, most-recent-updated search (up to 30 PRs per repository), not a complete historical backlog or full branch inventory. Talta Software remains outside the canonical lock registry and was not written to.

## Current open PR snapshot

### Jaipur Engineers — satnamkhowal/jaipurengineers.com
Observed open PRs include:
- #182 shared course FAQ heading
- #180 C sensor log and C++ library-loan guides (5 files, +52; API currently reports mergeable=false)
- #179 local enquiry capture
- #178 summer internship guidance
- #177 internship enquiry guidance
- #176 winter internship enquiry guidance
- #173 Core Java waitlist and JavaScript timer guides (4 files, +54; mergeable=false)
- #172 Python course comparison (3 files, +32; mergeable=false)
- #171 React frontend and Node backend comparison
- #170 SQL and Advanced Excel guides (4 files, +54; mergeable=false)
- #169 Power BI portfolio test (3 files, +34; mergeable=false)
- #167 Full Stack institute comparison (3 files, +97; mergeable=false)
- #168 legacy Python URL consolidation
- #147 confirmed-only batches and form fixes
- #146–#133 course SEO/link clarification PRs (including AWS, DevOps, Linux, Docker, Kubernetes, security, QA, React and JavaScript)
- #132 Data Analytics Internship editorial draft

The 2027 registry remains the source of truth for duplicate checking. No cumulative live-publication count was inferred from open PRs.

### Groot Academy — satnamkhowal/grootacademy.com
Observed content-related work includes #995 Java retrospective, #994 internship pathway linking, #990 Flutter SEO audit, #989 accessible form-error draft, #988 C lab roadmap draft, #987 JPA SEO audit, #983 Spring Boot audit draft, #978 Top 5 Full Stack Institutes 2027 draft (draft=true, +102), #976 staged Full Stack article batch draft, #974 CEH audit, #971 AWS audit draft, #967 Figma audit draft, #964 Docker audit draft, and several course SEO/a11y changes. #978 is explicitly draft and must not be counted as published.

### Forsk Coding School — satnamkhowal/forsk-coding-school
Observed open work includes #320 and #310 consent/security, #318 internship expectations, #315 image-queue dedupe, #314 attribution minimization, #311 Docker/Linux guides, #309 MERN guide, #308 DSA, #307 C/C++, #305 PHP, #304 Angular, #303 React/Node, #302 Python/JavaScript, #300 Core Java, #299 SQL, #298 industrial training, #297 Full Stack draft, and multiple enquiry/security changes. #303 changes existing article metadata/content; reconcile against current main before any competing rewrite.

### Clever Ape Academy — satnamkhowal/cleverapeacademy.com
Observed content PRs: #49 generative AI and AI productivity exercises; #44 paid ads/web design comparisons; #43 UI/UX; #42 Figma/graphic design; #40 Google Ads/social media; #39 email/content marketing; #38 SEO comparison; #29 digital marketing analytics internship draft; #24 Full Stack draft; plus #41 internship guidance and #27 Salesforce cards. #49 adds two course-specific article registry entries and must be checked against main before creating overlapping AI content.

### Mango Engineers — satnamkhowal/mangoengineers.com
Observed queue is heavily weighted toward draft diagram QA and technical audits: #875/#874/#873 Java-vs-Node diagram QA; #870 internship-duration correction; #863 image inventory draft; #858 internal-link audit; #857 course-route audit; plus Data Analytics and Kotlin QA branches. Do not add graphics until the image audit and course-route audit are reconciled.

### Groot Software — satnamkhowal/grootsoftware.com
Observed course-guide batch: #50 Linux/Docker, #49 Advanced Excel/Power BI, #48 SQL/software testing, #47 frontend/backend internships, #46 Data Science/ML internships, #45 Python internship, #44 UI/UX internship preparation. Also #40 internship editorial draft and several site UX/SEO changes.

### Forsk Technologies — satnamkhowal/forsktechnologies.com
Observed content batch #55 through #32 covers Python/Data Science/ML, GenAI, PHP/Django, Next.js/Node, Angular/Vue, React Native, Android/iOS, SEO/paid ads, Google Ads/social, content/email, web/graphic design, spoken English, C/C++/DSA, Kubernetes/AWS, Excel/Power BI, Spring Boot, JPA/Hibernate, Python analytics, Figma/UI/UX, JavaScript/React, DevOps/SQL, Docker/Linux and software testing. #27 Full Stack comparison and #31 AI/ML internship are drafts.

## PR-level validation sample
Fetched PR metadata and diffs for Jaipur Engineers #180, #173, #172, #170, #169, #167; Groot Academy #978; Forsk Coding School #303; Clever Ape Academy #49.
- All six sampled Jaipur PRs currently returned mergeable=false. They were not merged.
- Groot Academy #978 is a draft and returned mergeable=false.
- Forsk #303 and Clever Ape #49 are open and returned mergeable=false.
- A false mergeable value is not treated as proof of a specific conflict cause; check current branch/base and CI before action.

## Work completed in this run
- Fresh open-PR searches: 7 canonical site repositories.
- PR detail/diff samples inspected: 9.
- New site articles committed: 0.
- New image binaries committed: 0.
- PRs merged: 0.
- Live article/image HTTP checks: 0.
- New validated publications counted toward Jaipur Engineers' 500 target: 0.

## Why no new articles were pushed
Current open PRs cover the exact high-priority intents (Full Stack institutes, Python, Java, SQL/Excel, Power BI, React/Node, AI/GenAI and marketing). Sampled PRs are not merge-ready according to GitHub's current mergeability response. Writing parallel replacements now would risk slug, registry and canonical duplication. No claim of completed publishing is made.

## Next execution
1. Inspect exact changed-file lists, CI checks, base/head commits and branch freshness for the overlapping PR batches.
2. Rebase/fix only where the repository's existing workflow authorizes it; merge only after review, checks and PHP/index/image validation.
3. Once main and open-PR slug inventories are reconciled, select genuinely uncovered 2027 search intents and write original brand-specific batches.
4. Verify original logo and image assets before creating branded hero binaries; do not count Markdown prompts as image files.
5. Verify live article and image HTTP/render output separately from GitHub commit existence.
6. Add Talta only after its canonical repository is confirmed in `data/brand-repository-locks.json`.
