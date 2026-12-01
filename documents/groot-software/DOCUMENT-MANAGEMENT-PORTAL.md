# Central project record — Groot Software document management

Date: 2026-12-01

| Field | Value |
| --- | --- |
| Brand | Groot Software |
| Owner | Groot Software HR / authorized deployment administrator |
| Priority | P0 — document governance |
| Canonical source website repo | satnamkhowal/grootsoftware.com |
| Planned private application repo | satnamkhowal/groot-document-management (not created) |
| Proposed subdomain | documents.grootsoftware.com (not provisioned) |
| Status | Local MVP built; repository provisioning and deployment blocked |
| Evidence | [Website implementation handoff](https://github.com/satnamkhowal/grootsoftware.com/commit/94fade52befba4247fbb4745599c552c60d85879) |
| Document reference | GS/HR/OL/2026/12/001 (reserved, not verified employment) |
| PR | None; documentation-only main commit |
| Validation | PHP syntax and 9 domain tests passed locally; staging database, integration and security tests pending |
| Deployment | Not deployed |
| Blocker | New private repository creation capability and authorized hosting/database access unavailable |
| Next action | Provision private repo, staging environment and unique credentials; run release gates before live deployment |

The centralized portal is intended for legitimate records across multiple companies, with tenant segregation, access control and independent approvals. This public coordination record must never contain student personal data, signed documents, credentials or database exports. Do not use reference reservations as evidence of hiring or internship completion.

## GitHub-only release policy — 2026-12-01

Owner requested all deployments through GitHub. Separate private repository `satnamkhowal/groot-document-management` is still not visible to the connector; hosting management access has not been verified. Local release package `Groot_Document_Management_GitHub_Deployment.zip` (SHA-256 `2dae82f3272a3763afee3eb0c0fac743b6650c89414fcab64285e7199542959e`) now includes GitHub Actions CI, environment-gated SSH deployment, a source-only release allowlist, smoke checks, rollback pointer and hosting setup runbook. PHP domain tests (10 checks), PHP lint, YAML parse, shell syntax and ZIP integrity passed locally. No remote workflow run, database provisioning or live deployment occurred. Once the private repo and authorized hosting connection exist, push source, configure separate staging/production environments and secure credentials, validate staging and security gates, then release the reviewed main revision. Keep student records, credentials and signed artifacts out of Git and public web roots.
