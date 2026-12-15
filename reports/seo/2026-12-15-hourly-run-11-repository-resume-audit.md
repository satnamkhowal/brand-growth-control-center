# Jaipur Course SEO — Repository Resume Audit (15 December 2026, 19:41 IST)

## Scope and safety
This run resumed from the canonical repository lock file in `data/brand-repository-locks.json`. All repository writes are restricted to the locked canonical repositories. This audit itself is recorded in the control-center repository only. No site source files were changed in this run because the existing open PR backlog already contains overlapping course/article work and must be reconciled before creating more duplicates.

## Canonical repositories confirmed
- Jaipur Engineers — `satnamkhowal/jaipurengineers.com`
- Groot Academy — `satnamkhowal/grootacademy.com`
- Forsk Coding School — `satnamkhowal/forsk-coding-school`
- Clever Ape Academy — `satnamkhowal/cleverapeacademy.com`
- Mango Engineers — `satnamkhowal/mangoengineers.com`
- Groot Software — `satnamkhowal/grootsoftware.com`
- Forsk Technologies — `satnamkhowal/forsktechnologies.com`

The lock registry does not contain a Talta Software entry. A connected-repository search for “Talta Software” returned no repository. Do not write to a guessed Talta repository until its canonical identity is added to the lock registry.

## Jaipur Engineers: current native registry
Read `blogs/custom-posts.php` from main. It already contains recent 2027 project guides including SQL cohort retention, Excel inventory reorder point, Power BI enquiry funnel, Python CSV validation, MERN photo approval, JavaScript banner safe area, ICS calendar export, Hindi character counting, URL redirect history, interview debugging, industrial training, and the Java idempotent order API slug. The Java idempotent order API article source exists on main at:
https://github.com/satnamkhowal/jaipurengineers.com/blob/main/blogs/articles/java-idempotent-order-api-jaipur-2027.php

This confirms repository source existence only. It does not prove PHP lint, production deployment, HTTP availability, sitemap fetch, or visual rendering. Do not increment the 500-article verified-live counter from source presence alone.

## Open PR backlog — selected directly observed items
GitHub open-PR searches returned the following overlapping content work (not exhaustive; search results were capped):
- Jaipur Engineers: #180 C sensor log + C++ library-loan guides; #173 Core Java workshop waitlist + JavaScript reading timer; #172 Python course comparison; #170 SQL + Advanced Excel comparison; #169 Power BI portfolio test; #167 Full Stack institute guide; #112 BroadcastChannel guide; #72 promises/async-await guide.
- Groot Academy: #988 C programming lab roadmap draft; #989 accessible form-error guide draft; #913 shared-head dedupe; #782 Python runnable snippets; #660 diagrams for recovered lessons. The repository also has many blog-factory and QA PRs; reconcile the current-main successors before content merges.
- Forsk Coding School: #303 React/Node guides; #302 Python/JavaScript beginner project guides; #300 Core Java comparison; #299 SQL comparison; #298 industrial-training guide (draft); #297 Full Stack syllabus/project-evidence guide (draft).
- Clever Ape Academy: #49 generative AI + AI productivity exercises; #44 paid ads + web design comparisons; #43 UI/UX delivery-address guide; #42 Figma + print-proof guides; #40 Google Ads + social media comparisons; #39 email/content marketing comparisons; #38 SEO course comparison.
- Mango Engineers: #875/#874/#873 Java vs Node diagram/QA work; #870 internship-duration claim correction; #863 image inventory draft; #858 internal-link audit; #857 missing dedicated course-route audit; #855 JPG/WebP asset audit.
- Groot Software: #50 Linux/Docker, #49 Advanced Excel/Power BI, #48 SQL/software testing, #47 frontend/backend internship, #46 data science/ML internship, #45 Python internship, #44 UI/UX internship preparation.
- Forsk Technologies: #55 Python/data science/ML, #54 generative AI/productivity, #53 PHP/Django, #52 Next.js/Node, #51 Angular/Vue, #50 React Native/mobile, #49 Android Kotlin/iOS, #48 SEO/paid ads, #47 Google Ads/social, #46 content/email, #45 web/graphic design, #44 spoken English/personality development, #43 C/C++/DSA, #42 Kubernetes/AWS, #41 Excel/Power BI, #40 Spring Boot, #39 JPA/Hibernate, #38 Python stock reservation/returns analytics.

## Branch inventory caveat
Branch searches found relevant blog branches in Jaipur Engineers, Groot Academy, Clever Ape Academy and Mango Engineers. The Groot Academy search returned a continuation cursor, and Clever Ape's returned cursor also indicates more results. Forsk Coding School, Groot Software and Forsk Technologies returned no branches matching the literal query “blog”; this is not proof that no relevant branches exist. Branch audit remains incomplete until pagination and PR-head comparison are completed.

## This run's result
- New site articles committed: 0
- New image binaries committed: 0
- Site PRs merged: 0
- Site deployments/live URLs verified: 0
- New validated publications counted toward Jaipur Engineers' 500 target: 0

No quota has been claimed. Existing PRs contain enough overlapping material that starting another 40-article batch without reconciling their slugs, registries and exact branch heads would create duplication risk.

## Next actions
1. Finish paginated branch inventory and compare each content PR head against current main.
2. Read the changed files and registry/sitemap entries for candidate PRs; merge only non-draft, non-overlapping work after CI, PHP lint, image existence and rendered checks.
3. Resume fresh article creation only for search intents absent from both main registries and open PRs.
4. Complete actual 16:9 branded WebP assets with original logo files before enabling featured images/indexation.
5. Verify production article and image URLs independently; only then update per-brand cumulative publication counters.
6. Resolve Talta Software's canonical repository identity before any repository write.
