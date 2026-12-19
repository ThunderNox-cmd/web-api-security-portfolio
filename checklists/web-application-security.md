# Web Application Security Checklist

- [ ] Confirm written/lab authorization, in-scope URLs, and test accounts
- [ ] Map routes, forms, parameters, roles, and API calls via proxy
- [ ] Review authentication, registration, password reset, and MFA flows
- [ ] Check session creation, cookie flags, timeout, and server-side logout
- [ ] Test vertical and horizontal access control across distinct roles
- [ ] Check for IDOR, path traversal, and SSRF protections
- [ ] Review input handling (SQLi, NoSQLi, XSS, command injection, SSTI, XXE)
- [ ] Review file upload validation, storage isolation, and download headers
- [ ] Verify CORS, CSRF, clickjacking, CSP, and TLS configuration
- [ ] Review business logic invariants and error handling (no stack traces)
- [ ] Check for exposed backups, source maps, or debug endpoints
- [ ] Save sanitized evidence and verify every finding manually
