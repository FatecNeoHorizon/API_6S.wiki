## 1. User Story

As an administrator, I want the system to support logical deletion, consent preservation and anonymization-ready lifecycle controls for sensitive data, so that the platform can handle personal information in a traceable and LGPD-oriented way.

---

## 2. Related Requirements

- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RF12 — Terms, Policies and Acceptance History Management
- RF07 — User, Profile, Login and First Access Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Implement the initial operational foundation for personal data lifecycle management, using the existing user structure, consent history and database separation.

The objective of this functionality is to allow the system to:

- avoid physical deletion of users as the default behavior
- preserve the technical user identifier for referential integrity
- support logical deletion through lifecycle fields
- preserve consent history as an append-only record
- separate sensitive personal data from public analytical data
- prepare the system for future anonymization, retention and privacy request flows

This version focuses on the structural foundation required for LGPD-oriented lifecycle control. Full anonymization routines, access log retention automation and generic audit services may be added as future evolutions.

---

## 4. Consolidated Interpretation

This story represents the data lifecycle and governance foundation of the platform’s LGPD implementation.

The system already needs to preserve historical and technical consistency when a user is deactivated or removed from regular use. For this reason, user records must not be physically deleted by default.

The first version establishes the model and behavior needed to support this lifecycle:

- user lifecycle fields
- technical UUID preservation
- consent history preservation
- append-only consent records
- separation between PostgreSQL and MongoDB
- soft deletion foundation

This allows the platform to evolve safely toward complete anonymization, retention enforcement and privacy request execution.

---

## 5. First Version Scope

This version includes:

- PostgreSQL as the storage layer for sensitive user data
- MongoDB as the storage layer for public ANEEL/BDGD data
- user lifecycle fields:
  - `ACTIVE`
  - `DELETED_AT`
  - `ANONYMIZED_AT`
- preservation of `USER_UUID` as the technical user identifier
- soft deletion foundation through `DELETED_AT`
- consent history preservation in `TB_CONSENT_LOG`
- append-only behavior for consent history
- preservation of policy/version references
- preparation for anonymization of personal fields

This version does not include:

- complete anonymization routine for all personal fields
- automatic access log retention cleanup
- full generic audit table such as `TB_LOG`
- complete login attempt persistence in `TB_AUTH_ATTEMPT`
- automatic masking of all IP and personal data fields
- privacy request portal
- administrative retention dashboard
- automated legal SLA workflow

---

## 6. Business Rules

- Personal data must be stored in PostgreSQL.
- Public analytical ANEEL/BDGD data must remain stored separately in MongoDB.
- User records must preserve the technical identifier `USER_UUID`.
- User removal must not physically delete the user record by default.
- The current lifecycle model must support logical deletion through `DELETED_AT`.
- The user model must support future anonymization through `ANONYMIZED_AT`.
- Consent history must remain preserved after user deactivation or removal.
- Consent records must remain append-only.
- The lifecycle model must allow future anonymization of personal fields.
- A complete anonymization flow must overwrite personal fields when implemented.
- A complete removal/anonymization flow must set:
  - `DELETED_AT`
  - `ACTIVE = false`
  - `ANONYMIZED_AT`, when anonymization occurs
- Access log retention for 90 days must be prepared as a policy rule and enforced by a future cleanup or archival routine.

---

## 7. Applicable LGPD Rules

The implementation supports the following LGPD principles:

- necessity
- security
- prevention
- accountability
- transparency
- data subject rights preparation

### Practical Applications

- sensitive user data is separated from public analytical data
- users are preserved by technical identifier instead of physical deletion
- consent history remains available for future proof
- lifecycle fields prepare the system for deletion and anonymization requests
- audit and retention controls can evolve without breaking referential integrity

---

## 8. Data Subject Rights Prepared by This Story

This story prepares the platform for future support of:

- anonymization
- logical deletion
- consent history consultation
- data retention enforcement
- privacy request execution under LGPD Article 18

### Note

This version focuses on backend structure and lifecycle readiness. It does not require a complete self-service privacy request flow.

---

## 9. Technical Definition

### 9.1 Database Separation

- `PostgreSQL`:
  - users
  - credentials
  - profiles
  - sessions/tokens
  - consents
  - policy versions
  - sensitive lifecycle metadata

- `MongoDB`:
  - public ANEEL/BDGD data
  - analytical datasets

### 9.2 User Lifecycle Model

The user model must support:

- `ACTIVE`
- `DELETED_AT`
- `ANONYMIZED_AT`
- `USER_UUID`

The `USER_UUID` must remain preserved to maintain references with consent, logs and historical records.

### 9.3 Soft Deletion

The first version supports soft deletion as the initial lifecycle behavior.

Soft deletion may be represented by:

```text
DELETED_AT != null
```

A complete lifecycle flow may later also enforce:

```text
ACTIVE = false
ANONYMIZED_AT != null
```

when anonymization is applied.

### 9.4 Anonymization Readiness

The model must allow future anonymization of fields such as:

- username
- email hash
- encrypted email
- other personal identifiers, when applicable

The anonymization routine must preserve the technical user identifier.

### 9.5 Consent Preservation

Consent history must remain preserved in:

```text
TB_CONSENT_LOG
```

Consent records must be treated as append-only and must not be overwritten during user removal or anonymization.

### 9.6 Retention Policy

The platform must define access log retention as a policy rule.

Initial target:

```text
access logs retained for 90 days
```

The enforcement routine may be implemented as a future cleanup or archival service.

---

## 10. Data Structures

### 10.1 Existing Lifecycle Foundation

The current lifecycle foundation includes:

- `TB_USER.ACTIVE`
- `TB_USER.DELETED_AT`
- `TB_USER.ANONYMIZED_AT`
- `TB_USER.USER_UUID`
- `TB_CONSENT_LOG`
- policy/version structures
- PostgreSQL/MongoDB separation

### 10.2 Future Audit and Retention Structures

Future versions may include:

- `TB_AUTH_ATTEMPT`
- `TB_LOG`
- retention execution metadata
- anonymization execution metadata
- privacy request records

---

## 11. Processing Logic

1. Identify a user lifecycle operation.
2. Preserve the technical user identifier.
3. Apply soft deletion when removal is requested.
4. Populate `DELETED_AT` according to the current lifecycle rule.
5. Preserve consent records.
6. Preserve policy/version references.
7. Avoid physical deletion of sensitive historical records by default.
8. Prepare the record for future anonymization through `ANONYMIZED_AT`.
9. In a complete anonymization flow, overwrite personal fields and set `ACTIVE = false`.
10. Apply access log retention when the cleanup or archival routine is implemented.

---

## 12. Related Endpoints or Services

This functionality may be implemented mostly through backend lifecycle services.

### Current or Expected Services

- user lifecycle service
- consent preservation service
- policy/version preservation rules

### Future Services

- anonymization service
- retention cleanup service
- audit log service
- privacy request service

### Possible Future Endpoints

```text
POST /privacy/anonymize-user
GET /privacy/retention-status/{userId}
GET /audit/logs
```

These endpoints are not mandatory in the first version.

---

## 13. Acceptance Criteria

### Supported in This Version

- The system must store sensitive user data in PostgreSQL.
- The system must keep public ANEEL/BDGD data in MongoDB.
- The user model must support `ACTIVE`, `DELETED_AT` and `ANONYMIZED_AT`.
- The system must preserve `USER_UUID` as the technical user identifier.
- The system must support soft deletion through lifecycle metadata.
- The system must preserve consent history in `TB_CONSENT_LOG`.
- Consent history must be protected as append-only.
- User lifecycle behavior must avoid physical deletion by default.

### Required for Full Lifecycle Evolution

- Logical deletion must also set `ACTIVE = false`.
- Anonymization must overwrite personal fields.
- `ANONYMIZED_AT` must be populated when anonymization occurs.
- IP and sensitive values must be masked or protected in logs.
- Access logs must follow the 90-day retention policy.
- A retention or anonymization service must execute the policy.
- Generic audit records must identify actor, action, entity, result and timestamp.

---

## 14. Out of Scope for This Version

- full self-service deletion request portal
- legal SLA management for requests
- complete automated request orchestration
- interactive retention policy editor
- advanced administrative retention dashboard
- full legal evidence reporting UI
- complete generic audit table
- automatic access log cleanup
- full anonymization of every personal field

---

## 15. Future Evolution

Future versions may include:

- complete anonymization routine
- `ACTIVE = false` enforcement during removal
- automatic population of `ANONYMIZED_AT`
- access log retention cleanup after 90 days
- IP masking in sessions and consent records
- login attempt persistence
- generic audit table or equivalent audit service
- administrative privacy request flow
- retention status endpoint
- audit log search and filtering
- technical enforcement of synthetic data outside production

---

## 16. Final Technical Notes

This story defines the first operational foundation for LGPD-oriented personal data lifecycle management.

The current version establishes the required structure for soft deletion, consent preservation, append-only consent history and database separation. This keeps the system prepared for complete anonymization, retention enforcement, audit expansion and future privacy request workflows.

---

## 17. Known Technical Risks

- soft deletion without `ACTIVE = false` may keep removed users operationally visible
- absence of full anonymization may leave personal fields available after removal
- missing access log retention automation may delay full policy enforcement
- lack of generic audit records may limit administrative traceability
- inconsistent masking of IP or personal values may increase compliance risk

---

## 18. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| LGPD Retention Policy | Functional / Compliance | Retention and anonymization rules for sensitive data | _insert document link when available_ | In definition |
| Consent Log Structure | Architecture | Append-only consent history structure | N/A | Existing foundation |
| User Lifecycle Model | Backend / Functional | User lifecycle fields for soft deletion and anonymization readiness | N/A | Existing foundation |
