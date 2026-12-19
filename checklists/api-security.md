# API Security Checklist

- [ ] Collect OpenAPI/Swagger or GraphQL schema and compare with observed traffic
- [ ] Check for deprecated API versions or undocumented endpoints (API9)
- [ ] Verify authentication middleware across all non-public endpoints (API2)
- [ ] Test BOLA across two separate standard user accounts (API1)
- [ ] Test BFLA across standard vs. privileged roles and HTTP methods (API5)
- [ ] Check response bodies for excessive data exposure (API3)
- [ ] Check write endpoints for mass assignment of protected properties (API3)
- [ ] Review pagination caps, payload size limits, and rate limiting (API4)
- [ ] Review sensitive business flows for automation/abuse limits (API6)
- [ ] Check URL-fetching endpoints for SSRF protections (API7)
- [ ] Check CORS, security headers, TLS, and error verbosity (API8)
- [ ] Review how third-party API responses and webhooks are validated (API10)
