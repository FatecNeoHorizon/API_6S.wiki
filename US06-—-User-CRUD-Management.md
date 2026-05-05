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