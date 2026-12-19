# Business Logic and Concurrency Security

Covers: **Business logic vulnerabilities** and **Race conditions**.

---

## 1. Business Logic Vulnerabilities

- **OWASP / CWE:** A06:2025 – Insecure Design · [CWE-840](https://cwe.mitre.org/data/definitions/840.html)
- **Definition:** Flaws in the design or enforcement of application rules that let a user abuse legitimate features in unintended ways (for example, skipping workflow steps, reusing single-use coupons, or supplying negative quantities/prices).
- **Root Cause:** Assuming users follow the intended UI sequence, trusting client-submitted prices/totals/states, or missing explicit threat modeling during feature design.
- **Security Impact:** Financial loss, policy bypass, unauthorized privileges, inventory manipulation, or fraud.
- **Safe Lab-Based Observation:** `[Pending lab — review multi-step checkout, state transitions, and server-side total calculation in authorized Juice Shop / PortSwigger labs.]`
- **Prevention & Remediation:** Recompute prices, discounts, and state transitions strictly on the server; enforce state-machine checks before every workflow step; reject negative, zero, or out-of-range business values.
- **Secure Coding Practices:** Document invariants (e.g., "order cannot ship before payment completes") and enforce them with automated integration tests and threat modeling.
- **References:** [OWASP Business Logic Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html) · [CWE-840](https://cwe.mitre.org/data/definitions/840.html)

---

## 2. Race Conditions

- **OWASP / CWE:** A10:2025 – Mishandling of Exceptional Conditions / A06:2025 · [CWE-362](https://cwe.mitre.org/data/definitions/362.html) (Concurrent Execution using Shared Resource with Improper Synchronization)
- **Definition:** Time-of-check to time-of-use (TOCTOU) bugs where overlapping concurrent requests read the same outdated state before either request commits its update (for example, redeeming a single-use voucher or withdrawing a balance twice simultaneously).
- **Root Cause:** Non-atomic read-modify-write sequences performed without database transactions, row-level locking, unique constraints, or idempotency keys.
- **Security Impact:** Double spending, duplicate coupon redemption, rate-limit bypass, or corrupted data integrity.
- **Safe Lab-Based Observation:** `[Pending lab — study atomic database update patterns and test single-use state handling only in dedicated isolated labs.]`
- **Prevention & Remediation:** Use atomic SQL updates with conditional predicates (e.g., `UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?`), proper database transaction isolation, unique constraints, pessimistic row locking (`SELECT ... FOR UPDATE`), and idempotency keys for sensitive endpoints.
- **Secure Coding Practices:** Design state-changing operations to be safe under concurrent retries by default.
- **References:** [CWE-362](https://cwe.mitre.org/data/definitions/362.html) · [PortSwigger Race Conditions Guide](https://portswigger.net/web-security/race-conditions)
