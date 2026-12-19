# Authorization Checklist

- [ ] Deny-by-default authorization applied across all routes and API methods
- [ ] Authorization enforced server-side (not just hidden in frontend UI)
- [ ] Horizontal checks performed using User A vs. User B dummy resources
- [ ] Vertical checks performed using standard user vs. admin endpoints
- [ ] Ownership verified on read, update, **and** delete operations
- [ ] File download/view endpoints verify ownership and prevent path traversal
- [ ] Unexpected authorization errors fail closed (never fail open)
- [ ] Explicit response DTOs prevent exposing unauthorized object fields
- [ ] Explicit input allowlists prevent mass assignment of role/privilege flags
- [ ] Authorization denials (`403`) logged for monitoring
