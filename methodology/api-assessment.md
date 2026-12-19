# API Security Assessment Methodology

APIs often expose data models and functions directly without a UI hiding them. My API workflow aligns with the OWASP API Security Top 10:2023 and treats the API specification (OpenAPI/Swagger or GraphQL schema) as a primary map.

```mermaid
flowchart TD
    A["1. Scope & Spec Review (OpenAPI / Schema)"] --> B["2. Endpoint & Version Discovery"]
    B --> C["3. Auth & Token Analysis (JWT / OAuth / API Keys)"]
    C --> D["4. Authorization Matrix (BOLA / BFLA / BOPLA)"]
    D --> E["5. Input, Resource Limits & Business Flows"]
    E --> F["6. Misconfig, Inventory & 3rd-Party Checks"]
    F --> G["7. Manual Validation, Reporting & Retest"]
```

## 1. Specification and Inventory Review

- Import OpenAPI/Swagger definitions into Postman or proxy tooling if available.
- Compare documented endpoints with actual requests observed from the client app to spot undocumented ("shadow") endpoints or old versions (`/v1/` alongside `/v2/`).
- Note content types (`application/json`, XML, multipart), HTTP methods supported, and authentication requirements per endpoint.

## 2. Authentication and Token Review

- Check how credentials, API keys, OAuth 2.0 tokens, or JWTs are issued, transmitted, validated, and revoked.
- Verify rejected tokens cannot be replayed after expiration or logout.
- Inspect whether secrets or keys appear in URLs, client-side JavaScript, or error responses.

## 3. Authorization Matrix Testing

Build a quick table before testing:

| Endpoint | Method | Unauthenticated | User A | User B | Admin | Expected |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `/api/v1/orders/{id}` | GET | 401 | 200 (own) | 403/404 | 200 | Owner or Admin only |
| `/api/v1/admin/users` | GET | 401 | 403 | 403 | 200 | Admin only |

Testing systematically against this matrix catches **BOLA** (API1), **BFLA** (API5), and **Object Property Level Authorization** issues such as excessive data exposure or mass assignment (API3).

## 4. Resource Consumption, Logic, and Integrations

- Verify pagination limits, query depth/complexity controls (GraphQL), upload size caps, and rate limiting on expensive endpoints (API4).
- Review sensitive flows (account creation, coupons, password resets) for abuse resistance (API6).
- Check URL-fetching endpoints for SSRF protections (API7).
- Review CORS, error verbosity, TLS, and HTTP security headers (API8).
- Confirm third-party API responses are validated before internal use (API10).

## 5. Evidence and Sanitization

Always redact `Authorization: Bearer ...` values, API keys, cookies, and personal identifiers from exported requests before saving them to `evidence/` or a report.
