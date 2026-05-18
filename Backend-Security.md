# Backend Security

## Authentication

All protected endpoints require a `Bearer` JWT token in the `Authorization` header:

```
Authorization: Bearer <token>
```

Tokens are issued on login and signed with HS256 using a configurable secret. The payload includes:

| Claim | Value |
|---|---|
| `sub` | User email |
| `role` | e.g. `ROLE_STUDENT` |
| `iat` | Issued-at timestamp |
| `exp` | Expiry timestamp (configurable via `JWT_EXPIRATION`) |

---

## Roles

| Role | Spring authority | Description |
|---|---|---|
| `STUDENT` | `ROLE_STUDENT` | Registered students |
| `STAFF` | `ROLE_STAFF` | University staff members |
| `ADMIN` | `ROLE_ADMIN` | Platform administrators |

---

## Public Endpoints

Only `/api/auth/**` is publicly accessible. All other endpoints require a valid JWT. Fine-grained access control is applied per-endpoint via `@PreAuthorize`.

---

## Admin Registration

Admin accounts require a server-side `ADMIN_SECRET` to be provided in the request body as `adminSecret`. This prevents unauthorised admin account creation.
