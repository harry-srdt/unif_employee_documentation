# SCM Frontend Guide

The SCM frontend is the React application `z7_unif_scm_ui`. It provides the browser workspace for SCM users, functional administrators, approvers, buyers, store users, asset custodians and auditors.

This page documents the verified frontend structure: runtime stack, route map, layout, security context, protected route behavior, dynamic menus and API client organization.

## Runtime Stack

| Area | Implementation |
|---|---|
| Application | `React/z7_unif_scm_ui` |
| Package name | `unif-scm-ui` |
| Build tool | Vite |
| Language | TypeScript |
| UI framework | React 18 |
| Routing | React Router 7 |
| Server state | TanStack Query |
| HTTP client | Axios |
| Forms | React Hook Form |
| Validation | Zod |
| Styling | Tailwind CSS |
| Icons | `lucide-react` |
| Charts | `recharts` |
| Notifications | `react-hot-toast` |

## Scripts

| Script | Command | Purpose |
|---|---|---|
| Development | `npm run dev` | Starts Vite dev server |
| Build | `npm run build` | Runs TypeScript build and Vite production build |
| Lint | `npm run lint` | Runs ESLint |
| Preview | `npm run preview` | Serves production build preview |

## Runtime Configuration

Frontend runtime config is centralized in `src/config/appConfig.ts`.

| Config | Purpose |
|---|---|
| `VITE_GATEWAY_BASE` | Gateway base URL |
| `VITE_API_BASE` | API base URL; defaults to gateway base |
| `VITE_HOME_URL` | Browser/client base URL; defaults to `window.location.origin` |
| `VITE_OAUTH2_REGISTRATION_ID` | OAuth2 registration ID; defaults to `mga-react` |
| `oauthRedirectPath` | `/login/oauth2/code/<registration-id>` |
| `scmApiPrefix` | `/api/scm` |
| `authUserDetailsPath` | `/authorization-server/getUserDetails` |

SCM API calls must use the `/api/scm` prefix so they pass through the API Gateway route documented in [SCM Configuration](configuration.md).

## Application Layout

`AppLayout` is the root layout for authenticated SCM pages.

| Layout Part | Responsibility |
|---|---|
| `Topbar` | User/session controls and menu layout switch |
| `TopRibbonNavigation` | Top-ribbon navigation mode when selected |
| `NavigationLayout` | Sidebar or alternate menu layout |
| `BreadcrumbTrail` | Current page breadcrumb display |
| `Outlet` | Active routed page content |

`AppLayout` loads the authenticated platform user through `useAuthUser()`. If the user profile cannot be loaded, it redirects to sign-in.

The menu layout is driven by user preferences:

| Source | Behavior |
|---|---|
| `getUserPreferences()` | Reads saved preference values from SCM backend |
| `SCM_MENU_LAYOUT` | Preference key for menu layout |
| `updateUserPreference()` | Persists layout changes |
| Local fallback | Used when backend preference is not yet available |

## Route Map

Routes are defined in `src/routes/routes.tsx`. Most SCM pages are wrapped by `ProtectedRoute`.

| Route | Page Component | Functional Area |
|---|---|---|
| `/` | `RootLandingPage` | Landing/redirect decision |
| `/dashboard/department` | `DepartmentUserDashboardPage` | Dashboard |
| `/reference-data` | `ReferenceDataAdminPage` | Foundation |
| `/business-units` | `BusinessUnitAdminPage` | Foundation |
| `/document-numbering-rules` | `DocumentNumberingRulesPage` | Foundation |
| `/manage-calendar` | `CalendarAdminPage` | Foundation |
| `/uoms` | `UomAdminPage` | Foundation |
| `/item-categories` | `ItemCategoryAdminPage` | Foundation |
| `/item-code-rules` | `ItemCodeRulesPage` | Foundation |
| `/item-master` | `ItemMasterPage` | Masters |
| `/supplier-summary` | `SupplierSummaryDashboardPage` | Masters |
| `/supplier-master` | `SupplierMasterPage` | Masters |
| `/supplier-items` | `SupplierItemMappingPage` | Masters |
| `/purchasing/requisitions` | `PurchaseRequisitionPage` | Purchasing |
| `/purchasing/orders` | `PurchaseOrderPage` | Purchasing |
| `/inventory/setup` | `InventorySetupPage` | Inventory |
| `/inventory/goods-receipts` | `GoodsReceiptPage` | Inventory |
| `/inventory/stock-on-hand` | `InventoryStockPage` | Inventory |
| `/inventory/stock-requests` | `StockRequestPage` | Inventory |
| `/inventory/stock-request-fulfillment` | `StockRequestFulfillmentPage` | Inventory |
| `/inventory/issue-history` | `InventoryIssueHistoryPage` | Inventory |
| `/inventory/transfers` | `InventoryTransferPage` | Inventory |
| `/inventory/stock-adjustments` | `StockAdjustmentPage` | Inventory |
| `/inventory/physical-counts` | `PhysicalStockCountPage` | Inventory |
| `/assets/register` | `AssetRegisterPage` | Asset Management |
| `/assets/requests` | `AssetRequestPage` | Asset Management |
| `/assets/request-fulfillment` | `AssetRequestFulfillmentPage` | Asset Management |
| `/assets/assignments` | `AssetAssignmentPage` | Asset Management |
| `/assets/maintenance` | `AssetMaintenancePage` | Asset Management |
| `/assets/amc-contracts` | `AmcContractPage` | Asset Management |
| `/assets/acknowledgements` | `AssetAcknowledgementPage` | Asset Management |
| `/payables/invoices` | `SupplierInvoicePage` | Payables |
| `/approvals/my-tasks` | `MyApprovalsPage` | Workflow |
| `/security` | `SecurityAdminPage` | Security Administration |
| `/employee-directory` | `EmployeeDirectoryPage` | Security/Foundation |
| `/menu-administration` | `MenuAdministrationPage` | Navigation Administration |
| `/approval-workflow` | `ApprovalWorkflowPage` | Workflow Administration |
| `/approval-registry` | `ApprovalTransactionRegistryPage` | Workflow Administration |
| `/404` | `PageNotFound` | Error handling |

Redirects:

| Route | Redirects To |
|---|---|
| `/purchasing` | `/purchasing/requisitions` |
| `/invoicing` | `/payables/invoices` |
| unmatched route | `/404` |

## Security Context

`ScmSecurityContext.tsx` loads the current SCM security profile through `getCurrentScmSecurityUser()`, which calls `/api/scm/security/me`.

| Helper | Purpose |
|---|---|
| `user` | Current SCM user profile |
| `isLoading` | Indicates security profile loading |
| `isError` | Indicates security profile failure |
| `refetch()` | Invalidates and reloads the security profile |
| `hasPermission(permissionCode)` | Checks one permission |
| `hasAnyPermission(permissionCodes)` | Checks whether any listed permission is granted |
| `hasAllPermissions(permissionCodes)` | Checks whether all listed permissions are granted |
| `hasRole(roleCode)` | Checks one role |
| `hasAnyRole(roleCodes)` | Checks whether any listed role is assigned |

Permission and role checks normalize codes by trimming and uppercasing, so page code can safely compare against uppercase SCM role and permission codes.

## Protected Routes

`ProtectedRoute.tsx` protects most functional routes. It combines two checks:

| Check | Source |
|---|---|
| SCM security profile | `useScmSecurity()` / `/api/scm/security/me` |
| Route access | `getNavigationRouteAccess()` / `/api/scm/navigation/route-access` |

Route access supports three match strategies:

| Match Type | Behavior |
|---|---|
| `EXACT` | Current path must match configured route exactly |
| `PREFIX` | Current path must equal the base route or be below it |
| `PATTERN` | Route pattern segments beginning with `:` match one path segment |

If the security profile or route access list cannot be loaded, the UI shows `AccessDeniedPage` with a profile-unavailable message. If the current route is not allowed, it shows `AccessDeniedPage`.

## Dynamic Navigation

Navigation is database-driven through SCM backend APIs.

| Frontend Function | Backend Path | Purpose |
|---|---|---|
| `getNavigationMenu()` | `/api/scm/navigation/menu` | Loads visible menu tree for current user |
| `getNavigationRouteAccess()` | `/api/scm/navigation/route-access` | Loads current user's allowed routes |
| `getNavigationMenuAdminTree()` | `/api/scm/navigation/admin/menu-items` | Loads admin menu tree |
| `createNavigationMenuItem()` | `/api/scm/navigation/admin/menu-items` | Creates menu item |
| `updateNavigationMenuItem()` | `/api/scm/navigation/admin/menu-items/{id}` | Updates menu item |
| `moveNavigationMenuItem()` | `/api/scm/navigation/admin/menu-items/{id}/move` | Reorders menu item |
| `assignNavigationMenuPermissions()` | `/api/scm/navigation/admin/menu-items/{id}/permissions` | Assigns permissions to menu item |
| `previewNavigationMenuForRole()` | `/api/scm/navigation/admin/preview/roles/{roleId}` | Previews menu for role |
| `previewNavigationMenuForUser()` | `/api/scm/navigation/admin/preview/users/{userName}` | Previews menu for user |

The active menu-to-permission matrix is documented in [SCM Roles and Permissions](roles-and-permissions.md).

## API Client Organization

The shared Axios client is defined in `src/api/apiClient.ts`.

| Behavior | Detail |
|---|---|
| Base URL | `appConfig.apiBaseUrl` |
| Credentials | `withCredentials: true` |
| Timeout | `50000` ms |
| 401 handling | Redirects to gateway OAuth2 authorization URL |
| Other 4xx/5xx handling | Shows toast using `getErrorMessage(error)` |

SCM API modules live under `src/api/scm/`.

| API Module | Functional Area |
|---|---|
| `referenceData.ts` | Reference data |
| `businessUnits.ts` | Business units and document numbering |
| `calendars.ts` | Calendar setup |
| `uom.ts` | UOM setup |
| `itemCategories.ts` | Item categories |
| `itemCodeRules.ts` | Item code rules |
| `items.ts` | Item master |
| `suppliers.ts` | Supplier master |
| `supplierItems.ts` | Supplier-item mapping |
| `purchaseRequisitions.ts` | Purchase requisitions |
| `purchaseOrders.ts` | Purchase orders |
| `goodsReceipts.ts` | Goods receipts |
| `inventory.ts` | Inventory setup, stock, requests, transfers, adjustments and physical count flows |
| `assets.ts` | Asset management |
| `supplierInvoices.ts` | Supplier invoices/payables |
| `approvalRules.ts` | Approval workflow setup |
| `approvalTasks.ts` | User approval tasks |
| `security.ts` | SCM security, roles, permissions and access assignments |
| `navigation.ts` | Dynamic menu and route access |
| `employeeDirectory.ts` | Employee directory lookup |
| `userPreferences.ts` | User preferences |

## Page-Level Permission Checks

Protected routes control page access. Individual pages also use `useScmSecurity()` to control actions such as create, update, submit, approve, assign, fulfill or pay.

Examples from current pages:

| Page | Permission Checks |
|---|---|
| `SecurityAdminPage` | `SECURITY_USER_READ`, `SECURITY_ROLE_READ`, `SECURITY_PERMISSION_READ`, `SECURITY_ACCESS_MANAGE` and related manage permissions |
| `PurchaseRequisitionPage` | `PR_CREATE`, `PR_UPDATE`, `PR_SUBMIT` |
| `PurchaseOrderPage` | `PO_CREATE`, `PO_UPDATE`, `PO_SUBMIT`, `PO_AMEND`, `PO_ISSUE` |
| `GoodsReceiptPage` | `GRN_CREATE` |
| `StockRequestPage` | `STOCK_REQUEST_CREATE`, plus bypass permissions for fulfillment/setup/admin users |
| `SupplierInvoicePage` | `INVOICE_CREATE`, `INVOICE_SUBMIT`, `PAYMENT_UPDATE`, `PR_VIEW` |
| `ItemMasterPage` | `ITEM_CREATE`, `ITEM_UPDATE`, `ITEM_ACTIVATE`, `ITEM_BLOCK` |
| `MenuAdministrationPage` | `SCM_MENU_MANAGE` |

## Frontend Development Notes

| Rule | Reason |
|---|---|
| Use `appConfig.scmApiPrefix` for SCM API paths | Keeps frontend aligned with gateway routing |
| Use API modules under `src/api/scm/` | Keeps backend endpoint usage discoverable |
| Wrap functional pages in `ProtectedRoute` | Enforces dynamic route access before page rendering |
| Use `useScmSecurity()` for button/action visibility | Keeps UI aligned with active permissions |
| Do not rely only on frontend checks | Backend services still enforce permissions and data scopes |
| Invalidate relevant TanStack Query keys after writes | Keeps tables, menus and user profile data fresh |
| Keep request/response types in `src/types/**` aligned with backend DTOs | Reduces API drift |

## Evidence Sources

| Evidence | Source |
|---|---|
| Frontend stack and scripts | `React/z7_unif_scm_ui/package.json` |
| App runtime config | `React/z7_unif_scm_ui/src/config/appConfig.ts` |
| Route map | `React/z7_unif_scm_ui/src/routes/routes.tsx` |
| Layout and menu preference behavior | `React/z7_unif_scm_ui/src/components/layout/AppLayout.tsx` |
| Security context | `React/z7_unif_scm_ui/src/security/ScmSecurityContext.tsx` |
| Protected route behavior | `React/z7_unif_scm_ui/src/security/ProtectedRoute.tsx` |
| Navigation API client | `React/z7_unif_scm_ui/src/api/scm/navigation.ts` |
| Shared Axios client | `React/z7_unif_scm_ui/src/api/apiClient.ts` |

## Related Pages

- [SCM Architecture](architecture.md)
- [SCM Configuration](configuration.md)
- [SCM Roles and Permissions](roles-and-permissions.md)
- [SCM Security APIs](security-apis.md)
