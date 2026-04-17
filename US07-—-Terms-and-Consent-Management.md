## 1. User Story
As an administrator, I want to create and manage terms of use and privacy policies, so that users always accept the active versions required by the platform and the system maintains auditable consent records.

---

## 2. Related Requirements
- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF12 — Terms, Policies and Acceptance History Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Allow the management of the platform’s terms of use and privacy policies, including creation, editing, versioning, publication, inactivation and user acceptance recording.

This story covers:

- terms listing
- draft creation
- term editing
- publication of new versions
- status control
- recent acceptance history
- integration with the first access flow

The functionality must ensure that the system always presents the **latest active versions** of mandatory documents to the user and preserves an auditable history of consent in compliance with LGPD.

---

## 4. Consolidated Interpretation

This story represents the documentary and operational foundation of the platform’s consent layer.

It does not only cover CRUD operations for legal documents. It also structures the mechanism by which the system:

- versions policies
- defines which documents are active
- controls document mandatory status
- records acceptance in an auditable way
- preserves historical traceability

With the LGPD documentation already defined, this functionality must comply with the principle of transparency and preserve the full content of published versions, while also keeping consent history as an immutable record.

---

## 5. First Version Scope

This version includes:

- terms listing
- filtering by status
- search by type or description
- creation of terms in draft status
- editing of draft or active terms
- publication of terms
- automatic inactivation of the previous active version
- deletion of drafts only
- recent acceptance history
- integration with first access for mandatory documents

This version does **not** include:

- complex legal workflow
- advanced electronic signature
- multi-step approval flow
- consent revocation through the end-user interface
- management of multiple legal document types beyond the planned scope

---

## 6. First Version Document Types

Supported types:

- `Terms of Use`
- `Privacy Policy (LGPD)`

### Note
The functionality must allow future expansion to other document types, but at this stage the focus is on the two mandatory first access documents.

---

## 7. Business Rules

- Only administrators may access `/terms-management`.
- The system must allow creating terms in `Draft` status.
- The system must allow publishing terms in `Active` status.
- When publishing a new version of a term of the same type, the previous active version must be automatically inactivated.
- The system must allow editing terms in status:
  - `Draft`
  - `Active`
- Only terms in `Draft` status may be deleted.
- `Active` and `Inactive` terms must not be deleted.
- The first access flow must always display the most recent active version of mandatory documents.
- Acceptance of documents must be recorded with:
  - user
  - document type
  - version
  - date/time
- Acceptance history must not be overwritten or deleted.

---

## 8. Applicable LGPD Rules

- The system must guarantee transparency regarding the legal documents presented to the user.
- The full text of each policy version must be preserved.
- Versioning must allow identification of exactly which content was accepted.
- Consent must be explicit.
- Consent must be recordable and auditable.
- Consent history must be immutable.
- If future revocation exists, it must be recorded as a new event rather than a change to the original acceptance.
- The functionality must prepare support for clause-level modeling, if adopted.
- The system must preserve the full content of published versions for proof and audit purposes.

---

## 9. Functional Structure

## 9.1 Terms Listing
**Route:** `/terms-management`  
**Access:** Administrator only

### Components
- `Active Terms` card
- `Drafts` card
- `Inactive` card
- `Users Who Accepted` card
- status filter tabs
- search field
- terms table
- recent acceptance history panel
- `+ New Term` button

### Table Columns
- type
- version
- status
- mandatory
- publication date
- description
- actions

---

## 9.2 Create Term

### Fields
- type
- version
- description
- mandatory / optional
- full document content

### Actions
- cancel
- save draft
- publish term

---

## 9.3 Edit Term

### Rule
Available only for:
- `Draft`
- `Active`

### Fields
- same fields as creation, prefilled with existing data

---

## 9.4 Delete Draft

### Rule
Only documents in `Draft` status may be deleted.

### Expected Behavior
- display confirmation
- permanently remove the draft
- do not allow deletion of `Active` or `Inactive`

---

## 10. Technical Definition

### 10.1 Storage
- `PostgreSQL` for:
  - policy versions
  - clauses, when applicable
  - consent history
- `MongoDB` does not participate in this functionality

### 10.2 Planned Structures
The model must support:

- `TB_POLICY_VERSION`
- `TB_POLICY_CLAUSE`, when applicable
- `TB_CONSENT_LOG`

### 10.3 Versioning
Each published version must store:

- policy type
- version number
- description
- full content
- status
- publication date

### 10.4 Consent
Acceptance must be recorded as an immutable event.

Minimum expected fields:
- user
- policy_version_id
- action type
- date/time
- source, when applicable

### 10.5 Clause-Level Modeling
If the team implements clause-level granularity, each clause must have:

- identifier
- text
- `MANDATORY` indicator

In this sprint, this may be structured as the base model even if the UI still operates on the full document level.

---

## 11. Suggested Endpoints

### GET `/terms`
- lists terms

### POST `/terms`
- creates a term

### PUT `/terms/{id}`
- edits a term

### POST `/terms/{id}/publish`
- publishes a term

### DELETE `/terms/{id}`
- deletes a draft

### GET `/terms/acceptance-history`
- retrieves recent acceptance history

---

## 12. Initial Logs and Audit

At minimum, the system must record:

- term creation
- term editing
- term publication
- draft deletion
- term acceptance by the user

### Logging Rules
- record actor
- record action
- record entity
- record result
- record date/time
- do not improperly expose sensitive content in support logs
- preserve the consent trail in an append-only format

---

## 13. Acceptance Criteria

- The system must allow creating a term in draft status.
- The system must allow editing a draft or active term.
- The system must allow publishing a term.
- The system must automatically inactivate the previous active version of the same type when publishing a new one.
- The system must list terms by status.
- The system must allow search by type or description.
- Only drafts must be deletable.
- The system must store the full text of the published version.
- The system must display active terms in the first access flow.
- The system must record acceptance linked to the user and the accepted version.
- Acceptance history must be preserved as an immutable record.

---

## 14. Out of Scope for This Stage

- multi-step legal approval
- advanced digital signature
- end-user revocation portal
- full compliance dashboard
- optional clauses with advanced journey logic
- automated legal review workflow

---

## 15. Final Technical Notes

This story is the documentary foundation of LGPD compliance in the system.

It must ensure that:

- legal documents are properly versioned
- accepted content can be retrieved and audited
- the system has a reliable source for the first access flow
- consent history is not lost or tampered with

The proper modeling of this story is essential to avoid rework in the Sprint 3 LGPD-related functionalities.

---

## 16. Known Technical Risks

- lack of proper versioning may prevent proof of consent
- improper editing of active terms may compromise traceability
- absence of immutable consent records may weaken auditability
- future transition to clause-level modeling may require structural migration

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Terms Management Screen | UI | Listing and administration of terms | _insert artifact link when available_ | In definition |
| Create Term Modal | UI | Registration of a new term version | _insert artifact link when available_ | In definition |
| Edit Term Modal | UI | Update of a draft or active term | _insert artifact link when available_ | In definition |
| Acceptance History | Functionality | Auditable consent record | N/A | In definition |