## 1. User Story

As an administrator, I want the system to enforce access permissions by profile and protect routes and sensitive actions, so that each user can only access the features allowed for their role.

---

## 2. Related Requirements

- RF07 — User, Profile, Login and First Access Management
- RF10 — LGPD Compliance and Consent Management
- RF11 — Dual-Database Storage Architecture
- RNF06 — Security and Protection of Sensitive Data
- RNF07 — Auditability and Immutability of Sensitive Records

---

## 3. Functional Objective

Implement the authorization layer of the platform using the authenticated user context and the user profile associated with the session/token.

The objective of this functionality is to allow the system to:

- identify the authenticated user
- read the user profile from the authenticated context
- protect frontend routes from unauthenticated access
- restrict administrative screens by profile
- protect sensitive backend endpoints with authorization guards
- keep frontend and backend access rules aligned
- prepare the platform for future audit of unauthorized access attempts

This story complements authentication by defining what each authenticated user is allowed to access.

---

## 4. Consolidated Interpretation

This story represents the permission and authorization layer of the application.

The platform uses authentication to identify the user and profile-based authorization to control access to protected areas. The authorization model starts with a simple profile-based approach and may evolve later into more granular RBAC.

The first version establishes the foundation through:

- token/session authentication
- current-user resolution
- profile available in the authenticated context
- frontend protected routes
- frontend role-based route guards
- backend authorization guard for administrative access
- administrative protection already applied to some sensitive endpoints

The expected evolution is to apply the same authorization rule consistently to all sensitive endpoints, especially administrative user management APIs.

---

## 5. First Version Scope

This version includes:

- authentication-based access to protected frontend routes
- profile-aware frontend routing
- `ProtectedRoute` for authenticated areas
- `RoleRequiredRoute` or equivalent for administrative areas
- backend current-user resolution
- backend `require_admin` guard or equivalent
- administrative protection for terms-related backend routes
- profile information available in the session/token context
- foundation for consistent frontend/backend permission enforcement

This version does not include:

- full RBAC matrix editor
- custom permissions per user
- dynamic permission management
- field-level authorization
- delegated administration
- complete unauthorized-access audit trail
- fully centralized permission policy engine

---

## 6. Profiles in Scope

The authorization model is based on application profiles.

Current or expected profiles may include:

- `ADMIN`
- `ANALYST`
- `MANAGER`

The functional profile model may be normalized as:

- `Administrator`
- `Analyst`
- `Viewer`

### Initial Permission Interpretation

#### Administrator / ADMIN

Can access:

- administrative screens
- user management
- terms management
- analytical areas

#### Analyst / ANALYST

Can access:

- analytical dashboards
- analytical indicators
- business analysis screens
- geographic visualization screens

Cannot access:

- administrative user management
- terms management
- restricted administrative actions

#### Viewer / Read-Only Profile

Can access:

- read-only analytical views, when enabled

Cannot access:

- administrative screens
- data modification flows
- restricted management features

### Note

If `MANAGER` remains in the implementation, its permissions must be explicitly defined in the profile matrix.

---

## 7. Business Rules

- Only authenticated users may access protected application routes.
- The frontend must block access to protected routes when the user is not authenticated.
- The frontend must restrict administrative routes according to the user profile.
- Backend endpoints that expose sensitive or administrative resources must validate authorization.
- Frontend restrictions must be matched by backend endpoint protection.
- Direct API calls must not bypass administrative restrictions.
- Administrative terms endpoints must require administrator access.
- User management endpoints must require administrator access.
- The permission model must be deterministic and based on the authenticated user profile.
- A future audit layer may register relevant unauthorized access attempts.

---

## 8. Applicable LGPD Principles

This functionality supports:

- security
- prevention
- accountability
- necessity
- access limitation

### Practical Applications

- access to personal user data is restricted to authorized profiles
- administrative operations are not exposed to unauthorized users
- sensitive data is protected at API level, not only by frontend navigation
- user, consent and terms management areas require appropriate authorization

---

## 9. Functional Structure

### 9.1 Protected Frontend Routes

Protected frontend routes validate:

- authenticated session
- assigned profile
- allowed route mapping

Examples:

```text
/dashboard/*
/dashboard/usuarios
/dashboard/termos
```

Expected behavior:

- unauthenticated users are redirected to login
- unauthorized users are blocked or redirected to an allowed screen
- restricted navigation items should not expose unavailable actions

### 9.2 Protected Backend Endpoints

Protected backend endpoints validate:

- authenticated identity
- active user/session state
- authorized profile for the requested action

Administrative endpoints must use guards such as:

```text
get_current_user
require_admin
```

### 9.3 Unauthorized Access Behavior

If access is denied, the system must:

- block the route or action
- return an appropriate forbidden response
- avoid exposing restricted data
- avoid returning partial sensitive payloads

---

## 10. Technical Definition

### 10.1 Authorization Source

Authorization decisions use:

- authenticated user identity
- profile loaded from token/session or user context
- route/endpoint permission mapping

### 10.2 Storage

- `PostgreSQL`:
  - users
  - profiles
  - access-related metadata

- `MongoDB`:
  - does not define authorization rules

### 10.3 Minimum Authorization Model

The first version must support:

- frontend route guard for authenticated users
- frontend route guard for profile-based access
- backend current-user dependency
- backend admin guard
- consistent administrative endpoint protection

### 10.4 Profile Matrix

The project must maintain a simple profile matrix indicating which profiles can access:

- dashboards
- user management
- terms management
- analytical features
- sensitive administrative resources

---

## 11. Protected Resources

### Administrative Frontend Routes

Examples:

```text
/dashboard/usuarios
/dashboard/termos
```

### Administrative Backend Endpoints

Examples:

```text
/users
/admin/terms/*
```

### Analytical Resources

Analytical endpoints and dashboards may require authenticated access according to the platform access model.

Examples:

```text
DEC/FEC indicators
loss indicators
TAM/SAM indicators
heatmap or geographic views
```

---

## 12. Logs and Audit

In this version, authorization audit may remain limited to application logging.

Future versions may add structured records for:

- unauthorized access attempts
- administrative access to sensitive resources
- repeated denied access events
- direct API attempts without sufficient profile

### Logging Rules for Future Implementation

- identify authenticated actor when available
- record date/time
- record protected resource
- avoid logging sensitive payloads
- preserve audit compatibility

---

## 13. Acceptance Criteria

### Supported in This Version

- The system must restrict protected frontend routes to authenticated users.
- The system must provide user profile information in the authenticated context.
- The frontend must support profile-based route protection.
- Administrative frontend routes must be restricted by profile.
- The backend must provide a current-user resolver.
- The backend must provide an administrator authorization guard.
- Terms administration endpoints must require administrator authorization.

### Required for Complete Authorization Coverage

- User management backend endpoints must require administrator authorization.
- Frontend and backend permission rules must follow the same profile matrix.
- Direct API access must not expose administrative resources to unauthorized users.
- Analytical endpoints must have an explicit authentication/authorization decision.
- The role model must be normalized or documented, including whether `MANAGER` is official.
- Relevant unauthorized access attempts may be logged when audit scope is enabled.

---

## 14. Out of Scope for This Version

- full RBAC matrix editor
- per-user custom permissions
- permission inheritance model
- delegated administration
- dynamic access policy builder
- field-level authorization rules
- complete structured audit of every denied access attempt

---

## 15. Future Evolution

Future versions may include:

- centralized permission matrix shared by frontend and backend
- backend authorization on all sensitive endpoints
- normalization of profiles to `Administrator`, `Analyst` and `Viewer`
- explicit definition of `MANAGER`, if retained
- authentication requirement for all analytical APIs
- structured audit of denied access attempts
- permission management screen
- granular RBAC
- field-level authorization
- delegated administration

---

## 16. Final Technical Notes

This story defines the authorization foundation of the platform.

The implementation already relies on authenticated user context, profile-aware frontend routes and backend authorization guards. The next layer is to apply backend protection consistently to every sensitive endpoint, especially user management, and to keep the frontend and backend aligned through a simple profile matrix.

---

## 17. Known Technical Risks

- frontend-only protection may allow unauthorized access through direct API calls
- inconsistent use of backend guards may expose administrative resources
- undefined profile mapping may create permission ambiguity
- keeping `MANAGER` without formal definition may diverge from the expected role model
- analytical endpoints without explicit access rules may weaken the platform security model

---

## 18. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Protected Routes | Frontend / Architecture | Route-level access restrictions by profile | N/A | Existing foundation |
| Authorization Guards | Backend | Current-user and administrator guards for protected endpoints | N/A | Existing foundation |
| User Profiles Definition | Functional Model | Initial role definitions and access matrix | N/A | In definition |




| Recurso / Funcionalidade | ADMIN | MANAGER | ANALYST |
|---|---:|---:|---:|
| Login, logout e recuperação de senha | Sim | Sim | Sim |
| Primeiro acesso e aceite dos próprios termos | Sim | Sim | Sim |
| Dashboard de indicadores | Sim | Sim | Sim |
| Indicadores DEC/FEC e perdas | Sim | Sim | Sim |
| TAM/SAM e análises comerciais | Sim | Sim | Sim |
| Heatmap / visualização geográfica | Sim | Sim | Sim |
| Estrutura das redes | Sim | Sim | Sim |
| Consulta de dados analíticos | Sim | Sim | Sim |
| Upload de arquivos ANEEL/BDGD | Sim | Sim | Sim |
| Gestão de usuários | Sim | Sim | Não |
| Criar usuários | Sim | Sim | Não |
| Editar usuários | Sim | Sim | Não |
| Ativar/inativar usuários | Sim | Sim | Não |
| Listar usuários | Sim | SIm | Não |
| Gestão de perfis | Sim | Sim | Não |
| Gestão de termos e políticas | Sim | Sim | Não |
| Criar versões de termos | Sim | Sim | Não |
| Criar/editar cláusulas de termos | Sim | SIm | Não |
| Consultar administração de termos | Sim | Sim | Não |
| Histórico de aceite de termos dos usuários | Sim | Não | Não |
| Dados LGPD sensíveis / consentimentos | Sim | Não | Não |
| Alterar os próprios dados de perfil | Sim | Sim | Sim |
| Acessar recursos administrativos sensíveis | Sim | Não | Não |

Resumo dos perfis:

| Perfil | Regra geral |
|---|---|
| ADMIN | Dono/admin Horizon. Pode tudo, incluindo LGPD, usuários, termos, uploads e áreas analíticas. |
| MANAGER | Administrador Tecsys. Pode operar o sistema e fazer upload/análises, mas não acessa usuários, termos ou rotas LGPD. |
| ANALYST | Operacional/visualizador. Acessa dashboards, heatmap, estrutura de redes e próprios dados, sem gestão administrativa nem upload. 