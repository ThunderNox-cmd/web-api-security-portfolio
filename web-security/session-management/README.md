# Session Management and Real-Time Transport Security

Covers: **Session management weaknesses**, **Cross-Site Request Forgery (CSRF)**, and **WebSocket security**.

---

## 1. Session Management Weaknesses

- **OWASP / CWE:** A07:2025 – Authentication Failures · [CWE-384](https://cwe.mitre.org/data/definitions/384.html) (Session Fixation), [CWE-613](https://cwe.mitre.org/data/definitions/613.html) (Insufficient Session Expiration)
- **Definition:** Flaws in generating, transmitting, protecting, expiring, or invalidating session identifiers after login.
- **Root Cause:** Weak/predictable session IDs, missing `HttpOnly`/`Secure`/`SameSite` flags, failing to rotate the session ID after authentication, passing session IDs in URLs, or failing to invalidate sessions server-side on logout.
- **Security Impact:** Session hijacking, session fixation, unauthorized persistence after password change or logout, and impersonation.
- **Safe Lab-Based Observation:** `[Pending lab — inspect cookie flags, post-login ID rotation, and server-side logout behavior in authorized labs.]`
- **Prevention & Remediation:** Use framework-provided CSPRNG session IDs, regenerate session identifiers upon login/privilege change, enforce idle and absolute timeouts, set `HttpOnly`, `Secure`, and `SameSite` attributes, and delete server-side session records on logout.
- **Secure Coding Practices:** Store tokens safely (prefer `HttpOnly` cookies over `localStorage` for browser sessions where XSS risk exists).
- **References:** [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [CWE-384](https://cwe.mitre.org/data/definitions/384.html)

---

## 2. Cross-Site Request Forgery (CSRF)

- **OWASP / CWE:** A01:2025 – Broken Access Control · [CWE-352](https://cwe.mitre.org/data/definitions/352.html)
- **Definition:** An attack that tricks a victim's browser into sending an unintended, state-changing request to a site where the victim is already authenticated (because the browser attaches session cookies automatically).
- **Root Cause:** State-changing endpoints rely solely on ambient cookies without anti-CSRF tokens or `SameSite` cookie protections, or accept state changes over `GET`.
- **Security Impact:** Unauthorized profile updates, email/password changes, transfers, or account settings modifications executed under the victim's session.
- **Safe Lab-Based Observation:** `[Pending lab — verify CSRF token validation and SameSite cookie behavior on authorized lab forms.]`
- **Prevention & Remediation:** Use unpredictable per-session or per-request synchronizer CSRF tokens validated on the server, set `SameSite=Lax` or `Strict` cookies, require `POST`/`PUT`/`DELETE` for state changes, and add re-authentication for critical actions.
- **Secure Coding Practices:** Validate `Origin`/`Referer` headers as an additional defense-in-depth layer alongside anti-CSRF tokens.
- **References:** [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · [CWE-352](https://cwe.mitre.org/data/definitions/352.html)

---

## 3. WebSocket Security

- **OWASP / CWE:** A01:2025 / A07:2025 · [CWE-346](https://cwe.mitre.org/data/definitions/346.html) (Origin Validation Error), [CWE-1385](https://cwe.mitre.org/data/definitions/1385.html) (Missing Origin Validation in WebSockets)
- **Definition:** Security weaknesses in persistent bidirectional `ws://` or `wss://` channels, including missing `Origin` validation during the HTTP upgrade handshake (CSWSH), missing per-message authorization, unencrypted transport, or unvalidated message payloads.
- **Root Cause:** Treating WebSocket connections as inherently trusted after the initial handshake or overlooking that WebSocket upgrades do not follow the same-origin policy automatically for ambient cookies.
- **Security Impact:** Cross-site WebSocket hijacking, unauthorized reading/sending of real-time messages, or XSS/injection when message content is rendered unsafely.
- **Safe Lab-Based Observation:** `[Pending lab — inspect WebSocket upgrade headers, Origin handling, and message authorization in authorized PortSwigger WebSocket labs.]`
- **Prevention & Remediation:** Always use `wss://` (TLS), strictly validate the `Origin` header on handshake, require authenticated tokens/CSRF defenses on upgrade, authorize every action/channel subscription server-side, and validate/encode all message data.
- **Secure Coding Practices:** Enforce message size caps and rate limits on WebSocket frames to protect availability.
- **References:** [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) · [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455)
