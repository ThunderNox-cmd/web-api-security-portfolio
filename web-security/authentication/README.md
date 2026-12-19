# Authentication Security

Covers: **Authentication weaknesses** and **OAuth security**.

---

## 1. Authentication Weaknesses

- **OWASP / CWE:** A07:2025 – Authentication Failures · [CWE-287](https://cwe.mitre.org/data/definitions/287.html) (Improper Authentication), [CWE-307](https://cwe.mitre.org/data/definitions/307.html) (Improper Restriction of Excessive Authentication Attempts)
- **Definition:** Flaws in how an application verifies user identity during login, registration, password reset, or multi-factor authentication (MFA).
- **Root Cause:** Weak password policies, missing brute-force/rate limiting, distinct error messages enabling account enumeration, predictable reset tokens, or flawed MFA verification logic.
- **Security Impact:** Account takeover, unauthorized access to user or admin functions, credential stuffing exposure, and reputational damage.
- **Safe Lab-Based Observation:** `[Pending lab — document authorized login/reset behavior observations from PortSwigger or DVWA without storing real credentials.]` When reviewing login forms in labs, I check response differences (status code, message, timing) between valid and invalid usernames using dummy test accounts.
- **Prevention & Remediation:** Enforce strong password policies (NIST SP 800-63B guidance), require MFA on privileged and sensitive accounts, apply rate limiting/progressive delays, return generic login errors, and use single-use, time-limited cryptographic reset tokens.
- **Secure Coding Practices:** Hash passwords with Argon2id or bcrypt (never plaintext or unsalted MD5/SHA-1), compare reset tokens in constant time, and invalidate existing sessions on password change.
- **References:** [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [CWE-287](https://cwe.mitre.org/data/definitions/287.html)

---

## 2. OAuth Security

- **OWASP / CWE:** A07:2025 – Authentication Failures · [CWE-601](https://cwe.mitre.org/data/definitions/601.html) (Open Redirect), [CWE-352](https://cwe.mitre.org/data/definitions/352.html) (CSRF)
- **Definition:** Weaknesses in delegated authorization/sign-in flows using OAuth 2.0 or OpenID Connect (OIDC), such as missing `state` verification or loose `redirect_uri` matching.
- **Root Cause:** Using prefix/wildcard checks instead of exact `redirect_uri` allowlisting, omitting CSRF `state` parameters, skipping PKCE for public clients, or blindly trusting unverified email claims during account linking.
- **Security Impact:** Authorization code or access token theft, account takeover via account-linking abuse, or session login CSRF.
- **Safe Lab-Based Observation:** `[Pending lab — inspect OAuth redirect URL, state parameter presence, and PKCE usage in authorized PortSwigger OAuth labs.]`
- **Prevention & Remediation:** Enforce exact string matching for registered `redirect_uri` values, require and validate unpredictable `state` parameters, enable PKCE (`S256`) for public and SPA clients, and verify issuer/audience/email-verified claims before linking accounts.
- **Secure Coding Practices:** Use mature, maintained OIDC/OAuth libraries instead of custom protocol parsing; never log authorization codes or bearer tokens.
- **References:** [RFC 9700 – OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700) · [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
