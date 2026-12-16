# Jaipur Course SEO Workflow — Run 11

**Checked:** 2026-12-16 17:47 IST  
**Result:** repository and backlog reconciliation; no new article publication in this run.

## Repository map and inspected open work

| Brand | Repository | Open PRs inspected | Notes |
|---|---|---:|---|
| Jaipur Engineers | [jaipurengineers.com](https://github.com/satnamkhowal/jaipurengineers.com) | 30 | Native registry confirmed at `blogs/custom-posts.php`. |
| Groot Academy | [grootacademy.com](https://github.com/satnamkhowal/grootacademy.com) | 8 | #994 internship pathways; #990 Flutter SEO audit; #1013 is a retrospective dated 2013, not a 2027 target. |
| Forsk Coding School | [forsk-coding-school](https://github.com/satnamkhowal/forsk-coding-school) | 8 | #311 Docker/Linux and #309 MERN guides; #315 image queue deduplication is a coordination dependency. |
| Clever Ape Academy | [cleverapeacademy.com](https://github.com/satnamkhowal/cleverapeacademy.com) | 8 | AI/productivity, paid ads/web design, UI/UX, Figma/graphic design and marketing guides. |
| Mango Engineers | [mangoengineers.com](https://github.com/satnamkhowal/mangoengineers.com) | 8 | Current visible work dominated by diploma image mapping and QA stack #878–885. |
| Groot Software | [grootsoftware.com](https://github.com/satnamkhowal/grootsoftware.com) | 8 | Linux/Docker, Excel/Power BI, SQL/testing and internship preparation guides. |
| Forsk Technologies | [forsktechnologies.com](https://github.com/satnamkhowal/forsktechnologies.com) | 8 | Chained editorial series spans Python/AI, PHP/Django, Next/Node, frontend frameworks, mobile, marketing, design and programming labs. |
| Talta Software | **Not found** | — | GitHub repository search for `user:satnamkhowal Talta` returned no repository. Do not guess its name. |

These are inspected-window counts, not total open-PR counts.

## Jaipur Engineers — exact state

- Default branch is `main`; authenticated push permission confirmed.
- `blogs/custom-posts.php` fetched from main; blob SHA: `c2e688ed2169d82ff8f9a9619697ac0e40c30392`.
- Current registry already includes 2027 guides for Python forecast backtesting, SQL cohort retention, Excel reorder points, Power BI funnel reporting, Python CSV validation and several MERN/JavaScript portfolio exercises. Check it before selecting further topics.
- MERN inventory reservation source exists on main: [article PHP](https://github.com/satnamkhowal/jaipurengineers.com/blob/main/blogs/articles/mern-inventory-reservation-concurrency-jaipur-2027.php). It covers conditional atomic stock updates, idempotency and concurrency tests. Source presence is not live-render verification.
- Current open editorial PRs include [#180 C/C++ labs](https://github.com/satnamkhowal/jaipurengineers.com/pull/180), [#173 Core Java/JavaScript](https://github.com/satnamkhowal/jaipurengineers.com/pull/173), [#172 Python comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/172), [#171 React/Node comparisons](https://github.com/satnamkhowal/jaipurengineers.com/pull/171), [#170 SQL/Excel](https://github.com/satnamkhowal/jaipurengineers.com/pull/170), [#169 Power BI portfolio](https://github.com/satnamkhowal/jaipurengineers.com/pull/169), [#167 Full Stack institute guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/167). Several connector responses mark these non-mergeable; do not force merge or count as published.
- Other branches include stacked/draft form-security work. #183 is stacked on #147; security PR notes explicitly leave consent/CSRF/database verification unresolved. Keep separate from editorial release work.

## Other brand PR examples

- Groot Academy: [#994](https://github.com/satnamkhowal/grootacademy.com/pull/994), [#990](https://github.com/satnamkhowal/grootacademy.com/pull/990), [#1013](https://github.com/satnamkhowal/grootacademy.com/pull/1013).
- Forsk Coding School: [#311](https://github.com/satnamkhowal/forsk-coding-school/pull/311), [#309](https://github.com/satnamkhowal/forsk-coding-school/pull/309), [#315 image queue](https://github.com/satnamkhowal/forsk-coding-school/pull/315).
- Clever Ape Academy: [#49 AI/productivity](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49), [#44 paid ads/web design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44), [#43 UI/UX](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43), [#42 Figma/design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42).
- Mango Engineers: [#882 catalogue QA](https://github.com/satnamkhowal/mangoengineers.com/pull/882), [#883 image mapping](https://github.com/satnamkhowal/mangoengineers.com/pull/883), [#884–885 QA](https://github.com/satnamkhowal/mangoengineers.com/pull/884).
- Groot Software: [#50 Linux/Docker](https://github.com/satnamkhowal/grootsoftware.com/pull/50), [#49 Excel/Power BI](https://github.com/satnamkhowal/grootsoftware.com/pull/49), [#48 SQL/testing](https://github.com/satnamkhowal/grootsoftware.com/pull/48), [#47 internship preparation](https://github.com/satnamkhowal/grootsoftware.com/pull/47).
- Forsk Technologies: [#55 Python/data science/ML](https://github.com/satnamkhowal/forsktechnologies.com/pull/55), [#54 GenAI](https://github.com/satnamkhowal/forsktechnologies.com/pull/54), [#53 PHP/Django](https://github.com/satnamkhowal/forsktechnologies.com/pull/53), [#52 Next/Node](https://github.com/satnamkhowal/forsktechnologies.com/pull/52).

## Image workflow

No new image binaries were created or uploaded. Exact logo files, current image directories, visual rendering and live image URLs were not verified for every brand. Forsk image work must coordinate with PR #315. Future image batches must inspect the real logo and image directory, use the exact unchanged logo, create distinct 16:9 topic-specific assets with the approved readable headline, and verify committed and live URLs separately.

## Verified output this run

- New articles committed: **0**
- New image assets committed: **0**
- Live article URLs newly verified: **0**
- Article commits: **none**
- This report is backlog/state tracking only. It does not count toward the Jaipur Engineers 500-article goal or the four-site 10-per-run goal.

## Next batch order

1. Reconcile Jaipur Engineers editorial PRs against current main, exact base SHAs and full diffs; restack stale branches rather than merging stale snapshots. Validate PHP, registry, sitemap, canonical and public route.
2. Process Groot Academy, Forsk Coding School and Clever Ape Academy in distinct batches; inspect current archives first and carry shortfalls forward.
3. Coordinate Forsk image commits with PR #315; avoid Mango Engineers' active diploma image QA stack.
4. Continue Mango Engineers, Groot Software and Forsk Technologies from their existing backlogs.
5. Identify Talta's actual repository from an authoritative reference; until then report it as blocked.

**Counting rule:** only a new article committed to the intended production branch, validated and confirmed live counts as published. Drafts, PRs, registry-only entries, prompts and unverified URLs do not count.
