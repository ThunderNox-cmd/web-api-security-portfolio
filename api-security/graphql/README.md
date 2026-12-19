# GraphQL Security

GraphQL exposes a single endpoint (commonly `/graphql`) backed by a typed schema, allowing clients to request nested data structures. That flexibility introduces distinct security checks compared to REST.

## Core Security Risks

| Risk | Why It Happens | Defensive Fix |
| :--- | :--- | :--- |
| Exposed Introspection | `__schema` / `__type` queries left enabled in production, revealing the full API surface | Disable introspection in production or restrict it to authorized internal tooling |
| Missing Resolver-Level Authorization | Auth checked only at the root HTTP endpoint rather than on individual fields/objects | Enforce authorization inside business logic / resolvers for every object and field (BOLA/BFLA apply here too) |
| Deeply Nested / Complex Queries | Clients craft deeply nested cyclic queries that exhaust CPU or DB resources (API4:2023) | Enforce query depth limits, cost/complexity scoring, timeouts, and pagination |
| Query Batching / Alias Abuse | Sending many duplicated queries/mutations in a single HTTP request to bypass HTTP-layer rate limits | Limit aliases and batch array sizes; apply cost-based rate limiting instead of request-count-only limits |
| Verbose Field Suggestions & Errors | GraphQL error messages suggest similar field names or return stack traces | Disable field suggestions and mask internal stack traces in production |
| Injection via Resolver Arguments | Passing GraphQL arguments directly into raw SQL, NoSQL, or OS commands | Use parameterized queries and strict schema/input validation in resolvers |

## Safe Lab Observations
`[Pending lab — record authorized observations from PortSwigger GraphQL labs or OWASP DVGA.]`

## References
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [GraphQL Official Security Docs](https://graphql.org/learn/best-practices/)
