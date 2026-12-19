# Web / API Security Assessment Report: [Application / API Name]

> **Status:** `[Draft / Template Placeholder / Completed]`
> **Report ID:** `[e.g., WEB-001 or API-001]`
> **Assessor:** `[Your Full Name]`
> **Date:** `[YYYY-MM-DD]`
> **Classification:** Sanitized Authorized Lab Assessment

---

## 1. Executive Summary

Write 1–2 concise, plain-language paragraphs summarizing the application assessed, overall security posture, finding counts by severity, highest-priority risk, and recommended first fix.

## 2. Assessment Objectives

- Identify security weaknesses affecting authentication, authorization, session/token handling, input validation, API controls, and business logic within the authorized scope.
- Provide reproducible technical evidence, accurate risk classification, and actionable remediation guidance.

## 3. Scope and Authorization

| Field | Detail |
| :--- | :--- |
| Environment Owner | `[Self-hosted Lab / Authorized Training Platform]` |
| Authorization Basis | `[Written approval / Lab Terms of Service]` |
| In-Scope URLs / Endpoints | `[http://localhost:PORT or redacted lab URL]` |
| Out-of-Scope | `[Third-party services, host OS, production systems]` |
| Allowed Techniques | `[Manual proxy inspection, authorized test accounts, non-destructive verification]` |
| Prohibited Actions | `[DoS, destructive modifications, unauthorized scanning]` |
| Testing Window | `[YYYY-MM-DD to YYYY-MM-DD (timezone)]` |

## 4. Application Architecture

Summarize what is actually known about the target architecture:

- **Frontend:** `[e.g., React SPA / server-rendered HTML / TBD]`
- **Backend / API Style:** `[e.g., REST JSON / GraphQL / Node.js / Python / TBD]`
- **Authentication Mechanism:** `[e.g., Session cookie / JWT Bearer / OAuth 2.0 / TBD]`
- **Roles Tested:** `[e.g., Unauthenticated, User A, User B, Admin]`
- **Third-Party Integrations:** `[If observed in scope]`

## 5. Assessment Methodology

State the workflow followed (see [`methodology/web-assessment.md`](../methodology/web-assessment.md) or [`methodology/api-assessment.md`](../methodology/api-assessment.md)) aligned with OWASP WSTG, OWASP Top 10:2025, and OWASP API Security Top 10:2023.

## 6. Tools Used

List **only** tools genuinely used during this assessment:

- `[e.g., Burp Suite Community Edition — HTTP request inspection]`
- `[e.g., Browser Developer Tools — cookie/header review]`
- `[e.g., Postman / cURL — API endpoint verification]`

## 7. Findings Summary

| ID | Vulnerability Title | Severity | CVSS v3.1 | CWE | OWASP | Status |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `F-01` | `[Finding Title TBD]` | `[TBD]` | `[TBD]` | `[CWE-XXX]` | `[AXX:2025 / APIX:2023]` | `[Open / Remediated / Pending]` |

---

# Detailed Finding: F-01

*(Repeat Sections 8–18 for each confirmed finding.)*

## 8. Vulnerability Title

`F-01 — [Clear, Specific Vulnerability Title]`

## 9. Severity and CVSS Score

- **Severity:** `[Critical / High / Medium / Low / Informational]`
- **CVSS v3.1 Score:** `[e.g., 7.5]`
- **Vector String:** `[CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_]`
- **Justification:** `[Plain-language explanation of AV, AC, PR, UI, and CIA impact.]`

## 10. CWE and OWASP Classification

- **CWE:** `[e.g., CWE-639 — Authorization Bypass Through User-Controlled Key]`
- **OWASP Top 10:2025 / API Top 10:2023:** `[e.g., A01:2025 – Broken Access Control / API1:2023 – BOLA]`

## 11. Affected Functionality

- **Endpoint / Route:** `[e.g., GET /api/v1/orders/{id}]`
- **HTTP Method / Parameter:** `[Method + parameter name]`
- **Required Role:** `[Unauthenticated / Standard User / Admin]`

## 12. Technical Description

Explain clearly how the vulnerability works, what normal expected behavior should be, and what actual behavior was observed during manual verification.

## 13. Sanitized Evidence

```http
[Insert short, sanitized HTTP request/response excerpt. Remove cookies, Bearer tokens, API keys, and PII.]
```

- **Screenshot:** `![F-01 sanitized evidence](../evidence/REPLACE-WITH-FILENAME.png)`

## 14. Business and Technical Impact

- **Technical Impact:** `[Confidentiality / Integrity / Availability impact]`
- **Business Impact:** `[Realistic effect on users, data privacy, compliance, or operations]`

## 15. Root Cause

Explain the underlying defect (e.g., missing server-side authorization check, raw query concatenation, missing DTO allowlist, weak cookie configuration).

## 16. Remediation

- **Primary Fix:** `[Specific, actionable fix addressing the root cause]`
- **Defense-in-Depth:** `[Supporting hardening control]`
- **Detection / Logging:** `[What log/alert pattern helps catch abuse]`

## 17. Secure Implementation Example

```python
# Replace with a concise defensive snippet matching the target stack
# Example placeholder: enforce server-side ownership check before returning a record
```

## 18. Retesting Status

| Finding ID | Retest Date | Result | Observation |
| :--- | :--- | :--- | :--- |
| `F-01` | `[YYYY-MM-DD / Pending]` | `[Pending / Verified Fixed / Partially Fixed / Still Open]` | `[Describe exact verification outcome]` |

---

## 19. Assessment Limitations

- `[e.g., Lab-only environment without production WAF, CDN, or full monitoring]`
- `[e.g., Specific user roles or endpoints unavailable / out of scope]`
- `[e.g., Non-destructive testing only; no load/DoS testing]`

## 20. Conclusion

Summarize the overall assessment outcome, key takeaway or lesson learned from mistakes/troubleshooting during this lab, and next remediation or learning step.

## 21. References

- `[Official OWASP Top 10:2025 / API Security Top 10:2023 URL]`
- `[Official MITRE CWE URL]`
- `[Official FIRST CVSS v3.1 URL / RFC / Vendor docs]`
