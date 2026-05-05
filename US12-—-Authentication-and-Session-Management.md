## 1. User Story

As a user, I want the system to authenticate my access and maintain a secure session, so that I can use the platform safely and only while properly authenticated.

---

## 2. Related Requirements

- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RNF02 — Application Startup and Stability
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Consolidate the authentication and session management layer of the platform, ensuring that registered users can access protected features only after successful credential validation and while maintaining a valid authenticated session.

This story covers:

- authentication after login
- credential validation against PostgreSQL
- JWT issuance
- server-side session registration
- validation of authenticated requests
- session expiration
- blocking of inactive users
- blocking of users with incomplete first access
- pending consent blocking before protected access
- logout and session invalidation as a required lifecycle behavior
- authentication event logging as an audit evolution

This functionality defines the secure access foundation used by protected frontend routes and backend services.

---

## 4. Consolidated Interpretation

This story represents the authentication enforcement and session lifecycle layer of the platform.

The platform must validate user credentials, create an authenticated context, associate that context with a server-side session and enforce access rules across protected requests.

The first version is based on:

- email lookup by hash
- password validation
- JWT token generation
- session persistence in `TB_SESSION`
- token/session validation through authenticated dependencies
- frontend protection based on token validity
- consent middleware before dashboard access

The session lifecycle must also include logout and explicit invalidation of the active session.

---

## 5. First Version Scope

This version includes:

- `POST /auth/login`
- credential validation against PostgreSQL
- email lookup using hash
- password validation using `bcrypt`
- password storage as `PASSWORD_HASH`
- active account validation
- first access completion validation
- JWT generation after successful login
- JWT payload containing:
  - user identifier
  - session identifier
  - profile
  - expiration
  - token type
- server-side session registration in `TB_SESSION`
- session expiration through JWT `exp`
- session expiration through `TB_SESSION.EXPIRES_AT`
- protected request validation through current-user/session resolution
- frontend route protection when token is missing or expired
- pending consent blocking before protected access

This version also defines as required completion items:

- backend logout endpoint
- invalidation of the current session on logout
- authentication attempt logging for success and failure
- consistent use of authentication validation on protected backend endpoints

This version does not include:

- MFA
- SSO
- federated identity
- refresh token strategy unless explicitly adopted
- advanced device management
- adaptive authentication
- advanced anomaly detection on login behavior

---

## 6. Business Rules

- Only users with valid credentials may create authenticated sessions.
- Authentication must occur against user and credential data stored in PostgreSQL.
- Email lookup may use the protected email hash strategy.
- Password validation must compare the provided password with `PASSWORD_HASH`.
- Users with inactive accounts must not receive authenticated access.
- Users with incomplete first access must not receive full platform access.
- Users with pending mandatory consent must be blocked from protected dashboard access until consent is completed.
- The system must issue a valid token/session only after successful authentication checks.
- Authenticated access must expire according to JWT expiration and server-side session expiration.
- The user must be able to log out.
- Logout must invalidate the current session in `TB_SESSION`.
- Unauthenticated users must not access protected frontend routes.
- Protected backend endpoints must validate authenticated access.
- Authentication success and failure events must be recordable for audit purposes.

---

## 7. Applicable LGPD Rules

This functionality supports:

- security
- prevention
- accountability
- necessity
- access limitation

### Practical Applications

- credentials remain in PostgreSQL
- passwords are stored only as hashes
- authentication uses the minimum necessary identity data
- protected access requires a valid authenticated context
- pending consent can block protected access
- authentication events can be used for future audit and traceability

---

## 8. Functional Structure

### 8.1 Login Authentication Flow

Route:

```text
/login
```

Backend endpoint:

```text
POST /auth/login
```

Expected behavior:

- receive credentials
- locate user by protected email lookup
- validate password hash
- reject invalid credentials
- reject inactive users
- reject or redirect users with incomplete first access
- create server-side session
- issue JWT
- return authenticated context to the frontend
- route the user according to account and consent state

### 8.2 Authenticated Session

Expected behavior:

- maintain user identity in JWT
- maintain session identifier in JWT
- validate session existence and expiration
- reject missing, invalid or expired tokens
- reject expired server-side sessions
- provide current user context to protected backend routes

### 8.3 Pending Consent Access Control

Expected behavior:

- identify whether the authenticated user has pending mandatory consent
- block protected dashboard access while consent is pending
- allow access after required consent is completed

### 8.4 Logout

Backend endpoint to be provided:

```text
POST /auth/logout
```

Expected behavior:

- identify current authenticated session
- set session invalidation metadata, such as `INVALIDATED_AT`
- remove authenticated access on the frontend
- prevent reuse of the invalidated session

---

## 9. Technical Definition

### 9.1 Storage

- `PostgreSQL`:
  - users
  - credentials
  - sessions
  - consent
  - authentication metadata
  - sensitive logs, when implemented

- `MongoDB`:
  - does not participate in authentication

### 9.2 Credential Protection

Passwords must be stored as:

```text
PASSWORD_HASH
```

The validation strategy uses:

```text
submitted password + stored hash -> bcrypt verification
```

Plain text passwords must never be persisted.

### 9.3 Session Strategy

The platform uses a hybrid session strategy:

- JWT for client-side authenticated requests
- `TB_SESSION` for server-side session tracking

Minimum session fields include:

- session identifier
- user identifier
- expiration date/time
- invalidation date/time, when logout is implemented

### 9.4 Token Payload

The JWT must include enough data to validate and reconstruct the authenticated context, such as:

- `sub`
- `sid`
- `profile`
- `exp`
- `type`

### 9.5 Protected Access

Protected requests must validate:

- token presence
- token signature and expiration
- session existence
- session expiration
- account active state
- first access completion state, when applicable

---

## 10. Endpoints

### Implemented / Current

```text
POST /auth/login
```

Authenticates the user, creates a server-side session and returns a JWT.

### Required Completion

```text
POST /auth/logout
```

Invalidates the current authenticated session.

### Optional / Future

```text
GET /auth/me
POST /auth/refresh
```

`GET /auth/me` may be added to return the current authenticated user context.

`POST /auth/refresh` should only be added if the platform adopts a refresh-token strategy.

---

## 11. Logs and Audit

Authentication logging must support future auditability.

### Required Events

- successful login
- failed login attempt
- session creation
- logout
- session invalidation

### Current Foundation

Session creation is represented in `TB_SESSION`.

### Required Evolution

Authentication attempts should be persisted in a structure such as:

```text
TB_AUTH_ATTEMPT
```

### Logging Rules

- logs must contain date/time
- logs must identify the user or attempted identity when possible
- logs must record result
- logs must not expose passwords
- email and IP values must be masked or protected according to policy

---

## 12. Acceptance Criteria

### Supported in This Version

- The system must authenticate users using stored credentials.
- The system must validate credentials against PostgreSQL.
- The system must locate users through protected email lookup.
- The system must validate passwords using stored hashes.
- The system must store passwords only as `PASSWORD_HASH`.
- The system must block invalid credentials.
- The system must block inactive users.
- The system must block users with incomplete first access.
- The system must create a server-side session after successful login.
- The system must issue a JWT after successful login.
- The JWT must include user, session, profile, expiration and token type information.
- The system must validate token/session data on protected requests.
- Sessions must expire by JWT expiration and server-side `EXPIRES_AT`.
- The frontend must block protected routes when the token is missing or expired.
- The system must block protected access when mandatory consent is pending.

### Required for Complete Session Lifecycle

- The system must expose a backend logout endpoint.
- Logout must invalidate the current session in `TB_SESSION`.
- Authentication attempts must be recorded for success and failure.
- Protected backend endpoints must consistently validate authenticated access.
- `GET /auth/me` must exist if kept as part of the endpoint contract.
- Refresh logic must only exist if a refresh-token strategy is adopted.

---

## 13. Out of Scope for This Version

- MFA
- SSO
- social login
- advanced identity federation
- adaptive risk-based authentication
- device trust management
- refresh token flow, unless adopted explicitly
- advanced login anomaly detection

---

## 14. Future Evolution

Future versions may include:

- backend logout endpoint with `INVALIDATED_AT`
- authentication attempt table
- login success/failure audit
- logout audit
- `/auth/me`
- refresh token strategy
- session management screen
- forced logout from all devices
- MFA
- SSO
- risk-based authentication
- device/session visibility

---

## 15. Final Technical Notes

This story defines the platform authentication and session lifecycle.

The current foundation already includes credential validation, password hashing, JWT issuance, server-side session registration, session expiration and protected request validation. The required completion points are logout with session invalidation, authentication attempt logging and consistent authentication enforcement across protected backend endpoints.

---

## 16. Known Technical Risks

- missing backend logout may leave server-side sessions active until expiration
- lack of authentication attempt records may reduce auditability
- inconsistent use of authentication dependencies may expose protected APIs
- refresh endpoint should not be added without a clear refresh-token strategy
- pending first access and pending consent states must remain aligned with login routing

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Login Screen | UI | Existing login interface used to trigger authentication | _insert artifact link when available_ | Existing reference |
| First Access Flow | UI | Onboarding flow enforced before full access | _insert artifact link when available_ | Existing reference |
| Authentication Service | API / Backend | Credential validation, JWT issuance and session tracking | N/A | Existing foundation |
| Session Table | Data | Server-side session tracking in `TB_SESSION` | N/A | Existing foundation |