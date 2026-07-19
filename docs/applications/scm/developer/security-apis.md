# SCM Security APIs

The SCM Security APIs support SCM user enablement, role configuration, permission configuration, access-scope assignment, approval authority and access impact analysis.

This page is organized by endpoint. Each endpoint keeps its purpose, permission, frontend usage, request body, response body and database impact together so developers and functional configurators can understand one operation without jumping across the page.

!!! warning "Configuration APIs, not login APIs"
    These endpoints configure SCM application access after platform authentication. They do not issue access tokens, authenticate passwords or replace the Authorization Server. Every `/api/scm/**` request must first pass the OAuth2 resource-server gate.

## Security Boundary

SCM access is evaluated in layers. Passing one layer does not imply that the next layer will pass.

```mermaid
flowchart TB
  TOKEN[Bearer JWT] --> PLATFORM{ROLE_SCM_USER?}
  PLATFORM -->|No| DENY_PLATFORM[Reject At Resource Server]
  PLATFORM -->|Yes| PRINCIPAL[Resolve Principal Name]
  PRINCIPAL --> SCM_USER{Active SCM User?}
  SCM_USER -->|No| DENY_PROFILE[Reject SCM Profile]
  SCM_USER -->|Yes| PERMISSION[Evaluate Active Role Grants]
  PERMISSION --> SCOPE[Evaluate BU / Warehouse / Department Scope]
  SCOPE --> STATE[Evaluate Ownership / Task / Document State]
  STATE --> ALLOW[Allow Business Operation]
```

| Layer | Source | Typical Failure |
|---|---|---|
| Platform authentication | JWT validation in Spring Security | `401 Unauthorized` |
| Platform application authority | JWT authority `ROLE_SCM_USER` | `403` with OAuth2 `insufficient_scope` |
| SCM user enablement | Active `scm_user_security_status` row with status `ACTIVE` | `403` stating that the SCM user is not active/configured |
| SCM capability | Active user-role, role, role-permission and permission chain | `403` with `Missing SCM permission: ...` |
| Data scope | Business unit, warehouse or department access rows | `403` naming the missing target scope |
| Transaction context | Ownership, approval task, amount authority and lifecycle state | `403` or `409`, depending on the violated rule |

The JWT principal is resolved from `preferred_username`, then `username`, then JWT subject. That value must match the SCM `userName`; otherwise the platform token can be valid while `/security/me` still fails.

## Endpoint Catalogue

### Current User And User Administration

| Method | Path | SCM Permission | Purpose |
|---|---|---|---|
| `GET` | `/api/scm/security/me` | Active SCM profile | Return the current principal effective SCM profile |
| `POST` | `/api/scm/security/users` | `SECURITY_ACCESS_MANAGE` | Create an SCM security status record |
| `POST` | `/api/scm/security/users/onboard-employee` | `SECURITY_ACCESS_MANAGE` | Enable an active HCM employee and optionally synchronize login/access |
| `GET` | `/api/scm/security/login-users/{userName}` | `SECURITY_USER_READ` | Inspect the linked Authorization Server user |
| `GET` | `/api/scm/security/users` | `SECURITY_USER_READ` | List SCM security users |
| `GET` | `/api/scm/security/users/{userName}` | `SECURITY_USER_READ` | Read one SCM security profile |
| `GET` | `/api/scm/security/users/{userName}/effective-access` | `SECURITY_USER_READ` | Preview profile, visible menu and route access |
| `PATCH` | `/api/scm/security/users/{userName}/status` | `SECURITY_ACCESS_MANAGE` | Change SCM user status |

### Role, Permission And Assignment

| Method | Path | SCM Permission | Purpose |
|---|---|---|---|
| `POST` | `/api/scm/security/roles` | `SECURITY_ACCESS_MANAGE` | Create a non-system role |
| `PUT` | `/api/scm/security/roles/{roleId}` | `SECURITY_ACCESS_MANAGE` | Update role metadata or active state |
| `GET` | `/api/scm/security/roles` | `SECURITY_ROLE_READ` | List roles with assigned permissions |
| `GET` | `/api/scm/security/roles/{roleId}/impact` | `SECURITY_ROLE_READ` | Preview affected users, menu and routes |
| `POST` | `/api/scm/security/permissions` | `SECURITY_ACCESS_MANAGE` | Create a non-system permission |
| `GET` | `/api/scm/security/permissions` | `SECURITY_PERMISSION_READ` | List permissions with assigned roles |
| `GET` | `/api/scm/security/permissions/{permissionId}/impact` | `SECURITY_PERMISSION_READ` | Preview role and navigation impact |
| `POST` | `/api/scm/security/roles/{roleId}/permissions` | `SECURITY_ACCESS_MANAGE` | Replace the role permission set |
| `POST` | `/api/scm/security/users/{userName}/roles` | `SECURITY_ACCESS_MANAGE` | Replace the user role set |

### Scope And Approval Authority

| Method | Path | SCM Permission | Purpose |
|---|---|---|---|
| `POST` | `/api/scm/security/users/{userName}/business-units` | `SECURITY_ACCESS_MANAGE` | Replace BU assignments for one access type |
| `POST` | `/api/scm/security/users/{userName}/warehouses` | `SECURITY_ACCESS_MANAGE` | Replace warehouse assignments for one access type |
| `POST` | `/api/scm/security/users/{userName}/departments` | `SECURITY_ACCESS_MANAGE` | Replace department assignments for one access type |
| `POST` | `/api/scm/security/users/{userName}/approval-authority` | `SECURITY_ACCESS_MANAGE` | Add an approval-authority scope |
| `DELETE` | `/api/scm/security/users/{userName}/approval-authority/{approvalAuthorityId}` | `SECURITY_ACCESS_MANAGE` | Soft-remove one authority |

## Common Rules

| Area | Detail |
|---|---|
| Base path | `/api/scm/security` |
| Controller | `ScmSecurityController` |
| Platform authority | `ROLE_SCM_USER` is required for `/api/scm/**` |
| Response wrapper | All endpoints return `ApiResponse<T>` |
| Frontend API client | `z7_unif_scm_ui/src/api/scm/security.ts` |
| Functional screen | `z7_unif_scm_ui/src/pages/SecurityAdminPage.tsx` |
| Current user context | `z7_unif_scm_ui/src/security/ScmSecurityContext.tsx` |

```json
{
  "statusCode": 200,
  "status": "SUCCESS",
  "message": "Operation message",
  "data": {}
}
```

| Convention | Behavior |
|---|---|
| Authentication | Send `Authorization: Bearer <access-token>`; the gateway may relay this token |
| Content type | Mutating requests use `Content-Type: application/json` |
| Identifier encoding | URL-encode `userName` path values |
| Codes | Role, permission, status and access-type codes are normalized to uppercase where the service applies normalization |
| Deletion | Security assignments are generally deactivated through `active_flag`, preserving history |
| Audit actor | `created_by`/`updated_by` and security audit entries use the authenticated principal |
| Transactions | Mutating service methods are transactional for SCM database changes |
| Empty assignment list | Means remove/deactivate the existing assignment set in replacement endpoints |

!!! danger "Assignment endpoints replace state"
    `POST .../roles`, `POST .../permissions`, and the three data-scope assignment endpoints are not append-only operations. Send the complete intended set. An empty list intentionally removes the applicable active assignments.

## Current User Context

### Get Current SCM User

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/me` |
| Controller method | `me` |
| Backend service | `ScmAuthorizationService.getCurrentUserProfile()` |
| Required SCM permission | Active SCM user profile; no admin read permission |
| Frontend usage | `getCurrentScmSecurityUser()`; loaded by `ScmSecurityContext.tsx` |
| DB impact | Reads current user security status, active roles, active permissions and access scopes |

Request body: none.

Response data: `ScmUserSecurityResponse`

| Field | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM user identifier, usually employee/person number |
| `statusCode` | `String` | SCM security status |
| `remarks` | `String` | Functional/admin note |
| `activeFlag` | `String` | Active flag |
| `roles` | `List<ScmRoleResponse>` | Active assigned roles |
| `permissions` | `List<ScmPermissionResponse>` | Effective permissions from active role mappings |
| `businessUnits` | `List<DataAccessResponse>` | BU access scopes |
| `warehouses` | `List<DataAccessResponse>` | Warehouse access scopes |
| `departments` | `List<DataAccessResponse>` | Department access scopes |
| `approvalAuthorities` | `List<ApprovalAuthorityResponse>` | Approval authority scopes |

## User Management

### Create SCM User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users` |
| Controller method | `createUser` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `createSecurityUser(payload)` |
| DB impact | Reads existing user status; writes `scm_user_security_status` and `scm_security_audit_log` |

Request body: `CreateScmUserRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `userName` | `String` | Required, max 150 | Authenticated username/person number used by SCM |
| `statusCode` | `String` | Required, max 100, uppercase snake-case | Common values include `ACTIVE`, `INACTIVE`, `BLOCKED` |
| `remarks` | `String` | Optional, max 500 | Functional/admin note |

```json
{
  "userName": "EMP00123",
  "statusCode": "ACTIVE",
  "remarks": "Enabled for SCM"
}
```

Response data: `ScmUserSecurityResponse` with the created SCM user profile, assigned roles, effective permissions and access scopes.

### Onboard Employee For SCM

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/onboard-employee` |
| Controller method | `onboardEmployee` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `onboardSecurityEmployee(payload)` |
| DB impact | Reads employee/auth integration data and SCM security status; writes `scm_user_security_status`, assignment tables and `scm_security_audit_log`; may create/enable Authorization Server login user |

Request body: `OnboardScmEmployeeRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `personNumber` | `String` | Required, max 150 | Employee/person number; becomes SCM `userName` |
| `createLoginUser` | `Boolean` | Optional | When true, SCM also calls Authorization Server user enablement |
| `temporaryPassword` | `String` | Optional, max 200 | Sensitive; never place real values in documentation, screenshots or tickets |
| `authRoles` | `List<String>` | Optional, item max 50 | Authorization Server roles; frontend defaults to `USER` |
| `roleIds` | `List<Long>` | Optional | SCM roles assigned during onboarding |
| `businessUnitIds` | `List<Long>` | Optional | Initial BU access |
| `departmentIds` | `List<Long>` | Optional | Initial department access |
| `warehouseIds` | `List<Long>` | Optional | Initial warehouse access |
| `accessTypeCode` | `String` | Optional, max 100 | Common values: `READ`, `WRITE`, `APPROVE`, `ADMIN` |
| `remarks` | `String` | Optional, max 500 | SCM user note |

```json
{
  "personNumber": "EMP00123",
  "createLoginUser": true,
  "temporaryPassword": "<temporary-password>",
  "authRoles": ["USER"],
  "roleIds": [21],
  "businessUnitIds": [1],
  "departmentIds": [10],
  "warehouseIds": [5],
  "accessTypeCode": "READ",
  "remarks": "SCM onboarding"
}
```

Response data: `ScmUserSecurityResponse` for the onboarded employee.

### Get Authorization Login User

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/login-users/{userName}` |
| Controller method | `getLoginUser` |
| Required SCM permission | `SECURITY_USER_READ` |
| Frontend usage | `getAuthLoginUser(userName)` |
| DB impact | Reads Authorization Server/login-user integration data; no SCM write |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | Login username/person number |

Request body: none.

Response data: `AuthLoginUserResponse` or `null`

| Field | Type | Notes |
|---|---|---|
| `username` | `String` | Login username |
| `enabled` | `Boolean` | Login enabled flag |
| `fullName` | `String` | Display name |
| `email` | `String` | Email |
| `phone` | `String` | Phone |
| `roles` | `List<String>` | Authorization Server roles |

### List SCM Users

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/users` |
| Controller method | `getUsers` |
| Required SCM permission | `SECURITY_USER_READ` |
| Frontend usage | `getSecurityUsers()` |
| DB impact | Reads `scm_user_security_status`, `scm_user_role`, `scm_role`, `scm_role_permission`, `scm_permission` and access-scope tables |

Request body: none.

Response data: `List<ScmUserSecurityResponse>`.

### Get SCM User

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/users/{userName}` |
| Controller method | `getUser` |
| Required SCM permission | `SECURITY_USER_READ` |
| Frontend usage | Security user detail/selection flows in `SecurityAdminPage.tsx` |
| DB impact | Reads one SCM user profile, active roles, active permissions and access scopes |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: none.

Response data: `ScmUserSecurityResponse`.

### Get User Effective Access

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/users/{userName}/effective-access` |
| Controller method | `getUserEffectiveAccess` |
| Required SCM permission | `SECURITY_USER_READ` |
| Frontend usage | `getUserEffectiveAccess(userName)` for impact/preview views |
| DB impact | Reads user security profile, active menus and route access derived from active permissions |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: none.

Response data: `ScmUserEffectiveAccessResponse`

| Field | Type | Notes |
|---|---|---|
| `user` | `ScmUserSecurityResponse` | Effective SCM user profile |
| `visibleMenu` | `List<NavigationMenuItemResponse>` | Menu visible to the user |
| `routeAccess` | `List<NavigationRouteAccessResponse>` | Routes allowed by active permissions |

### Update SCM User Status

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/security/users/{userName}/status` |
| Controller method | `updateUserStatus` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `updateSecurityUserStatus(userName, payload)` |
| DB impact | Reads existing SCM user status; updates `scm_user_security_status`; writes `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `UpdateUserStatusRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `statusCode` | `String` | Required, max 100, uppercase snake-case | New SCM user status |
| `reason` | `String` | Optional, max 500 | Audit/update reason |

```json
{
  "statusCode": "INACTIVE",
  "reason": "Transferred out of SCM function"
}
```

Response data: `ScmUserSecurityResponse` with updated status.

## Role Management

### Create Role

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/roles` |
| Controller method | `createRole` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `createSecurityRole(payload)` |
| DB impact | Reads role uniqueness/existing role state; writes `scm_role` and `scm_security_audit_log` |

Request body: `CreateRoleRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `roleCode` | `String` | Required, max 100, uppercase snake-case | Unique SCM role code |
| `roleName` | `String` | Required, max 200 | Display name |
| `description` | `String` | Optional, max 500 | Functional description |

```json
{
  "roleCode": "SCM_SAMPLE_ROLE",
  "roleName": "SCM Sample Role",
  "description": "Example role for documentation"
}
```

Response data: `ScmRoleResponse`.

### Update Role

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/security/roles/{roleId}` |
| Controller method | `updateRole` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `updateSecurityRole(roleId, payload)` |
| DB impact | Reads existing role; updates `scm_role`; writes `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `roleId` | `Long` | SCM role primary key |

Request body: `UpdateRoleRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `roleName` | `String` | Required, max 200 | Display name |
| `description` | `String` | Optional, max 500 | Functional description |
| `activeFlag` | `String` | Optional | `Y` or `N`; system roles cannot be deactivated by normal configuration |

Response data: `ScmRoleResponse`.

### List Roles

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/roles` |
| Controller method | `getRoles` |
| Required SCM permission | `SECURITY_ROLE_READ` |
| Frontend usage | `getSecurityRoles()` |
| DB impact | Reads `scm_role`, `scm_role_permission` and `scm_permission` |

Request body: none.

Response data: `List<ScmRoleResponse>`.

`ScmRoleResponse` fields:

| Field | Type | Notes |
|---|---|---|
| `roleId` | `Long` | Role primary key |
| `roleCode` | `String` | Functional role code |
| `roleName` | `String` | Display name |
| `description` | `String` | Functional description |
| `systemFlag` | `String` | `Y` for system-managed role |
| `activeFlag` | `String` | Active flag |
| `permissions` | `List<ScmPermissionResponse>` | Role permissions |

### Get Role Impact

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/roles/{roleId}/impact` |
| Controller method | `getRoleImpact` |
| Required SCM permission | `SECURITY_ROLE_READ` |
| Frontend usage | `getRoleImpact(roleId)` |
| DB impact | Reads role, assigned permissions, assigned users, visible menu and route access |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `roleId` | `Long` | SCM role primary key |

Request body: none.

Response data: `ScmRoleImpactResponse`

| Field | Type | Notes |
|---|---|---|
| `role` | `ScmRoleResponse` | Role being analyzed |
| `permissions` | `List<ScmPermissionResponse>` | Permissions granted by the role |
| `users` | `List<ScmUserSecurityResponse>` | Users assigned to the role |
| `visibleMenu` | `List<NavigationMenuItemResponse>` | Menus made visible by role permissions |
| `routeAccess` | `List<NavigationRouteAccessResponse>` | Routes made accessible by role permissions |

## Permission Management

### Create Permission

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/permissions` |
| Controller method | `createPermission` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `createSecurityPermission(payload)` |
| DB impact | Reads permission uniqueness/existing permission state; writes `scm_permission` and `scm_security_audit_log` |

Request body: `CreatePermissionRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `permissionCode` | `String` | Required, max 150, uppercase snake-case | Code used in backend `requirePermission` checks |
| `permissionName` | `String` | Required, max 200 | Display name |
| `moduleName` | `String` | Required, max 100 | Functional module label |
| `moduleCode` | `String` | Optional, max 100, uppercase snake-case when present | Catalog module code |
| `permissionCategoryCode` | `String` | Optional, max 100, uppercase snake-case when present | Category such as `VIEW`, `CREATE`, `MANAGE`, `APPROVE` |
| `transactionTypeCode` | `String` | Optional, max 100, uppercase snake-case when present | Workflow/approval transaction type |
| `description` | `String` | Optional, max 500 | Permission description |

Response data: `ScmPermissionResponse`.

### List Permissions

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/permissions` |
| Controller method | `getPermissions` |
| Required SCM permission | `SECURITY_PERMISSION_READ` |
| Frontend usage | `getSecurityPermissions()` |
| DB impact | Reads `scm_permission`, `scm_role_permission` and `scm_role` |

Request body: none.

Response data: `List<ScmPermissionResponse>`.

`ScmPermissionResponse` fields:

| Field | Type | Notes |
|---|---|---|
| `permissionId` | `Long` | Permission primary key |
| `permissionCode` | `String` | Code used by backend and frontend checks |
| `permissionName` | `String` | Display name |
| `moduleName` | `String` | Functional module label |
| `moduleCode` | `String` | Normalized module code |
| `permissionCategoryCode` | `String` | Permission category |
| `transactionTypeCode` | `String` | Optional transaction type |
| `description` | `String` | Functional description |
| `systemFlag` | `String` | `Y` for system-managed permission |
| `activeFlag` | `String` | Active flag |
| `roles` | `List<ScmRoleResponse>` | Roles using this permission |

### Get Permission Impact

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/security/permissions/{permissionId}/impact` |
| Controller method | `getPermissionImpact` |
| Required SCM permission | `SECURITY_PERMISSION_READ` |
| Frontend usage | `getPermissionImpact(permissionId)` |
| DB impact | Reads permission, roles, menu bindings and route access linked to the permission |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `permissionId` | `Long` | SCM permission primary key |

Request body: none.

Response data: `ScmPermissionImpactResponse`

| Field | Type | Notes |
|---|---|---|
| `permission` | `ScmPermissionResponse` | Permission being analyzed |
| `roles` | `List<ScmRoleResponse>` | Roles containing the permission |
| `menuItems` | `List<NavigationMenuAdminResponse>` | Menu entries bound to the permission |
| `routeAccess` | `List<NavigationRouteAccessResponse>` | Routes enabled by the permission |

## Role and User Assignment

### Assign Permissions To Role

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/roles/{roleId}/permissions` |
| Controller method | `assignPermissionsToRole` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignPermissionsToRole(roleId, payload)` |
| DB impact | Reads role and permission validity; replaces/writes `scm_role_permission`; writes `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `roleId` | `Long` | SCM role primary key |

Request body: `IdListRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `ids` | `List<Long>` | Required | Permission IDs to assign to the role |

```json
{
  "ids": [101, 102, 103]
}
```

Response data: `null`.

### Assign Roles To User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/{userName}/roles` |
| Controller method | `assignRolesToUser` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignRolesToUser(userName, payload)` |
| DB impact | Reads SCM user and role validity; replaces/writes `scm_user_role`; writes `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `IdListRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `ids` | `List<Long>` | Required | Role IDs to assign to the user |

```json
{
  "ids": [21, 22]
}
```

Response data: `null`.

## Data Access Assignment

### Assign Business Units To User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/{userName}/business-units` |
| Controller method | `assignBusinessUnits` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignBusinessUnitsToUser(userName, payload)` |
| DB impact | Reads SCM user and active BU records; writes BU access mappings and `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `AssignBusinessUnitAccessRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `businessUnitIds` | `List<Long>` | Required; each value non-null | Business units to assign |
| `accessTypeCode` | `String` | Required, uppercase snake-case | Access type such as `READ`, `WRITE`, `APPROVE`, `ADMIN` |

```json
{
  "businessUnitIds": [1, 2],
  "accessTypeCode": "READ"
}
```

Response data: `null`.

### Assign Warehouses To User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/{userName}/warehouses` |
| Controller method | `assignWarehouses` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignWarehousesToUser(userName, payload)` |
| DB impact | Reads SCM user and active warehouse records; writes warehouse access mappings and `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `AssignWarehouseAccessRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `warehouseIds` | `List<Long>` | Required; each value non-null | Warehouses to assign |
| `accessTypeCode` | `String` | Required, uppercase snake-case | Access type such as `READ`, `WRITE`, `APPROVE`, `ADMIN` |

Response data: `null`.

### Assign Departments To User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/{userName}/departments` |
| Controller method | `assignDepartments` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignDepartmentsToUser(userName, payload)` |
| DB impact | Reads SCM user and active department records; writes department access mappings and `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `AssignDepartmentAccessRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `departmentIds` | `List<Long>` | Required; each value non-null | Departments to assign |
| `accessTypeCode` | `String` | Required, uppercase snake-case | Access type such as `READ`, `WRITE`, `APPROVE`, `ADMIN` |

Response data: `null`.

## Approval Authority

### Assign Approval Authority To User

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/security/users/{userName}/approval-authority` |
| Controller method | `assignApprovalAuthority` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | `assignApprovalAuthorityToUser(userName, payload)` |
| DB impact | Reads SCM user and optional scope records; writes `scm_user_approval_authority` and `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |

Request body: `AssignApprovalAuthorityRequest`

| Field | Type | Validation | Notes |
|---|---|---|---|
| `moduleName` | `String` | Required, max 100 | Module name |
| `transactionType` | `String` | Required, max 100 | Transaction type |
| `businessUnitId` | `Long` | Optional | BU scope |
| `departmentId` | `Long` | Optional | Department scope |
| `warehouseId` | `Long` | Optional | Warehouse scope |
| `amountLimit` | `BigDecimal` | Optional, minimum 0 | Approval amount limit |
| `currencyCode` | `String` | Optional, max 20 | Currency code |

```json
{
  "moduleName": "SCM",
  "transactionType": "PURCHASE_REQUISITION",
  "businessUnitId": 1,
  "departmentId": 10,
  "warehouseId": null,
  "amountLimit": 50000,
  "currencyCode": "INR"
}
```

Response data: `null`.

### Remove Approval Authority From User

| Field | Value |
|---|---|
| Method | `DELETE` |
| Path | `/api/scm/security/users/{userName}/approval-authority/{approvalAuthorityId}` |
| Controller method | `deactivateApprovalAuthority` |
| Required SCM permission | `SECURITY_ACCESS_MANAGE` |
| Frontend usage | Security admin approval-authority removal flow |
| DB impact | Reads SCM user and approval authority; deactivates `scm_user_approval_authority`; writes `scm_security_audit_log` |

Path parameters:

| Name | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM username/person number |
| `approvalAuthorityId` | `Long` | Approval authority primary key |

Request body: none.

Response data: `null`.

## Effective Profile Semantics

`GET /api/scm/security/me` is the canonical runtime security profile for the frontend. It is assembled for the authenticated principal, not for a username supplied by the caller.

```mermaid
flowchart TB
  USER[Active SCM User] --> USER_ROLE[Active User Role Links]
  USER_ROLE --> ROLE[Active Roles]
  ROLE --> ROLE_PERMISSION[Active Role Permission Links]
  ROLE_PERMISSION --> PERMISSION[Active Permissions]
  PERMISSION --> UNION[Distinct Permission Union]
  USER --> BU[Business Unit Access]
  USER --> WH[Warehouse Access]
  USER --> DEPT[Department Access]
  USER --> AUTHORITY[Approval Authorities]
  UNION --> PROFILE[ScmUserSecurityResponse]
  BU --> PROFILE
  WH --> PROFILE
  DEPT --> PROFILE
  AUTHORITY --> PROFILE
```

The permission result is additive across active roles and contains distinct effective permissions. There is no separate deny rule and no implied permission inheritance. For example, `PO_VIEW` does not imply `PO_CREATE`.

### Representative Current-User Response

```json
{
  "statusCode": 200,
  "status": "SUCCESS",
  "message": "Current SCM userName security context fetched",
  "data": {
    "userName": "EMP00123",
    "statusCode": "ACTIVE",
    "remarks": "Store manager",
    "activeFlag": "Y",
    "roles": [
      {
        "roleId": 8,
        "roleCode": "SCM_STORE_MANAGER",
        "roleName": "Store Manager",
        "description": "Store management access",
        "systemFlag": "Y",
        "activeFlag": "Y",
        "permissions": []
      }
    ],
    "permissions": [
      {
        "permissionId": 41,
        "permissionCode": "INVENTORY_STOCK_VIEW",
        "permissionName": "View Inventory Stock",
        "moduleName": "Inventory",
        "moduleCode": "INVENTORY",
        "permissionCategoryCode": "VIEW",
        "transactionTypeCode": "INVENTORY_STOCK",
        "description": "View stock balances",
        "systemFlag": "Y",
        "activeFlag": "Y",
        "roles": []
      }
    ],
    "businessUnits": [{ "targetId": 1, "accessTypeCode": "READ" }],
    "warehouses": [{ "targetId": 5, "accessTypeCode": "ADMIN" }],
    "departments": [],
    "approvalAuthorities": []
  }
}
```

Nested role/permission collections may be intentionally shallow depending on the response assembly path. Consumers should use top-level `permissions` as the current user effective capability list.

## Replacement And Deactivation Semantics

The assignment APIs reconcile desired state. Existing links not present in the submitted set are deactivated; existing matching links are reactivated; missing links are inserted. Duplicate IDs are collapsed before processing.

| Endpoint | Replacement Boundary | Empty List Effect | Validation |
|---|---|---|---|
| Role permissions | All permissions for the role | Deactivate all role-permission links | Role and every permission must exist and be active |
| User roles | All roles for the user | Deactivate all user-role links | User must be active; every role must exist and be active |
| Business units | BU links for the submitted `accessTypeCode` | Remove that access type from all BUs | Every BU must be active |
| Warehouses | Warehouse links for the submitted `accessTypeCode` | Remove that access type from all warehouses | Every warehouse must be active |
| Departments | Department links for the submitted `accessTypeCode` | Remove that access type from all departments | Every department must be active |

```json
{
  "ids": [11, 14, 19]
}
```

!!! important "Read before replace"
    A client editing assignments should first load the current state, let the administrator modify the complete set, and then submit the entire desired set. Sending only a newly selected ID can unintentionally deactivate existing assignments.

Data-scope replacement is partitioned by `accessTypeCode`. Replacing `READ` warehouse access does not by itself replace `ADMIN` warehouse access. Runtime warehouse and department checks accept `ADMIN` as a qualifying override where implemented by the mapper; business-unit access checks require an active assignment but do not request an access type.

## Employee Onboarding Transaction

The onboarding endpoint coordinates HCM employee validation, optional Authorization Server synchronization and SCM configuration.

```mermaid
flowchart TB
  REQUEST[Onboarding Request] --> HCM{Active HCM Employee?}
  HCM -->|No| STOP[Reject Request]
  HCM -->|Yes| LOGIN{createLoginUser?}
  LOGIN -->|Yes| AUTH[Create Or Enable Login User]
  LOGIN -->|No| SCM[Create Or Reactivate SCM User]
  AUTH --> SCM
  SCM --> ROLES[Replace Roles If Supplied]
  ROLES --> BU[Replace BU Access If Supplied]
  BU --> DEPT[Replace Department Access If Supplied]
  DEPT --> WH[Replace Warehouse Access If Supplied]
  WH --> RESULT[Return Effective SCM Profile]
```

| Input State | Behavior |
|---|---|
| Employee absent from active HCM directory | `404 Not Found` |
| Employee exists but is inactive | `409 Conflict` |
| `createLoginUser = true` | Calls Authorization Server create-or-enable integration |
| `authRoles = null` | Defaults Authorization Server roles to `USER` |
| SCM user does not exist | Creates status `ACTIVE` |
| SCM user exists but is inactive | Reactivates it with status `ACTIVE` |
| `accessTypeCode = null` | Defaults initial scope assignments to `READ` |
| Any assignment list is `null` | Leaves that assignment category unchanged |
| Any supplied assignment list is empty | Applies normal replacement semantics and removes that category/set |

!!! caution "Cross-service consistency"
    The SCM method is transactional for SCM database work, but the Authorization Server call is external. A later SCM failure cannot automatically roll back a login user already created or enabled remotely. Retry and reconciliation procedures should inspect both systems. Never log or persist a temporary password outside the approved credential flow.

## Approval Authority Semantics

Approval authority is added and removed individually rather than replaced as one list.

| Field | Meaning |
|---|---|
| `moduleName` | Approval module/domain expected by the workflow configuration |
| `transactionType` | Transaction type handled by the authority |
| `businessUnitId` | Optional BU restriction |
| `departmentId` | Optional department restriction |
| `warehouseId` | Optional warehouse restriction |
| `amountLimit` | Optional non-negative approval ceiling |
| `currencyCode` | Optional currency dimension for the limit |

The service rejects a duplicate active authority for the same user, module, transaction type, scope identifiers and currency. Scope identifiers, when supplied, must point to active records. Removing authority soft-deactivates only the active row belonging to the path user and authority ID.

Approval authority does not alone make a pending task actionable. Runtime approval still depends on the effective approval permission, task assignment, workflow level, transaction state and domain-specific checks.

## Impact Analysis APIs

Use impact endpoints before changing security configuration. They are read-only projections of current active relationships.

| API | Returns | Recommended Use |
|---|---|---|
| User effective access | User profile, visible menu and route access | Confirm the exact experience for one active user |
| Role impact | Role, permissions, assigned users, visible menu and routes | Assess role change blast radius |
| Permission impact | Permission, roles, menu bindings and route access | Assess permission creation/rebinding |

A preview of an inactive user or role returns `409 Conflict`; it does not simulate hypothetical reactivation. Preview output describes navigation eligibility, not row-level business data visibility or transaction-state authorization.

### Route Access Response

```json
{
  "path": "/assets/register",
  "menuCode": "ASSET_REGISTER",
  "label": "Asset Register",
  "matchType": "EXACT",
  "permissionCodes": ["ASSET_VIEW", "ASSET_REGISTER"],
  "allowed": true
}
```

`matchType` is `EXACT`, `PREFIX` or `PATTERN`. Frontend route protection consumes this server-derived list, but backend services remain authoritative for every API action.

## Audit Behavior

Mutating security operations write `scm_security_audit_log` with serialized before/after snapshots where applicable.

| Operation | Audit Scope | Action | Target |
|---|---|---|---|
| Create/update SCM user status | `USER_STATUS` | `CREATE` / `UPDATE` | User |
| Synchronize login during onboarding | `AUTH_LOGIN` | `CREATE_OR_ENABLE` | User |
| Create/update role | `ROLE` | `CREATE` / `UPDATE` | Role |
| Create permission | `PERMISSION` | `CREATE` | Permission |
| Replace role permissions | `ROLE_PERMISSION` | `REPLACE` | Role |
| Replace user roles | `USER_ROLE` | `REPLACE` | User |
| Replace BU/warehouse/department access | `DATA_ACCESS` | `REPLACE` | Scope category and user |
| Add/remove approval authority | `APPROVAL_AUTHORITY` | `ASSIGN` / `DEACTIVATE` | User or authority |

Audit records support investigation and accountability; they are not an undo mechanism. A rollback must be performed through a deliberate inverse configuration change or an approved database correction.

## Related Runtime Access APIs

The security profile is consumed with navigation and preference endpoints. These are separate controllers but part of the same frontend bootstrap.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/api/scm/navigation/menu` | Active SCM user | Return the permitted menu tree |
| `GET` | `/api/scm/navigation/route-access` | Active SCM user | Return all configured page routes with `allowed` decisions |
| `GET` | `/api/scm/navigation/admin/menu-items` | `SCM_MENU_VIEW` | Return the administrative menu tree |
| `GET` | `/api/scm/navigation/admin/preview/roles/{roleId}` | `SCM_MENU_VIEW` or `SECURITY_ROLE_READ` | Preview menu for a role |
| `GET` | `/api/scm/navigation/admin/preview/users/{userName}` | `SCM_MENU_VIEW` or `SECURITY_USER_READ` | Preview menu for a user |
| `POST` | `/api/scm/navigation/admin/menu-items` | `SCM_MENU_MANAGE` | Create a menu item |
| `PUT` | `/api/scm/navigation/admin/menu-items/{menuItemId}` | `SCM_MENU_MANAGE` | Update a menu item |
| `POST` | `/api/scm/navigation/admin/menu-items/{menuItemId}/move` | `SCM_MENU_MANAGE` | Move/reorder a menu item |
| `POST` | `/api/scm/navigation/admin/menu-items/{menuItemId}/permissions` | `SCM_MENU_MANAGE` | Replace menu permission bindings |
| `GET` | `/api/scm/user-preferences` | `ROLE_SCM_USER` platform gate | Read current-user preferences |
| `PUT` | `/api/scm/user-preferences/{preferenceKey}` | `ROLE_SCM_USER` platform gate | Upsert one current-user preference |

The currently supported preference is `SCM_MENU_LAYOUT`, with values `SIDEBAR_POPIN` or `TOP_RIBBON`. User-preference endpoints do not require `SECURITY_ACCESS_MANAGE`; they operate only on the authenticated principal.

## Frontend Integration And Cache Refresh

A normal authenticated bootstrap uses these resources together:

1. load `/security/me` for roles, effective permissions and data scopes;
2. load `/navigation/menu` for visible navigation;
3. load `/navigation/route-access` for protected-route decisions; and
4. load `/user-preferences` for presentation preferences.

After a security administrator changes a user role, role permission or menu binding, invalidate/refetch the affected security profile, menu and route-access queries. A successful write response does not mutate an already cached current-user profile in another browser session. Reauthentication may also be required when the platform JWT authority itself changed.

## Validation And Error Behavior

Request payloads use Jakarta Bean Validation through `@Valid`. Missing required fields, oversized strings, negative approval amount limits and invalid uppercase snake-case values are rejected before service execution.

Service-layer validation also checks whether users, roles, permissions and access-scope targets exist and are active before applying configuration changes.

### Error Envelopes

A Jakarta validation failure returns field details:

```json
{
  "statusCode": 400,
  "status": "FAILED",
  "message": "Validation failed",
  "data": {
    "message": "Validation failed",
    "errors": [
      {
        "field": "permissionCode",
        "code": "Pattern",
        "message": "must be uppercase snake-case"
      }
    ]
  }
}
```

A service authorization failure uses the common failure wrapper:

```json
{
  "statusCode": 403,
  "status": "FAILED",
  "message": "Missing SCM permission: SECURITY_ACCESS_MANAGE",
  "data": null
}
```

| HTTP Status | Typical Security API Cause | Developer Action |
|---|---|---|
| `400 Bad Request` | Bean validation failure, blank username, unsupported preference key/value | Correct request shape or supported code |
| `401 Unauthorized` | Missing, expired or invalid bearer token | Repair authentication/token relay |
| `403 Forbidden` from resource server | JWT lacks `ROLE_SCM_USER` | Correct Authorization Server role and obtain a new token |
| `403 Forbidden` from SCM | Inactive SCM user or missing SCM permission/scope | Inspect `/security/me` and active grant chain |
| `404 Not Found` | User, role, permission, employee or scope target does not exist/qualify | Verify identifier and source master data |
| `409 Conflict` | Duplicate code, inactive preview target, system-role deactivation, duplicate authority or no state change | Reconcile current state before retrying |
| `500 Internal Server Error` | Unhandled backend/integration failure; public message is generic | Correlate server logs, database state and downstream availability |

Spring Security failures can occur before `GlobalExceptionHandler` and may have an OAuth2 header/body rather than the SCM `ApiResponse` wrapper. `insufficient_scope` points to the platform authority layer, while `Missing SCM permission` points to SCM application authorization.

## Safe Change Procedure

1. Read the target user, role or permission and capture current IDs.
2. Call the relevant impact endpoint before changing shared roles or permissions.
3. Prepare the complete intended replacement set.
4. Apply the smallest configuration change.
5. Reload the target user effective-access response.
6. Verify expected menus and route entries.
7. Test one allowed API and one explicitly forbidden API.
8. Confirm out-of-scope BU, warehouse or department data remains unavailable.
9. Refresh frontend security/navigation caches or sign in again.
10. Review the audit record for actor, target and before/after state.

!!! warning "Avoid self-lockout"
    Before removing `SECURITY_ACCESS_MANAGE`, `SCM_MENU_MANAGE` or their supporting route bindings from the role currently performing administration, ensure a separate tested administrator can restore access.

## Verification Matrix

| Scenario | Expected Result |
|---|---|
| Valid token with `ROLE_SCM_USER`, active SCM user | `/security/me` returns `200` |
| Valid token without `ROLE_SCM_USER` | Request rejected before controller execution |
| Platform role present, SCM user absent/inactive | `/security/me` returns SCM `403` |
| Reader has `SECURITY_USER_READ` only | User/effective-access reads succeed; mutation fails |
| Manager has `SECURITY_ACCESS_MANAGE` | Security mutations succeed, subject to target validation |
| Empty `ids` sent to user-role replacement | All active user-role links are deactivated |
| Inactive permission included in role replacement | `409 Conflict`; assignment is not applied |
| Duplicate role or permission code | `409 Conflict` |
| System role deactivation attempted | `409 Conflict` |
| Duplicate approval authority scope | `409 Conflict` |
| Authority ID belongs to another user or is inactive | `404 Not Found` |
| Security change completed but UI is stale | Refetch profile/menu/routes; backend remains authoritative |

## Implementation Evidence

| Concern | Backend Source |
|---|---|
| Resource-server/JWT gate | `config/SecurityConfig.java` |
| Security endpoints | `controller/ScmSecurityController.java` |
| Current-user permission/scope checks | `service/impl/ScmAuthorizationServiceImpl.java` |
| Administrative mutation and audit behavior | `service/impl/ScmSecurityAdminServiceImpl.java` |
| Effective profile assembly | `service/impl/ScmSecuritySupport.java` |
| Security queries and soft-deactivation | `mapper/ScmSecurityMapper.java` |
| Navigation derivation and preview | `service/impl/NavigationMenuServiceImpl.java` |
| Navigation endpoints | `controller/NavigationMenuController.java` |
| Current-user preferences | `controller/UserPreferenceController.java` and `service/impl/UserPreferenceServiceImpl.java` |
| Error envelopes | `exception/GlobalExceptionHandler.java` |
| Frontend API adapter | `src/api/scm/security.ts` |
| Frontend current-user cache | `src/security/ScmSecurityContext.tsx` |

## Related Pages

- [SCM Roles, Permissions And Navigation](roles-and-permissions.md)
- [SCM Architecture](architecture.md)
- [Frontend Development](frontend.md)
- [Configuration Reference](configuration.md)
- [User Role-Based Access](../user-manual/role-based-access.md)
- [User Navigation Guide](../user-manual/navigation-guide.md)
