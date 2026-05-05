Sim. Como aqui são **duas histórias**, deixei separadas:

1. **US05 — Primeiro Acesso e Definição de Senha**
2. **US06 — Gestão Administrativa de Usuários**

---

## US05 — Primeiro Acesso e Definição de Senha

```md
# US05 — Primeiro Acesso e Definição de Senha

## 1. User Story

As a newly registered user, I want to access the platform for the first time and define my password, so that I can complete my account activation securely.

---

## 2. Related Requirements

- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RNF06 — Security and Protection of Sensitive Data

---

## 3. Functional Objective

Provide a first version of the first access flow, allowing newly created users to complete account activation and access the platform securely.

The objective of this functionality is to allow the system to:

- create a user with initial access preparation
- support first access token usage
- allow the user to define or update the initial password
- integrate first access with authentication
- prepare the account for regular login after completion

In this version, the implementation may use a temporary password or development token return as part of the MVP flow. A complete email-based invitation flow is considered future evolution.

---

## 4. Consolidated Interpretation

The original story expects that a newly created user does not receive a password during registration and completes first access through a link sent by email.

However, the delivered MVP focuses on enabling the technical first access flow and authentication activation using the mechanisms currently available in the backend.

Therefore, this version should be interpreted as:

- an initial account activation flow
- supported by temporary credentials or token handling
- integrated with login
- sufficient for validating the user access lifecycle in the MVP

The full production flow with automatic email delivery, invitation link and no password at creation is future evolution.

---

## 5. First Version Scope

This version includes:

- creation of user access credentials
- first access support
- temporary password or token-based activation mechanism
- password definition or update flow
- authentication after account activation
- backend support for validating the first access process

This version does not include:

- mandatory creation of users without any password
- automatic email sending with first access link
- production-ready invitation email flow
- token delivery exclusively through email
- full expiration/retry management for invitation links
- advanced account activation audit trail

---

## 6. Business Rules

- A newly created user must be able to complete account activation.
- The system must provide a secure way to define or initialize the user password.
- Passwords must be stored only as secure hashes.
- Temporary credentials or first access tokens must not be exposed in production logs.
- In development environments, returning the token in the response may be accepted as an MVP support mechanism.
- Full email invitation is not mandatory in this version.
- The user must be able to authenticate after completing the first access process.

---

## 7. Technical Definition

### 7.1 First Access Flow

The MVP may follow one of the supported flows:

```text
Admin creates user
System creates temporary access credential or token
User completes first access
User defines or confirms password
User becomes able to login
```

### 7.2 Password Handling

Passwords must follow the security strategy:

```text
plain password input -> secure hash -> persisted credential
```

Plain text passwords must not be persisted.

### 7.3 Token Handling

When tokens are used, they may be returned in development for testing purposes.

Future versions should deliver the token through a secure email invitation flow.

---

## 8. Existing Behavior

The current implementation supports first access through the available backend flow.

In the MVP, user creation may require a temporary password, and the first access token may be returned in development responses.

This is accepted for the current delivery as a functional account activation mechanism.

---

## 9. Acceptance Criteria

- The system must allow a newly created user to complete first access.
- The system must allow the user password to be defined or initialized securely.
- The system must store passwords only as hashes.
- The system must allow login after first access completion.
- The system may use temporary credentials in this version.
- The system may return first access token in development context.
- The system must not require automatic email delivery in this version.
- The system must not require a production-ready invitation link flow in this version.

---

## 10. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- user creation without temporary password
- automatic first access email
- secure invitation link delivery by email
- production-only token delivery rules
- invitation expiration management
- invitation resend flow
- full first access audit trail
- administrative monitoring of pending activations

---

## 11. Future Evolution

Future versions may include:

- account creation without temporary password
- automatic email invitation
- secure first access link
- token expiration and renewal
- resend invitation action
- pending activation status
- first access audit events
- stronger integration with consent and terms acceptance

---

## 12. Final Technical Notes

This version delivers the operational foundation for first access and password activation.

The complete invitation model, where the user receives a secure link and no password is handled during administrative registration, is classified as future evolution and not mandatory scope for the current delivery.
```

---

## US06 — Gestão Administrativa de Usuários

```md
# US06 — Gestão Administrativa de Usuários

## 1. User Story

As an administrator, I want to create, edit, list and manage users, so that I can control who has access to the platform and maintain user records.

---

## 2. Related Requirements

- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Provide a first version of administrative user management, allowing administrators to create, list, update and control user access in the platform.

The objective of this functionality is to allow the system to:

- list registered users
- create users
- edit basic user information
- assign user profiles
- change user status
- perform soft deletion
- support administrative access control in the frontend

In this version, the focus is on functional user management. Advanced backend authorization enforcement, full LGPD anonymization, persisted administrative audit and complete search by name/email are considered future evolutions.

---

## 4. Consolidated Interpretation

The original story describes a complete user management module with stronger LGPD and audit requirements.

However, the delivered MVP focuses on the core administrative operations needed to manage platform access:

- user listing
- user creation
- user editing
- profile assignment
- status change
- soft deletion
- frontend access restriction for administrative screens

Therefore, this version should be interpreted as an MVP user management module, not as a complete identity governance or LGPD lifecycle management system.

Items such as backend-wide admin enforcement, search by encrypted email/name, full anonymization and persistent audit trail are future improvements.

---

## 5. First Version Scope

This version includes:

- user listing
- user creation
- editing of available user fields
- profile assignment
- status management through available endpoint or flow
- soft deletion using `DELETED_AT`
- frontend protection of `/user-management`
- storage of sensitive user data in PostgreSQL
- password protection through hashing
- basic operational logging when available

This version does not include:

- user creation without temporary password
- automatic first access email link
- backend `require_admin` enforcement on every user endpoint
- complete search by name and email
- email returned in all user listing responses
- email editing
- full logical deletion with anonymization
- persistent audit trail for creation, edition, status change and deletion
- final profile matrix limited to `Administrator`, `Analyst`, `Viewer`

---

## 6. First Version Profiles

The current implementation may support profiles such as:

- `ADMIN`
- `ANALYST`
- `MANAGER`

These profiles are accepted for the MVP as operational access categories.

Future versions may normalize the profile model to:

- `Administrator`
- `Analyst`
- `Viewer`

---

## 7. Business Rules

- Administrative users must be able to manage users through the user management screen.
- The frontend must restrict `/user-management` to administrative users.
- The backend must expose user management operations through available endpoints.
- Email must remain protected according to the system’s sensitive data strategy.
- Passwords must never be stored in plain text.
- User status must allow access control.
- User removal may be implemented as soft deletion in this version.
- Full anonymization is not mandatory in this MVP.
- Persistent administrative audit is not mandatory in this version.

---

## 8. LGPD and Security Considerations

This version supports LGPD principles through:

- separation of sensitive user data in PostgreSQL
- password hashing
- controlled user status
- soft deletion support
- limited exposure of personal data where applicable

The absence of email in listing responses may be treated as a privacy-oriented implementation decision, even if it differs from the complete administrative table planned in the original story.

---

## 9. Functional Structure

### 9.1 User Listing

Route:

```text
/user-management
```

Access:

```text
Frontend restricted to administrative users
```

Expected MVP behavior:

- display registered users
- show available user fields
- allow administrative actions according to the current implementation

### 9.2 Create User

The MVP supports user creation with the currently required fields.

Temporary password requirement is accepted in this version as part of the current first access implementation.

### 9.3 Edit User

The MVP supports editing available fields such as:

- username
- profile

Status may be changed through a separate endpoint or action.

Email editing is future evolution.

### 9.4 Remove User

The MVP supports soft deletion through deletion metadata such as:

```text
DELETED_AT
```

Full anonymization of personal data is future evolution.

---

## 10. Technical Definition

### 10.1 Storage

- `PostgreSQL`:
  - users
  - credentials
  - profiles
  - status/deletion metadata
  - sensitive user data

- `MongoDB`:
  - does not participate in user management

### 10.2 Sensitive Data

Passwords must be stored as secure hashes.

Email and personal fields must follow the protection strategy adopted by the backend.

### 10.3 Deletion

The MVP deletion strategy may use:

```text
soft delete
```

with fields such as:

```text
DELETED_AT
```

Future versions may add anonymization of name and email while preserving technical identifiers.

---

## 11. Existing Endpoints

The current implementation may use endpoint patterns such as:

```text
GET /users
POST /users
PUT /users/{id}
PATCH /users/{id}/status
DELETE /users/{id}
```

The exact contract may differ from the originally planned wiki contract and is accepted for this MVP.

---

## 12. Acceptance Criteria

- The system must allow user listing.
- The system must allow user creation.
- The system must allow editing of available user fields.
- The system must allow profile assignment.
- The system must allow status control through the available flow.
- The system must restrict `/user-management` in the frontend to administrative users.
- The system must store user data in PostgreSQL.
- The system must protect passwords using hashing.
- The system must support soft deletion.
- The system must not require user creation without temporary password in this version.
- The system must not require automatic first access email link in this version.
- The system must not require backend admin enforcement on every user endpoint in this version.
- The system must not require search by both name and email in this version.
- The system must not require full anonymization in this version.
- The system must not require persisted administrative audit trail in this version.

---

## 13. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- backend `require_admin` enforcement on `/users`
- search by name and email
- listing with email in every response
- editing email
- user creation without temporary password
- first access link sent to the user by email
- logical deletion with full anonymization
- persistent audit of:
  - user creation
  - user editing
  - status change
  - deletion
- profile normalization to only:
  - `Administrator`
  - `Analyst`
  - `Viewer`
- full RBAC
- fine-grained permissions
- data subject export
- complete LGPD request workflow

---

## 14. Future Evolution

Future versions may include:

- strict backend admin authorization on all user management endpoints
- search by name and protected email
- email display with masking rules
- email editing with uniqueness validation
- user creation without password
- automatic first access invitation email
- full anonymization on deletion
- persisted administrative audit trail
- profile matrix normalization
- full RBAC
- self-service privacy flows
- export and correction of user personal data

---

## 15. Final Technical Notes

This version delivers the functional MVP for administrative user management.

The implementation should be evaluated as a first operational user management module, with user listing, creation, editing, profile/status control and soft deletion.

The advanced items related to first access by email, backend-wide admin enforcement, search by name/email, anonymization and persistent audit are classified as future evolution, not mandatory scope for the current delivery.

---

## 16. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| User Management Screen | UI | Administrative listing of users | _insert artifact link when available_ | In definition |
| Create User Modal | UI | Initial user registration modal | _insert artifact link when available_ | In definition |
| Edit User Modal | UI | Update of user registration data and profile | _insert artifact link when available_ | In definition |
| Remove User Modal | UI | Confirmation modal for logical/anonymized deletion | _insert artifact link when available_ | In definition |