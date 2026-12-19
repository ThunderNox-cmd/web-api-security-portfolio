# Input Validation Checklist

- [ ] Server-side allowlist validation applied to all path, query, header, and body inputs
- [ ] Exact data types enforced (reject objects where strings are expected — NoSQLi prevention)
- [ ] String lengths, numeric bounds, and array sizes capped
- [ ] SQL queries use parameterized statements / safe ORM binding
- [ ] HTML/attribute/JS outputs use context-aware encoding (XSS prevention)
- [ ] No untrusted input concatenated into OS shell commands or template strings
- [ ] XML parsers disable DTDs and external entities (XXE prevention)
- [ ] File uploads allowlist extensions, verify content type/signature, rename files, and cap sizes
- [ ] Expected `Content-Type` enforced strictly (reject unexpected types with `415`)
- [ ] Unknown JSON properties rejected or ignored cleanly
