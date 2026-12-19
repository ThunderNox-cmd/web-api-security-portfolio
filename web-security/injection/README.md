# Injection and Data Integrity Vulnerabilities

Covers: **SQL Injection**, **NoSQL Injection**, **XSS**, **Command Injection**, **Server-Side Template Injection (SSTI)**, **XXE**, and **Insecure Deserialization**.

---

## 1. SQL Injection (SQLi)

- **OWASP / CWE:** A05:2025 – Injection · [CWE-89](https://cwe.mitre.org/data/definitions/89.html)
- **Definition:** Untrusted input is concatenated into a SQL statement, altering query logic or structure.
- **Root Cause:** Building dynamic SQL strings directly from request parameters instead of using parameterized queries (prepared statements).
- **Security Impact:** Authentication bypass, unauthorized reading/modification/deletion of database records, and in severe misconfigured cases OS-level exposure.
- **Safe Lab-Based Observation:** `[Pending lab — record safe, non-destructive lab observations from DVWA/PortSwigger SQLi labs.]`
- **Prevention & Remediation:** Use parameterized queries / prepared statements consistently; apply ORM APIs safely (avoid raw string interpolation); restrict database user privileges.
- **Secure Coding Practices:** Allowlist dynamic identifiers (sort columns, table names) because bind parameters only cover data values, not SQL keywords or identifiers.
- **References:** [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

---

## 2. NoSQL Injection

- **OWASP / CWE:** A05:2025 – Injection · [CWE-943](https://cwe.mitre.org/data/definitions/943.html)
- **Definition:** Untrusted input alters database query operators or syntax in document/key-value stores (e.g., MongoDB), typically through unvalidated JSON objects containing query operators or unsafe server-side JavaScript evaluation.
- **Root Cause:** Passing parsed JSON request bodies straight into database filter objects without strict schema and type validation (for instance, expecting a string but accepting an object).
- **Security Impact:** Authentication bypass, unintended data disclosure, or query manipulation leading to denial of service.
- **Safe Lab-Based Observation:** `[Pending lab — note strict type validation differences between raw JSON body passing and schema-validated input in a local lab.]`
- **Prevention & Remediation:** Validate exact input types (e.g., string-only for usernames/passwords), disable server-side JavaScript execution in database queries where unnecessary, and sanitize/reject unexpected operator keys.
- **Secure Coding Practices:** Use schema validation libraries (such as Pydantic, Zod, or Joi) before constructing database queries, and follow least-privilege database roles.
- **References:** [OWASP Testing for NoSQL Injection](https://owasp.org/www-project-web-security-testing-guide/) · [CWE-943](https://cwe.mitre.org/data/definitions/943.html)

---

## 3. Cross-Site Scripting (XSS)

- **OWASP / CWE:** A05:2025 – Injection · [CWE-79](https://cwe.mitre.org/data/definitions/79.html)
- **Definition:** Untrusted data is rendered into a web page without proper context-aware encoding or sanitization, allowing untrusted script execution in a victim's browser. Categories include Reflected, Stored, and DOM-based XSS.
- **Root Cause:** Inserting raw user input into HTML, attributes, JavaScript contexts, or unsafe DOM sinks (`innerHTML`, `dangerouslySetInnerHTML`) without encoding/sanitization.
- **Security Impact:** Actions performed on behalf of the victim, reading accessible client-side data/tokens, phishing overlays, or defacement.
- **Safe Lab-Based Observation:** `[Pending lab — verify harmless output encoding checks across HTML, attribute, and DOM contexts in authorized labs.]`
- **Prevention & Remediation:** Apply context-aware output encoding by default (modern templating frameworks help), sanitize rich HTML with maintained allowlist sanitizers (e.g., DOMPurify), mark session cookies `HttpOnly`, and deploy a strong Content Security Policy (CSP) as defense-in-depth.
- **Secure Coding Practices:** Prefer `textContent` over `innerHTML` in frontend code and avoid inline event handlers or dynamic `eval`-style sinks.
- **References:** [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) · [CWE-79](https://cwe.mitre.org/data/definitions/79.html)

---

## 4. Command Injection

- **OWASP / CWE:** A05:2025 – Injection · [CWE-78](https://cwe.mitre.org/data/definitions/78.html)
- **Definition:** User-controlled input is passed to an operating system command shell without safe separation of command and arguments.
- **Root Cause:** Invoking shell wrappers (`shell=True`, `system()`, `exec()`) with concatenated user input.
- **Security Impact:** Arbitrary command execution under the application service account, data exposure, lateral pivot risk, or availability disruption.
- **Safe Lab-Based Observation:** `[Pending lab — review safe subprocess handling in authorized local test code/labs.]`
- **Prevention & Remediation:** Avoid spawning OS commands whenever a native language library exists (e.g., use DNS/file/image APIs instead of shelling out). When unavoidable, pass arguments as a fixed array without a shell and validate input against a strict allowlist.
- **Secure Coding Practices:** Run application processes with minimal OS privileges and avoid running web servers as root/Administrator.
- **References:** [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) · [CWE-78](https://cwe.mitre.org/data/definitions/78.html)

---

## 5. Server-Side Template Injection (SSTI)

- **OWASP / CWE:** A05:2025 – Injection · [CWE-1336](https://cwe.mitre.org/data/definitions/1336.html)
- **Definition:** User input is embedded directly into a server-side template string (rather than passed as a data variable), allowing template engine expressions to be interpreted by the server.
- **Root Cause:** Dynamically concatenating user-supplied text into template source code (email templates, custom pages, error rendering).
- **Security Impact:** Exposure of server-side context/secrets, configuration reads, and in some engines arbitrary code execution.
- **Safe Lab-Based Observation:** `[Pending lab — verify template engine variable binding vs. string concatenation in a local lab.]`
- **Prevention & Remediation:** Always pass untrusted data strictly as template context parameters (`render_template("page.html", name=user_input)`), never as part of the template string itself. Use logic-less or sandboxed template engines where user-editable templates are a strict requirement.
- **Secure Coding Practices:** Treat user-customizable templates as untrusted code and isolate rendering workers.
- **References:** [CWE-1336](https://cwe.mitre.org/data/definitions/1336.html) · [PortSwigger SSTI Overview](https://portswigger.net/web-security/server-side-template-injection)

---

## 6. XML External Entity (XXE)

- **OWASP / CWE:** A02:2025 – Security Misconfiguration · [CWE-611](https://cwe.mitre.org/data/definitions/611.html)
- **Definition:** An improperly configured XML parser processes Document Type Definitions (DTDs) and external entity declarations from untrusted XML input.
- **Root Cause:** Relying on legacy XML parser defaults that leave external entities and DTD resolution enabled.
- **Security Impact:** Local file disclosure, server-side requests (SSRF), or denial of service via entity expansion ("billion laughs").
- **Safe Lab-Based Observation:** `[Pending lab — review parser hardening settings in authorized lab XML/SOAP/SVG endpoints.]`
- **Prevention & Remediation:** Disable DTDs and external entities completely in the XML parser configuration (for example, `defusedxml` in Python), or prefer safer data formats such as JSON where possible.
- **Secure Coding Practices:** Remember XML can appear in unexpected places such as SVG uploads, DOCX/XLSX archives, and SOAP/SAML endpoints.
- **References:** [OWASP XXE Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) · [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

---

## 7. Insecure Deserialization

- **OWASP / CWE:** A08:2025 – Software or Data Integrity Failures · [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
- **Definition:** Deserializing untrusted binary or object-graph data (such as Python `pickle`, Java native serialization, or unsafe PHP `unserialize`) without integrity checks or type restrictions.
- **Root Cause:** Treating serialized client-side state (cookies, tokens, API payloads) as safe objects to reconstruct directly in memory.
- **Security Impact:** Object tampering, privilege escalation, denial of service, or remote code execution depending on available gadget chains.
- **Safe Lab-Based Observation:** `[Pending lab — document authorized conceptual review of unsafe vs. safe serialization formats.]`
- **Prevention & Remediation:** Avoid native object serialization for untrusted data; use plain data formats such as JSON with strict schema validation. If signed client state is required, verify an HMAC/digital signature before parsing.
- **Secure Coding Practices:** Keep session and object state server-side whenever feasible, and monitor for unexpected deserialization errors.
- **References:** [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) · [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
