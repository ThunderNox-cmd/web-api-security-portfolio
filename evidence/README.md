# Evidence Naming Conventions and Sanitization

This folder holds **sanitized** screenshots and approved visual evidence referenced by reports inside `../reports/`.

## Naming Convention

```text
<REPORT-ID>-<FINDING-ID>-<stage>-<short-description>.png
```

Examples:
- `WEB-001-f01-observe-missing-cookie-flags.png`
- `API-001-f02-retest-403-forbidden.png`

Keep `<stage>` concise: `observe`, `verify`, or `retest`.

## Sanitization Rules (Required Before Committing)

- [ ] Redact all `Authorization`, `Cookie`, `Set-Cookie`, and API key values
- [ ] Replace any passwords, hashes, or JWT signatures with placeholders
- [ ] Crop or blur local usernames, emails, private hostnames, or unrelated browser tabs
- [ ] Remove restricted platform identifiers, flags, or proprietary lab watermarks
- [ ] Store raw `.burp`, `.har`, and unsanitized screenshots outside Git (ignored by `.gitignore`)
