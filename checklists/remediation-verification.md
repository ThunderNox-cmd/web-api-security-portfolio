# Remediation Verification (Retesting) Checklist

- [ ] Obtain confirmation of what change was deployed (code patch, config change, WAF rule)
- [ ] Confirm authorized retest scope and test account availability
- [ ] Replay the exact original verification steps against the patched lab environment
- [ ] Check closely related endpoints/parameters for incomplete fixes (variant testing)
- [ ] Verify normal authorized functionality still works without regressions
- [ ] Distinguish a **root-cause fix** from a temporary workaround or filter
- [ ] Check server logs or responses confirm proper status codes (`401`/`403`/`400`/`429`)
- [ ] Record retest date, status (`Verified Fixed`, `Partially Fixed`, `Still Open`), and sanitized evidence
- [ ] Update the report and [remediation tracker](../remediation/remediation-tracker.md)
