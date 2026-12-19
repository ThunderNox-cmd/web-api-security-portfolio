# Secure Code Examples

Short, defensive reference snippets illustrating how to fix common web and API vulnerabilities at the root cause. These examples are educational patterns—always adapt and test them for your framework and database driver.

---

## 1. Parameterized SQL Query (Prevents SQLi — CWE-89)

```python
# Unsafe pattern: concatenating untrusted input into SQL
# cursor.execute(f"SELECT id, username FROM users WHERE username = '{username}'")

# Safe pattern: bind parameters separately from query structure
def get_user_by_username(cursor, username: str):
    cursor.execute(
        "SELECT id, username, role FROM users WHERE username = ?",
        (username,),
    )
    return cursor.fetchone()
```

---

## 2. Server-Side Object Ownership Check (Prevents IDOR / BOLA — CWE-639)

```python
def get_invoice(db, current_user_id: int, invoice_id: str):
    # Always scope the lookup to the authenticated owner (or verified admin role)
    invoice = db.query_one(
        "SELECT id, total, status, created_at FROM invoices WHERE id = ? AND owner_id = ?",
        (invoice_id, current_user_id),
    )
    if invoice is None:
        return {"error": "Not found"}, 404
    return dict(invoice), 200
```

*Note: returning explicit columns (`id, total, status, created_at`) also avoids excessive data exposure (API3:2023).*

---

## 3. Explicit Field Allowlisting (Prevents Mass Assignment — CWE-915)

```python
ALLOWED_PROFILE_FIELDS = {"display_name", "bio", "timezone"}

def filter_profile_update(payload: dict) -> dict:
    # Reject or ignore privileged fields such as role, is_admin, or balance
    return {
        key: value
        for key, value in payload.items()
        if key in ALLOWED_PROFILE_FIELDS and isinstance(value, str)
    }
```

---

## 4. Strict JWT Verification (CWE-347)

```python
import os
import jwt  # PyJWT

def verify_access_token(token: str) -> dict:
    public_key = os.environ["JWT_PUBLIC_KEY"]
    # Pin exact allowed algorithm and require core claims
    return jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        audience="my-api",
        issuer="https://auth.example.local",
        options={"require": ["exp", "iat", "sub", "aud", "iss"]},
    )
```

---

## 5. Safe DOM Text Rendering (Prevents DOM XSS — CWE-79)

```javascript
// Unsafe: interpreting untrusted input as HTML
// profileEl.innerHTML = userInput;

// Safe: rendering untrusted text literally
profileEl.textContent = userInput;
```

---

## 6. Atomic Conditional Update (Prevents Balance Race Conditions — CWE-362)

```sql
-- Perform check and update atomically in a single statement inside a transaction
UPDATE accounts
SET balance_cents = balance_cents - ?
WHERE id = ? AND balance_cents >= ?;
```

Check that exactly `1` row was affected before proceeding.

---

## 7. Safe XML Parsing in Python (Prevents XXE — CWE-611)

```python
from defusedxml import ElementTree as SafeET

def parse_xml_safely(raw_xml: bytes):
    # Disables DTDs and external entity resolution safely
    return SafeET.fromstring(raw_xml)
```

---

## 8. General Secure Coding Habits

- Validate types, lengths, bounds, and enums on the server before business logic runs.
- Keep secrets in environment variables or a secrets manager, never in source code.
- Return generic error messages to clients; write diagnostic details to protected logs.
- Use mature, maintained frameworks and update dependencies regularly (OWASP A03:2025).
