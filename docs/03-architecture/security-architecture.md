# LifeOS — Security Architecture

## 1. Security Principles

Security and user privacy are foundational pillars in LifeOS. The security architecture enforces defense-in-depth across the application lifecycle.

```
+-------------------------------------------------------------------------------+
|                            Defense-in-Depth Model                             |
+-------------------------------------------------------------------------------+
|                                                                               |
|  [ Network / Perimeter ]  -> TLS 1.3, HTTPS, CORS policies, Rate Limiting    |
|                                                                               |
|  [ Gateway / Auth ]       -> JWT Validation, Session Expiry, CSRF protection  |
|                                                                               |
|  [ Application Layer ]    -> Pydantic strict schemas, RBAC, User Isolation   |
|                                                                               |
|  [ Persistence Layer ]    -> Parameterized queries, Password hashing,        |
|                              Encryption at rest, Database user least-privilege|
|                                                                               |
+-------------------------------------------------------------------------------+
```

---

## 2. Key Security Controls

### 2.1 Authentication & Tokens
- **Mechanism**: JSON Web Tokens (JWT) signed using HMAC-SHA256 (`HS256`) or asymmetric `RS256`.
- **Token Lifecycles**:
  - **Access Token**: Short-lived (60 minutes).
  - **Refresh Token**: Long-lived (7-14 days), stored with rotation and invalidation support.
- **Password Security**: Passwords hashed using `bcrypt` (work factor 12) or `argon2id`. Plaintext passwords are never logged or stored.

### 2.2 User Data Isolation & Authorization
- **Zero Cross-Tenant Leakage**: Every service method and database query must explicitly filter by the authenticated `user_id` extracted from the verified JWT payload.
- **Resource Ownership Checks**: Modifying or deleting any entity (bill, expense, reminder, document) requires verifying that `entity.user_id == current_user.id`.

### 2.3 Injection & Attack Mitigation
- **SQL Injection**: Prevented by utilizing SQLAlchemy async ORM with parameterized binding across all SQL operations.
- **NoSQL Injection**: Prevented by validating all MongoDB query criteria through strongly typed Pydantic models.
- **Cross-Site Scripting (XSS)**: React handles automatic escaping. All user-rendered HTML is sanitized.
- **Cross-Origin Resource Sharing (CORS)**: Strict origin whitelisting configured in FastAPI middleware.

### 2.4 Secrets Management & Environment Isolation
- No credentials, API tokens, or encryption keys in source control.
- Configuration managed via standard environment variables and validated at startup using Pydantic `BaseSettings`.
