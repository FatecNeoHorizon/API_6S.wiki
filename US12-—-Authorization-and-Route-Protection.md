## 1. User Story
As an administrator, I want the system to enforce access permissions by profile and protect routes and actions, so that each user can only access the features allowed for their role.

---

## 2. Related Requirements
- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Implement authorization and route protection rules in the platform, ensuring that each authenticated user can access only the screens, actions and API endpoints allowed for their assigned profile.

This story covers:

- profile-based authorization
- route protection
- protected API endpoints
- restriction of administrative features
- blocked access when the user lacks permission
- initial audit of unauthorized access attempts, when applicable

This functionality complements the authentication layer by defining **what the authenticated user is allowed to do** after login.

---

## 4. Consolidated Interpretation

After authentication is in place, the platform must differentiate access according to the user’s profile. This story therefore establishes the **authorization layer** of the application.

The first version does not need a highly granular RBAC model, but it must enforce the minimum separation between the existing profiles and their expected areas of use.

The current profile model already defined in the project is:

- `Administrator`
- `Analyst`
- `Viewer`

This story ensures that:

- administrative screens are restricted
- analytical screens are made available according to profile
- protected routes and endpoints are not accessible to unauthorized users
- the frontend and backend follow the same permission logic

This functionality also strengthens LGPD compliance by ensuring that access to user, consent and administrative data is restricted to appropriate roles.

---

## 5. First Version Scope

This version includes:

- authorization by profile
- frontend route protection
- backend endpoint protection
- access restriction to user management
- access restriction to terms management
- access restriction to LGPD/audit-sensitive areas
- access restriction behavior for unauthorized users
- profile-aware user context after authentication

This version does **not** include:

- full fine-grained RBAC
- custom permissions per user
- dynamic permission editor
- policy-based authorization engine
- hierarchical role management
- delegated administration

---

## 6. Profiles in Scope

Profiles supported in the first version:

- `Administrator`
- `Analyst`
- `Viewer`

### Initial Permission Interpretation

#### Administrator
Must be allowed to access:
- user management
- terms management
- administrative audit-sensitive areas
- platform analytical areas

#### Analyst
Must be allowed to access:
- analytical dashboards
- analytical indicators
- business analysis screens
- geographic visualization screens

Must not be allowed to access:
- user management
- terms management
- administrative-only features

#### Viewer
Must be allowed to access:
- read-only analytical views, when enabled

Must not be allowed to access:
- administrative screens
- data modification flows
- restricted management features

### Note
The first version enforces profile-based access at a practical level. More granular permission rules may be introduced in future stages.

---

## 7. Business Rules

- Only authenticated users may access protected routes.
- Route authorization must be based on the user’s assigned profile.
- Protected backend endpoints must validate both:
  - authentication
  - authorization
- If a user does not have permission to access a route, the system must block access.
- If a user does not have permission to perform an action, the system must deny the operation.
- Administrative routes must be restricted to `Administrator`.
- The same permission logic must be consistently applied in frontend navigation and backend API enforcement.
- Unauthorized users must not gain access through direct URL navigation or direct API calls.
- The permission model must be deterministic and based on the stored user profile.

---

## 8. Applicable LGPD Rules

- Access to personal data and consent-related data must be restricted to authorized profiles only.
- Administrative areas involving sensitive user records must not be exposed to unauthorized users.
- The system must preserve confidentiality by ensuring that user data is visible only within proper authorization boundaries.
- Unauthorized access attempts to sensitive resources should be traceable when relevant.
- Role-based access control must contribute to accountability and prevention principles under LGPD.

---

## 9. Functional Structure

### 9.1 Protected Frontend Routes
Protected routes must validate:
- authenticated user
- assigned profile
- route permission mapping

Examples of restricted routes:
- `/user-management`
- `/terms-management`
- `/audit/*`, when applicable

### 9.2 Protected Backend Endpoints
Protected endpoints must validate:
- authenticated identity
- active account status
- authorized profile for the requested resource/action

### 9.3 Unauthorized Access Behavior
If the user lacks permission, the system must:

- block the route or action
- return an appropriate unauthorized/forbidden response
- optionally redirect the user to an allowed screen
- avoid exposing restricted data in any partial response

---

## 10. Technical Definition

### 10.1 Authorization Source
The authorization decision must be based on:

- authenticated user identity
- stored profile
- route/endpoint permission mapping

### 10.2 Storage
- `PostgreSQL` for:
  - users
  - profiles
  - access-related metadata
- `MongoDB` does not define authorization rules

### 10.3 Minimum Authorization Model
At minimum, the implementation must support:

- profile-to-route mapping
- profile-to-endpoint mapping
- role check at request time
- frontend route guards
- backend authorization guards or middleware

### 10.4 Access Denial
Denied access must not:
- reveal restricted data
- reveal sensitive internal authorization details
- allow inconsistent UI/API behavior

---

## 11. Suggested Endpoints / Protected Resources

### Examples of protected administrative endpoints
- `GET /users`
- `POST /users`
- `PUT /users/{id}`
- `DELETE /users/{id}`
- `GET /terms`
- `POST /terms`
- `PUT /terms/{id}`
- `POST /terms/{id}/publish`

### Examples of analytical endpoints
- dashboards and reports endpoints
- heatmap endpoints
- SAM/TAM analytical endpoints

These must be accessible according to the profile rules defined in the first version.

---

## 12. Logs and Audit

At minimum, the system should be able to register:

- relevant unauthorized access attempts
- administrative access to restricted areas
- critical authorization denials, when applicable

### Logging Rules
- logs must contain date/time
- logs must identify the actor when authenticated
- logs must register the protected resource or route
- logs must not expose sensitive payloads
- logs must preserve traceability for audit purposes

---

## 13. Acceptance Criteria

- The system must restrict protected routes to authenticated users only.
- The system must enforce profile-based access rules.
- The system must restrict administrative screens to `Administrator`.
- The system must block unauthorized access to protected API endpoints.
- The system must apply the same permission logic in frontend and backend.
- The system must not expose restricted content through direct URL access.
- The system must not expose restricted content through direct API access.
- The system must deny unauthorized actions consistently.
- The system must preserve route and endpoint protection after session validation.
- The system must support future evolution to more granular permissions.

---

## 14. Out of Scope for This Stage

- full RBAC matrix editor
- per-user custom permissions
- permission inheritance model
- delegated administration
- dynamic access policy builder
- field-level authorization rules

---

## 15. Final Technical Notes

This story represents the **authorization layer** of the platform and should be implemented as the step that defines what authenticated users are actually allowed to access.

It depends on authentication being correctly in place and prepares the application for:

- secure administrative management
- restricted access to sensitive data
- controlled analytical access by role
- stronger LGPD compliance through access limitation

The first version should remain simple and profile-based, avoiding unnecessary complexity while still enforcing meaningful access separation.

---

## 16. Known Technical Risks

- inconsistent permission logic between frontend and backend may create security gaps
- an undefined route-to-profile matrix may cause ambiguity during implementation
- missing backend enforcement may allow access through direct API calls
- over-simplified profile rules may require refactoring when permission granularity increases

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Protected Routes | Frontend / Architecture | Route-level access restrictions by profile | N/A | In definition |
| Authorization Middleware / Guards | Backend | Enforcement of profile-based access on protected endpoints | N/A | In definition |
| User Profiles Definition | Functional Model | Initial role definitions for Administrator, Analyst and Viewer | N/A | Existing reference |