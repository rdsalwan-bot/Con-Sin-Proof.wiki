# Court Filing Workflow

> Not legal advice.

This page describes a practical Con-Sin workflow for court filings (e-filing or paper filing) so you can later prove what was actually submitted and detect substitution, truncation, mislabeling, or transformation during intake.

---

## Rule Zero (Con-Sin discipline)

- Finalize the filing packet first (no further edits).
- Hash the **exact file(s)** you are submitting.
- Record: **filename, bytes, SHA-256, tool/OS/command, date/time + timezone**.
- Treat the hashed file as the **Canonical Copy**.
- If the court scans/re-OCRs/re-saves and generates a new file, that is expected; the hash proves the filed version you held.

---

## Step 1 — Build the filing packet (final)

Choose one approach:

### A) Single PDF packet (recommended)
One PDF containing:
- Motion/pleading + memo
- Declaration/affidavit(s)
- Exhibits (with cover pages)
- Proposed order (if applicable)
- Con-Sin Certificate (last page or as Exhibit “CS-1”)

### B) Separate PDFs (when required by rules)
Multiple PDFs (e.g., Motion.pdf, Decl.pdf, Exhs.pdf), each hashed separately.

---

## Step 2 — Standardize naming (avoid ambiguity)

Use consistent filenames that survive download and re-upload:

- `2026-02-09_Motion_to_Quash_PACKET.pdf`
- `2026-02-09_Exhibits_A-G.pdf`
- `2026-02-09_Proposed_Order.pdf`

If you file multiple versions the same day, append:
- `..._v1.pdf`, `..._v2.pdf`

---

## Step 3 — Generate SHA-256 + bytes (per file)

For each file you will submit:
- Compute SHA-256
- Record bytes
- Record tool/OS/command
- Record timestamp + timezone

(See [[Hashing Tools]].)

**Best practice:** re-hash using a second tool or second machine before filing.

---

## Step 4 — Attach the Con-Sin Certificate (minimum)

### Reminder: where to place it
Choose one:
- **Last page** of the PDF packet, titled “Certificate of Canonical Copy (Con-Sin Minimum)”; or
- A short **exhibit cover page** as Exhibit “CS-1”; or
- A short block inside the declarant’s declaration.

Use the paste-ready language in [[Minimum Certification]].

---

## Step 5 — File (e-filing) — capture the court’s receipt artifacts

After submission, preserve:
- E-file confirmation page / receipt
- Submission ID / envelope ID / filing ID (whatever the system provides)
- Timestamp shown by the system
- A downloaded copy of what the system says you filed (if available)
- Any “accepted/rejected” notices and reasons

### Con-Sin note
If the system provides a “stamped” or “accepted” PDF, hash **that returned file** as a separate item and label it:
- `..._COURT_RETURNED.pdf`
This creates a clean comparison layer: your Canonical Copy vs. court-returned artifact.

---

## Step 6 — File (paper filing) — capture intake anchors

If you file in person or by mail, preserve:
- A conformed/stamped copy (if you can obtain one)
- Clerk receipt, cashier receipt, or tracking proof (FedEx/USPS)
- Photos of the packet before handoff (optional but useful)
- Any cover letter that itemizes the contents

### Con-Sin best practice (paper)
- Hash the **final PDF you printed from** (Canonical Copy).
- Keep the printing/export log if available.
- If the clerk later scans it, the scan will not match; that is normal.

---

## Step 7 — Exhibits: add hash visibility without clutter

For exhibits, prefer one of these:
- Put the SHA-256 + bytes on the **exhibit cover page** (cleanest).
- Or add an **Exhibit Index** page listing each exhibit file and hash.

Example exhibit index line:
- Exhibit D — `Bank_Statement.pdf` — 123456 bytes — SHA-256: `...`

---

## Step 8 — Optional hardening (recommended)

- **Second custodian verification:** another person re-hashes and signs.
- **External timestamp:** record digest externally (email header retention, notarized log, or a public timestamping method).
- **Chain-of-custody log:** record transfers, custodians, and storage locations.

---

## Common failure modes (and how to avoid)

- **Hashing drafts instead of final** → hash only after final export.
- **Truncating hashes** → record all 64 hex characters.
- **Forgetting bytes** → always log byte size.
- **Filename drift** → use consistent naming and versioning.
- **Assuming court scan must match** → it usually will not; treat it as a separate artifact.

---

## Minimal checklist (copy/paste)

- [ ] Final packet assembled (single PDF or split by rule)
- [ ] Filenames standardized (date + title + version)
- [ ] SHA-256 computed for each submitted file
- [ ] Byte size recorded for each submitted file
- [ ] Tool/OS/command recorded
- [ ] Date/time + timezone recorded
- [ ] Con-Sin Certificate attached (or as Exhibit CS-1)
- [ ] E-file receipt / filing ID preserved (or paper receipt/tracking)
- [ ] Optional: court-returned stamped PDF hashed separately
