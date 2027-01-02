# Jaipur Course SEO — scheduled reconciliation — 2027-01-02 06:41 IST

## Run outcome

This run completed fresh public-course research and a connected GitHub audit across the seven known repositories. It did **not** add a new article or merge any PR. The reason is concrete: the current open-PR backlog already contains overlapping 2027 topics, draft content, registry work, security/release gates and image tasks. Adding another article without reconciling those branches would increase duplicate/cannibalisation risk and create more competing edits to shared registries.

No article, image or production publication is counted as new in this run.

## Fresh public course research (checked 2027-01-02)

- Jaipur Engineers course catalogue: https://jaipurengineers.com/courses — currently exposes practical course paths including DevOps, Google Ads, Java Testing, JDBC, Power BI and Servlets/JSP.
- Jaipur Engineers Java Full Stack: https://jaipurengineers.com/java-full-stack-course-jaipur — Core Java, Spring Boot, REST APIs, Hibernate, MySQL and frontend integration.
- Jaipur Engineers Data Analytics: https://jaipurengineers.com/data-analytics-course-jaipur — Excel, SQL, Power BI, Python and data visualisation.
- Groot Academy course catalogue: https://www.grootacademy.com/courses/ — Full Stack, MERN, Python and Java.
- Groot Academy Data Analytics: https://grootacademy.com/courses/data-analytics-course-jaipur/ — Excel, SQL, Python, statistics and Power BI; page currently states 16 modules and 6 projects.
- Forsk Coding School courses: https://forskcodingschool.com/courses — Java Full Stack, React, Node, Spring Boot and related paths.
- Clever Ape Academy digital marketing: https://cleverapeacademy.com/courses/digital-marketing-course-jaipur — current curriculum includes SEO, Google Ads, social, content/email, analytics and AI-assisted marketing; page states 16 weeks.
- Clever Ape Academy SEO: https://cleverapeacademy.com/courses/seo-course-jaipur — keyword research, on-page, technical/local SEO, link building and Search Console.

## Connected GitHub open-PR audit

Search API returned:
- Jaipur Engineers: 100 results (search cap; not exact total).
- Groot Academy: 100 results (search cap; not exact total).
- Forsk Coding School: 23.
- Clever Ape Academy: 27.
- Mango Engineers: 100 results (search cap; not exact total).
- Groot Software: 22.
- Forsk Technologies: 19.
- Talta: repository search `talta user:satnamkhowal` returned zero repositories. No canonical Talta repo could be verified; no write attempted.

### Jaipur Engineers — current high-priority overlap set

- [#273 Django multi-step form validation](https://github.com/satnamkhowal/jaipurengineers.com/pull/273), branch `seo/python-django-multistep-form-validation-jaipur-2027-run11`.
- [#271 replace 90 generic blog entries](https://github.com/satnamkhowal/jaipurengineers.com/pull/271), branch `seo/public-indexing-20261230`.
- [#270 Django static files deployment audit](https://github.com/satnamkhowal/jaipurengineers.com/pull/270).
- [#269 Excel XLOOKUP invoice reconciliation](https://github.com/satnamkhowal/jaipurengineers.com/pull/269).
- [#268 React optimistic UI rollback](https://github.com/satnamkhowal/jaipurengineers.com/pull/268).
- [#266 ML feature-importance stability](https://github.com/satnamkhowal/jaipurengineers.com/pull/266).
- [#265 Power Query folder combine](https://github.com/satnamkhowal/jaipurengineers.com/pull/265).
- [#264 SQL reconciliation exception report](https://github.com/satnamkhowal/jaipurengineers.com/pull/264).
- [#263 Python API pagination/retry](https://github.com/satnamkhowal/jaipurengineers.com/pull/263).
- [#262 Python timezone-aware event deduplication](https://github.com/satnamkhowal/jaipurengineers.com/pull/262).
- [#261 Python structured log redaction](https://github.com/satnamkhowal/jaipurengineers.com/pull/261).
- [#260 Python CSV schema drift](https://github.com/satnamkhowal/jaipurengineers.com/pull/260).
- [#259 Data Analytics metric dictionary](https://github.com/satnamkhowal/jaipurengineers.com/pull/259).
- [#258 Spring Boot correlation ID observability](https://github.com/satnamkhowal/jaipurengineers.com/pull/258).
- [#257 Data Analytics after BA](https://github.com/satnamkhowal/jaipurengineers.com/pull/257).

The current `blogs/custom-posts.php` was fetched from main. It contains 174 registry slug entries, including the two previously committed records `react-form-autosave-recovery-jaipur-2027` and `mern-refresh-token-rotation-jaipur-2027`. These 174 are total current registry entries, **not** 174 newly verified 2027 publications. The MERN refresh-token article file was read back successfully from main. The earlier 500-target baseline is not yet a verified live-publication count.

A duplicate-intent search found open Jaipur Engineers PRs #187, #197, #206, #210 and #221 around Java REST API idempotency, Spring Boot idempotency, inventory reservation/concurrency and API integration testing. These remain PRs and are not counted as merged/live articles. This illustrates why another adjacent idempotency article should not be created.

### Groot Academy — current recovery and content gates

- [#1040 shared footer social links](https://github.com/satnamkhowal/grootacademy.com/pull/1040).
- [#1039 recover hidden course content and 26 historical articles](https://github.com/satnamkhowal/grootacademy.com/pull/1039).
- [#1038 recover 471 verified Search Console routes and batch calendar](https://github.com/satnamkhowal/grootacademy.com/pull/1038).
- [#1035 Jaipur internship project selection draft](https://github.com/satnamkhowal/grootacademy.com/pull/1035).
- [#1032 robots/sitemap declaration consistency](https://github.com/satnamkhowal/grootacademy.com/pull/1032).
- [#1031 academy course summary PHP syntax repair](https://github.com/satnamkhowal/grootacademy.com/pull/1031).
- [#1029 academy course registry PHP parse repair](https://github.com/satnamkhowal/grootacademy.com/pull/1029).
- [#1023 Python CSV import checkpoint guide](https://github.com/satnamkhowal/grootacademy.com/pull/1023).

### Forsk Coding School

23 open PRs returned. Priority current branches:
- [#400 city sitemap reconciliation](https://github.com/satnamkhowal/forskcodingschool.com/pull/400).
- [#399 Hyderabad winter internship practice](https://github.com/satnamkhowal/forskcodingschool.com/pull/399).
- [#396 separate general/seasonal internship intent](https://github.com/satnamkhowal/forskcodingschool.com/pull/396).
- [#395 territory navigation test](https://github.com/satnamkhowal/forskcodingschool.com/pull/395).
- [#393 stale course-card image references](https://github.com/satnamkhowal/forskcodingschool.com/pull/393).
- [#390 remove tracked credential fallbacks](https://github.com/satnamkhowal/forskcodingschool.com/pull/390).
- [#364 Java JDBC transaction/rollback 2027 draft](https://github.com/satnamkhowal/forskcodingschool.com/pull/364).
- [#352 Java lessons and learning sitemap](https://github.com/satnamkhowal/forskcodingschool.com/pull/352).

### Clever Ape Academy

27 open PRs returned:
- [#67 education guide recovery and homepage canonical](https://github.com/satnamkhowal/cleverapeacademy.com/pull/67).
- [#66 remove redirected legacy URLs from sitemap](https://github.com/satnamkhowal/cleverapeacademy.com/pull/66).
- [#65 Playwright visual regression 2027](https://github.com/satnamkhowal/cleverapeacademy.com/pull/65).
- [#63 enquiry remediation draft](https://github.com/satnamkhowal/cleverapeacademy.com/pull/63).
- [#62 Playwright accessibility 2027](https://github.com/satnamkhowal/cleverapeacademy.com/pull/62).
- [#61 flaky test triage 2027](https://github.com/satnamkhowal/cleverapeacademy.com/pull/61).
- [#58 Google Ads location targeting 2027](https://github.com/satnamkhowal/cleverapeacademy.com/pull/58).
- [#57 distinct digital marketing module descriptions](https://github.com/satnamkhowal/cleverapeacademy.com/pull/57).
- [#56 local SEO citation consistency 2027](https://github.com/satnamkhowal/cleverapeacademy.com/pull/56).

### Mango Engineers

100 results returned (search cap). Current release coordination includes:
- [#1151 clean release review for FAQ/enrolment graphics](https://github.com/satnamkhowal/mangoengineers.com/pull/1151).
- [#1150 responsive FAQ/enrolment graphics QA](https://github.com/satnamkhowal/mangoengineers.com/pull/1150).
- [#1148 integrate responsive decision-map SVGs](https://github.com/satnamkhowal/mangoengineers.com/pull/1148).
- [#1147 replace legacy FAQ/enrolment placeholders](https://github.com/satnamkhowal/mangoengineers.com/pull/1147).
- [#1145 enquiry consent/CSRF security](https://github.com/satnamkhowal/mangoengineers.com/pull/1145).
- [#1144 image performance/accessibility baseline](https://github.com/satnamkhowal/mangoengineers.com/pull/1144).
- [#1136 DevOps course depth](https://github.com/satnamkhowal/mangoengineers.com/pull/1136).

### Groot Software

22 open PRs returned:
- [#61 consolidate obsolete training tags](https://github.com/satnamkhowal/grootsoftware.com/pull/61).
- [#59 clarify internship enquiry response](https://github.com/satnamkhowal/grootsoftware.com/pull/59).
- [#58 remove personal data from AI consultation URLs](https://github.com/satnamkhowal/grootsoftware.com/pull/58).
- [#57 fix Academy links and full-stack guide destinations](https://github.com/satnamkhowal/grootsoftware.com/pull/57).
- [#56 add courses and 45/60-day internship pathways](https://github.com/satnamkhowal/grootsoftware.com/pull/56).
- [#50 Linux/Docker course guides](https://github.com/satnamkhowal/grootsoftware.com/pull/50).
- [#49 Excel/Power BI project guides](https://github.com/satnamkhowal/grootsoftware.com/pull/49).
- [#48 SQL/software testing project guides](https://github.com/satnamkhowal/grootsoftware.com/pull/48).

### Forsk Technologies

19 open PRs returned:
- [#59 repair training links in 27 course guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/59).
- [#55 Python data science/ML guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/55).
- [#54 Generative AI/AI productivity guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/54).
- [#53 PHP/Django backend guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/53).
- [#39 JPA/Hibernate guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/39).
- [#38 Python stock reservation/returns analytics](https://github.com/satnamkhowal/forsktechnologies.com/pull/38).
- [#37 Figma handoff/UI/UX research](https://github.com/satnamkhowal/forsktechnologies.com/pull/37).
- [#36 JavaScript/React project guides](https://github.com/satnamkhowal/forsktechnologies.com/pull/36).
- [#35 DevOps release rehearsal/SQL enquiry reporting](https://github.com/satnamkhowal/forsktechnologies.com/pull/35).
- [#34 Docker/Linux course comparison](https://github.com/satnamkhowal/forsktechnologies.com/pull/34).

## Work completed this run

- Fresh public course pages checked and linked above.
- Connected GitHub repository list and PR search checked.
- Jaipur main registry fetched; 174 existing slug records counted.
- Existing MERN article source read back from main.
- Open PR duplicate-intent search performed for Jaipur Java idempotency/concurrency.
- No PR merged, no new article/image created, no branch overwritten, no new publication count claimed.

## Image and validation status

Exact logo preservation still requires binary asset access and image compositing; no placeholder logo or invented image URL should be used. For all already committed Jaipur entries, the hero binary, PHP lint, rendered route, sitemap and production HTTP checks need a verified release pass before live counting. The existing PR descriptions themselves flag these release gates; PR existence is not proof of validation.

## Next safe execution order

1. Reconcile and review the Jaipur Engineers PR queue in descending dependency order, starting with #271 (index/registry scope) and #273/#270 plus adjacent unique content branches. Do not merge conflicting shared-file changes without exact-head diff and checks.
2. Establish the true 500 baseline from distinct substantive 2027 articles that are merged, indexable and live—not raw registry count or PR count.
3. Close release gates for the two already committed Jaipur articles before adding overlapping React/MERN topics.
4. Prioritise Groot #1038/#1039 route/content recovery and #1029/#1031 PHP parse fixes before adding further Groot content.
5. Coordinate Forsk #393 asset repair and #396 internship intent before new Forsk imagery or internship pages.
6. Coordinate Clever Ape #67/#66 recovery/canonical work before adding further SEO guides.
7. Let Mango #1151/#1150/#1148/#1147 graphics/FAQ review settle before touching shared image and FAQ assets.
8. Continue the verified existing course-guide queues for Groot Software and Forsk Technologies.
9. Resolve Talta repository identity; current connected account search did not return a Talta repository.

## Counts

| Brand | Open PR results returned | New articles committed this run | New live verified this run |
|---|---:|---:|---:|
| Jaipur Engineers | 100 (cap) | 0 | 0 |
| Groot Academy | 100 (cap) | 0 | 0 |
| Forsk Coding School | 23 | 0 | 0 |
| Clever Ape Academy | 27 | 0 | 0 |
| Mango Engineers | 100 (cap) | 0 | 0 |
| Groot Software | 22 | 0 | 0 |
| Forsk Technologies | 19 | 0 | 0 |
| Talta Software | 0 repo results | 0 | 0 |

The 40-per-run completed-publication target remains unmet. No drafts, prompts, open PRs or unverified deploys have been included in published totals.
