## 1. User Story

As an administrator, I want the system to manage versions of terms of use and privacy policies, so that users accept the applicable platform documents and the system preserves consent records.

---

## 2. Related Requirements

- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF12 — Terms, Policies and Acceptance History Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Provide a first version of terms and privacy policy management focused on versioning, active document availability and user consent recording.

The objective of this functionality is to allow the system to:

- register versions of legal documents
- define when a document version becomes applicable
- present applicable documents during consent flow
- record user acceptance
- preserve consent history
- support the LGPD compliance foundation

In this version, the focus is on document versioning and consent registration. Full administrative lifecycle management with draft, manual publishing, editing, draft deletion and acceptance history panel is considered future evolution.

---

## 4. Consolidated Interpretation

The original story describes a complete terms management module. However, the delivered MVP focuses on the core compliance flow:

- creation of policy versions
- future effective date for applicability
- clause registration when available
- consent acceptance recording
- preservation of policy and consent history
- integration with the consent flow

Therefore, this version should be interpreted as an MVP for terms versioning and user consent, not as a complete CMS-like legal document management interface.

Items such as formal `Draft`, `Active` and `Inactive` statuses, manual publication, editing, draft deletion and administrative acceptance history are future improvements.

---

## 5. First Version Scope

This version includes:

- registration of terms or policy versions
- support for policy type and version
- effective date for document applicability
- storage of full policy content
- clause structure when implemented
- consent recording linked to the accepted policy version
- integration with user consent flow
- preservation of acceptance history in the database
- use of administrative endpoints currently available

This version does not include:

- formal draft status
- manual publish action
- manual inactivation of previous versions
- explicit `status` column with `Draft`, `Active` and `Inactive`
- term editing through `PUT/PATCH`
- deletion restricted to draft versions
- `description` field as mandatory
- administrative acceptance history panel
- generic audit of term administration actions
- endpoint contract using `/terms`, `/terms/{id}/publish` and `/terms/acceptance-history`

---

## 6. First Version Document Types

Supported or expected document types include:

- Terms of Use
- Privacy Policy / LGPD Policy

The model may allow future expansion to other document types.

---

## 7. Business Rules

- The system must allow registering legal document versions.
- Each policy version must contain the document type, version and content.
- A policy version may become applicable based on its configured effective date.
- The consent flow must use the applicable policy version.
- User acceptance must be recorded and linked to the accepted version.
- Consent history must be preserved.
- Published or applicable content must remain available for future audit.
- Formal draft and publication workflow is not mandatory in this version.
- Editing and deleting policy versions are not mandatory in this version.
- Inactivation of previous versions may be inferred by effective date rather than stored as explicit status in this version.

---

## 8. Applicable LGPD Rules

This version supports the following LGPD principles:

- transparency
- accountability
- security
- prevention
- necessity

### Practical Applications

- the accepted policy version is identifiable
- consent is recorded as a historical event
- document content is preserved
- user acceptance is not overwritten
- sensitive data is kept in PostgreSQL, not in the public analytical database

---

## 9. Functional Structure

### 9.1 Terms Version Registration

The system supports the registration of policy versions through the current administrative flow.

Current route pattern:

```text
/admin/terms/versions
```

### 9.2 Consent Flow

The system supports consent recording through the current consent flow.

Current route pattern:

```text
/consent
```

### 9.3 Applicable Version

A version may be considered applicable according to:

```text
effective_from
```

The most recent applicable version can be used by the consent flow.

### 9.4 Clause Support

When available, clauses may be stored and linked to a policy version.

Clause-level management may evolve later into more detailed UI behavior.

---

## 10. Technical Definition

### 10.1 Storage

- `PostgreSQL`:
  - policy versions
  - policy clauses
  - consent history

- `MongoDB`:
  - does not participate in this functionality

### 10.2 Policy Version

Minimum expected information:

- policy type
- version
- full content
- effective date
- creation date/time

### 10.3 Consent Log

Minimum expected information:

- user reference
- policy version reference
- consent action
- date/time
- source metadata, when available

### 10.4 Status Handling

In this MVP, status may be inferred from effective dates instead of being stored as an explicit field.

Future versions may introduce formal statuses:

```text
Draft
Active
Inactive
```

---

## 11. Existing Endpoints

The current implementation uses endpoint patterns such as:

```text
/admin/terms/versions
/consent
```

These endpoints support the MVP flow for policy version registration and consent recording.

---

## 12. Future Endpoint Contract

Future versions may introduce a more complete administrative contract:

```text
GET /terms
POST /terms
PUT /terms/{id}
POST /terms/{id}/publish
DELETE /terms/{id}
GET /terms/acceptance-history
```

These endpoints are not mandatory for this version.

---

## 13. Initial Logs and Audit

In this MVP, auditability is primarily supported by:

- preserved policy versions
- preserved consent log
- immutable or append-only controls on consent-related records when available

Full administrative audit of term creation, editing, publication and deletion is future scope.

---

## 14. Acceptance Criteria

- The system must allow registering policy or term versions.
- The system must store document type, version and content.
- The system must support an effective date for applicability.
- The consent flow must use an applicable policy version.
- The system must record user acceptance.
- The acceptance record must reference the accepted policy version.
- Consent history must be preserved.
- The system must not require formal draft status in this version.
- The system must not require manual publication in this version.
- The system must not require manual inactivation of previous versions in this version.
- The system must not require editing policy versions in this version.
- The system must not require deletion of draft versions in this version.
- The system must not require an administrative acceptance history panel in this version.

---

## 15. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- creating terms as `Draft`
- explicit publication action
- automatic inactivation of previous active versions
- editing existing policy versions
- deleting only draft versions
- formal status field:
  - `Draft`
  - `Active`
  - `Inactive`
- mandatory `description` field
- full table with type, version, status, mandatory, publication, description and actions
- administrative acceptance history endpoint
- endpoint `/terms`
- endpoint `/terms/{id}/publish`
- endpoint `/terms/acceptance-history`
- audit trail for term creation, editing, publication and deletion
- advanced legal approval workflow
- end-user revocation portal

---

## 16. Future Evolution

Future versions may include:

- complete terms management screen
- draft creation
- manual publication workflow
- explicit active/inactive status
- automatic inactivation of previous versions
- term editing
- draft deletion
- description field
- acceptance history panel
- search and filters
- audit of administrative actions
- complete `/terms` endpoint contract
- clause-level acceptance logic
- consent revocation workflow
- legal approval workflow

---

## 17. Final Technical Notes

This version delivers the essential foundation for terms versioning and consent recording.

The implementation should be evaluated as an MVP compliance mechanism, not as a full administrative legal document management system.

The advanced lifecycle features such as draft, publish, edit, delete, status control, acceptance history panel and administrative audit are classified as future evolution, not mandatory scope for the current delivery.

---

## 18. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Terms Management Screen | UI | Listing and administration of terms | _insert artifact link when available_ | In definition |
| Create Term Modal | UI | Registration of a new term version | _insert artifact link when available_ | In definition |
| Edit Term Modal | UI | Update of a draft or active term | _insert artifact link when available_ | In definition |
| Acceptance History | Functionality | Auditable consent record | N/A | In definition |