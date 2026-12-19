# Security Misconfiguration, Cryptography, and Transport

Covers: **Security misconfiguration**, **CORS misconfiguration**, **Clickjacking**, **File Upload Security**, **HTTP Request Smuggling concepts**, **Information Disclosure**, and **Cryptographic Failures**.

---

## 1. Security Misconfiguration

- **OWASP / CWE:** A02:2025 – Security Misconfiguration · [CWE-16](https://cwe.mitre.org/data/definitions/16.html) / [CWE-276](https://cwe.mitre.org/data/definitions/276.html)
- **Definition:** Insecure defaults, leftover debug modes, unused features/ports, exposed admin panels, missing security headers, or unhardened cloud/container settings.
- **Root Cause:** Deploying development configurations to production, skipping hardening baselines, or lacking automated configuration review.
- **Security Impact:** Broadened attack surface, exposed secrets or internals, or simplified chaining with other vulnerabilities.
- **Safe Lab-Based Observation:** `[Pending lab — check HTTP response headers, debug endpoints, and default settings in authorized lab apps.]`
- **Prevention & Remediation:** Apply repeatable hardening baselines (CIS Benchmarks), disable debug/directory listing in production, remove sample apps/unused routes, and add security headers (`CSP`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`, `Referrer-Policy`).
- **Secure Coding Practices:** Manage configuration via reviewed templates/IaC and fail safe if required security environment variables are missing.
- **References:** [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) · [OWASP Top 10:2025](https://owasp.org/Top10/)

---

## 2. CORS Misconfiguration

- **OWASP / CWE:** A02:2025 – Security Misconfiguration · [CWE-942](https://cwe.mitre.org/data/definitions/942.html)
- **Definition:** Overly permissive Cross-Origin Resource Sharing policies (such as blindly reflecting any `Origin` header with `Access-Control-Allow-Credentials: true`, or trusting `null` / weak regex prefix matches).
- **Root Cause:** Trying to solve legitimate cross-origin frontend errors by loosening CORS globally instead of maintaining an exact allowlist.
- **Security Impact:** Unauthorized cross-origin websites may read authenticated user responses from the victim's browser.
- **Safe Lab-Based Observation:** `[Pending lab — note differences between wildcard origin, reflected origin with credentials, and strict exact allowlist in authorized labs.]`
- **Prevention & Remediation:** Maintain an explicit exact-match allowlist of trusted origins, never combine arbitrary reflected origins with `Access-Control-Allow-Credentials: true`, avoid trusting `null`, and set `Vary: Origin`.
- **Secure Coding Practices:** Remember CORS is a browser relaxation mechanism, not a substitute for server-side authentication or authorization.
- **References:** [MDN CORS Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) · [CWE-942](https://cwe.mitre.org/data/definitions/942.html)

---

## 3. Clickjacking

- **OWASP / CWE:** A02:2025 – Security Misconfiguration · [CWE-1021](https://cwe.mitre.org/data/definitions/1021.html)
- **Definition:** Embedding a target application inside a transparent or disguised `<iframe>` so a user unwittingly clicks sensitive controls on the target site.
- **Root Cause:** Missing framing restrictions in HTTP response headers.
- **Security Impact:** Unintended account changes, deletions, permission grants, or preference modifications triggered by a deceived user.
- **Safe Lab-Based Observation:** `[Pending lab — inspect Content-Security-Policy frame-ancestors and X-Frame-Options headers on sensitive lab pages.]`
- **Prevention & Remediation:** Set `Content-Security-Policy: frame-ancestors 'none'` (or `'self'` / explicit trusted origins) and optionally `X-Frame-Options: DENY` / `SAMEORIGIN` for legacy browser compatibility.
- **Secure Coding Practices:** Apply framing headers globally at the reverse proxy or middleware level.
- **References:** [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) · [CWE-1021](https://cwe.mitre.org/data/definitions/1021.html)

---

## 4. File Upload Security

- **OWASP / CWE:** A02:2025 / A05:2025 · [CWE-434](https://cwe.mitre.org/data/definitions/434.html)
- **Definition:** Weak validation or unsafe storage of user-uploaded files, potentially allowing unexpected file types, path traversal filenames, oversized files, or stored script execution (e.g., unsafe HTML/SVG rendering).
- **Root Cause:** Relying only on client-side checks or HTTP `Content-Type` headers, storing files inside an executable web root, or preserving raw user filenames.
- **Security Impact:** Server-side code execution (if uploaded files are interpreted), stored XSS, disk exhaustion, or malicious file distribution.
- **Safe Lab-Based Observation:** `[Pending lab — inspect upload validation logic, storage path, and Content-Disposition behavior in authorized labs.]`
- **Prevention & Remediation:** Allowlist permitted file extensions and verify actual file signatures/content (magic bytes), enforce size caps, rename files to server-generated UUIDs, store outside the executable web root (or in isolated object storage), and serve downloads with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
- **Secure Coding Practices:** Re-encode uploaded images when practical and scan untrusted documents in an isolated pipeline.
- **References:** [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) · [CWE-434](https://cwe.mitre.org/data/definitions/434.html)

---

## 5. HTTP Request Smuggling Concepts

- **OWASP / CWE:** A02:2025 / A10:2025 · [CWE-444](https://cwe.mitre.org/data/definitions/444.html) (Inconsistent Interpretation of HTTP Requests)
- **Definition:** A protocol-level desynchronization where a front-end reverse proxy/CDN and a back-end server disagree on where one HTTP/1.1 request ends and the next begins (often due to ambiguous `Content-Length` and `Transfer-Encoding` headers, or HTTP/2 downgrade handling).
- **Root Cause:** Conflicting HTTP parsing behavior across chained proxies and application servers, combined with connection reuse.
- **Security Impact:** Bypassing front-end access controls, cache poisoning, or interfering with other users' requests in transit.
- **Safe Lab-Based Observation:** `[Conceptual study note — only practice in dedicated isolated PortSwigger request smuggling labs; never probe shared/production proxies.]`
- **Prevention & Remediation:** Use end-to-end HTTP/2 where supported (avoiding downgrades), configure front-end proxies to normalize/reject ambiguous requests containing both `Content-Length` and `Transfer-Encoding`, and keep proxy/server software patched.
- **Secure Coding Practices:** Avoid custom HTTP parsers; rely on well-maintained, RFC-compliant reverse proxies and servers.
- **References:** [RFC 9112 – HTTP/1.1 Message Syntax](https://datatracker.ietf.org/doc/html/rfc9112) · [CWE-444](https://cwe.mitre.org/data/definitions/444.html)

---

## 6. Information Disclosure

- **OWASP / CWE:** A02:2025 / A10:2025 – Mishandling of Exceptional Conditions · [CWE-200](https://cwe.mitre.org/data/definitions/200.html), [CWE-209](https://cwe.mitre.org/data/definitions/209.html)
- **Definition:** Unintended exposure of sensitive technical or business data through stack traces, verbose errors, source maps, backup files, directory listings, comments, or detailed response headers.
- **Root Cause:** Leaving development error pages enabled, lacking centralized exception handlers, or accidentally exposing `.git`/backup artifacts inside web roots.
- **Security Impact:** Reveals frameworks, internal paths, database schema hints, or secrets that assist attackers in targeting other weaknesses.
- **Safe Lab-Based Observation:** `[Pending lab — review error handling responses and public static paths in authorized lab apps.]`
- **Prevention & Remediation:** Return generic user-facing error messages while writing detailed diagnostic traces only to protected server logs; remove backup files, `.git` directories, and unnecessary source maps from public deployment artifacts.
- **Secure Coding Practices:** Implement a global exception handler so unhandled errors always fail safely without leaking internals.
- **References:** [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) · [CWE-209](https://cwe.mitre.org/data/definitions/209.html)

---

## 7. Cryptographic Failures

- **OWASP / CWE:** A04:2025 – Cryptographic Failures · [CWE-327](https://cwe.mitre.org/data/definitions/327.html), [CWE-319](https://cwe.mitre.org/data/definitions/319.html)
- **Definition:** Weak, missing, or misapplied cryptography leading to exposure of sensitive data in transit or at rest (e.g., plaintext HTTP, weak/obsolete ciphers, hardcoded keys, fast password hashes).
- **Root Cause:** Using deprecated algorithms (MD5, SHA-1, RC4, TLS 1.0/1.1), inventing custom crypto, neglecting key rotation, or failing to classify sensitive data properly.
- **Security Impact:** Eavesdropping, credential theft, tampering with protected data, or regulatory/compliance violations.
- **Safe Lab-Based Observation:** `[Pending lab — check TLS usage, HSTS headers, and cookie Secure flags in authorized environments.]`
- **Prevention & Remediation:** Enforce TLS 1.2/1.3 everywhere with HSTS, use authenticated encryption (e.g., AES-256-GCM), hash passwords with Argon2id or bcrypt, and store keys in a dedicated secrets manager rather than source code.
- **Secure Coding Practices:** Use vetted, standard cryptographic libraries and never hardcode keys or reuse IVs/nonces.
- **References:** [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) · [CWE-327](https://cwe.mitre.org/data/definitions/327.html)
