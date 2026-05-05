## 1. User Story

As an administrator, I want the system to register consent and protect sensitive user data, so that the platform starts complying with LGPD principles and prepares the foundation for future auditability.

---

## 2. Related Requirements

- RF10 — LGPD Compliance and Consent Management
- RF07 — User, Profile, Login and First Access Management
- RF11 — Dual-Database Storage Architecture
- RF12 — Terms, Policies and Acceptance History Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Implement the initial LGPD compliance foundation for sensitive data protection, consent records and basic traceability.

The objective of this functionality is to allow the system to:

- separate sensitive user data from public operational data
- protect authentication credentials
- register consent and terms acceptance events
- preserve policy and consent history
- support soft deletion of users
- avoid exposure of sensitive fields in application logs
- prepare the architecture for broader auditability in future versions

In this version, the focus is on consent, policy versioning, sensitive data protection and the initial foundation for LGPD compliance. A complete generic audit trail for all login and administrative events is considered future evolution.

---

## 4. Consolidated Interpretation

The original story includes a broad audit and LGPD traceability scope. However, the delivered MVP focuses on the structural foundation needed for compliance:

- separation between sensitive and public databases
- secure handling of credentials
- policy versioning
- consent history
- append-only protection for consent-related records
- soft deletion support
- initial precautions against sensitive data exposure in logs

Therefore, this version should be interpreted as an LGPD foundation, not as a complete audit/logging platform.

Items such as login event persistence, failed login audit, generic `TB_LOG`, administrative action audit, audit endpoint and formal retention policy are planned future improvements.

---

## 5. First Version Scope

This version includes:

- PostgreSQL usage for sensitive user data
- MongoDB usage for public ANEEL/BDGD data
- secure password storage through hashing
- protected handling of personal data fields where implemented
- terms and policy version structures
- consent acceptance history
- append-only protection for consent and policy-related records
- soft deletion or user status control
- partial application logging without exposing sensitive fields
- tests or safeguards for avoiding password exposure in logs, when available

This version does not include:

- persisted login audit events in `TB_AUTH_ATTEMPT` or `TB_LOG`
- persisted failed login audit events
- generic audit table with actor/action/entity/result
- complete administrative action audit
- global sanitizer for all sensitive fields
- audit endpoint such as `GET /audit/logs`
- full anonymization workflow
- formal database retention policy for logs
- append-only protection for every possible audit event

---

## 6. Business Rules

- Sensitive data must be stored in the sensitive data layer.
- Public operational ANEEL/BDGD data must remain separated from sensitive user data.
- Passwords must never be stored in plain text.
- Passwords must not be exposed in logs.
- Consent acceptance must be recorded.
- Consent and policy history must be preserved.
- Policy versions must remain traceable.
- Consent-related records must not be retroactively changed.
- User deletion may be treated as logical deletion in this version.
- Full administrative audit is not mandatory in the MVP.
- Login and failed-login audit persistence are not mandatory in this version.

---

## 7. Applicable LGPD Principles

This version supports the initial implementation of the following LGPD principles:

- security
- prevention
- accountability
- transparency
- necessity
- purpose limitation

### Practical Applications in This Version

- sensitive user data is stored separately from public analytical data
- passwords are protected by hashing
- consent history is registered
- policy versions are preserved
- development and production data handling should remain separated
- logs should avoid exposing sensitive fields

---

## 8. Data Subject Rights Prepared by This Story

This story prepares the foundation for future support of:

- access to accepted policies
- correction of personal data
- consent revocation
- logical deletion/anonymization
- information about data usage
- export through the application layer

### Note

These flows do not need to be fully exposed in the interface in this version.

---

## 9. Technical Definition

### 9.1 Database Separation

- `PostgreSQL`:
  - users
  - credentials
  - terms
  - policy versions
  - consent logs
  - sensitive application data

- `MongoDB`:
  - public ANEEL/BDGD data
  - analytical operational datasets

### 9.2 Consent

Consent is recorded as a historical event.

Implemented or expected structures may include:

- policy version
- policy clauses
- consent log

### 9.3 Sensitive Field Protection

Sensitive fields must follow the protection strategy adopted by the system.

Examples:

- password:
  - stored only as hash
  - never logged in plain text

- personal fields:
  - protected, masked or avoided in logs when applicable

- logs:
  - must avoid password exposure
  - should avoid unnecessary personal data exposure

### 9.4 Audit Foundation

In this MVP, auditability is mainly supported through:

- consent history
- policy version history
- soft deletion/status records
- application logs for operational support
- append-only controls for consent and policy-related structures

A complete generic audit structure will be added later.

---

## 10. Data Structures

### 10.1 Implemented or Expected Sensitive Structures

The MVP may include structures equivalent to:

- users
- policy versions
- policy clauses
- consent logs

### 10.2 Consent Log

Minimum expected consent information:

- user reference
- policy version reference
- consent action
- source reference, when available
- creation date/time

### 10.3 Policy Version

Minimum expected policy information:

- policy type
- version
- content
- status
- creation date/time

### 10.4 Future Generic Audit Structure

A future version may include a generic audit table equivalent to:

```text
TB_LOG
```

with fields such as:

- actor
- action
- entity
- entity identifier
- result
- source IP
- user agent
- protected details
- created date/time

---

## 11. Processing Logic

1. Store sensitive user data in PostgreSQL.
2. Store public operational ANEEL/BDGD data in MongoDB.
3. Hash credentials before persistence.
4. Register terms or policy versions.
5. Register user consent acceptance.
6. Preserve consent history.
7. Apply append-only protection to consent and policy-related structures when available.
8. Use soft deletion or status change for user removal when applicable.
9. Avoid logging sensitive values such as passwords.

---

## 12. Related Endpoints or Services

This story may be implemented mostly through authentication, terms and consent services.

### Existing or Current Services May Include

- authentication service
- user service
- terms/policy service
- consent recording service

### Future Endpoints

The following endpoints are future evolutions and are not mandatory in this version:

```text
GET /audit/logs
GET /terms/acceptance-history
POST /privacy/anonymize-user
```

---

## 13. Acceptance Criteria

- The system must store sensitive user data separately from public operational data.
- The system must store passwords securely using hashing.
- The system must not expose passwords in logs.
- The system must support policy or terms versioning.
- The system must register terms or consent acceptance.
- The system must preserve consent history.
- Consent and policy-related records must be protected against improper modification when supported.
- The system must support user soft deletion or status control.
- The system must not require a generic `TB_LOG` structure in this version.
- The system must not require persisted login logs in this version.
- The system must not require persisted failed-login logs in this version.
- The system must not require full administrative action audit in this version.
- The system must not require a public audit endpoint in this version.

---

## 14. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- login event persistence
- failed login event persistence
- `TB_AUTH_ATTEMPT`
- generic `TB_LOG`
- complete audit structure with actor/action/entity/result/date
- complete administrative action audit
- append-only enforcement for all generic logs
- global sensitive-field sanitizer
- endpoint `GET /audit/logs`
- full anonymization workflow
- complete data subject request workflow
- explicit audit retention policy in database
- full LGPD compliance dashboard
- full consent revocation flow in the final user interface

---

## 15. Future Evolution

Future versions may include:

- persisted login audit
- persisted failed-login audit
- generic audit event service
- `TB_LOG` or equivalent audit table
- audit of administrative actions
- global log sanitizer
- administrative audit screen
- audit search and filters
- retention policy for audit records
- anonymization workflow
- consent revocation workflow
- data subject rights interface
- export of user privacy data
- append-only protection for every audit record

---

## 16. Final Technical Notes

This version delivers the LGPD compliance foundation focused on sensitive data separation, credential protection, consent history and policy versioning.

The broader audit layer, including login logs, failed-login logs, administrative action records, generic audit trail, audit endpoint, anonymization workflow and formal retention policy, is classified as future evolution and not mandatory scope for the current delivery.

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| LGPD Compliance Documentation | Documentation | Rules for protection, consent, audit and environment separation | _insert document link when available_ | Validated foundation |
| Sensitive Logs Structure | Architecture | Initial audit trail model | N/A | In definition |
| Consent Structure | Architecture | Policy versioning and acceptance model | N/A | In definition |