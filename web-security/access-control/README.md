# Access Control Security

Covers: **Broken Access Control**, **IDOR**, **Path Traversal**, and **Server-Side Request Forgery (SSRF)**.

---

## 1. Broken Access Control

- **OWASP / CWE:** A01:2025 – Broken Access Control · [CWE-284](https://cwe.mitre.org/data/definitions/284.html), [CWE-862](https://cwe.mitre.org/data/definitions/862.html) (Missing Authorization)
- **Definition:** Failure to properly restrict what authenticated or unauthenticated users are allowed to view, modify, or execute.
- **Root Cause:** Relying on hidden UI links/buttons instead of server-side checks, inconsistent authorization middleware across routes, or failing closed vs. open on unexpected errors.
- **Security Impact:** Unauthorized reading, editing, or deletion of sensitive records, privilege escalation to admin actions, or tenant boundary bypass.
- **Safe Lab-Based Observation:** `[Pending lab — compare allowed routes across two authorized test roles (standard user vs. admin) in a local lab.]`
- **Prevention & Remediation:** Deny by default, enforce authorization on every server-side request, centralize access control policies, and log denied access attempts.
- **Secure Coding Practices:** Check both user role and resource ownership inside a shared authorization helper before returning data or mutating state.
- **References:** [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [CWE-862](https://cwe.mitre.org/data/definitions/862.html)

---

## 2. Insecure Direct Object Reference (IDOR)

- **OWASP / CWE:** A01:2025 – Broken Access Control · [CWE-639](https://cwe.mitre.org/data/definitions/639.html)
- **Definition:** A subtype of broken access control where an application accepts a user-supplied identifier (ID, filename, account number) and returns the referenced object without verifying that the requesting user owns or may access it.
- **Root Cause:** Developer checks that the user is logged in, but forgets to verify ownership/tenant scope on the specific object ID.
- **Security Impact:** Exposure or modification of other users' profiles, invoices, messages, or documents across the entire user base.
- **Safe Lab-Based Observation:** `[Pending lab — document authorized two-account comparison in Juice Shop / PortSwigger using dummy data only.]` Note: switching from numeric IDs to UUIDs alone slows guessing but does **not** fix missing ownership checks.
- **Prevention & Remediation:** Verify ownership on every lookup using the authenticated session identity (`WHERE id = ? AND owner_id = ?`).
- **Secure Coding Practices:** Pair opaque identifiers (UUIDs) with strict server-side ownership checks and automated negative authorization unit tests.
- **References:** [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) · [CWE-639](https://cwe.mitre.org/data/definitions/639.html)

---

## 3. Path Traversal

- **OWASP / CWE:** A01:2025 – Broken Access Control · [CWE-22](https://cwe.mitre.org/data/definitions/22.html)
- **Definition:** Insufficient validation of user-supplied filenames or paths allows navigating outside the intended base directory to read or write unauthorized files.
- **Root Cause:** Concatenating untrusted input directly into filesystem paths without canonicalization and base-directory containment checks.
- **Security Impact:** Disclosure of configuration files, application source code, logs, or credentials; potential file overwrite when paired with write operations.
- **Safe Lab-Based Observation:** `[Pending lab — note how authorized lab apps handle file-download parameters before and after canonicalization.]`
- **Prevention & Remediation:** Avoid passing raw filenames from users (map opaque file IDs via a database lookup instead). If filenames are required, strip directory separators, canonicalize the path, and verify it starts with the intended root directory.
- **Secure Coding Practices:** Run the web service with least-privilege filesystem permissions and chroot/container isolation where practical.
- **References:** [CWE-22](https://cwe.mitre.org/data/definitions/22.html) · [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)

---

## 4. Server-Side Request Forgery (SSRF)

- **OWASP / CWE:** A01:2025 – Broken Access Control *(absorbed into A01 in 2025)* · API7:2023 · [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
- **Definition:** A vulnerability where the server fetches a URL or resource influenced by user input without properly restricting permitted destinations, enabling requests to unintended internal or cloud metadata services.
- **Root Cause:** Blindly passing user-provided URLs (webhooks, image importers, PDF generators, URL previews) to HTTP clients without scheme/host/IP allowlisting or redirect re-validation.
- **Security Impact:** Internal port/service discovery, access to internal admin interfaces, exposure of cloud instance metadata credentials, or data exfiltration.
- **Safe Lab-Based Observation:** `[Pending lab — document authorized SSRF prevention behavior in a local isolated lab environment.]`
- **Prevention & Remediation:** Enforce strict allowlists of permitted hostnames and HTTPS schemes, block private/loopback/link-local IP ranges after DNS resolution (mitigating DNS rebinding), disable unnecessary HTTP redirects, and enforce IMDSv2 on cloud instances.
- **Secure Coding Practices:** Segment outbound traffic at the network level so application servers cannot reach internal admin subnets or metadata endpoints unnecessarily.
- **References:** [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
