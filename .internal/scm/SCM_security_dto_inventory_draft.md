# SCM Security DTO Inventory Draft

Generated from backend DTO classes in `dto/security`. Validation annotations still need to be added to final API docs where relevant.

## ApprovalAuthorityResponse

| Field | Type |
|---|---|
| `approvalAuthorityId` | `Long` |
| `moduleName` | `String` |
| `transactionType` | `String` |
| `businessUnitId` | `Long` |
| `departmentId` | `Long` |
| `warehouseId` | `Long` |
| `amountLimit` | `BigDecimal` |
| `currencyCode` | `String` |

## AssignApprovalAuthorityRequest

| Field | Type |
|---|---|
| `moduleName` | `String` |
| `transactionType` | `String` |
| `businessUnitId` | `Long` |
| `departmentId` | `Long` |
| `warehouseId` | `Long` |
| `amountLimit` | `BigDecimal` |
| `currencyCode` | `String` |

## AssignBusinessUnitAccessRequest

| Field | Type |
|---|---|
| `businessUnitIds` | `List<Long>` |
| `accessTypeCode` | `String` |

## AssignDepartmentAccessRequest

| Field | Type |
|---|---|
| `departmentIds` | `List<Long>` |
| `accessTypeCode` | `String` |

## AssignWarehouseAccessRequest

| Field | Type |
|---|---|
| `warehouseIds` | `List<Long>` |
| `accessTypeCode` | `String` |

## AuthEmployeeLoginUserRequest

| Field | Type |
|---|---|
| `personNumber` | `String` |
| `displayName` | `String` |
| `email` | `String` |
| `phone` | `String` |
| `temporaryPassword` | `String` |
| `enabled` | `Boolean` |
| `roles` | `List<String>` |

## AuthLoginUserResponse

| Field | Type |
|---|---|
| `username` | `String` |
| `enabled` | `Boolean` |
| `fullName` | `String` |
| `email` | `String` |
| `phone` | `String` |
| `roles` | `List<String>` |

## CreatePermissionRequest

| Field | Type |
|---|---|
| `permissionCode` | `String` |
| `permissionName` | `String` |
| `moduleName` | `String` |
| `moduleCode` | `String` |
| `permissionCategoryCode` | `String` |
| `transactionTypeCode` | `String` |
| `description` | `String` |

## CreateRoleRequest

| Field | Type |
|---|---|
| `roleCode` | `String` |
| `roleName` | `String` |
| `description` | `String` |

## CreateScmUserRequest

| Field | Type |
|---|---|
| `userName` | `String` |
| `statusCode` | `String` |
| `remarks` | `String` |

## DataAccessResponse

| Field | Type |
|---|---|
| `targetId` | `Long` |
| `accessTypeCode` | `String` |

## IdListRequest

| Field | Type |
|---|---|
| `ids` | `List<Long>` |

## OnboardScmEmployeeRequest

| Field | Type |
|---|---|
| `personNumber` | `String` |
| `createLoginUser` | `Boolean` |
| `temporaryPassword` | `String` |
| `authRoles` | `List<String>` |
| `roleIds` | `List<Long>` |
| `businessUnitIds` | `List<Long>` |
| `departmentIds` | `List<Long>` |
| `warehouseIds` | `List<Long>` |
| `accessTypeCode` | `String` |
| `remarks` | `String` |

## ScmPermissionImpactResponse

| Field | Type |
|---|---|
| `permission` | `ScmPermissionResponse` |
| `roles` | `List<ScmRoleResponse>` |
| `menuItems` | `List<NavigationMenuAdminResponse>` |
| `routeAccess` | `List<NavigationRouteAccessResponse>` |

## ScmPermissionResponse

| Field | Type |
|---|---|
| `permissionId` | `Long` |
| `permissionCode` | `String` |
| `permissionName` | `String` |
| `moduleName` | `String` |
| `moduleCode` | `String` |
| `permissionCategoryCode` | `String` |
| `transactionTypeCode` | `String` |
| `description` | `String` |
| `systemFlag` | `String` |
| `activeFlag` | `String` |
| `roles` | `List<ScmRoleResponse>` |

## ScmRoleImpactResponse

| Field | Type |
|---|---|
| `role` | `ScmRoleResponse` |
| `permissions` | `List<ScmPermissionResponse>` |
| `users` | `List<ScmUserSecurityResponse>` |
| `visibleMenu` | `List<NavigationMenuItemResponse>` |
| `routeAccess` | `List<NavigationRouteAccessResponse>` |

## ScmRoleResponse

| Field | Type |
|---|---|
| `roleId` | `Long` |
| `roleCode` | `String` |
| `roleName` | `String` |
| `description` | `String` |
| `systemFlag` | `String` |
| `activeFlag` | `String` |
| `permissions` | `List<ScmPermissionResponse>` |

## ScmUserEffectiveAccessResponse

| Field | Type |
|---|---|
| `user` | `ScmUserSecurityResponse` |
| `visibleMenu` | `List<NavigationMenuItemResponse>` |
| `routeAccess` | `List<NavigationRouteAccessResponse>` |

## ScmUserSecurityResponse

| Field | Type |
|---|---|
| `userName` | `String` |
| `statusCode` | `String` |
| `remarks` | `String` |
| `activeFlag` | `String` |
| `roles` | `List<ScmRoleResponse>` |
| `permissions` | `List<ScmPermissionResponse>` |
| `businessUnits` | `List<DataAccessResponse>` |
| `warehouses` | `List<DataAccessResponse>` |
| `departments` | `List<DataAccessResponse>` |
| `approvalAuthorities` | `List<ApprovalAuthorityResponse>` |

## UpdateRoleRequest

| Field | Type |
|---|---|
| `roleName` | `String` |
| `description` | `String` |
| `activeFlag` | `String` |

## UpdateUserStatusRequest

| Field | Type |
|---|---|
| `statusCode` | `String` |
| `reason` | `String` |
