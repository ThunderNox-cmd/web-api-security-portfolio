# Rate Limiting, Resource Consumption, Business Flows, and Input Validation

Covers: **Unrestricted Resource Consumption (API4:2023)**, **Rate limiting**, **Sensitive Business Flow Protection (API6:2023)**, and **Input validation**.

---

## 1. Unrestricted Resource Consumption (API4:2023) & Rate Limiting
- **CWE:** [CWE-770](https://cwe.mitre.org/data/definitions/770.html)
- **Risk:** APIs without request, payload, pagination, or cost limits allow abuse that degrades availability (DoS) or causes runaway cloud/third-party billing (SMS, email, AI/inference, or payment API calls).
- **What to Verify in Labs:**
  - Is there a max `limit`/`pageSize` cap on collection endpoints?
  - Are login, OTP, password reset, and search endpoints throttled (returning `429 Too Many Requests` with `Retry-After`)?
  - Are request body sizes, file uploads, and execution timeouts bounded?
- **Remediation:** Apply layered rate limiting (per IP, per user ID, per API key, and per sensitive action), enforce strict pagination caps, limit body/upload sizes at the gateway, and monitor spending alerts on paid third-party integrations.
- **Note on Bypass Pitfalls:** Rate limiting only by client-controllable headers (e.g., blindly trusting `X-Forwarded-For` without trusted proxy configuration) can be bypassed. Always identify client IPs via trusted reverse proxy hops and tie authenticated limits to the verified user ID.

---

## 2. Unrestricted Access to Sensitive Business Flows (API6:2023)
- **Risk:** Even when an endpoint enforces authentication and basic rate limits, automated scripts can abuse legitimate workflows (ticket hoarding, coupon farming, referral abuse, mass account creation, review spam).
- **Remediation:** Understand which endpoints carry real business value, add device/behavioral friction or CAPTCHA where appropriate, enforce per-account quotas and cooldown windows, require email/phone verification carefully, and monitor anomalous flow velocity.

---

## 3. API Input Validation
Every API should validate incoming headers, path/query parameters, and JSON/XML bodies **server-side** using strict allowlist schemas before processing:

- **Type & Format:** Reject strings where integers/UUIDs/booleans are expected; validate emails, dates, and enums strictly.
- **Bounds:** Enforce min/max string lengths, numeric ranges (reject negative quantities/prices), and array item counts.
- **Unknown Fields:** Reject or explicitly strip unexpected JSON properties (prevents mass assignment).
- **Content-Type:** Require exact expected `Content-Type` headers (e.g., `application/json`) and reject unexpected formats cleanly with `415 Unsupported Media Type`.

---

## References
- [OWASP API4:2023 – Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- [OWASP API6:2023 – Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
