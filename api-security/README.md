# API Security Notes

Organized reference notes aligned with the **OWASP API Security Top 10:2023** and core REST, GraphQL, JWT, and OAuth 2.0 security practices.

## OWASP API Security Top 10:2023 Mapping

| ID | Category | Portfolio Location |
| :--- | :--- | :--- |
| API1:2023 | Broken Object Level Authorization (BOLA) | [authorization/](authorization/README.md) |
| API2:2023 | Broken Authentication | [authentication/](authentication/README.md) |
| API3:2023 | Broken Object Property Level Authorization (Excessive Data Exposure & Mass Assignment) | [authorization/](authorization/README.md) |
| API4:2023 | Unrestricted Resource Consumption | [rate-limiting/](rate-limiting/README.md) |
| API5:2023 | Broken Function Level Authorization (BFLA) | [authorization/](authorization/README.md) |
| API6:2023 | Unrestricted Access to Sensitive Business Flows | [rate-limiting/](rate-limiting/README.md) |
| API7:2023 | Server Side Request Forgery (SSRF) | [rest-api/](rest-api/README.md) · [web-security/access-control/](../web-security/access-control/README.md) |
| API8:2023 | Security Misconfiguration | [rest-api/](rest-api/README.md) |
| API9:2023 | Improper Inventory Management | [rest-api/](rest-api/README.md) |
| API10:2023 | Unsafe Consumption of APIs | [rest-api/](rest-api/README.md) |

## Topic Folders

- [rest-api/README.md](rest-api/README.md) — REST fundamentals, API versioning, Swagger/OpenAPI review, headers, logging & monitoring, API7, API8, API9, API10
- [graphql/README.md](graphql/README.md) — GraphQL security
- [authentication/README.md](authentication/README.md) — Broken Authentication (API2), OAuth 2.0, API keys & token management
- [authorization/README.md](authorization/README.md) — BOLA (API1), BFLA (API5), Object Property Level Authorization / Excessive Data Exposure / Mass Assignment (API3)
- [jwt-security/README.md](jwt-security/README.md) — JWT security
- [rate-limiting/README.md](rate-limiting/README.md) — Unrestricted Resource Consumption (API4), rate limiting, Sensitive Business Flow Protection (API6), input validation
