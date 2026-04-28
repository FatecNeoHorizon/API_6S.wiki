## 1. User Story
As a user, I want visibility and transparency over my personal data and accepted legal documents, so that I can understand how my information is handled and which consents are currently associated with my account.

---

## 2. Related Requirements
- RF10 — LGPD Compliance and Consent Management
- RF12 — Terms, Policies and Acceptance History Management
- RF07 — User, Profile, Login and First Access Management
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Provide a user-facing transparency and consent management layer that allows authenticated users to view their personal data, review accepted legal documents and understand the current consent context associated with their account.

This story covers:

- visibility of the personal data stored for the user
- visibility of accepted terms and privacy policy versions
- display of acceptance date/time and document version
- transparency about how the user’s data is handled
- preparation for future data subject rights flows

This functionality must ensure that the platform goes beyond internal compliance and also offers the user a clear and auditable view of their own consent and personal data context.

---

## 4. Consolidated Interpretation

This story represents the **user-facing LGPD transparency layer** of the platform.

While previous stories established login, user management, terms management and audit foundations, this story focuses on making that information visible and understandable to the data subject.

The feature is not yet a full self-service privacy portal, but it must provide the minimum transparency required so the user can understand:

- which personal data is stored
- which legal documents were accepted
- when the acceptance occurred
- which version of each document was accepted
- that the system stores and protects this information under LGPD rules

This story therefore bridges internal compliance structures and external user-facing transparency.

---

## 5. First Version Scope

This version includes:

- display of the user’s own personal data
- display of profile information
- display of accepted Terms of Use and Privacy Policy versions
- display of acceptance date/time
- display of the active legal documents associated with the account context
- transparency text or section explaining basic data handling
- user access to their own consent history in a simplified format

This version does **not** include:

- full self-service correction flow
- direct self-service revocation of consent
- automated portability export
- full privacy request management
- advanced privacy dashboard
- complete request workflow for Art. 18 rights

---

## 6. Business Rules

- Users may only access their own personal data and consent information.
- The platform must display the minimum personal data stored for the user.
- The platform must display the versions of legal documents accepted by the user.
- The platform must display the acceptance timestamp for each accepted document.
- The platform must not allow the user to alter immutable consent history directly.
- If future revocation exists, it must be implemented as a new event, not as a mutation of the original acceptance.
- Transparency information must be clear enough for the user to understand what data is held and why.
- This first version may focus on consultation and visibility rather than full self-service action.

---

## 7. Applicable LGPD Rules

- The implementation must reinforce:
  - transparency
  - free access
  - adequacy
  - necessity
  - accountability
- Users must be able to understand which personal data is stored.
- Users must be able to identify which policies they accepted.
- The system must preserve immutable proof of consent.
- Personal data must be shown only to the authenticated data subject.
- Sensitive internal records must not be overexposed beyond what is needed for user understanding.
- The functionality must prepare the path for future implementation of the rights defined in Art. 18 of the LGPD.

---

## 8. Data Subject Rights Prepared by This Story

This story must prepare visibility for future support of:

- access to personal data
- information about accepted policies
- awareness of stored account data
- awareness of acceptance history
- future correction requests
- future deletion/anonymization requests
- future consent revocation requests

### Note
This first version is focused on **visibility and transparency**, not on the full execution of all rights.

---

## 9. Functional Structure

### 9.1 My Profile / Personal Data View
**Route:** `/profile` or equivalent user-facing account route  
**Access:** Authenticated user, own account only

#### Components
- user identity block
- personal data summary
- account profile/role
- account status, when applicable
- informational section about data handling

#### Expected Fields
- full name
- email
- profile/role

### 9.2 Accepted Terms and Policies View
#### Components
- list of accepted documents
- document type
- accepted version
- acceptance date/time
- status or historical context, when applicable

### 9.3 Transparency Section
#### Components
- summary explaining what data is stored
- explanation of why the data is stored
- note about legal document acceptance
- note about how requests may be handled in future versions

---

## 10. Technical Definition

### 10.1 Storage
- `PostgreSQL` for:
  - users
  - profiles
  - accepted terms/policies
  - consent history
- `MongoDB` does not participate in this functionality

### 10.2 Consent Source
The information displayed must come from the official consent and policy structures, such as:

- `TB_POLICY_VERSION`
- `TB_POLICY_CLAUSE`, when applicable
- `TB_CONSENT_LOG`

### 10.3 Visibility Rule
The user must only be able to read:
- their own personal data
- their own accepted document history
- their own relevant consent information

### 10.4 Immutability
Displayed consent records must reflect immutable source records.
The user must not be able to overwrite or delete accepted historical entries from the interface.

---

## 11. Suggested Endpoints

### GET `/profile/me`
- returns the authenticated user’s personal data summary

### GET `/profile/consents`
- returns the accepted legal documents and their metadata

### GET `/profile/privacy-summary`
- returns the privacy/transparency summary shown to the user

---

## 12. Logs and Audit

At minimum, the system should be able to register:

- access to personal data transparency views, when needed for auditing
- access to consent history views, when required by policy
- relevant failed attempts to access another user’s data, if applicable

### Logging Rules
- logs must contain date/time
- logs must identify the authenticated actor
- logs must not expose unnecessary personal data in support logs
- logs must remain compatible with the append-only audit model when applicable

---

## 13. Acceptance Criteria

- The system must allow the authenticated user to view their own personal data summary.
- The system must allow the authenticated user to view the accepted Terms of Use and Privacy Policy versions.
- The system must display the acceptance timestamp of each accepted document.
- The system must not allow a user to view another user’s personal data or consent history.
- The system must not allow modification of immutable acceptance history through the interface.
- The system must display transparency information explaining the stored data context.
- The system must use PostgreSQL as the source of personal data and consent information.
- The functionality must prepare the platform for future LGPD rights expansion.

---

## 14. Out of Scope for This Stage

- direct consent revocation by the user
- full self-service correction workflow
- automated data portability export
- full privacy request workflow
- legal SLA tracking for rights requests
- full privacy dashboard with case management

---

## 15. Final Technical Notes

This story represents the **user-facing transparency layer** of LGPD compliance.

Its role is to ensure that the user can understand:

- what personal data the platform stores
- which legal documents were accepted
- when the acceptance occurred
- how this information is linked to their account

This feature should remain focused on transparency and consultation in the first version, while preparing the path for deeper data subject rights workflows in later iterations.

---

## 16. Known Technical Risks

- exposing too much internal consent structure may reduce usability
- showing too little information may weaken LGPD transparency goals
- inconsistent linkage between consent records and displayed versions may confuse users
- future clause-level detail may require UI restructuring

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| My Profile Screen | UI | User-facing screen for personal data and account information | _insert artifact link when available_ | In definition |
| Consent History View | Functionality | User-facing view of accepted documents and acceptance timestamps | N/A | In definition |
| Privacy Transparency Section | Functional Content | Informational block explaining stored data and accepted policies | N/A | In definition |
