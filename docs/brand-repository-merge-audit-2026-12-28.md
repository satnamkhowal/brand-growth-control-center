# Canonical brand repository merge safety audit — 28 December 2026

## Result

- Verified all nine canonical source repositories already use their official domain name and default branch `main`.
- Forsk Coding School's former repository name redirects to the same GitHub repository ID (1359958667); the canonical lock registry was updated in commit [34e9ec9](https://github.com/satnamkhowal/brand-growth-control-center/commit/34e9ec995721182bb1b28e556b946343f13fae6c).
- **No source-repository merge, branch deletion, force-push, or deployment was performed in this audit.** No branch met the policy's safe merge gates.

## Inventory and analysis

Exhausted the paginated GitHub branch, open/closed pull request, and pinned main commit history inventories. Classified every branch ref by reachability, confirmed merged PR evidence, or comparison against the pinned `main` head; duplicate refs sharing a commit were compared once. Refreshed Jaipur Engineers after its main changed during the scan. Counts are a point-in-time snapshot, not a promise about subsequent concurrent activity.

| Brand | Branch refs (incl. main) | Reachable from main | PR merged to main (merge commit reachable) | Diverged | Unrelated history | Ahead only | Open PRs | Draft PRs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [Jaipur Engineers](https://github.com/satnamkhowal/jaipurengineers.com) | 254 | 28 | 76 | 149 | 0 | 0 | 126 | 111 |
| [Mango Engineers](https://github.com/satnamkhowal/mangoengineers.com) | 1106 | 35 | 62 | 1004 | 0 | 4 | 602 | 577 |
| [Forsk Coding School](https://github.com/satnamkhowal/forskcodingschool.com) | 344 | 332 | 1 | 10 | 0 | 0 | 7 | 7 |
| [Groot Academy](https://github.com/satnamkhowal/grootacademy.com) | 1359 | 26 | 105 | 381 | 846 | 0 | 392 | 389 |
| [Clever Ape Academy](https://github.com/satnamkhowal/cleverapeacademy.com) | 66 | 7 | 23 | 35 | 0 | 0 | 26 | 18 |
| [CadMate India](https://github.com/satnamkhowal/cadmateindia.com) | 7 | 0 | 0 | 6 | 0 | 0 | 4 | 2 |
| [Groot Software](https://github.com/satnamkhowal/grootsoftware.com) | 64 | 9 | 26 | 28 | 0 | 0 | 21 | 11 |
| [Forsk Technologies](https://github.com/satnamkhowal/forsktechnologies.com) | 67 | 31 | 5 | 30 | 0 | 0 | 19 | 7 |
| [Disha Computer Classes](https://github.com/satnamkhowal/dishacomputerclasses.com) | 7 | 1 | 1 | 4 | 0 | 0 | 4 | 4 |
| **Total** | **3274** | **469** | **299** | **1647** | **846** | **4** | **1201** | **1126** |

A branch with evidence of a previous merge does not require a new merge of the same head. Do not infer from that evidence alone that later main commits did not intentionally modify or remove its changes. The nine main refs account for the difference between the branch total and the disposition columns.

**All 75 non-draft open PRs diverged from main.** Of the four ahead-only branches (all Mango Engineers), three are drafts: one has failed exact-head PR workflow runs and two lack returned exact-head workflow/status evidence. The remaining branch is an active, unreviewed task-board claim, with no returned checks. None should be merged as-is.

## Design and safety findings

- Forsk Coding School: 333 of the 343 non-main branches have main reachability or previous merge evidence; ten diverge. Direct source comparison verified that the old homepage work has a different shared homepage layout and stylesheet from the current main design (43 commits behind at snapshot). Do not wholesale merge it. Separately reconcile useful bug or content updates against current source.
- Groot Academy: 846 branch refs have no common ancestor with the pinned main according to GitHub's compare endpoint; they must not be merged using unrelated-history shortcuts.
- For diverged branches, compare metadata and available changed-file paths are triage only. They do not establish code-level compatibility or a successful build. A full per-file diff review, current-main reconciliation, exact-head CI and applicable functional/release checks are required before merge.

## Pinned main verification
- Jaipur Engineers: [b3493ff9cd5f](https://github.com/satnamkhowal/jaipurengineers.com/commit/b3493ff9cd5fc65c0a378f7fc59c789f55507929)
- Mango Engineers: [d4b99121abe6](https://github.com/satnamkhowal/mangoengineers.com/commit/d4b99121abe65a1e27143ccca932ffea0062d97f)
- Forsk Coding School: [6dfb3d46f37f](https://github.com/satnamkhowal/forskcodingschool.com/commit/6dfb3d46f37f137ace6b741a36478b90187e01b0)
- Groot Academy: [e4ee06157815](https://github.com/satnamkhowal/grootacademy.com/commit/e4ee06157815d79bdb4957ddfd781939b56269bf)
- Clever Ape Academy: [857b2ee4455a](https://github.com/satnamkhowal/cleverapeacademy.com/commit/857b2ee4455adee6eea26f33c830f256f6bb224a)
- CadMate India: [9d2125ddea75](https://github.com/satnamkhowal/cadmateindia.com/commit/9d2125ddea752f72f8e0831a826125107b4bae0f)
- Groot Software: [0e6a05b9635d](https://github.com/satnamkhowal/grootsoftware.com/commit/0e6a05b9635d5c02bcd4532d59331ab5fb82caac)
- Forsk Technologies: [e5f3c6f70f83](https://github.com/satnamkhowal/forsktechnologies.com/commit/e5f3c6f70f8352c0530736fad153b3c96d540f5b)
- Disha Computer Classes: [cf5c6d47958f](https://github.com/satnamkhowal/dishacomputerclasses.com/commit/cf5c6d47958f2847548e111e391175f8f9e04a21)

## Next action

Process unique, valuable changes in scoped batches: first review active non-draft PRs with small diffs; inspect current design/source and duplicate work; restack without force-pushing; test the exact candidate head and verify review and security requirements; merge only once all gates pass. Preserve draft, closed, unrelated, and historic work until the responsible owner confirms disposition. After a verified merge, record PR and CI links and deployment state independently. No cleanup or deletion of historical branches is authorized by this report.
