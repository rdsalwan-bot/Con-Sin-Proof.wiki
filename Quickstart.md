# Quickstart

Con-Sin Proof Protocol is a lightweight workflow that lets you identify a finalized document as a **Canonical Copy** using a **SHA-256** digest + byte size, so later substitution or transformation can be detected.

> Not legal advice. Con-Sin is a technical integrity protocol and does not guarantee admissibility or outcomes.

---

## 1) Decide the Canonical Copy (finalize first)

Before hashing, make sure the document is **final**:
- No further edits expected
- Correct exhibit labels/attachments
- Correct pagination
- Final export format chosen (PDF recommended for filing)

**Rule:** If you re-save, OCR, print/scan, or re-export, you may create a different file with a different hash. Treat that as a new version.

---

## 2) Compute the SHA-256 + record byte size

Compute the SHA-256 **on the exact file you will rely on**.

### Windows (built-in)
- `certutil -hashfile "FILE.pdf" SHA256`
or
- PowerShell: `Get-FileHash -Algorithm SHA256 "FILE.pdf"`

### macOS (built-in)
- `shasum -a 256 "FILE.pdf"`

### Linux (built-in)
- `sha256sum "FILE.pdf"`

### Minimum data to record
- File name (exact)
- File size (bytes)
- SHA-256 (64 hex characters, not truncated)
- Tool used (command + OS)
- Date/time + timezone

**Best practice:** Verify the hash twice (two tools or two machines). Same file bytes must produce the same hash.

---

## 3) Create the Con-Sin Certificate (minimum)

Add a one-page certification (or a block in your declaration/affidavit) that states:

- The file’s name, byte size, and SHA-256
- That it is designated the **Canonical Copy**
- That any authentic duplicate must be **byte-identical** and produce the same SHA-256
- Who computed it, when, and with what tool

(Use the wiki page [[Minimum Certification]] for paste-ready language.)

---

## 4) Attach and distribute correctly

### If filing with a court/agency
- Attach the **Certificate** as the last page of the PDF packet (or as its own exhibit).
- If using exhibits, put the SHA-256 on the exhibit cover page or in an index line.

### If serving another party
- Hash the **served packet** (the exact bundle served).
- Include the hash/bytes in the Proof of Service attachment list or in an attached certificate.

---

## 5) Optional hardening (recommended)

You can strengthen the protocol with one or more of the following:

- **Multi-custodian witnesses:** a second person independently re-hashes and signs.
- **External timestamp anchor:** store the SHA-256 in a timestamped medium (email to self + header retention, notarized log, public timestamping, or blockchain timestamping).
- **Chain-of-custody log:** record transfers and custody changes (see “Chain of Custody” page if/when added).

---

## 6) Common pitfalls (avoid)

- **Truncating the hash** (record all 64 hex characters).
- **Not recording bytes** (hash alone is strong; hash + bytes reduces clerical error).
- **Hashing the wrong version** (draft vs final; different export settings).
- **OCR/rescan confusion** (rescans are new files; hash will differ—log as a new version).
- **Timezone ambiguity** (always note timezone or use UTC).

---

## 7) Minimal checklist (copy/paste)

- [ ] Finalized document (no further edits)
- [ ] SHA-256 computed
- [ ] Byte size recorded
- [ ] Tool/OS recorded
- [ ] Date/time + timezone recorded
- [ ] Certificate attached to filing/service packet
- [ ] Optional: second-person re-hash verification
- [ ] Optional: external timestamp/anchor
