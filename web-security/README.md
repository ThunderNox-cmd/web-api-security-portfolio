# Web Application Security Notes

Organized reference notes covering the **OWASP Top 10:2025** (finalized January 2026) and 25 core web vulnerability areas. Every topic includes definition, root cause, impact, safe lab-based observation notes, prevention/remediation, secure coding guidance, and official references.

## OWASP Top 10:2025 Overview

| ID | Category | Key Shift / Portfolio Location |
| :--- | :--- | :--- |
| A01:2025 | Broken Access Control | Remains #1; now absorbs SSRF — see [access-control/](access-control/README.md) |
| A02:2025 | Security Misconfiguration | Moved up from #5 in 2021 — see [security-misconfiguration/](security-misconfiguration/README.md) |
| A03:2025 | Software Supply Chain Failures | New expanded category covering dependencies & build pipelines — noted in [remediation/owasp-cwe-mapping.md](../remediation/owasp-cwe-mapping.md) |
| A04:2025 | Cryptographic Failures | See [security-misconfiguration/](security-misconfiguration/README.md) |
| A05:2025 | Injection | SQLi, NoSQLi, XSS, Command Injection, SSTI — see [injection/](injection/README.md) |
| A06:2025 | Insecure Design | Workflow and business logic flaws — see [business-logic/](business-logic/README.md) |
| A07:2025 | Authentication Failures | Auth, OAuth, sessions — see [authentication/](authentication/README.md) and [session-management/](session-management/README.md) |
| A08:2025 | Software or Data Integrity Failures | Deserialization, unsigned updates — see [injection/](injection/README.md) |
| A09:2025 | Security Logging & Alerting Failures | Highlighted across remediation sections and checklists |
| A10:2025 | Mishandling of Exceptional Conditions | New category covering fail-open logic, stack traces, race/edge cases — see [business-logic/](business-logic/README.md) and [security-misconfiguration/](security-misconfiguration/README.md) |

## Topic Folders

- [authentication/README.md](authentication/README.md) — Authentication weaknesses, OAuth security
- [access-control/README.md](access-control/README.md) — Broken Access Control, IDOR, Path Traversal, SSRF
- [injection/README.md](injection/README.md) — SQL Injection, NoSQL Injection, XSS, Command Injection, SSTI, XXE, Insecure Deserialization
- [session-management/README.md](session-management/README.md) — Session management weaknesses, CSRF, WebSocket security
- [security-misconfiguration/README.md](security-misconfiguration/README.md) — Security misconfiguration, CORS, Clickjacking, File Upload Security, HTTP Request Smuggling concepts, Information Disclosure, Cryptographic Failures
- [business-logic/README.md](business-logic/README.md) — Business logic vulnerabilities, Race conditions
