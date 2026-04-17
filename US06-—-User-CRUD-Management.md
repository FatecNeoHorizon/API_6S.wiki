## 1. User Story
As an administrator, I want to create, edit, list and manage users, so that I can control who has access to the platform and maintain user records in compliance with LGPD principles.

---

## 2. Related Requirements
- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Allow administrators to manage platform users through listing, creation, editing, activation, inactivation and logical deletion, while storing only the minimum data necessary for system access.

This story covers:

- user listing
- user creation
- user editing
- status change
- logical deletion / anonymization, according to the adopted rule
- summarized profile view
- search by name or email

The functionality must comply with LGPD principles by ensuring data minimization, personal data protection, referential integrity and administrative traceability.

---

## 4. Consolidated Interpretation

This story represents the administrative layer for user registration and maintenance in the platform.

Although user management had initially been treated as an optional delivery in part of the planning, the current Sprint 2 scope indicates a partial and structured delivery of this functionality, including:

- user CRUD
- registration backend
- integration with first access flow
- initial LGPD compliance foundation

This functionality must not be treated as a simple registration form. It must also address personal data protection, logical retention and the preservation of technical links with logs and consent records.

---

## 5. First Version Scope

This version includes:

- user listing
- search by name and email
- user creation
- user editing
- profile change
- status change
- integration with the first access flow
- storage in PostgreSQL
- personal data protection according to LGPD guidelines
- logical deletion preserving referential integrity

This version does **not** include:

- advanced authentication with granular permissions
- full RBAC
- registration approval workflow
- permanent cascading physical deletion
- full self-service portal for data subject rights
- complete LGPD revocation management by the end user

---

## 6. First Version Profiles

Planned profiles:

- `Administrator`
- `Analyst`
- `Viewer`

### Initial Operational Interpretation
- `Administrator`: access to administrative screens such as users, terms and management resources
- `Analyst`: access to the analytical screens of the platform
- `Viewer`: read-only access, when enabled

### Note
At this stage, profiles exist as access classification and registration organization.  
Detailed permission rules may be refined later.

---

## 7. Business Rules

- Only users with the `Administrator` profile may access `/user-management`.
- The minimum user registration must contain:
  - full name
  - email
  - profile
- A newly created user does not receive a password during registration.
- The password must be defined by the user in the first access flow.
- The email must be unique in the system.
- The administrator may:
  - create users
  - edit users
  - change profile
  - change status
  - logically remove users
- User status must allow, at minimum:
  - `Active`
  - `Inactive`
- User removal must preserve integrity with:
  - logs
  - consents
  - action history
- Physical deletion must not be the default behavior in this version.
- The preferred behavior must be:
  - `soft delete`
  - anonymization of personal data
  - preservation of the user’s technical identifier

---

## 8. Applicable LGPD Rules

- The functionality must follow the principles of:
  - purpose limitation
  - adequacy
  - necessity
  - security
  - prevention
  - accountability
- The system must store only strictly necessary personal data:
  - name
  - email
  - password
  - profile
- Email must follow the protection strategy defined by the architecture:
  - protected/encrypted value
  - hash for lookup, when applicable
- User removal must preserve:
  - referential integrity
  - audit traceability
- In case of deletion/anonymization:
  - personal data must be overwritten with anonymized values
  - `DELETED_AT` must be populated
  - `ACTIVE` must be set to false
  - the technical user UUID must be preserved
- The system must avoid improper exposure of personal data in administrative screens and logs.
- The system must allow future implementation of data subject rights established by Art. 18 of the LGPD.

---

## 9. Functional Structure

## 9.1 User Listing
**Route:** `/user-management`  
**Access:** Administrator only

### Components
- `Total Users` card
- `Active Users` card
- `Inactive Users` card
- search bar
- user table
- `+ New User` button

### Table Columns
- avatar + name
- email
- profile
- status
- last access
- actions

---

## 9.2 Create User

### Fields
- full name
- email
- profile

### Rules
- email must be unique
- the created user must proceed to the first access flow
- no password value is defined during administrative registration

---

## 9.3 Edit User

### Fields
- full name
- email
- profile
- status

### Rules
- changes must be persisted in PostgreSQL
- administrative changes must be logged when the audit trail is available

---

## 9.4 Remove User

### Initial Version Rule
Removal must follow a logical deletion and anonymization policy, preserving the technical audit linkage.

### Expected Behavior
- personal data is no longer displayed
- the user becomes inactive
- consent and log records remain intact
- the operation may be functionally irreversible, if that remains the team decision

---

## 10. Technical Definition

### 10.1 Storage
- `PostgreSQL` for:
  - users
  - profiles
  - statuses
  - credentials
  - consents
  - sensitive logs
- `MongoDB` does not participate in this functionality

### 10.2 Protection of Sensitive Fields
- password stored as a secure hash
- email protected according to the architecture
- no sensitive data may be stored in plain text outside the defined policy

### 10.3 Logical Deletion
The model must provide, at minimum:
- `ACTIVE`
- `DELETED_AT`

And, when applicable:
- anonymization routine for name and email

---

## 11. Suggested Endpoints

### GET `/users`
- lists users

### POST `/users`
- creates a user

### PUT `/users/{id}`
- updates a user

### PATCH `/users/{id}/status`
- changes user status

### DELETE `/users/{id}`
- performs logical/anonymized deletion according to the application rule

---

## 12. Initial Logs and Audit

At minimum, this functionality must register:

- user creation
- user editing
- status change
- logical/anonymized removal

### Logging Rules
- register the action actor
- register date/time
- register the affected entity
- register the operation result
- do not expose passwords in logs
- avoid full exposure of email in logs, according to the masking policy

---

## 13. Acceptance Criteria

- The system must list registered users.
- The system must allow search by name and email.
- The system must allow creating a new user.
- The system must allow editing an existing user.
- The system must allow changing profile and status.
- The system must store the data in PostgreSQL.
- The email must be unique.
- The created user must proceed to the first access flow.
- The system must store only the minimum necessary personal data.
- The system must allow logical user removal.
- The system must anonymize personal data when the removal policy is applied.
- The system must preserve referential integrity with logs and consents.
- The system must not expose sensitive data in plain-text logs.

---

## 14. Out of Scope for This Stage

- full RBAC
- fine-grained resource permissions
- full end-user self-service
- data subject export
- complete deletion request workflow
- advanced audit and compliance dashboard

---

## 15. Final Technical Notes

This story represents the administrative foundation for platform user management and must be implemented with focus on:

- operational simplicity
- integration with first access
- protection of personal data
- preparation for LGPD compliance

The main architectural decision at this stage is to avoid physical deletion as the default rule, prioritizing logical deletion and anonymization in order to maintain consistency with auditability, consent history and referential integrity.

---

## 16. Known Technical Risks

- unclear decision between physical deletion and logical deletion may generate rework
- absence of a detailed permission matrix may limit profile clarity
- inadequate email protection may violate the LGPD strategy
- inconsistency between user status and first access flow may create operational blocks

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| User Management Screen | UI | Administrative listing of users | _insert artifact link when available_ | In definition |
| Create User Modal | UI | Initial user registration modal | _insert artifact link when available_ | In definition |
| Edit User Modal | UI | Update of user registration data and profile | _insert artifact link when available_ | In definition |
| Remove User Modal | UI | Confirmation modal for logical/anonymized deletion | _insert artifact link when available_ | In definition |