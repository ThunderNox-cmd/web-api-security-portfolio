# Tools and HTTP Fundamentals Reference

Before listing any tool below on a resume, ensure you have personally used it in an authorized lab and can explain how to interpret its output.

| Tool / Topic | Purpose | Legitimate Assessment Use | Result Interpretation | Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **Burp Suite** | Intercepting HTTP/S proxy & testing workbench | Inspect requests/responses, map endpoints, replay requests across test roles (Repeater), decode Base64/URL/JWT strings | Focus on status codes, headers, diffs between roles, and actual server-side behavior | Community Edition lacks automated active scanner and throttles some features; requires manual verification |
| **OWASP ZAP** | Open-source web app proxy & scanner | Passive header/cookie checks, crawling authorized local apps, baseline checks in CI/CD | Review alerts critically—separate informational header notes from real risks | Automated scans miss business logic and multi-user access control flaws |
| **Postman** | API client & collection manager | Import OpenAPI specs, organize REST/GraphQL requests, switch test user tokens cleanly | Compare response schema, HTTP status codes, and unexpected exposed fields | Does not replace a proxy for intercepting live browser flows or weird malformed HTTP |
| **cURL** | CLI HTTP client | Quick reproducible checks of headers, methods, TLS behavior, and sanitized API responses | Always inspect full headers (`-i`) and status codes; avoid relying on response body alone | Less convenient for complex browser/cookie/JS workflows |
| **Browser DevTools** | Built-in client inspection | Network waterfall, cookies/storage (`HttpOnly`/`Secure`/`SameSite`), DOM inspection, console errors, CORS messages | Distinguishes client-side UI hiding from server-side enforcement | Only reflects what the browser executes; attackers can bypass client JS directly |
| **Swagger / OpenAPI** | Machine-readable API specification | Map endpoints, methods, parameter types, auth schemes, and detect undocumented routes | Check for missing `security` definitions or loose object schemas | Specs are often outdated compared to live endpoints ("drift") |
| **Nmap** | Network/port/service discovery | Identify authorized host open ports, web servers on non-standard ports, and TLS scripts | Confirm open ports manually; treat version banners as leads, not confirmed CVEs | Does not test application logic, authentication, or authorization |
| **Wireshark** | Packet capture & protocol analysis | Verify whether traffic in isolated labs is encrypted (TLS vs. plaintext HTTP/WebSocket) | Focus on TLS handshake, cleartext leakage, and unexpected DNS/outbound requests | Encrypted TLS traffic cannot be read without proper lab keys; large captures generate noise |
| **Python** | Scripting & automation | Parse OpenAPI/JSON outputs, write small header-check helpers, verify pagination or safe test scripts | Log HTTP status/timing carefully and handle errors explicitly | Custom scripts require rate awareness and strict scope pinning |

## HTTP Fundamentals Worth Knowing Cold

- **Request Anatomy:** Method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`), path & query string, headers (`Host`, `Authorization`, `Cookie`, `Origin`, `Content-Type`), optional body.
- **Status Codes:**
  - `2xx` Success (`200 OK`, `201 Created`, `204 No Content`)
  - `3xx` Redirect (`301`/`302`/`307`) — check `Location` header for open redirects or auth flow behavior
  - `4xx` Client errors (`400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `415 Unsupported Media Type`, `429 Too Many Requests`)
  - `5xx` Server errors (`500`, `502`, `503`) — watch for verbose stack traces or fail-open behavior
- **Statelessness & Identity:** HTTP itself has no memory; identity is carried via cookies, Bearer tokens, or API keys on every single request.
- **Same-Origin Policy vs. CORS:** SOP isolates origins (`scheme + host + port`) by default in browsers; CORS defines controlled exceptions via response headers.
