# Jaipur course SEO workflow — 14 Dec 2026, 15:48 IST

## Run result
No new article or image was published in this run. I did not count drafts, open PRs, historical reports, or unverified production URLs as publications. The current Jaipur Engineers custom-post registry confirms the previously logged 2027 article entries; the earlier 42-article cumulative claim is not independently reconciled to a 500-target baseline in this audit.

## Current open pull-request inventory
Live GitHub search on 2026-12-14 returned the following open PR counts (search result cap applies where noted):
- Jaipur Engineers — 63 open PRs.
- Groot Academy — 100 returned; search cap reached.
- Forsk Coding School — 100 returned; search cap reached.
- Clever Ape Academy — 14 open PRs.
- Mango Engineers — 100 returned; search cap reached.
- Groot Software — 16 open PRs.
- Forsk Technologies (`satnamkhowal/forsktechnologies.com`) — 31 open PRs.
- Talta Software — no matching repository found in the accessible repository search.

## High-priority existing article PRs (avoid duplicate new topics)
### Jaipur Engineers
- [#172 Python course comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/172)
- [#171 React frontend and Node.js backend comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/171)
- [#170 SQL and Advanced Excel comparison](https://github.com/satnamkhowal/jaipurengineers.com/pull/170)
- [#169 Power BI course guide](https://github.com/satnamkhowal/jaipurengineers.com/pull/169)
- [#180 C and C++ project guides](https://github.com/satnamkhowal/jaipurengineers.com/pull/180)
- [#173 Core Java and JavaScript workshop guides](https://github.com/satnamkhowal/jaipurengineers.com/pull/173)

### Groot Academy
- [#991 Data Science guide](https://github.com/satnamkhowal/grootacademy.com/pull/991)
- [#992 Generative AI guide](https://github.com/satnamkhowal/grootacademy.com/pull/992)
- [#993 AWS and DevOps guides](https://github.com/satnamkhowal/grootacademy.com/pull/993)
- [#986 Python and Core Java guides](https://github.com/satnamkhowal/grootacademy.com/pull/986)
- [#985 SQL and Power BI guides](https://github.com/satnamkhowal/grootacademy.com/pull/985)
- [#982 Full-stack salary guides](https://github.com/satnamkhowal/grootacademy.com/pull/982)

### Forsk Coding School
- [#309 MERN guide refresh](https://github.com/satnamkhowal/forsk-coding-school/pull/309)
- [#308 DSA guide refresh](https://github.com/satnamkhowal/forsk-coding-school/pull/308)
- [#307 C and C++ guides](https://github.com/satnamkhowal/forsk-coding-school/pull/307)
- [#305 PHP guide](https://github.com/satnamkhowal/forsk-coding-school/pull/305)
- [#304 Angular guide](https://github.com/satnamkhowal/forsk-coding-school/pull/304)
- [#303 React and Node.js guides](https://github.com/satnamkhowal/forsk-coding-school/pull/303)
- [#302 Python and JavaScript guides](https://github.com/satnamkhowal/forsk-coding-school/pull/302)

### Clever Ape Academy
- [#49 Generative AI and AI productivity](https://github.com/satnamkhowal/cleverapeacademy.com/pull/49)
- [#44 Paid ads and web design](https://github.com/satnamkhowal/cleverapeacademy.com/pull/44)
- [#43 UI/UX course guide](https://github.com/satnamkhowal/cleverapeacademy.com/pull/43)
- [#42 Figma and graphic design guides](https://github.com/satnamkhowal/cleverapeacademy.com/pull/42)
- [#40 Google Ads and social media](https://github.com/satnamkhowal/cleverapeacademy.com/pull/40)
- [#39 Email and content marketing](https://github.com/satnamkhowal/cleverapeacademy.com/pull/39)
- [#38 SEO course comparison](https://github.com/satnamkhowal/cleverapeacademy.com/pull/38)

### Mango Engineers / Groot Software / Forsk Technologies
- Mango Engineers: responsive-image and Linux/Docker QA work remains active; coordinate before touching shared image paths. [Open PR queue](https://github.com/satnamkhowal/mangoengineers.com/pulls)
- Groot Software: [#50 Linux and Docker](https://github.com/satnamkhowal/grootsoftware.com/pull/50), [#49 Excel and Power BI](https://github.com/satnamkhowal/grootsoftware.com/pull/49), [#48 SQL and software testing](https://github.com/satnamkhowal/grootsoftware.com/pull/48), [#47 frontend/backend internship](https://github.com/satnamkhowal/grootsoftware.com/pull/47).
- Forsk Technologies: [#55 Python/Data Science/ML](https://github.com/satnamkhowal/forsktechnologies.com/pull/55), [#54 GenAI](https://github.com/satnamkhowal/forsktechnologies.com/pull/54), [#53 PHP/Django](https://github.com/satnamkhowal/forsktechnologies.com/pull/53), [#52 Next.js/Node](https://github.com/satnamkhowal/forsktechnologies.com/pull/52).

## Architecture and asset blockers
- Jaipur Engineers: `blogs/custom-posts.php`, article files and sitemap are present on `main`; this run verified the existing photo-approval article registry entry and PHP article structure.
- Groot Academy: `blogs/custom-posts.php` returned 404; inspect its actual blog registry before writing to main.
- Forsk Coding School: `blogs/custom-posts.php` returned 404; use the existing PRs and discover the native architecture before any write.
- Clever Ape Academy: `blogs/custom-posts.php` returned 404; discover the native architecture first.
- Exact original logo/image assets were not retrieved and no new hero files were uploaded in this run. Do not treat previous image previews as new commits or live assets.
- No production HTTP/render verification was completed.

## Next batch order
1. Review the existing Jaipur PRs #169–#173 and #180 for 2027 title compliance, originality, metadata, internal links, registry and sitemap changes. Merge only after full checks and no conflicts.
2. Inspect Groot/Forsk/Clever Ape actual blog architecture and open PR diffs before drafting new topics; many course topics already have active PRs.
3. Review Forsk Technologies PRs #46–#55 as a coherent batch.
4. Resolve Talta repository identity before claiming it is covered.
5. Resume Jaipur Engineers 500-target publishing only after reconciling registry entries, PR drafts, live URLs and the starting baseline. Do not count PR drafts or unverified deployments.
