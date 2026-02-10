# Service Workflow

> Not legal advice.

This page describes a practical Con-Sin workflow for **service of documents** (personal service, mail service, overnight delivery, or e-service) so you can later prove what was actually served and detect substitution, omission, or “version drift.”

---

## Rule Zero (Con-Sin discipline)

- Serve only from a **finalized packet**.
- Hash the **exact file(s)** served (not a draft, not a later re-export).
- Record: **filename, bytes, SHA-256, tool/OS/command, date/time + timezone**.
- Treat the served file as the **Served Canonical Copy**.
- If you later file a similar packet, treat “served” and “filed” as separate artifacts unless they are byte-identical.

---

## Step 1 — Build the service packet (final)

Choose one approach:

### A) Single PDF packet (recommended)
One PDF that includes:
- Pleading/motion
- Declaration(s)
- Exhibits
- Any required notices
- (Optional) Con-Sin Certificate page as the last page

### B) Multiple files (when required)
Separate PDFs (Motion.pdf, Decl.pdf, Exhs.pdf). Hash each one.

---

## Step 2 — Standardize naming (avoid confusion)

Recommended pattern:
- `2026-02-09_Service_PACKET.pdf`
- `2026-02-09_Service_Motion.pdf`
- `2026-02-09_Service_Exhibits_A-G.pdf`

If multiple attempts/updates exist:
- `..._v1.pdf`, `..._v2.pdf`

---

## Step 3 — Compute SHA-256 + bytes (per served file)

For each file served:
- Compute SHA-256
- Record bytes
- Record tool/OS/command
- Record timestamp + timezone

(See [[Hashing Tools]].)

**Best practice:** verify with a second tool or second machine before sending/printing.

---

## Step 4 — Embed Con-Sin into the Proof of Service (minimum)

You have three clean options:

### Option A — Hash line inside the Proof of Service (recommended)
Add one paragraph listing the served canonical copy identifier(s).

Example block (insert into POS):
- “Attached and served concurrently: `Service_PACKET.pdf` — [BYTES] bytes — SHA-256: [SHA-256].”

### Option B — Attach a Certificate as an exhibit to the POS
Attach “Certificate of Canonical Copy (Con-Sin Minimum)” as:
- “Exhibit CS-1” to the Proof of Service, or
- last page of the served packet.

### Option C — Cover sheet / Service Index page
First page of the packet lists contents and the packet hash.

Use the language from [[Minimum Certification]] as needed.

---

## Step 5 — Serve and preserve carrier/system artifacts

Preserve proof artifacts based on service method:

### Personal service
- Signed Proof of Service (original)
- Process server notes (time, location, description, attempts)
- GPS/photo evidence if available (optional)
- If a server uses an app, export the service log if possible

### Mail / overnight delivery
- USPS certified receipt / tracking
- Carrier tracking page (screenshot or PDF print)
- Mailing log / manifest if available

### Email / e-service
- Sent email with attachments listed
- Full email headers if possible
- Delivery/read receipts if generated (do not rely on read receipts)

### Portal / platform service (if applicable)
- Submission confirmation page
- Timestamp and transaction ID
- Any system-generated copy of what was served

---

## Step 6 — If you served printed paper

If you served paper prints:
- Hash the **PDF you printed from** (Served Canonical Copy)
- Preserve print/export settings if relevant
- Keep a copy of the exact paper packet retained by the server (if feasible)

Note: later scans of paper will almost never match the original PDF hash; treat scans as separate artifacts.

---

## Step 7 — Multiple recipients (best practice)

If serving multiple parties:
- Serve the **same packet** (byte-identical) when possible
- Use one hash for all recipients if identical
- If any recipient gets a different packet (even one page difference), compute a separate hash and label it:
  - `Service_PACKET_to_OpposingCounsel.pdf`
  - `Service_PACKET_to_CourtClerk.pdf`

---

## Step 8 — Optional hardening (recommended)

- **Second custodian verification:** another person re-hashes and signs.
- **External timestamp:** record digest externally (email header retention, notarized log, or public timestamping).
- **Chain-of-custody log:** record transfers and custodians (who had the file and when).

---

## Common failure modes (and how to avoid)

- **Serving a draft** → hash only after final export.
- **Serving one version, filing another** → treat as separate artifacts unless byte-identical.
- **Truncated hashes** → record all 64 hex characters.
- **Attachment omission** → use a service index page or packet-based hashing.
- **Timezone ambiguity** → record timezone or use UTC.

---

## Minimal checklist (copy/paste)

- [ ] Final service packet assembled (single PDF or split)
- [ ] Filenames standardized (date + “Service” + version)
- [ ] SHA-256 computed for each served file
- [ ] Byte size recorded for each served file
- [ ] Tool/OS/command recorded
- [ ] Date/time + timezone recorded
- [ ] POS includes Con-Sin hash line OR Certificate attached
- [ ] Carrier/system receipts preserved (tracking/confirmation IDs)
- [ ] Optional: second-person re-hash verification
