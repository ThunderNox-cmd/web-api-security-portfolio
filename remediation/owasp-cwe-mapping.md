# OWASP and CWE Mapping Reference

Official references checked against **OWASP Top 10:2025** (finalized January 2026), **OWASP API Security Top 10:2023**, and **MITRE CWE**.

## Web Application Mapping (OWASP Top 10:2025)

| Vulnerability / Topic | OWASP Top 10:2025 | Primary CWE(s) |
| :--- | :--- | :--- |
| Broken Access Control | A01:2025 | [CWE-284](https://cwe.mitre.org/data/definitions/284.html), [CWE-862](https://cwe.mitre.org/data/definitions/862.html) |
| IDOR | A01:2025 | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) |
| Path Traversal | A01:2025 | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) |
| SSRF | A01:2025 *(absorbed in 2025)* | [CWE-918](https://cwe.mitre.org/data/definitions/918.html) |
| CSRF | A01:2025 | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) |
| Security Misconfiguration | A02:2025 | [CWE-16](https://cwe.mitre.org/data/definitions/16.html) |
| CORS Misconfiguration | A02:2025 | [CWE-942](https://cwe.mitre.org/data/definitions/942.html) |
| Clickjacking | A02:2025 | [CWE-1021](https://cwe.mitre.org/data/definitions/1021.html) |
| XXE | A02:2025 | [CWE-611](https://cwe.mitre.org/data/definitions/611.html) |
| Software Supply Chain Failures | A03:2025 *(new expanded)* | [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html), [CWE-1395](https://cwe.mitre.org/data/definitions/1395.html) |
| Cryptographic Failures | A04:2025 | [CWE-327](https://cwe.mitre.org/data/definitions/327.html), [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |
| SQL Injection | A05:2025 | [CWE-89](https://cwe.mitre.org/data/definitions/89.html) |
| NoSQL Injection | A05:2025 | [CWE-943](https://cwe.mitre.org/data/definitions/943.html) |
| XSS | A05:2025 | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) |
| Command Injection | A05:2025 | [CWE-78](https://cwe.mitre.org/data/definitions/78.html) |
| SSTI | A05:2025 | [CWE-1336](https://cwe.mitre.org/data/definitions/1336.html) |
| File Upload Security | A02:2025 / A05:2025 | [CWE-434](https://cwe.mitre.org/data/definitions/434.html) |
| Business Logic / Insecure Design | A06:2025 | [CWE-840](https://cwe.mitre.org/data/definitions/840.html) |
| Authentication Weaknesses / OAuth | A07:2025 | [CWE-287](https://cwe.mitre.org/data/definitions/287.html), [CWE-307](https://cwe.mitre.org/data/definitions/307.html), [CWE-601](https://cwe.mitre.org/data/definitions/601.html) |
| Session Management Weaknesses | A07:2025 | [CWE-384](https://cwe.mitre.org/data/definitions/384.html), [CWE-613](https://cwe.mitre.org/data/definitions/613.html) |
| Insecure Deserialization | A08:2025 | [CWE-502](https://cwe.mitre.org/data/definitions/502.html) |
| Security Logging & Alerting Failures | A09:2025 | [CWE-778](https://cwe.mitre.org/data/definitions/778.html) |
| Mishandling of Exceptional Conditions / Info Disclosure / Race Conditions | A10:2025 *(new)* | [CWE-209](https://cwe.mitre.org/data/definitions/209.html), [CWE-362](https://cwe.mitre.org/data/definitions/362.html), [CWE-755](https://cwe.mitre.org/data/definitions/755.html) |
| HTTP Request Smuggling | A02:2025 / A10:2025 | [CWE-444](https://cwe.mitre.org/data/definitions/444.html) |
| WebSocket Origin Validation | A01:2025 / A07:2025 | [CWE-1385](https://cwe.mitre.org/data/definitions/1385.html) |

## API Security Mapping (OWASP API Security Top 10:2023)

| API Category | OWASP API ID | Primary CWE(s) |
| :--- | :--- | :--- |
| Broken Object Level Authorization (BOLA) | API1:2023 | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) |
| Broken Authentication | API2:2023 | [CWE-287](https://cwe.mitre.org/data/definitions/287.html), [CWE-347](https://cwe.mitre.org/data/definitions/347.html) |
| Broken Object Property Level Authorization (BOPLA) | API3:2023 | [CWE-915](https://cwe.mitre.org/data/definitions/915.html), [CWE-213](https://cwe.mitre.org/data/definitions/213.html) |
| Unrestricted Resource Consumption | API4:2023 | [CWE-770](https://cwe.mitre.org/data/definitions/770.html) |
| Broken Function Level Authorization (BFLA) | API5:2023 | [CWE-285](https://cwe.mitre.org/data/definitions/285.html) |
| Unrestricted Access to Sensitive Business Flows | API6:2023 | [CWE-840](https://cwe.mitre.org/data/definitions/840.html), [CWE-799](https://cwe.mitre.org/data/definitions/799.html) |
| Server Side Request Forgery (SSRF) | API7:2023 | [CWE-918](https://cwe.mitre.org/data/definitions/918.html) |
| Security Misconfiguration | API8:2023 | [CWE-16](https://cwe.mitre.org/data/definitions/16.html), [CWE-942](https://cwe.mitre.org/data/definitions/942.html) |
| Improper Inventory Management | API9:2023 | [CWE-1059](https://cwe.mitre.org/data/definitions/1059.html) |
| Unsafe Consumption of APIs | API10:2023 | [CWE-20](https://cwe.mitre.org/data/definitions/20.html) |
