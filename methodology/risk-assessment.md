# Risk Assessment and Severity Classification

Technical severity alone does not always tell the full story. I pair **CVSS v3.1** base scoring (FIRST) with a straightforward **likelihood vs. impact** risk matrix so non-technical readers understand remediation priority.

> Reference: [FIRST CVSS v3.1 Specification](https://www.first.org/cvss/v3.1/specification-document) · [FIRST CVSS Calculator](https://www.first.org/cvss/calculator/3.1) · [FIRST CVSS v4.0 Overview](https://www.first.org/cvss/v4.0/)

## 1. Vulnerability Severity Classification Matrix

| Severity | CVSS v3.1 Range | Typical Characteristics | Remediation Target (General Guidance) |
| :--- | :---: | :--- | :--- |
| Critical | 9.0 – 10.0 | Unauthenticated or low-privilege compromise with major impact (e.g., broad data breach or server compromise) | Immediate / Emergency |
| High | 7.0 – 8.9 | Significant breach of confidentiality, integrity, or access control with practical prerequisites | High priority (days to ~1–2 weeks) |
| Medium | 4.0 – 6.9 | Meaningful weakness requiring specific user interaction, chaining, or limited scope | Planned fix (next sprint / ~30 days) |
| Low | 0.1 – 3.9 | Minor exposure, weak defense-in-depth, or hard-to-exploit edge case | Scheduled hardening (~60–90 days) |
| Informational | 0.0 / N/A | Best-practice observation or hardening note without direct exploit impact | Optional / backlog |

*Remediation timelines depend on the organization's real SLA and risk tolerance.*

## 2. Qualitative Risk Assessment Matrix (Likelihood × Impact)

| Likelihood \ Impact | Low Impact | Medium Impact | High Impact |
| :--- | :---: | :---: | :---: |
| **High Likelihood** (trivial, exposed, no auth) | Medium | High | Critical |
| **Medium Likelihood** (auth or specific condition needed) | Low | Medium | High |
| **Low Likelihood** (rare precondition, hard to chain) | Informational / Low | Low | Medium |

## 3. Contextual Factors I Check Before Assigning Final Risk

- **Exposure:** Is the endpoint internet-facing, internal-only, or behind a VPN/WAF?
- **Data Sensitivity:** Does it handle public catalog items, PII, financial records, or admin credentials?
- **Blast Radius:** Does a single flaw affect one user or every tenant/account?
- **Compensating Controls:** Are rate limiting, MFA, strict egress filtering, or alerting actively reducing risk?

## 4. Explaining CVSS Without Jargon

In reports, I always pair the vector string (e.g., `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`) with plain-language bullets stating:

- Who can reach the issue (unauthenticated vs. logged-in vs. admin).
- Whether victim interaction is needed.
- What data or functionality is actually affected.
