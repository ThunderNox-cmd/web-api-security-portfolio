# API Security Assessment Report: [Target API TBD]

> **Status:** Template Placeholder — awaiting real authorized lab results
> **Report ID:** `API-001`
> **Assessor:** `[Your Full Name]`
> **Date:** `[YYYY-MM-DD]`

---

## 1. Executive Summary
`[Add a plain-language summary once an authorized API lab assessment is completed.]`

## 2. Assessment Objectives
Assess API authentication, authorization (BOLA/BFLA/BOPLA), input validation, rate limiting, specification accuracy, headers, and business flows within authorized scope.

## 3. Scope and Authorization
- **Authorization:** `[Self-hosted local API lab — e.g., OWASP crAPI / Juice Shop API]`
- **In-Scope Base URL / Spec:** `[http://localhost:PORT/api or redacted lab URL]`
- **Out-of-Scope:** External/third-party APIs, host OS, production services

## 4. Application Architecture
`[Document API style (REST/GraphQL), auth scheme (JWT/OAuth/API key), versioning, and test roles.]`

## 5. Assessment Methodology
Followed [`methodology/api-assessment.md`](../../methodology/api-assessment.md) and [`checklists/api-security.md`](../../checklists/api-security.md).

## 6. Tools Used
`[List only tools actually used during this assessment.]`

## 7. Findings Summary

| ID | Title | Severity | CVSS v3.1 | CWE | OWASP API Top 10:2023 | Status |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `F-01` | `[No finding recorded yet — placeholder]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | Pending Lab |

## 8. Vulnerability Title
`F-01 — [Replace with verified finding title]`

## 9. Severity and CVSS Score
`[CVSS v3.1 score, vector string, and plain-language rationale.]`

## 10. CWE and OWASP Classification
`[Map to MITRE CWE and OWASP API Security Top 10:2023.]`

## 11. Affected Functionality
`[Endpoint, HTTP method, parameter/property, and required user role.]`

## 12. Technical Description
`[Explain expected vs. observed API behavior factually.]`

## 13. Sanitized Evidence
```http
[Paste short, sanitized API request/response excerpt — redact Bearer tokens, API keys, and PII.]
```

## 14. Business and Technical Impact
`[Confidentiality, integrity, availability, cost, and operational impact.]`

## 15. Root Cause
`[Underlying authorization, validation, schema, or rate-limit flaw.]`

## 16. Remediation
`[Specific primary fix, defense-in-depth hardening, and API logging/alerting recommendation.]`

## 17. Secure Implementation Example
```python
# Replace with concise defensive code matching the target API stack.
```

## 18. Retesting Status
| Finding ID | Retest Date | Result | Observation |
| :--- | :--- | :--- | :--- |
| `F-01` | `[TBD]` | Pending | `[Confirm after applying fix]` |

## 19. Assessment Limitations
`[Note lab constraints, unavailable endpoints, or non-destructive testing boundaries.]`

## 20. Conclusion
`[Summarize assessment outcome, mistakes/troubleshooting lessons learned, and next step.]`

## 21. References
- [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [FIRST CVSS v3.1](https://www.first.org/cvss/v3.1/specification-document)
