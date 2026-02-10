# FAQ / Objections

> Not legal advice.

This page answers common questions and objections about **Con-Sin Proof Protocol** (hash-based Canonical Copy identification for filings and service).

---

## One-sentence explanation (for clerks / judges / opposing counsel)

Con-Sin identifies a finalized document by its **SHA-256 + byte size** as a **Canonical Copy**, so any later substitution, truncation, or transformation can be detected by re-hashing and comparing.

---

## Core FAQ

### 1) Is Con-Sin “legal” to use?
Yes in the ordinary sense: you are documenting your own records and attaching a verification statement. Con-Sin does not require the court to do anything and does not alter court procedures.  
**Caution:** always comply with local rules on page limits, formatting, and exhibit rules.

### 2) Does Con-Sin change the document or add hidden data?
No. Hashing does not modify the file. It computes a fingerprint of the existing bytes.

### 3) Is Con-Sin “blockchain”?
Not necessarily. Blockchain timestamping is **optional**. Con-Sin works with:
- **No external anchor** (minimum),
- a **witness / second-custodian re-hash**, and/or
- an **external timestamp** (email header retention, notarized log, or blockchain timestamp).

### 4) What does SHA-256 prove (and what does it NOT prove)?
**It proves:** the file bytes you designated can be uniquely identified and later verified as the *same bytes*.  
**It does NOT prove by itself:** who authored the document, whether contents are truthful, or that the court received/accepted it.  
Those require normal foundations: sworn declaration, receipts, e-filing IDs, service proofs, and chain-of-custody discipline.

### 5) Will the court’s scan/OCR match my hash?
Usually **no**. Courts often scan, OCR, compress, re-save, or re-package PDFs. That changes bytes and changes the hash.  
**Con-Sin response:** hash (a) your Canonical Copy and (b) any court-returned/stamped PDF as a separate artifact, then compare.

### 6) “If the hash won’t match the court scan, isn’t this useless?”
No. The point is to preserve a verifiable identifier for **what you actually finalized and submitted/served**, and to detect later substitution or “mysterious” changes.  
The mismatch is often evidence of *processing*, not fraud—Con-Sin helps you separate normal transformation from suspicious substitution.

### 7) Can someone fake a SHA-256 match with a different document?
In practical litigation contexts, producing a different file with the same SHA-256 is considered computationally infeasible.  
**Operational safeguard:** always record **(i) full 64-hex digest** and **(ii) exact byte size**, and keep the Canonical Copy stored read-only.

### 8) Why record byte size if SHA-256 already exists?
Byte size:
- reduces clerical errors (wrong file hashed),
- provides a fast sanity check, and
- helps identify truncated/incorrect copies.

### 9) Should I truncate the hash for readability?
No. Record the full **64 hex characters**. If you want readability, you may display grouped blocks, but store the canonical string unbroken.

### 10) Does Con-Sin reveal confidential content?
No. A SHA-256 digest is a one-way fingerprint; it does not expose the contents.  
**However:** your *filing/service packet* might include sensitive material—handle that under the usual privacy/redaction rules.

### 11) Is Con-Sin the same as an electronic signature or notarization?
No.  
- **Hash** = identifies bytes.  
- **Signature / declaration** = who is certifying and under what penalty.  
- **Notary** (optional) = third-party witnessing of identity/act of signing.

### 12) Is Con-Sin admissible?
Con-Sin is not “admissibility by itself.” It is a **foundation aid**: you are offering a repeatable method for identifying the same file. Courts decide admissibility under their evidence rules and discretion.  
**Best practice:** pair Con-Sin with normal proof artifacts (receipts, IDs, service records).

### 13) Where should I put Con-Sin information?
Any of these are acceptable patterns:
- inside a **declaration** (short block),
- as a **Certificate of Canonical Copy** (last page),
- on **exhibit cover pages**, or
- as an **Exhibit Index** line.

### 14) What if local rules restrict extra pages or attachments?
Use the minimal approach:
- Put a **single paragraph** in your declaration or proof of service, or
- put the hash/bytes line on the exhibit index, or
- keep the certificate off-docket but preserved for later (and reference it if needed).

### 15) If I correct a typo after hashing, what happens?
Any change (even invisible formatting changes) can change the hash. Treat it as:
- a **new version**, with a new hash, and
- an updated filename (e.g., `_v2`).

### 16) “This is technical nonsense / irrelevant.”
Con-Sin is simple: it is a reproducible fingerprint. The verification question is binary:
- same bytes → same hash,
- different bytes → different hash.

### 17) What if the other side refuses to verify?
That refusal is itself informative. Con-Sin gives you a clean offer:
- “Here is the file; compute SHA-256 and compare.”  
If they won’t, you still preserve the record for the court.

---

## Common objections and short responses (script-ready)

### Objection: “This is not part of court rules.”
Response: “Correct—Con-Sin is not a rule. It is a factual integrity statement identifying the exact file I relied on. It does not ask the court to change procedure.”

### Objection: “The court scan doesn’t match.”
Response: “Expected. The court often transforms files during intake (scan/OCR/re-save). Con-Sin identifies my finalized Canonical Copy and separately identifies any court-returned artifact.”

### Objection: “This doesn’t authenticate anything.”
Response: “It authenticates *file identity* (byte-for-byte sameness). Authorship and truthfulness are established by sworn declarations and other evidence.”

### Objection: “Hashes can be fabricated.”
Response: “Anyone can write a string, but verification is objective: re-hash the same file bytes and compare. Con-Sin is designed to be independently checkable.”

---

## Best practices (what makes Con-Sin credible)

- Hash only the **final export** you actually remember/serve/file.
- Record **tool + command** (not just “hashed”).
- Record **bytes + timezone**.
- Do a **second independent re-hash** (different tool or machine).
- Preserve receipts/IDs (e-filing confirmation, service tracking).
- Store Canonical Copies **read-only** (no resave/OCR).

---

## Licensing FAQ (repository-level)

### What license applies by default?
Unless a file says otherwise, repository content is **CC BY-SA 4.0**.

### Are templates CC0?
Only the template files **explicitly marked** as CC0 are CC0. Everything else remains CC BY-SA 4.0.

---

## “What does this mean?” (lay explanation)

If two files are truly identical, they will produce the exact same SHA-256. If a file is altered—even slightly—the SHA-256 changes. Con-Sin uses that property to preserve a stable identifier for what you actually submitted or served.
