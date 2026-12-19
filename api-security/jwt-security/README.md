# JWT Security

JSON Web Tokens (JWTs) are widely used for stateless API authentication and OAuth/OIDC tokens. Because JWTs are signed (not encrypted by default), misconfigurations in verification or claim handling can undermine authentication completely.

## JWT Structure Reminder
`base64url(header).base64url(payload).signature`

Anyone holding a standard JWS token can Base64URL-decode and read the header and payload. **Never put passwords, sensitive PII, or secrets inside a JWT payload.**

## Common Weaknesses to Check (Authorized Labs)

| Weakness | Root Cause | Prevention / Fix |
| :--- | :--- | :--- |
| Accepting `alg: none` or wrong algorithm | Verification library trusts header `alg` without allowlisting | Strictly allowlist expected algorithm (e.g., `RS256` or `HS256`) on the server |
| Algorithm confusion (RS256 vs. HS256) | Treating an asymmetric public key as an HMAC symmetric secret | Pin the exact algorithm family and key type in server config |
| Weak HMAC signing secret | Short, dictionary-based, or hardcoded signing keys | Use high-entropy random keys (256+ bits) stored in a secrets manager, or asymmetric keys (RS256/EdDSA) |
| Missing claim checks (`exp`, `iss`, `aud`) | Verifying signature only without checking lifetime or target service | Require and validate `exp`, `nbf`, `iss`, and `aud`; keep access token TTL short |
| Untrusted header parameters (`jwk`, `jku`, `kid`) | Fetching attacker-controlled keys or passing `kid` to SQL/file paths | Never trust remote URLs or embedded public keys from unverified token headers; validate `kid` against an allowlist |
| No revocation strategy | Assuming stateless tokens cannot be invalidated after logout/compromise | Pair short-lived access tokens with rotated refresh tokens and a revocation/denylist strategy for critical events |

## Safe Lab Observations
`[Pending lab — document observations from authorized PortSwigger JWT labs; never commit real tokens or secrets.]`

## References
- [RFC 7519 – JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 8725 – JWT Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [CWE-347 – Improper Verification of Cryptographic Signature](https://cwe.mitre.org/data/definitions/347.html)
