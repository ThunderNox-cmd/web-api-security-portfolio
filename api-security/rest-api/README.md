# REST API Security, Inventory, and Operations

Covers: **REST API fundamentals**, **API versioning**, **Swagger / OpenAPI documentation review**, **API security headers**, **API logging and monitoring**, **SSRF (API7:2023)**, **Security Misconfiguration (API8:2023)**, **Improper Inventory Management (API9:2023)**, and **Unsafe Consumption of APIs (API10:2023)**.

---

## 1. REST API Fundamentals
RESTful APIs expose resources over HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) using predictable URL structures and typically JSON payloads. Because APIs are stateless, **every request** must carry valid authentication and pass server-side authorization checks. Never confuse a UI restriction with an API security control.

---

## 2. API Versioning & Improper Inventory Management (API9:2023)
- **CWE:** [CWE-1059](https://cwe.mitre.org/data/definitions/1059.html)
- **Risk:** Keeping deprecated versions (e.g., `/api/v1/` alongside `/api/v2/`), staging hosts, or undocumented "shadow" endpoints live often leaves weaker authentication, missing patches, or looser validation reachable.
- **Assessment Focus:** Compare observed client requests against official API docs, note version prefixes and sunset headers, and verify retired endpoints return `404`/`410`.
- **Remediation:** Maintain a centralized API inventory, document ownership and deprecation dates, decommission old versions cleanly, and block non-production endpoints from public access.

---

## 3. Swagger / OpenAPI Documentation Review
When reviewing an authorized OpenAPI/Swagger spec:
- Verify whether Swagger UI / `openapi.json` is intentionally public or accidentally exposed for internal/admin APIs.
- Check that every non-public operation defines explicit `security` requirements.
- Look for undocumented endpoints observed in proxy traffic that are missing from the spec.
- Check parameter schemas for strict types, min/max bounds, `enum` restrictions, and `additionalProperties: false` to discourage mass assignment.

---

## 4. Server Side Request Forgery (API7:2023)
- **CWE:** [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
- **Risk:** API features that fetch remote URLs (webhooks, profile image imports, PDF renderers) can be abused to access internal services or cloud metadata endpoints if destinations are not validated.
- **Remediation:** Use strict allowlists of hostnames/schemes, block internal/loopback/link-local IP ranges post-DNS resolution, restrict redirects, and use IMDSv2 on cloud hosts. See [web-security/access-control/README.md](../../web-security/access-control/README.md#4-server-side-request-forgery-ssrf).

---

## 5. Security Misconfiguration (API8:2023) & API Security Headers
Common API misconfigurations include wildcard/reflected CORS with credentials, verbose JSON stack traces, missing TLS enforcement, unused HTTP methods (`TRACE`, unexpected `PUT`/`DELETE`), and missing response headers.

Recommended baseline headers for JSON APIs:
- `Content-Type: application/json; charset=utf-8`
- `X-Content-Type-Options: nosniff`
- `Cache-Control: no-store` (for sensitive responses)
- `Strict-Transport-Security: max-age=31536000; includeSubDomains` (when serving HTTPS)
- `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` (for non-HTML API responses)

---

## 6. Unsafe Consumption of APIs (API10:2023)
- **Risk:** Treating responses from third-party APIs or partner webhooks as inherently trustworthy can introduce injection, logic errors, or SSRF via redirects when that data is stored or rendered.
- **Remediation:** Validate and sanitize third-party API responses against strict schemas just like user input, verify webhook HMAC signatures and timestamps, enforce HTTPS and short timeouts, and isolate outbound calls.

---

## 7. API Logging and Monitoring
Effective API monitoring helps spot abuse early (aligned with OWASP A09:2025):
- Log authentication successes/failures, authorization denials (`401`/`403`), rate-limit hits (`429`), and unusual admin actions.
- Include correlation/request IDs, user ID (not raw passwords/tokens), endpoint, HTTP method, status code, and timestamp.
- Alert on spikes in `403`/`404` across sequential object IDs (potential BOLA enumeration) or repeated token validation failures.

---

## References
- [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
