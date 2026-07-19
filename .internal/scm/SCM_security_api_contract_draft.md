# SCM Security API Contract Draft

Discovery artifact for SCM security, roles, permissions, access assignment and impact analysis APIs. This draft is based on `ScmSecurityController`, `ScmSecurityAdminServiceImpl`, frontend `security.ts`, frontend `SecurityAdminPage.tsx`, and backend DTOs under `dto/security`.

All paths are served through the gateway route `/api/scm/**` and require a valid authenticated session/JWT with `ROLE_SCM_USER` at the resource-server layer. Endpoint-specific SCM permissions are enforced inside the SCM service.

## Permission Model Summary

| Operation Area | Required SCM Permission | Evidence |
|---|---|---|
| Current user profile | Active SCM user status | `ScmAuthorizationServiceImpl.getCurrentUserProfile()` |
| Read users / user access | `SECURITY_USER_READ` | `ScmSecurityAdminServiceImpl.getUsers`, `getUser`, `getUserEffectiveAccess`, `getLoginUser` |
| Read roles / role impact | `SECURITY_ROLE_READ` | `ScmSecurityAdminServiceImpl.getRoles`, `getRoleImpact` |
| Read permissions / permission impact | `SECURITY_PERMISSION_READ` | `ScmSecurityAdminServiceImpl.getPermissions`, `getPermissionImpact` |
| Create/update users, roles, permissions and access mappings | `SECURITY_ACCESS_MANAGE` | `ScmSecuritySupport.SECURITY_ADMIN_PERMISSION` used by `requireSecurityManage()` |

## Frontend Usage

| Frontend File | Purpose |
|---|---|
| `src/api/scm/security.ts` | Security API client functions |
| `src/types/security.ts` | TypeScript request/response types |
| `src/pages/SecurityAdminPage.tsx` | Functional UI for users, roles, permissions, access, impact views and menu preview |
| `src/security/ScmSecurityContext.tsx` | Loads current SCM user from `/security/me` and exposes `hasPermission`/`hasRole` helpers |

## Endpoint Summary

| Method | Path | Handler | Required Permission | Request Body | Response Data |
|---|---|---|---|---|---|
| GET | `/api/scm/security/me` | `me` | Active SCM user | None | `ScmUserSecurityResponse` |
| POST | `/api/scm/security/users` | `createUser` | `SECURITY_ACCESS_MANAGE` | `CreateScmUserRequest` | `ScmUserSecurityResponse` |
| POST | `/api/scm/security/users/onboard-employee` | `onboardEmployee` | `SECURITY_ACCESS_MANAGE` | `OnboardScmEmployeeRequest` | `ScmUserSecurityResponse` |
| GET | `/api/scm/security/login-users/{userName}` | `getLoginUser` | `SECURITY_USER_READ` | None | `AuthLoginUserResponse` or `null` |
| GET | `/api/scm/security/users` | `getUsers` | `SECURITY_USER_READ` | None | `List<ScmUserSecurityResponse>` |
| GET | `/api/scm/security/users/{userName}` | `getUser` | `SECURITY_USER_READ` | None | `ScmUserSecurityResponse` |
| GET | `/api/scm/security/users/{userName}/effective-access` | `getUserEffectiveAccess` | `SECURITY_USER_READ` | None | `ScmUserEffectiveAccessResponse` |
| PATCH | `/api/scm/security/users/{userName}/status` | `updateUserStatus` | `SECURITY_ACCESS_MANAGE` | `UpdateUserStatusRequest` | `ScmUserSecurityResponse` |
| POST | `/api/scm/security/roles` | `createRole` | `SECURITY_ACCESS_MANAGE` | `CreateRoleRequest` | `ScmRoleResponse` |
| PUT | `/api/scm/security/roles/{roleId}` | `updateRole` | `SECURITY_ACCESS_MANAGE` | `UpdateRoleRequest` | `ScmRoleResponse` |
| GET | `/api/scm/security/roles` | `getRoles` | `SECURITY_ROLE_READ` | None | `List<ScmRoleResponse>` |
| GET | `/api/scm/security/roles/{roleId}/impact` | `getRoleImpact` | `SECURITY_ROLE_READ` | None | `ScmRoleImpactResponse` |
| POST | `/api/scm/security/permissions` | `createPermission` | `SECURITY_ACCESS_MANAGE` | `CreatePermissionRequest` | `ScmPermissionResponse` |
| GET | `/api/scm/security/permissions` | `getPermissions` | `SECURITY_PERMISSION_READ` | None | `List<ScmPermissionResponse>` |
| GET | `/api/scm/security/permissions/{permissionId}/impact` | `getPermissionImpact` | `SECURITY_PERMISSION_READ` | None | `ScmPermissionImpactResponse` |
| POST | `/api/scm/security/roles/{roleId}/permissions` | `assignPermissionsToRole` | `SECURITY_ACCESS_MANAGE` | `IdListRequest` | `null` |
| POST | `/api/scm/security/users/{userName}/roles` | `assignRolesToUser` | `SECURITY_ACCESS_MANAGE` | `IdListRequest` | `null` |
| POST | `/api/scm/security/users/{userName}/business-units` | `assignBusinessUnits` | `SECURITY_ACCESS_MANAGE` | `AssignBusinessUnitAccessRequest` | `null` |
| POST | `/api/scm/security/users/{userName}/warehouses` | `assignWarehouses` | `SECURITY_ACCESS_MANAGE` | `AssignWarehouseAccessRequest` | `null` |
| POST | `/api/scm/security/users/{userName}/departments` | `assignDepartments` | `SECURITY_ACCESS_MANAGE` | `AssignDepartmentAccessRequest` | `null` |
| POST | `/api/scm/security/users/{userName}/approval-authority` | `assignApprovalAuthority` | `SECURITY_ACCESS_MANAGE` | `AssignApprovalAuthorityRequest` | `null` |
| DELETE | `/api/scm/security/users/{userName}/approval-authority/{approvalAuthorityId}` | `deactivateApprovalAuthority` | `SECURITY_ACCESS_MANAGE` | None | `null` |

## Request Bodies

### CreateScmUserRequest

| Field | Type | Notes |
|---|---|---|
| `userName` | `String` | Authenticated username/person number used by SCM |
| `statusCode` | `String` | Typically `ACTIVE`, `INACTIVE`, `BLOCKED` from `SCM_USER_STATUS` |
| `remarks` | `String` | Optional note |

### OnboardScmEmployeeRequest

| Field | Type | Notes |
|---|---|---|
| `personNumber` | `String` | Employee/person number; used as SCM `userName` |
| `createLoginUser` | `Boolean` | If true, SCM calls Authorization Server to create/enable login user |
| `temporaryPassword` | `String` | Sensitive; never document real values |
| `authRoles` | `List<String>` | Authorization Server roles; defaults to `USER` in frontend |
| `roleIds` | `List<Long>` | SCM role IDs to assign after enablement |
| `businessUnitIds` | `List<Long>` | Optional BU access assignments |
| `departmentIds` | `List<Long>` | Optional department access assignments |
| `warehouseIds` | `List<Long>` | Optional warehouse access assignments |
| `accessTypeCode` | `String` | `READ`, `WRITE`, `APPROVE`, `ADMIN`; defaults to `READ` when omitted |
| `remarks` | `String` | Optional SCM user note |

### UpdateUserStatusRequest

| Field | Type | Notes |
|---|---|---|
| `statusCode` | `String` | New SCM user status |
| `reason` | `String` | Audit/update reason |

### CreateRoleRequest

| Field | Type | Notes |
|---|---|---|
| `roleCode` | `String` | Uppercase snake-case role code |
| `roleName` | `String` | Display name |
| `description` | `String` | Optional description |

### UpdateRoleRequest

| Field | Type | Notes |
|---|---|---|
| `roleName` | `String` | Display name |
| `description` | `String` | Optional description |
| `activeFlag` | `String` | `Y` or `N`; system roles cannot be deactivated |

### CreatePermissionRequest

| Field | Type | Notes |
|---|---|---|
| `permissionCode` | `String` | Uppercase snake-case permission code |
| `permissionName` | `String` | Display name |
| `moduleName` | `String` | Functional module label |
| `moduleCode` | `String` | Optional normalized module code |
| `permissionCategoryCode` | `String` | Optional category such as `VIEW`, `CREATE`, `MANAGE`, `APPROVE` |
| `transactionTypeCode` | `String` | Optional transaction type for approval/workflow-aware permissions |
| `description` | `String` | Optional description |

### IdListRequest

| Field | Type | Notes |
|---|---|---|
| `ids` | `List<Long>` | Role or permission IDs depending on endpoint |

### AssignBusinessUnitAccessRequest

| Field | Type | Notes |
|---|---|---|
| `businessUnitIds` | `List<Long>` | Active business units to assign |
| `accessTypeCode` | `String` | Access type from `SCM_ACCESS_TYPE` |

### AssignWarehouseAccessRequest

| Field | Type | Notes |
|---|---|---|
| `warehouseIds` | `List<Long>` | Active warehouses to assign |
| `accessTypeCode` | `String` | Access type from `SCM_ACCESS_TYPE` |

### AssignDepartmentAccessRequest

| Field | Type | Notes |
|---|---|---|
| `departmentIds` | `List<Long>` | Active departments to assign |
| `accessTypeCode` | `String` | Access type from `SCM_ACCESS_TYPE` |

### AssignApprovalAuthorityRequest

| Field | Type | Notes |
|---|---|---|
| `moduleName` | `String` | Module, for example `SCM` |
| `transactionType` | `String` | Transaction type, for example `PURCHASE_REQUISITION` |
| `businessUnitId` | `Long` | Optional scope |
| `departmentId` | `Long` | Optional scope |
| `warehouseId` | `Long` | Optional scope |
| `amountLimit` | `BigDecimal` | Optional approval amount limit |
| `currencyCode` | `String` | Optional currency code |

## Response Bodies

### ScmUserSecurityResponse

| Field | Type | Notes |
|---|---|---|
| `userName` | `String` | SCM user identifier, typically employee/person number |
| `statusCode` | `String` | SCM user status |
| `remarks` | `String` | Optional note |
| `activeFlag` | `String` | Active flag |
| `roles` | `List<ScmRoleResponse>` | Assigned SCM roles |
| `permissions` | `List<ScmPermissionResponse>` | Effective permissions from active role mappings |
| `businessUnits` | `List<DataAccessResponse>` | User BU access mappings |
| `warehouses` | `List<DataAccessResponse>` | User warehouse access mappings |
| `departments` | `List<DataAccessResponse>` | User department access mappings |
| `approvalAuthorities` | `List<ApprovalAuthorityResponse>` | Approval authority scopes |

### ScmRoleResponse

| Field | Type | Notes |
|---|---|---|
| `roleId` | `Long` | Role primary key |
| `roleCode` | `String` | Role code |
| `roleName` | `String` | Display name |
| `description` | `String` | Optional description |
| `systemFlag` | `String` | `Y` for system-managed roles |
| `activeFlag` | `String` | Active flag |
| `permissions` | `List<ScmPermissionResponse>` | Included by role list/impact responses |

### ScmPermissionResponse

| Field | Type | Notes |
|---|---|---|
| `permissionId` | `Long` | Permission primary key |
| `permissionCode` | `String` | Permission code used by backend checks |
| `permissionName` | `String` | Display name |
| `moduleName` | `String` | Functional module |
| `moduleCode` | `String` | Catalog module code |
| `permissionCategoryCode` | `String` | Permission category |
| `transactionTypeCode` | `String` | Optional transaction type |
| `description` | `String` | Description |
| `systemFlag` | `String` | System-managed flag |
| `activeFlag` | `String` | Active flag |
| `roles` | `List<ScmRoleResponse>` | Included by permission list/impact responses |

### Impact Responses

| Response | Includes |
|---|---|
| `ScmUserEffectiveAccessResponse` | User profile, visible menu and route access |
| `ScmRoleImpactResponse` | Role, permissions, users, visible menu and route access |
| `ScmPermissionImpactResponse` | Permission, roles, menu bindings and route access |

## Database Impact Summary

| Endpoint Group | Main Tables Read | Main Tables Written |
|---|---|---|
| User reads | `scm_user_security_status`, `scm_user_role`, `scm_role`, `scm_role_permission`, `scm_permission`, access tables | None |
| User create/status/onboard | `scm_user_security_status`, employee directory/auth integration | `scm_user_security_status`, `scm_security_audit_log`; optionally Authorization Server user |
| Role read/impact | `scm_role`, `scm_role_permission`, `scm_permission`, `scm_user_role`, menu tables | None |
| Role create/update | `scm_role` | `scm_role`, `scm_security_audit_log` |
| Permission read/impact | `scm_permission`, `scm_role_permission`, `scm_role`, menu tables | None |
| Permission create | `scm_permission` | `scm_permission`, `scm_security_audit_log` |
| Assign role permissions | `scm_role`, `scm_permission`, `scm_role_permission` | `scm_role_permission`, `scm_security_audit_log` |
| Assign user roles | `scm_user_security_status`, `scm_role`, `scm_user_role` | `scm_user_role`, `scm_security_audit_log` |
| Assign data access | user status, active BU/warehouse/department tables | BU/warehouse/department access tables, `scm_security_audit_log` |
| Assign approval authority | user status and scope tables | `scm_user_approval_authority`, `scm_security_audit_log` |

## Follow-Up Required

1. Add exact validation annotations from Java DTO source to each request body field.
2. Confirm complete table impact from `ScmSecurityMapper` for each write method.
3. Add JSON examples for each request and representative responses.
4. Reconcile frontend validation rules in `SecurityAdminPage.tsx` with backend validation.
5. Move this draft into final docs after review.
