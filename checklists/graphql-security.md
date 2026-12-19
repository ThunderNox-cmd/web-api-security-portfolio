# GraphQL Security Checklist

- [ ] Introspection disabled or restricted in production environments
- [ ] Field suggestions disabled in production error responses
- [ ] Query depth limits enforced to prevent cyclic/nested DoS
- [ ] Query cost/complexity analysis and execution timeouts enforced
- [ ] Alias count and batched query array sizes limited
- [ ] Cost-based rate limiting applied (not HTTP request count alone)
- [ ] Authorization verified inside resolvers for every object and sensitive field
- [ ] Resolver arguments validated and passed to parameterized queries
- [ ] Verbose stack traces masked in production GraphQL errors
- [ ] CSRF protection applied if cookies are used for authentication
