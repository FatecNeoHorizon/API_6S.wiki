## 1. User Story
As a registered user, I want to log into the platform and complete my first access flow, so that I can securely activate my account and access the system.

---

## 2. Related Requirements
- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RNF02 — Application Startup and Stability
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Allow previously registered users to access the platform through authentication and complete the first access flow by defining a password and accepting the mandatory legal terms before entering the system.

This story covers:

- login screen
- login backend
- first access flow
- password definition
- mandatory acceptance of active terms
- consent recording
- redirection to the dashboard after completion

---

## 4. Consolidated Interpretation

This functionality represents the entry point to the application's sensitive data layer, being responsible for authentication, initial account activation and user consent recording.

In addition to enabling system access, the first access flow establishes the initial LGPD compliance foundation because it:

- collects only the minimum necessary data
- requires explicit acceptance of mandatory documents
- records consent with traceability
- protects credentials and personal data in PostgreSQL

This functionality must operate exclusively on the sensitive data layer, separated from the public ANEEL/BDGD data layer.

---

## 5. First Version Scope

This version includes:

- login with email and password
- credential validation in PostgreSQL
- first access flow for pending users
- password definition with minimum requirements
- mandatory acceptance of active terms
- acceptance timestamp recording
- redirection to the dashboard after completion

This version does **not** include:

- MFA
- SSO
- full password recovery flow
- advanced session policy
- advanced end-user consent revocation management

---

## 6. Business Rules

- Login must validate credentials exclusively in PostgreSQL.
- If the user is in first access status, they must be redirected to `/first-access`.
- The user may only access the system after:
  - defining a valid password
  - accepting the active mandatory terms
- The password must be stored only as a secure hash.
- The hashing algorithm must follow the architectural policy, preferably `Argon2id`.
- The password must never be stored in plain text.
- Acceptance of terms must be recorded with:
  - user
  - term/policy version
  - date/time
  - document type
- Consent must be stored as an immutable event.
- Consent history must not be overwritten or deleted.
- If clause-level modeling is adopted, acceptance must respect the defined granularity.
- The user must be redirected to the dashboard after completing onboarding.

---

## 7. Applicable LGPD Rules

- The system must follow the principles of:
  - purpose limitation
  - adequacy
  - necessity
  - transparency
  - security
  - accountability
- Only the minimum necessary data must be used for authentication:
  - full name
  - email
  - password
  - profile
- Personal data and credentials must remain exclusively in PostgreSQL.
- Consent must be explicit for mandatory documents.
- Consent history must be preserved as future proof.
- No sensitive data may be exposed in plain text in logs.
- Email must follow the protection strategy defined by the architecture:
  - protected/encrypted value for operational use
  - hash for lookup, when applicable

---

## 8. Functional Structure

## 8.1 Login
**Route:** `/login`  
**Access:** Public

### Components
- platform logo and name
- email field
- password field
- "remember me" checkbox
- "forgot password?" link
- "sign in" button
- institutional footer

### Expected Behavior
- validate credentials
- redirect to the dashboard when the user is already active
- redirect to first access when the registration is still pending

---

## 8.2 First Access — Step 1
**Route:** `/first-access`

### Objective
Define the user's initial password.

### Components
- progress stepper
- new password field
- requirement checklist
- password confirmation field
- "continue" button

### Rules
- the password must include:
  - at least 8 characters
  - lowercase letter
  - uppercase letter
  - number
  - special character
- the "continue" button is enabled only when:
  - all requirements are met
  - password confirmation matches

---

## 8.3 First Access — Step 2

### Objective
Accept the mandatory legal terms.

### Components
- stepper
- terms of use accordion
- acceptance checkbox
- privacy policy accordion
- acceptance checkbox
- "back" button
- "complete registration" button

### Rules
- the system must display the most recent active version of:
  - terms of use
  - privacy policy
- the final button may only be enabled when both documents are accepted
- acceptance must be recorded with date/time
- onboarding completion must unlock access to the dashboard

---

## 9. Technical Definition

### 9.1 Storage
- `PostgreSQL` for:
  - users
  - credentials
  - consent
  - sensitive logs
- `MongoDB` does not participate in this functionality

### 9.2 Credential Protection
- password stored as `PASSWORD_HASH`
- passwords must never be stored in plain text
- email protection must follow the system architecture:
  - protected/encrypted value
  - hash for lookup, when applicable

### 9.3 Consent
Consent records must preserve:

- user
- document
- version
- date/time
- event result

If future revocation exists, it must generate a new event instead of changing the original acceptance.

---

## 10. Suggested Endpoints

### POST `/auth/login`
- authenticates the user
- returns session/token according to implementation

### POST `/auth/first-access/password`
- defines the initial password

### POST `/auth/first-access/accept-terms`
- records acceptance of mandatory terms

---

## 11. Initial Logs and Audit

At minimum, the system must record:

- relevant login attempts
- successful login
- initial password definition
- terms acceptance

### Logging Rules
- logs must contain date/time
- logs must contain actor identifier
- logs must not expose passwords
- sensitive fields must be masked or protected
- consent records must be append-only

---

## 12. Acceptance Criteria

- The system must allow login with email and password.
- The system must identify users in first access state.
- The system must require valid password creation in first access.
- The system must require acceptance of active mandatory terms.
- The system must record acceptance with timestamp and user reference.
- The system must block dashboard access until the flow is completed.
- The password must be stored as a secure hash in PostgreSQL.
- The system must not store passwords in plain text.
- The system must maintain immutable consent history.
- The system must record minimum login and onboarding events.
- The system must not expose sensitive data in plain-text logs.

---

## 13. Out of Scope for This Stage

- MFA
- SSO
- advanced password recovery
- manual consent revocation by the end user
- full audit dashboard
- advanced session management

---

## 14. Final Technical Notes

This story represents the foundation of secure authentication and onboarding for the platform, while also initiating LGPD compliance at the user entry flow.

It must be implemented with clear separation between:

- authentication
- credential protection
- terms acceptance
- consent traceability

This functionality prepares the base for later stages of user management, terms management and data subject rights.

---

## 15. Known Technical Risks

- inconsistency between active term versions may affect the acceptance flow
- failures in consent versioning may compromise auditability
- improper exposure of email or IP in logs may violate the protection strategy
- if clause-level modeling is adopted later, the initial consent record may need structural adjustments

---

## 16. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Login Screen | UI | Initial authentication screen | _insert artifact link when available_ | In definition |
| First Access Screen — Step 1 | UI | Initial password definition | _insert artifact link when available_ | In definition |
| First Access Screen — Step 2 | UI | Acceptance of mandatory terms | _insert artifact link when available_ | In definition |