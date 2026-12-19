# Security Terminology Glossary

| Term | Plain-English Meaning |
| :--- | :--- |
| **Attack Surface** | All reachable entry points (pages, forms, API endpoints, headers, uploads, WebSockets) where data enters or leaves an app. |
| **Authentication (AuthN)** | Verifying *who* a user or client is (login, API key, MFA, OAuth). |
| **Authorization (AuthZ)** | Verifying *what* an authenticated user is allowed to access or do. |
| **BOLA (API1)** | Broken Object Level Authorization — accessing another user's resource by changing its ID when ownership is unchecked. |
| **BFLA (API5)** | Broken Function Level Authorization — calling an admin or restricted endpoint/method as a lower-privileged user. |
| **BOPLA (API3)** | Broken Object Property Level Authorization — exposing too many fields on read or accepting restricted fields on write (mass assignment). |
| **CORS** | Cross-Origin Resource Sharing — HTTP headers controlling which external browser origins may read responses. |
| **CSRF** | Cross-Site Request Forgery — forcing a logged-in victim's browser to send an unintended state-changing request. |
| **CSP** | Content Security Policy — HTTP header limiting where scripts, styles, frames, and connections may load from. |
| **CVSS** | Common Vulnerability Scoring System — standardized FIRST framework for scoring technical vulnerability severity (0.0–10.0). |
| **CWE** | Common Weakness Enumeration — MITRE catalog categorizing software and hardware weakness types. |
| **DTO** | Data Transfer Object — explicit input/output structure limiting which fields an API accepts or returns. |
| **Horizontal Privilege Escalation** | Accessing another user's data at the *same* privilege level (e.g., User A viewing User B's order). |
| **IDOR** | Insecure Direct Object Reference — accessing an object via a user-supplied identifier without server-side ownership validation. |
| **JWT** | JSON Web Token — compact, signed token format (`header.payload.signature`) commonly used for stateless auth. |
| **PKCE** | Proof Key for Code Exchange — OAuth 2.0 extension protecting authorization codes from interception on public clients. |
| **Rate Limiting** | Restricting request frequency per IP, user, key, or action to curb brute force and resource exhaustion. |
| **SSRF** | Server-Side Request Forgery — coercing a server to send requests to unintended internal or external destinations. |
| **TOCTOU** | Time-of-Check to Time-of-Use — race condition where state changes between checking a rule and executing the action. |
| **Vertical Privilege Escalation** | Gaining higher privileges than assigned (e.g., standard user performing admin actions). |
