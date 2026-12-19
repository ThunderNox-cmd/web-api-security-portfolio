# Business Logic Checklist

- [ ] Prices, discounts, fees, and totals calculated exclusively on the server
- [ ] Negative, zero, and extreme numeric boundary values handled properly
- [ ] Multi-step workflows enforce valid server-side state transitions (no step skipping)
- [ ] Single-use tokens, coupons, and gift cards enforced atomically
- [ ] Concurrency/race-condition safety checked via DB transactions, locks, or unique constraints
- [ ] Idempotency keys supported on sensitive financial or state-changing actions
- [ ] Per-account quotas and cooldowns protect sensitive business flows (API6)
- [ ] Currency, rounding, and unit-conversion edge cases validated
- [ ] Duplicate request replays handled safely
- [ ] Audit logs record critical business state changes
