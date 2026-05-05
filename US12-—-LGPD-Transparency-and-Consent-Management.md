## 1. User Story

As a user, I want the system to preserve my consent history and prepare a secure way to consult my personal data and accepted legal documents, so that I can understand how my information is handled by the platform.

---

## 2. Related Requirements

- RF10 — LGPD Compliance and Consent Management
- RF12 — Terms, Policies and Acceptance History Management
- RF07 — User, Profile, Login and First Access Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Provide the foundation for a user-facing transparency layer based on the existing authentication, user, policy versioning and consent structures.

The objective of this functionality is to allow the platform to:

- identify the authenticated user securely
- preserve the user’s personal/account data in PostgreSQL
- preserve accepted legal document history
- associate consent records with policy versions and clauses
- support future read-only consultation of personal data and consent history
- prepare a simple profile/privacy view for LGPD transparency

This version focuses on the backend and data foundation required for transparency. The dedicated user-facing profile/privacy screen and read-only consultation endpoints may be added as the next implementation step.

---

## 4. Consolidated Interpretation

This story represents the user transparency foundation of the platform’s LGPD implementation.

The system must be able to identify the authenticated user and preserve the consent events associated with that user. These records form the official source for future consultation of accepted terms, accepted policy versions and acceptance timestamps.

The first version establishes the structures needed for transparency:

- authenticated user resolution
- user/account data storage
- policy version structure
- policy clause structure
- consent log linked to the user
- consent flow through `/consent` and `/first-access`

This prepares the platform for a future profile or privacy area where the user can view their own data and consent history.

---

## 5. First Version Scope

This version includes:

- authenticated user identification through session/token
- protection of user access through current-user resolution
- PostgreSQL storage for user data, profiles, policies and consent logs
- user model with name, protected email, profile and status
- policy version structure
- policy clause structure
- consent log linked to:
  - user
  - policy version
  - clause, when applicable
  - acceptance date/time
- consent flow through `/consent`
- pending consent verification through `/consent/pending`
- first access integration with consent acceptance
- immutable consent history foundation

This version does not include:

- dedicated frontend route such as `/profile`, `/my-account` or `/privacy`
- endpoint `GET /profile/me`
- endpoint `GET /profile/consents`
- user-facing accepted consent history view
- user-facing personal data summary screen
- transparency text section in the interface
- audit log specifically for privacy screen access
- self-service correction, revocation, deletion or portability flows

---

## 6. Business Rules

- The system must identify the authenticated user through the session/token flow.
- User-related operations must be based on the authenticated user context when accessing personal data.
- Consent acceptance must be linked to the user and the accepted policy version.
- Consent records must preserve the acceptance date/time.
- Consent history must not be overwritten or deleted.
- Users must not be able to access another user’s consent or personal data when the consultation endpoints are implemented.
- The current consent endpoints may focus on pending acceptances.
- A future profile/privacy view must expose only the minimum information needed for transparency.
- Historical consent records must remain read-only from the user interface.

---

## 7. Applicable LGPD Principles

The implementation supports the following LGPD principles:

- transparency
- free access
- adequacy
- necessity
- accountability
- security

### Practical Applications

- the platform identifies the authenticated data subject
- consent is recorded with policy/version reference
- acceptance history is preserved
- personal data is stored in PostgreSQL
- public analytical data remains outside this flow
- future consultation must expose only the user’s own information

---

## 8. Data Subject Rights Prepared by This Story

This story prepares the platform for future support of:

- access to personal data summary
- access to accepted legal document history
- awareness of policy versions accepted
- awareness of acceptance timestamps
- future correction requests
- future deletion/anonymization requests
- future consent revocation requests
- future portability/export requests

### Note

This version focuses on preserving the data required for transparency. Full self-service execution of LGPD rights is not part of this first implementation.

---

## 9. Functional Structure

### 9.1 Current Consent Flow

Current route examples:

```text
/consent
/first-access
```

Expected behavior:

- display pending mandatory consent when required
- record user acceptance
- link acceptance to the authenticated user
- preserve consent event history

### 9.2 Pending Consent Check

Current endpoint example:

```text
/consent/pending
```

Expected behavior:

- return pending documents or clauses that still require acceptance
- support access blocking until required consents are completed

### 9.3 Future Profile / Privacy View

Future route example:

```text
/profile
```

or:

```text
/privacy
```

Expected behavior:

- display personal/account data summary
- display accepted legal documents
- display accepted versions
- display acceptance date/time
- include a short transparency explanation

---

## 10. Technical Definition

### 10.1 Storage

- `PostgreSQL`:
  - users
  - profiles
  - policy versions
  - policy clauses
  - consent logs

- `MongoDB`:
  - does not participate in personal data transparency or consent history

### 10.2 Authenticated User Source

The authenticated user must be resolved through the current session/token mechanism.

The backend must rely on the current authenticated user instead of accepting arbitrary external user identifiers for personal-data consultation.

### 10.3 Consent Source

Consent information must come from structures such as:

- `TB_CONSENT_LOG`
- `TB_POLICY_VERSION`
- `TB_POLICY_CLAUSE`

### 10.4 Immutability

Consent records must be treated as historical records.

A future user-facing view must not allow modification, deletion or overwrite of accepted historical consent records.

---

## 11. Existing and Future Endpoints

### Existing Consent Endpoints

Current endpoint examples:

```text
GET /consent/pending
POST /consent
```

These support pending consent verification and acceptance recording.

### Future Transparency Endpoints

Future endpoint examples:

```text
GET /profile/me
GET /profile/consents
GET /profile/privacy-summary
```

These endpoints may expose read-only user transparency data.

---

## 12. Logs and Audit

In this version, the main audit foundation is the consent history itself.

Future versions may register:

- access to personal data transparency views
- access to consent history views
- failed attempts to access another user’s data

### Logging Rules for Future Implementation

- logs must identify the authenticated actor
- logs must contain date/time
- logs must avoid exposing unnecessary personal data
- logs must remain compatible with append-only audit behavior

---

## 13. Acceptance Criteria

### Supported in This Version

- The system must identify the authenticated user through session/token.
- The system must store user/account data in PostgreSQL.
- The system must store policy versions in PostgreSQL.
- The system must store policy clauses when applicable.
- The system must record consent events linked to the user.
- The system must link consent events to policy versions.
- The system must preserve consent acceptance date/time.
- The system must support pending consent verification.
- The system must preserve consent records as historical records.

### Required for Full User Transparency

- The system must provide a read-only personal data summary for the authenticated user.
- The system must provide a read-only consent history for the authenticated user.
- The system must display accepted Terms of Use and Privacy Policy versions.
- The system must display acceptance timestamps.
- The system must ensure users cannot view another user’s personal data or consent history.
- The interface must display a simple transparency explanation.
- Historical consent records must not be modifiable through the interface.

---

## 14. Out of Scope for This Version

- direct consent revocation by the user
- self-service correction workflow
- automated data portability export
- full privacy request workflow
- legal SLA tracking for rights requests
- full privacy dashboard with case management
- dedicated profile/privacy frontend screen
- privacy-view access audit
- exportable user data report

---

## 15. Future Evolution

Future versions may include:

- `/profile` or `/privacy` frontend route
- `GET /profile/me`
- `GET /profile/consents`
- consent history table for the user
- privacy transparency text section
- active legal documents associated with the account
- data correction request flow
- consent revocation request flow
- anonymization/deletion request flow
- portability/export request flow
- audit log for privacy view access

---

## 16. Final Technical Notes

This story defines the transparency foundation for LGPD consent and personal data visibility.

The current implementation must preserve the authenticated user context and consent history correctly, so that a future user-facing profile or privacy view can expose this information safely.

The first version focuses on the data and authentication foundation. The user-facing consultation screen and read-only profile/consent endpoints are planned as the next layer over this foundation.

---

## 17. Known Technical Risks

- lack of a profile/privacy endpoint may delay user-facing transparency
- exposing encrypted or protected email may require a safe display strategy
- consent records must be joined correctly with policy versions and clauses
- future clause-level display may require UI simplification
- accepting external user identifiers in transparency routes could expose another user’s data

---

## 18. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Consent Flow | Functional | Current user acceptance flow for mandatory documents | N/A | Existing foundation |
| Consent Log Structure | Data | Historical consent records linked to user and policy version | N/A | Existing foundation |
| Profile / Privacy View | UI | Future user-facing transparency screen | N/A | Future evolution |