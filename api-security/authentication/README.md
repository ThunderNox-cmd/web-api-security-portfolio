# API Authentication, OAuth 2.0, and Token Management

Covers: **Broken Authentication (API2:2023)**, **OAuth 2.0**, and **API keys and token management**.

---

## 1. Broken Authentication (API2:2023)
- **CWE:** [CWE-287](https://cwe.mitre.org/data/definitions/287.html)
- **Definition:** Flaws in API authentication endpoints or token validation that let an attacker forge, reuse, steal, or bypass credentials to impersonate another user.
- **Common Causes:** Missing rate limits on login/OTP endpoints, weak token entropy, missing expiration/revocation checks, leaking tokens in URLs or error responses, or forgetting authentication middleware on secondary routes.
- **Remediation:** Apply centralized authentication middleware, rate limit login/OTP/refresh endpoints, validate token signatures and lifetimes strictly, enforce MFA for privileged flows, and revoke tokens on logout or password reset.

---

## 2. OAuth 2.0 for APIs
- **Key Practices:**
  - Use **Authorization Code Flow with PKCE** (`S256`) for browser/mobile public clients (avoid the deprecated Implicit flow).
  - Always validate `state` to prevent login CSRF and enforce exact `redirect_uri` allowlisting.
  - Use short-lived access tokens scoped strictly to required API permissions (`scope` checks on the resource server, not just the client).
  - Validate `iss` (issuer), `aud` (audience), and `exp` (expiration) on every API call accepting bearer tokens.
- **Reference:** [RFC 9700 – OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)

---

## 3. API Keys and Token Management
- **API Keys Are Often Identifiers, Not Full User Auth:** Do not treat a static client-side API key embedded in a web/mobile app as a secret.
- **Transport:** Pass keys and bearer tokens in HTTP headers (`Authorization: Bearer ...` or dedicated header), **never** in query strings where they end up in access logs, browser history, and `Referer` headers.
- **Lifecycle:**
  - Generate keys using cryptographically secure random generators.
  - Store only hashed API keys on the server (similar to passwords).
  - Apply least-privilege scopes, expiration dates, and straightforward rotation/revocation.
  - Never commit real keys or tokens to Git repositories (use environment variables or a secrets manager).

---

## Safe Lab Observations
`[Pending lab — record observations from OWASP crAPI or Juice Shop API auth labs with all tokens redacted.]`

## References
- [OWASP API2:2023 – Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/)
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
