# Authentication Checklist

- [ ] Generic error messages on invalid username vs. invalid password
- [ ] Brute-force protection (rate limiting, progressive delay, lockout)
- [ ] Password policy enforces length and blocks common breached passwords
- [ ] Passwords hashed with Argon2id, bcrypt, or scrypt (verified via code review/docs)
- [ ] MFA enforced for privileged actions and protected against bypass
- [ ] Password reset tokens are cryptographically random, single-use, and time-limited
- [ ] Existing sessions/tokens invalidated after password change
- [ ] OAuth `redirect_uri` uses exact allowlist matching
- [ ] OAuth `state` parameter required and PKCE (`S256`) enabled for public clients
- [ ] Authentication failures logged without recording plaintext passwords
