# API Authorization

Covers: **BOLA (API1:2023)**, **BFLA (API5:2023)**, and **Object Property Level Authorization (API3:2023)** — including **Excessive Data Exposure** and **Mass Assignment**.

---

## 1. Broken Object Level Authorization — BOLA (API1:2023)
- **CWE:** [CWE-639](https://cwe.mitre.org/data/definitions/639.html)
- **Definition:** An API endpoint accepts a resource identifier (e.g., `/api/invoices/1042`) and returns, edits, or deletes that record without verifying the authenticated user owns or has access to it.
- **Root Cause:** Missing object-ownership checks in the backend handler (authentication checked, authorization skipped).
- **Impact:** Horizontal privilege escalation across users/tenants; mass harvesting of sensitive records if IDs are predictable.
- **Remediation:** Verify resource ownership on every database query and mutation using the server-side authenticated identity; pair ownership checks with non-sequential UUIDs and deny-by-default policies.
- **Reference:** [OWASP API1:2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)

---

## 2. Broken Function Level Authorization — BFLA (API5:2023)
- **CWE:** [CWE-285](https://cwe.mitre.org/data/definitions/285.html)
- **Definition:** Regular users can invoke administrative or privileged API functions (for example, changing an HTTP method from `GET` to `DELETE` or calling `/api/admin/...` directly) because role checks are missing or inconsistent.
- **Root Cause:** Complex/ad-hoc role hierarchies, assuming clients will only call buttons shown in their UI, or forgetting role middleware on a specific HTTP verb.
- **Impact:** Vertical privilege escalation, unauthorized user/system management, data modification, or deletion.
- **Remediation:** Deny by default, enforce role/permission checks centrally per route **and** HTTP method, and include automated negative tests verifying standard users receive `403 Forbidden` on privileged endpoints.
- **Reference:** [OWASP API5:2023](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)

---

## 3. Broken Object Property Level Authorization — BOPLA (API3:2023)
API3:2023 merges two classic issues because they share the same root cause (missing per-property read/write authorization):

### Excessive Data Exposure (Read side)
- **Problem:** Returning raw database objects/ORM models in JSON responses (e.g., including password hashes, internal flags, emails, or tokens) and expecting the frontend to display only selected fields.
- **Remediation:** Return explicit response DTOs/serializers containing only fields the requesting user is authorized to see.

### Mass Assignment (Write side)
- **CWE:** [CWE-915](https://cwe.mitre.org/data/definitions/915.html)
- **Problem:** Binding raw incoming JSON directly onto a database model, letting a user set restricted properties such as `isAdmin`, `role`, `accountBalance`, or `verified`.
- **Remediation:** Use strict allowlisted input schemas/DTOs specifying exactly which fields a user is permitted to create or update; reject or ignore unknown/protected properties.
- **Reference:** [OWASP API3:2023](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)

---

## Safe Lab Observations
`[Pending lab — populate after comparing multi-user access matrices in OWASP crAPI or Juice Shop using dummy accounts.]`
