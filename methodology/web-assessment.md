# Web Application Assessment Methodology

My web testing workflow is grounded in the OWASP Web Security Testing Guide (WSTG) and OWASP Top 10:2025. Rather than running noisy automated scans immediately, I map the application manually so I actually understand how authentication, sessions, roles, and data flows behave.

## 1. Scope Confirmation and Setup

- Confirm the exact authorized URL, ports, test accounts, and excluded paths.
- Verify my local proxy (e.g., Burp Suite or OWASP ZAP) is configured to intercept only in-scope lab traffic.
- Prepare separate browser profiles or sessions for distinct roles (for example, unauthenticated, standard user, admin) to test access control cleanly.

## 2. Reconnaissance and Application Mapping

- Walk through the application as a normal user first to populate proxy history.
- Document tech stack indicators, routes, forms, parameters, cookies, headers, and client-side API calls.
- Check for exposed configuration files, debug endpoints, or overly verbose error messages.

## 3. Core Testing Phases

1. **Authentication & Registration:** User enumeration cues, password policy, lockout/rate limiting, reset flow logic, OAuth/SSO redirect handling.
2. **Session Management:** Cookie attributes (`HttpOnly`, `Secure`, `SameSite`), logout invalidation, session fixation resistance, token storage.
3. **Authorization & Access Control:** Compare endpoints across roles (vertical) and between separate standard users (horizontal / IDOR), ensuring enforcement happens on the server.
4. **Input Handling & Injection Concepts:** Verify how untrusted input is processed in SQL/NoSQL queries, HTML output, OS interfaces, templates, XML parsers, and file paths.
5. **Client-Side & Transport Controls:** CORS policy, CSRF protections, clickjacking headers, CSP, TLS settings, WebSocket origin checks.
6. **Business Logic & State Handling:** Multi-step workflow integrity, negative/boundary values, duplicate submission handling, and race condition behavior in isolated lab scenarios.

## 4. Manual Verification

Every suspected issue is verified manually with the least intrusive check possible before it enters a report. If I cannot prove a security boundary is broken, I document it as an observation or false positive rather than a confirmed vulnerability.

## 5. Documentation and Retesting

- Record sanitized HTTP requests/responses and timestamps immediately while testing.
- Map confirmed findings to CVSS, CWE, and OWASP Top 10:2025.
- After remediation is applied in the lab, replay the exact check to verify the fix holds without breaking normal functionality.
