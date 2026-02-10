# Hashing Tools (SHA-256)

In **Codex / GitHub Codespaces**, the terminal is typically a **Linux environment**, so the Linux commands below (`sha256sum`, `stat`) work as-is.

> Not legal advice.

---

## Rule Zero (Con-Sin discipline)

- Hash the **finalized** file you will rely on.
- Record the **full 64-hex digest** (do not truncate).
- Record the **exact byte size**.
- Record **tool + OS + command**.
- Record **date/time + timezone**.
- Best practice: verify with a **second independent tool**.

---

## Codex / GitHub Codespaces (Linux default)

### SHA-256
```bash
sha256sum "FILE.pdf"

Byte size
stat -c%s "FILE.pdf"

One-line (bytes + SHA-256)
printf "bytes=%s sha256=%s\n" "$(stat -c%s "FILE.pdf")" "$(sha256sum "FILE.pdf" | awk '{print $1}')"

## Windows (built-in)

### Option 1 — certutil (recommended minimum)
certutil -hashfile "FILE.pdf" SHA256

### Option 2 — PowerShell Get-FileHash
Get-FileHash -Algorithm SHA256 "FILE.pdf"

### Byte size (built-in)
(Get-Item "FILE.pdf").Length

## macOS (built-in)

### shasum
shasum -a 256 "FILE.pdf"

### Byte size
stat -f%z "FILE.pdf"

## Linux (built-in)

sha256sum
sha256sum "FILE.pdf"

### Byte size
stat -c%s "FILE.pdf"

## Cross-platform (common)

### OpenSSL
openssl dgst -sha256 "FILE.pdf"

---

## Browser / Web tools (use with caution)

Web hash calculators can be convenient, but:
- You must upload the document (privacy risk).
- Large PDFs may fail or be altered by the browser pipeline.

If you use one, verify again with a local built-in tool above.

---

## Output format (what you should record)

Minimum Con-Sin log fields:
- **Filename:** `FILE.pdf`
- **Bytes:** `123456`
- **SHA-256:** `64-hex-digest...`
- **Tool/OS:** `Windows certutil` / `macOS shasum` / `Linux sha256sum`
- **Command:** exact command line used
- **Timestamp:** `YYYY-MM-DD HH:MM:SS TZ`

---

## Common errors (and fixes)

- **Truncated hash** → record all 64 characters.
- **Spaces/line breaks** → store digest as one continuous hex string.
- **Wrong file version** → hash only after export/finalization.
- **OCR / rescan changed hash** → expected; treat as a **new version** and log it.
- **Timezone ambiguity** → write timezone or use UTC.

---

## Quick verification pattern (best practice)

1. Compute SHA-256 with your primary tool.
2. Compute again with a different tool (or on a second machine).
3. Confirm: **digest matches** and **byte size matches**.
4. Only then sign the Certificate (see [[Minimum Certification]]).

::contentReference[oaicite:0]{index=0}

