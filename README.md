# Web Application and API Security Portfolio
> [Portfolio guide](PORTFOLIO_GUIDE.md): a short path to the implementation, evidence and limitations.


This repository organizes my web application and API security study notes, assessment methodology, reusable VAPT reporting templates, secure coding references, checklists, and authorized lab tracking as I prepare for the OSCP certification and entry-level security roles.

Everything here is meant to show how I approach an application logically: understanding architecture and authentication flows first, testing authorization boundaries carefully, verifying findings manually, mapping risk to OWASP and CWE standards, and documenting practical fixes in plain English. Where I have not yet finished a lab or assessment, entries are marked honestly as **Not Started** or **Template Placeholder**.

---

## About Me

I have completed a Bachelor of Computer Applications (BCA) and a Diploma in Cybersecurity and Ethical Hacking. I am currently a fresher building structured, documented hands-on practice across web application security, API security, and technical reporting.

- **Education:** Bachelor of Computer Applications (BCA)
- **Additional Qualification:** Diploma in Cybersecurity and Ethical Hacking
- **Experience Level:** Fresher (building authorized lab experience)
- **Certification Goal:** OSCP (in preparation)
- **Target Roles:** Junior Penetration Tester, VAPT Analyst, Application Security Analyst, Cybersecurity Analyst

---

## Technical Skills

| Area | Current Focus |
| :--- | :--- |
| Web Application Security | OWASP Top 10:2025 concepts, authentication, session handling, access control, input validation, business logic |
| API Security | OWASP API Security Top 10:2023, REST & GraphQL fundamentals, BOLA/BFLA, JWT, OAuth 2.0, rate limiting |
| Assessment & Verification | Scope review, HTTP request/response analysis, manual validation, false-positive reduction, CVSS scoring |
| Remediation & Secure Coding | Root-cause analysis, parameterized queries, server-side authorization checks, security headers, logging basics |
| Technical Reporting | Executive summaries, reproducible evidence formatting, sanitized screenshots, retest tracking |
| Fundamentals | HTTP/HTTPS, cookies, CORS, JSON/XML, basic Python scripting, networking basics |

---

## Repository Navigation

```text
web-api-security-portfolio/
├── README.md
├── LICENSE
├── DISCLAIMER.md
├── CONTRIBUTING.md
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── methodology/
├── web-security/
│   ├── authentication/
│   ├── access-control/
│   ├── injection/
│   ├── session-management/
│   ├── security-misconfiguration/
│   └── business-logic/
├── api-security/
│   ├── rest-api/
│   ├── graphql/
│   ├── authentication/
│   ├── authorization/
│   ├── jwt-security/
│   └── rate-limiting/
├── reports/
│   ├── web-assessments/
│   └── api-assessments/
├── checklists/
├── evidence/
├── templates/
├── remediation/
├── secure-code-examples/
├── lab-tracker/
├── resources/
└── lessons-learned/
```

Quick links:

- **Methodology & Risk:** [methodology/README.md](methodology/README.md) · [Web Assessment](methodology/web-assessment.md) · [API Assessment](methodology/api-assessment.md) · [Risk Assessment](methodology/risk-assessment.md)
- **Web Security Notes:** [web-security/README.md](web-security/README.md)
- **API Security Notes:** [api-security/README.md](api-security/README.md)
- **Report Templates:** [Markdown (21 sections)](templates/web-api-assessment-report.md) · [PDF-Ready HTML](templates/pdf-ready-report.html) · [Single Finding](templates/vulnerability-finding.md) · [Executive Summary](templates/executive-summary.md)
- **Assessment Checklists (12):** [checklists/README.md](checklists/README.md)
- **Remediation & Mapping:** [remediation/README.md](remediation/README.md) · [OWASP & CWE Mapping](remediation/owasp-cwe-mapping.md) · [Remediation Tracker](remediation/remediation-tracker.md)
- **Secure Code Examples:** [secure-code-examples/README.md](secure-code-examples/README.md)
- **Lab Tracker:** [lab-tracker/README.md](lab-tracker/README.md)
- **Tools, Glossary & Resources:** [resources/README.md](resources/README.md) · [Tools Reference](resources/tools-and-fundamentals.md) · [Glossary](resources/glossary.md) · [Git & Maintenance](resources/git-and-maintenance-guide.md)
- **Evidence & Lessons Learned:** [evidence/README.md](evidence/README.md) · [lessons-learned/README.md](lessons-learned/README.md)

---

## Assessment Methodology

```mermaid
flowchart LR
    A["1. Scope & Architecture"] --> B["2. Reconnaissance & Mapping"]
    B --> C["3. Auth, Session & Access Control"]
    C --> D["4. Input, Logic & API Testing"]
    D --> E["5. Manual Validation & CVSS"]
    E --> F["6. Reporting & Retesting"]
```

Detailed guides live in [web-assessment.md](methodology/web-assessment.md), [api-assessment.md](methodology/api-assessment.md), and [risk-assessment.md](methodology/risk-assessment.md).

---

## Web Vulnerability Coverage

Aligned with the **OWASP Top 10:2025** and companion testing guides. Full notes are split across [`web-security/`](web-security/README.md):

| Folder | Topics Covered |
| :--- | :--- |
| [authentication/](web-security/authentication/README.md) | Authentication weaknesses, OAuth security |
| [access-control/](web-security/access-control/README.md) | Broken Access Control, IDOR, Path Traversal, SSRF |
| [injection/](web-security/injection/README.md) | SQL Injection, NoSQL Injection, XSS, Command Injection, SSTI, XXE, Insecure Deserialization |
| [session-management/](web-security/session-management/README.md) | Session management weaknesses, CSRF, WebSocket security |
| [security-misconfiguration/](web-security/security-misconfiguration/README.md) | Security misconfiguration, CORS, Clickjacking, File Upload Security, HTTP Request Smuggling concepts, Information Disclosure, Cryptographic Failures |
| [business-logic/](web-security/business-logic/README.md) | Business logic vulnerabilities, Race conditions |

---

## API Security Coverage

Aligned with the **OWASP API Security Top 10:2023** release. Full notes are split across [`api-security/`](api-security/README.md):

| Folder | Topics Covered |
| :--- | :--- |
| [rest-api/](api-security/rest-api/README.md) | REST fundamentals, API versioning, Swagger/OpenAPI review, API security headers, logging & monitoring, SSRF (API7), Security Misconfiguration (API8), Improper Inventory Management (API9), Unsafe Consumption of APIs (API10) |
| [graphql/](api-security/graphql/README.md) | GraphQL security (introspection, depth/complexity, batching, authorization) |
| [authentication/](api-security/authentication/README.md) | Broken Authentication (API2), OAuth 2.0, API keys & token management |
| [authorization/](api-security/authorization/README.md) | BOLA (API1), BFLA (API5), Object Property Level Authorization / Excessive Data Exposure / Mass Assignment (API3) |
| [jwt-security/](api-security/jwt-security/README.md) | JWT structure, signing verification, claims, expiration, key hygiene |
| [rate-limiting/](api-security/rate-limiting/README.md) | Unrestricted Resource Consumption (API4), rate limiting, Sensitive Business Flow Protection (API6), input validation |

---

## Assessment Index

Reports below are currently **template placeholders** awaiting real authorized lab assessments.

| ID | Category | Target / Lab | Status | Link |
| :--- | :--- | :--- | :--- | :--- |
| WEB-001 | Web Application | `[Authorized Lab App TBD]` | Template Placeholder | [WEB-001-placeholder-report.md](reports/web-assessments/WEB-001-placeholder-report.md) |
| API-001 | API Security | `[Authorized Lab API TBD]` | Template Placeholder | [API-001-placeholder-report.md](reports/api-assessments/API-001-placeholder-report.md) |

---

## Lab Progress Tracker

I track hands-on progress across authorized training platforms (PortSwigger Web Security Academy, OWASP Juice Shop, OWASP crAPI, DVWA, WebGoat, TryHackMe, and Hack The Box Academy) in [`lab-tracker/README.md`](lab-tracker/README.md). Labs are marked **Not Started** until I finish them, record notes, and understand the remediation.

---

## Tools and Technologies

Reference notes covering purpose, legitimate testing use, result interpretation, and limitations are documented in [resources/tools-and-fundamentals.md](resources/tools-and-fundamentals.md):

- Burp Suite, OWASP ZAP, Postman, cURL, Browser Developer Tools
- Swagger / OpenAPI, Nmap, Wireshark, Python, HTTP fundamentals

> This is a reference list; it does not claim completed use of every tool in an assessment.

---

## Learning Outcomes

Building and maintaining this portfolio helps me practice:

- Mapping application attack surfaces and API endpoints before testing.
- Separating confirmed issues from theoretical or scanner-only noise.
- Explaining root causes and defensive fixes clearly to both developers and managers.
- Following consistent evidence sanitization, CVSS scoring, and Git documentation habits.

---

## Ethical Security Disclaimer

All documentation, examples, and future assessment reports in this repository strictly apply to **authorized** environments (self-hosted vulnerable apps, isolated VMs, and approved training platforms). I do not test systems without explicit permission and do not publish live credentials, sensitive third-party data, or restricted exam content. See [DISCLAIMER.md](DISCLAIMER.md).

---

## Author

Abhishek Thakur
