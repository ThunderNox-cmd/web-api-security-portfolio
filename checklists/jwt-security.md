# JWT Security Checklist

- [ ] No passwords, secrets, or sensitive PII stored in JWT payload
- [ ] Server strictly allowlists expected signing algorithm (rejects `alg: none` and confusion)
- [ ] Signing secret is high-entropy (256+ bits) and stored outside source code
- [ ] Asymmetric keys (RS256/EdDSA) verified with pinned server-side public key only
- [ ] `exp`, `nbf`, `iss`, and `aud` claims validated on every request
- [ ] Access tokens use short expiration lifetimes
- [ ] Untrusted `jwk`, `jku`, and `x5u` header parameters ignored
- [ ] `kid` header parameter validated strictly if used
- [ ] Refresh tokens rotated and revocable server-side
- [ ] Tokens transmitted via `Authorization` header or `HttpOnly` cookie (never URL)
