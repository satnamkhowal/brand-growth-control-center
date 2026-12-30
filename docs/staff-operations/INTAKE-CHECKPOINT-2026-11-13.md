# Private staff-operations intake checkpoint — 2026-11-13

**Purpose:** Public, non-personal operational checkpoint for the Groot Academy / Forsk Coding School management system. Source records are stored outside the public repository.

## Verified pilot state
- **1** student fee-receipt entry was recorded in a separate private offline register; a successful, access-controlled Google Sheets import and bank reconciliation are not verified.
- **1** staff attendance entry submitted via photo and self-declared as present/late.
- The photo-submission timestamp is stored separately from actual arrival, which is **unknown**.
- Staff name/role came from the submitter's declaration. Face recognition and verified account association have **not** been performed.
- **1** image evidence item was reported in the private intake materials; cloud storage and owner-only access have not been independently verified for this checkpoint.
- A native reporting sheet was reported as created with tabs for receipts, attendance, evidence and audit records; its creation does not prove that private records were successfully imported or that permissions were verified.
- Separate private offline workbook and image-evidence bundle were generated for owner retrieval.
- **0** staff photos, student names, phone numbers, receipts, links to private records, or other personal data committed to this public repository.

## Still required before accepting live production attendance
1. Verified sign-in per employee, role-based access and organization boundaries.
2. Official late/present rules, shift timetable and handling of authorized self-attendance.
3. Automatic OCR/image extraction pipeline with a review queue.
4. Server-side append-only audit trail, duplicate detection, tamper-resistant attendance ledger and edit restrictions.
5. Secure photo retention, backups, restore tests and explicit access/retention policy.
6. Verified integration with cloud records so a chat submission does not depend on an individual assistant run.

## Public-repo policy
Do not upload personal attendance data or selfies to GitHub. This file is a coordination status report, not the authoritative attendance ledger.

Status: pilot entries were recorded in private offline materials. Secure cloud persistence, access controls and automated locked attendance remain **unverified/not implemented**.
