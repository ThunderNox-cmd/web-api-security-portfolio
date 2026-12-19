# Security Headers Checklist

- [ ] `Strict-Transport-Security` (HSTS) set on HTTPS responses
- [ ] `Content-Security-Policy` (CSP) configured appropriately (no overly broad wildcards where avoidable)
- [ ] `Content-Security-Policy: frame-ancestors` or `X-Frame-Options` set against clickjacking
- [ ] `X-Content-Type-Options: nosniff` set globally
- [ ] `Referrer-Policy` set (e.g., `strict-origin-when-cross-origin` or `no-referrer`)
- [ ] `Permissions-Policy` restricts unused browser features
- [ ] `Cache-Control: no-store` set on sensitive authenticated/API responses
- [ ] CORS `Access-Control-Allow-Origin` uses strict exact allowlist (never blind reflection with credentials)
- [ ] `Vary: Origin` included when CORS responds dynamically
- [ ] Unnecessary server version disclosure headers trimmed where practical
