# Web Security Assessment Report: [Target Web App TBD]

> **Status:** Template Placeholder — awaiting real authorized lab results
> **Report ID:** `WEB-001`
> **Assessor:** `[Your Full Name]`
> **Date:** `[YYYY-MM-DD]`

---

## 1. Executive Summary
`[Add a plain-language summary once an authorized web lab assessment is completed.]`

## 2. Assessment Objectives
Assess authentication, session handling, access control, input validation, headers, and business logic within the authorized local web application scope.

## 3. Scope and Authorization
- **Authorization:** `[Self-hosted local app — e.g., OWASP Juice Shop / DVWA / PortSwigger]`
- **In-Scope URL:** `[http://localhost:PORT or redacted lab URL]`
- **Out-of-Scope:** External sites, third-party APIs, host OS

## 4. Application Architecture
`[Record frontend, backend, database type (if known), authentication mechanism, and roles tested.]`

## 5. Assessment Methodology
Followed [`methodology/web-assessment.md`](../../methodology/web-assessment.md) and [`checklists/web-application-security.md`](../../checklists/web-application-security.md).

## 6. Tools Used
`[List only tools actually used during this assessment.]`

## 7. Findings Summary

| ID | Title | Severity | CVSS v3.1 | CWE | OWASP Top 10:2025 | Status |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `F-01` | `[No finding recorded yet — placeholder]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | Pending Lab |

## 8. Vulnerability Title
`F-01 — [Replace with verified finding title]`

## 9. Severity and CVSS Score
`[CVSS v3.1 score, vector string, and plain-language rationale.]`

## 10. CWE and OWASP Classification
`[Map to MITRE CWE and OWASP Top 10:2025.]`

## 11. Affected Functionality
`[Route, HTTP method, parameter, and required user role.]`

## 12. Technical Description
`[Explain expected vs. observed behavior factually.]`

## 13. Sanitized Evidence
```http
[Paste short, sanitized HTTP request/response excerpt — remove cookies, tokens, and PII.]
```

## 14. Business and Technical Impact
`[Confidentiality, integrity, availability, and operational impact.]`

## 15. Root Cause
`[Underlying design, coding, or configuration issue.]`

## 16. Remediation
`[Specific primary fix, defense-in-depth hardening, and logging recommendation.]`

## 17. Secure Implementation Example
```python
# Replace with concise defensive code matching the target stack.
```

## 18. Retesting Status
| Finding ID | Retest Date | Result | Observation |
| :--- | :--- | :--- | :--- |
| `F-01` | `[TBD]` | Pending | `[Confirm after applying fix]` |

## 19. Assessment Limitations
`[Note lab constraints, untested roles, or time-boxed scope.]`

## 20. Conclusion
`[Summarize assessment outcome, mistakes/troubleshooting lessons learned, and next step.]`

## 21. References
- [OWASP Top 10:2025](https://owasp.org/Top10/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [FIRST CVSS v3.1](https://www.first.org/cvss/v3.1/specification-document)
