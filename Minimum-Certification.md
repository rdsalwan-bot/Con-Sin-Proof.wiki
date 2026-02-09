# Minimum Certification (Paste-Ready)

Use this page to copy/paste a minimum Con-Sin certification into:
- a standalone “Certificate of Canonical Copy,”
- an affidavit/declaration paragraph block, or
- an exhibit cover page / filing index line.

> Not legal advice. Con-Sin is a technical integrity protocol and does not guarantee admissibility or outcomes.

---

## A) One-Paragraph Minimum (tight)

**Canonical Copy Certification (Con-Sin Minimum).**  
I certify that the file titled **[FILE NAME]** (**[BYTES] bytes**) was finalized and hashed by me on **[DATE] [TIME] [TIMEZONE]** using **[TOOL/OS]**. The SHA-256 digest is: **[SHA-256]**. This file is designated the **Canonical Copy**. Any purported duplicate is authentic only if it is **byte-identical** and independently produces the **same SHA-256** digest and byte size.

---

## B) One-Page Certificate (recommended)

### Certificate of Canonical Copy (Con-Sin Minimum)

1. **Document title (exact):** [FILE NAME]  
2. **File size (bytes):** [BYTES]  
3. **SHA-256 (64-hex):** [SHA-256]  
4. **Hashed on:** [DATE] [TIME] [TIMEZONE]  
5. **Hashed using (tool/OS/command):** [TOOL/OS + COMMAND]  
6. **Custodian / Declarant:** [NAME], [ROLE OR “Declarant”]  

**Certification Statement.**  
I certify under penalty of perjury that I computed the SHA-256 digest above by hashing the exact byte stream of the file identified above. I designate that file as the **Canonical Copy** for Con-Sin purposes. Any purported copy, duplicate, or later-produced version is authentic only if it is **byte-identical** and independently reproduces the **same SHA-256** digest and byte size.

**Signature:** ______________________  
**Name:** [NAME]  
**Date:** [DATE]  
**Location:** [CITY, STATE]

---

## C) Exhibit Cover / Index Line (one-liner)

**Canonical Copy (Con-Sin):** [FILE NAME] — [BYTES] bytes — SHA-256: [SHA-256]

---

## D) Fill-in Guidance (what to put in brackets)

- **[FILE NAME]**: exact filename, including extension (e.g., `Motion_to_Quash.pdf`)
- **[BYTES]**: exact byte count (not KB/MB)
- **[SHA-256]**: full 64-hex digest (do not truncate; no spaces)
- **[TOOL/OS + COMMAND]**: e.g.  
  - Windows: `certutil -hashfile "FILE.pdf" SHA256`  
  - PowerShell: `Get-FileHash -Algorithm SHA256 "FILE.pdf"`  
  - macOS: `shasum -a 256 "FILE.pdf"`  
  - Linux: `sha256sum "FILE.pdf"`

---

## E) Optional (but strongly recommended) add-ons

Add one line if you have it:

- **Independent verification:** “A second custodian independently computed the same SHA-256 digest from the same file bytes on [DATE/TIME] using [TOOL].”
- **External timestamp/anchor:** “Digest recorded externally on [METHOD] at [DATE/TIME] (reference: [ID/tx/email header/notary log]).”
