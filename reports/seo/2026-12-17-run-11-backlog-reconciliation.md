# SEO publishing continuation — 17 December 2026

## This execution: repository and backlog reconciliation

No new articles were committed in this pass. The current main-branch registry and open course-guide PRs must be reconciled before adding more content; creating another article without resolving that queue risks duplicate search intent and stale registry edits.

### Confirmed repository identities
- Jaipur Engineers: `satnamkhowal/jaipurengineers.com`
- Groot Academy: `satnamkhowal/grootacademy.com` (non-empty site repository; the similarly named `satnamkhowal/grootacademy` is an empty repository)
- Forsk Coding School: `satnamkhowal/forsk-coding-school`
- Clever Ape Academy: `satnamkhowal/cleverapeacademy.com`
- Mango Engineers: `satnamkhowal/mangoengineers.com`
- Groot Software: `satnamkhowal/grootsoftware.com`
- Forsk Technologies: `satnamkhowal/forsktechnologies.com`
- Talta Software: repository not located under the supplied owner/name search; no write attempted.

### Current open PR audit (GitHub search returned up to 100)
| Repository | Open PRs returned | Course-content queue examples |
|---|---:|---|
| Jaipur Engineers | 63 | #167 full-stack institute guide; #170 SQL/Excel; #171 React/Node; #172 Python; #173 Java/JavaScript; #180 C/C++ |
| Groot Academy | 100 (search cap) | #994 internship pathway; latest results also include course-route and historical roadmap work |
| Forsk Coding School | Not yet queried against confirmed canonical repository | Confirmed repository is `forsk-coding-school`, not `forskcodingschool.com` |
| Clever Ape Academy | 14 | #39–44 marketing/design course guides; #49 GenAI exercises |
| Mango Engineers | 100 (search cap) | Data Analytics and diploma graphics/content QA queue; do not treat image-audit drafts as published blogs |
| Groot Software | 17 | #45–50 Python, data science, SQL/testing, frontend/backend, Excel/Power BI and Linux/Docker guides |
| Forsk Technologies | 31 | #48–55 SEO/paid ads, mobile, frontend frameworks, backend, AI and data science guides |
| Talta Software | unresolved | No repository identity confirmed |

### Jaipur Engineers main-branch verification
- `blogs/custom-posts.php` was fetched from main and contains an established 2027 course/project-guide registry.
- `java-csv-import-validation-jaipur-2027.php` exists on main and contains substantive content, test cases, and a Java Full Stack internal link.
- `sql-payment-reconciliation-jaipur-2027.php` exists on main and contains substantive SQL reconciliation guidance, synthetic-data caveats, query example, audit-trail guidance and Data Analytics context.
- These are source-level observations only. PHP lint, live deployment, sitemap response, canonical response and image rendering were not verified in this pass.
- The previous reported commit hashes should be independently reconciled against GitHub commit history before using them as production evidence.

### Image workflow
No new image assets were created or uploaded in this pass. Do not expose image URLs as live. For each new article, the required image remains a separate 16:9 WebP asset with a topic-specific 3–7 word headline and the exact repository logo asset; verify logo path and existing blog-image directory first.

### Next batch order
1. Reconcile the existing Jaipur Engineers PRs #167, #170–173 and #180 against current `custom-posts.php` and article files; merge/publish only non-duplicate, validated work.
2. Audit the native registries and image directories for Groot Academy, Forsk Coding School and Clever Ape Academy before selecting new topics.
3. Continue Mango Engineers, Groot Software and Forsk Technologies from their existing course-guide queues.
4. Resolve Talta Software's canonical repository identity before writing there.
5. Count only unique articles committed to main and independently verified live; drafts and open PRs do not count toward Jaipur Engineers' 500 target.

## Publication counts for this pass
- New article commits: 0
- New image commits: 0
- New live-verified articles: 0
- Jaipur Engineers verified cumulative count toward 500: unchanged / not established by this audit
