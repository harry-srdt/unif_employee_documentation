# SCM Roles, Permissions And Navigation

SCM uses layered, permission-based authorization. A role is a maintainable bundle of permissions; it is not itself the final authorization decision. Effective access also depends on active user status, active menu bindings, route matching, data scope, document state and, for approvals, task assignment and authority.

This page describes the **intended model after manual SQL scripts `001` through `058`**. Because scripts `039` through `058` are applied manually, the deployed database must be verified before treating a role or menu mapping as effective.

!!! warning "Manual migration baseline"
    Earlier active-security exports under `.internal/scm/SCM_active_*` were captured before the latest Asset Management and navigation scripts. Fixed role/menu counts from that export have therefore been removed from this page. Regenerate the exports after script `058` is applied in the target environment.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">SCM Access Architecture</p>
    <h2>Trace access from platform identity to a permitted business action</h2>
    <p>Roles package permissions for administration, but effective access is calculated from active assignments and then narrowed by menu bindings, route matching, organisational scope, ownership, document state and approval assignment.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Platform gate</span>
    <strong>ROLE_SCM_USER</strong>
    <span>Business gate</span>
    <strong>SCM permission + scope</strong>
    <span>Presentation</span>
    <strong>Menu + protected route</strong>
  </div>
</div>

## Model At A Glance

<div class="api-domain-grid" markdown>

<div class="api-domain-card" markdown>

### :material-account-check-outline: Identity

A valid platform principal must map to an active SCM security record before SCM roles or permissions are considered.

</div>

<div class="api-domain-card api-domain-card--accent" markdown>

### :material-shield-key-outline: Capability

Active role assignments contribute active permissions. Multiple roles form an additive permission union.

</div>

<div class="api-domain-card" markdown>

### :material-domain: Scope

Business unit, warehouse, department, ownership and approval authority determine where a capability applies.

</div>

<div class="api-domain-card" markdown>

### :material-map-marker-path: Navigation

Active menu bindings translate effective permissions into visible pages and allowed frontend routes.

</div>

</div>

## Evidence And Precedence

When sources disagree, use this order:

1. backend permission and data-scope checks;
2. active deployed database configuration;
3. frontend route and action checks;
4. manual SQL migration intent; and
5. documentation.

| Concern | Primary Evidence |
|---|---|
| Platform API guard | `UNIF_SCM_Service/.../config/SecurityConfig.java` |
| Backend operations | `authorizationService.requirePermission(...)` and `hasPermission(...)` in service implementations |
| Current SCM user | `/api/scm/security/me` and `ScmAuthorizationServiceImpl` |
| Dynamic route access | `/api/scm/navigation/route-access` |
| Frontend route guard | `z7_unif_scm_ui/src/security/ProtectedRoute.tsx` |
| Frontend actions | `ScmSecurityContext` helpers and page-level permission checks |
| Role/menu configuration | `scm_role`, `scm_permission`, `scm_role_permission`, `scm_menu_item`, `scm_menu_permission` |
| Data scope | SCM user business-unit, warehouse, department and approval-authority tables |
| Current migration intent | SQL scripts `039` through `058` |

## Access Evaluation

```mermaid
flowchart TB
  LOGIN[Authenticated Platform User] --> JWT[JWT]
  JWT --> PLATFORM{ROLE_SCM_USER?}
  PLATFORM -->|No| DENY1[Reject SCM API]
  PLATFORM -->|Yes| ACTIVE{Active SCM User?}
  ACTIVE -->|No| DENY2[Reject SCM Access]
  ACTIVE -->|Yes| ROLES[Active User Roles]
  ROLES --> PERMS[Effective Active Permissions]
  PERMS --> MENU[Visible Menu Items]
  PERMS --> ROUTE[Allowed Route Entries]
  ROUTE --> PAGE[Protected React Page]
  PAGE --> ACTION[Visible Page Actions]
  ACTION --> BACKEND[Backend Permission Check]
  BACKEND --> SCOPE[BU / Warehouse / Department / Approval Scope]
  SCOPE --> STATE[Document State And Assignment]
  STATE --> RESULT[Allow Or Reject Operation]
```

1. `/api/scm/**` requires JWT authority `ROLE_SCM_USER`; health and actuator paths are exceptions.
2. SCM loads the current profile through `/api/scm/security/me`.
3. Active user-role and role-permission links produce effective permissions.
4. Menu permissions determine which active entries are returned to the UI.
5. `ProtectedRoute` compares the current path with allowed `EXACT`, `PREFIX` or `PATTERN` route entries.
6. Pages use `hasPermission`, `hasAnyPermission`, `hasAllPermissions`, `hasRole` and `hasAnyRole` for action visibility.
7. Backend services enforce the operation again and apply data scope and transaction-state rules.

!!! important "Visibility is not authorization"
    A visible menu, route, tab or button is never sufficient proof that an API operation is allowed. Backend enforcement is authoritative.

## Effective Access Calculation

The current implementation uses grant-based role permissions. It does not implement a separate negative or deny permission that overrides a grant.

```mermaid
flowchart TB
  USER[scm_user_security_status]
  UR[scm_user_role]
  ROLE[scm_role]
  RP[scm_role_permission]
  PERM[scm_permission]
  UNION[Distinct Effective Permission Union]
  PROFILE["/api/scm/security/me"]

  USER -->|active_flag Y and status ACTIVE| UR
  UR -->|active_flag Y| ROLE
  ROLE -->|active_flag Y| RP
  RP -->|active_flag Y| PERM
  PERM -->|active_flag Y| UNION
  UNION --> PROFILE
```

### Required Active Chain

A permission is effective only when every row in its grant chain is active:

| Link | Required State |
|---|---|
| SCM user | `active_flag = 'Y'` and `status_code = 'ACTIVE'` |
| User-role assignment | `scm_user_role.active_flag = 'Y'` |
| Role | `scm_role.active_flag = 'Y'` |
| Role-permission assignment | `scm_role_permission.active_flag = 'Y'` |
| Permission | `scm_permission.active_flag = 'Y'` |

`ScmSecurityMapper.findActivePermissionsByUserName(...)` returns distinct permissions across all qualifying roles. If two roles grant the same permission, the user receives one effective permission entry. Removing one of those roles does not remove the capability while another active grant remains.

!!! note "Assigned roles and effective permissions are different views"
    The profile's role list describes user-role assignments, while the effective-permission query applies the complete active chain. Diagnose access using the permissions returned by `/api/scm/security/me`, not by assuming every displayed role is currently effective.

### Additive Semantics

| Scenario | Result |
|---|---|
| Role A grants `PO_VIEW`; Role B grants `PO_CREATE` | User receives both permissions |
| Two active roles grant `ASSET_VIEW` | One distinct effective `ASSET_VIEW` capability |
| One grant is disabled but another active role grants the same permission | Permission remains effective |
| Role is inactive | Its permission grants do not contribute |
| Permission definition is inactive | It does not contribute through any role |
| User is inactive | No SCM application permission is effective |

There is no implicit inheritance between permission names. `PO_VIEW` does not imply `PO_CREATE`, and `ASSET_VIEW` does not imply `ASSET_REGISTER`. Any supporting read permission required by a command flow must be assigned explicitly.

### Data-Scope Evaluation

Permissions are global capability codes, while user scope records restrict their application.

| Scope Check | Current Mapper Semantics |
|---|---|
| Business unit | Any active assignment for the target business unit qualifies |
| Warehouse | Active `ADMIN` or the requested access type qualifies |
| Department | Active `ADMIN` or the requested access type qualifies |
| Approval authority | Exact configured module, transaction type and nullable scope/currency combination is stored and evaluated by approval setup/runtime behavior |

A list service may filter inaccessible rows, while a command service may reject an explicit inaccessible identifier with `403 Forbidden`. Therefore an empty list and a forbidden command can represent the same missing scope at different interaction points.

## Worked Access Trace: Asset Registration

The Asset Register demonstrates why a page, tab and command can have different access requirements.

```mermaid
flowchart TB
  ROLE[SCM_ASSET_REGISTRAR]
  GRANTS[ASSET_VIEW + ASSET_REGISTER]
  MENU[Asset Register Menu]
  ROUTE["/assets/register"]
  PAGE[ProtectedRoute Allows Page]
  TAB[Pending Asset Stock Tab]
  READ[Read Eligible Asset Stock]
  COMMAND[Register Assets]
  SCOPE[Business Unit Access]
  WRITE[Asset + Status History]

  ROLE --> GRANTS
  GRANTS --> MENU
  MENU --> ROUTE
  ROUTE --> PAGE
  PAGE --> TAB
  TAB --> READ
  READ --> COMMAND
  COMMAND --> SCOPE
  SCOPE --> WRITE
```

| Layer | Check |
|---|---|
| Role grant | `SCM_ASSET_REGISTRAR` receives both `ASSET_VIEW` and `ASSET_REGISTER` |
| Menu | Asset Register is visible when an active bound permission matches |
| Route | `/assets/register` must be returned as allowed by route access |
| Page | `ProtectedRoute` must match the current path |
| Tab/action | `AssetRegisterPage` exposes Pending Asset Stock only when `hasPermission("ASSET_REGISTER")` is true |
| Stock read | Eligible stock reads require `ASSET_VIEW` and apply business-unit filtering |
| Purchase source | Purchase-source lookup requires `ASSET_REGISTER` and business-unit access |
| Registration command | `AssetManagementServiceImpl.registerAssets(...)` requires `ASSET_REGISTER` and business-unit access |
| Persistence | Successful registration writes the asset and status history transactionally |

This is why granting only `ASSET_REGISTER` without its supporting view permission would be an incomplete user journey, even though the registration service still protects its command independently.

!!! important "Test direct API access"
    Hiding Pending Asset Stock is only the UI layer. Verification must also call the registration endpoint as a user without `ASSET_REGISTER` and confirm the backend rejects it.

## Security Dimensions

| Dimension | Question Answered |
|---|---|
| Platform authority | May this token call SCM APIs at all? |
| SCM user status | Is this user enabled in SCM? |
| Role | Which functional permission bundles are assigned? |
| Permission | Which view, create, update, submit, manage or action capability is granted? |
| Menu binding | Should a page appear in dynamic navigation? |
| Route access | May the protected frontend route render? |
| Business unit | Which organisational transactions may the user access? |
| Warehouse/location | Which inventory locations may the user operate on? |
| Department | Which department requests may the user create or inspect? |
| Approval authority | Which assigned tasks and value/scope limits may the user decide? |
| Document state | Is the requested action valid for the current lifecycle state? |

## Functional Role Families

### Platform And Administration

| Role | Intended Responsibility |
|---|---|
| `SCM_SYSTEM_ADMIN` | Full SCM administration and controlled support access |
| `SCM_BUSINESS_UNIT_ADMIN` | Business-unit, calendar and related access administration |
| `SCM_REFERENCE_ADMIN` | Reference-value administration |
| `SCM_ITEM_ADMIN` | Item, UOM, category and item-code-rule administration |
| `SCM_SUPPLIER_ADMIN` | Supplier and supplier-item administration |
| `SCM_TAX_ADMIN` | GST and charge configuration |
| `SCM_WORKFLOW_ADMIN` | Approval workflow configuration |

### Purchasing

| Role | Intended Responsibility |
|---|---|
| `SCM_DEPARTMENT_USER` | Raise scoped demand, including stock and asset requests where granted |
| `SCM_PURCHASING_BUYER` | Prepare and process PR and PO documents |
| `SCM_PURCHASING_MANAGER` | Purchasing processing with controlled amendment, issue and GST authority |
| `SCM_PR_APPROVER` | PR review context for assigned approval work |
| `SCM_PO_APPROVER` | PO review context for assigned approval work |
| `SCM_PURCHASING_AUDITOR` | Read-only purchasing visibility |
| `SCM_PURCHASING_ADMIN` | Broad controlled purchasing administration; not preferred for routine users |

The broad legacy `SCM_PURCHASING_USER` role is retired by script `040`; assign a function-specific purchasing role instead.

### Inventory And Receiving

| Role | Intended Responsibility |
|---|---|
| `SCM_INVENTORY_SETUP_ADMIN` | Warehouse, sub-inventory, locator, room and item-location setup |
| `SCM_STORE_OPERATOR` | Day-to-day GRN, fulfillment, transfer and stock visibility operations |
| `SCM_STORE_MANAGER` | Store operations plus adjustment and physical-count responsibility |
| `SCM_INVENTORY_AUDITOR` | Read-only inventory and report visibility |

The broad legacy `SCM_STORE_USER` role is retired by script `039`. Store roles do not receive Asset Management operating permissions merely because assets originate from stock.

### Supplier Invoices And Payables

| Role | Intended Responsibility |
|---|---|
| `SCM_INVOICE_USER` | Create and submit supplier invoices; no payment-update authority |
| `SCM_FINANCE_USER` | Review invoice chains and update payment status; no invoice creation/submission |
| `SCM_INVOICE_APPROVER` | Read invoice context for assigned approval work |
| `SCM_PAYABLES_AUDITOR` | Read-only invoice and payment visibility |

Purchasing roles may receive `INVOICE_VIEW` for document-chain traceability without invoice creation, submission or payment authority.

### Asset Management

Script `053` separates registration, custody, request, maintenance, AMC and audit responsibilities.

| Role | Intended Active Permissions After `058` |
|---|---|
| `SCM_ASSET_REGISTRAR` | `ASSET_VIEW`, `ASSET_REGISTER`, `INVENTORY_STOCK_VIEW`, `GRN_VIEW`, `PO_VIEW` |
| `SCM_ASSET_CONTROLLER` | `ASSET_VIEW`, `ASSET_ASSIGN`, `ASSET_REQUEST_VIEW`, `ASSET_REQUEST_FULFILL` |
| `SCM_ASSET_REQUESTER` | `ASSET_REQUEST_VIEW`, `ASSET_REQUEST_CREATE`, `ASSET_ACCEPT` |
| `SCM_ASSET_MAINTENANCE_MANAGER` | `ASSET_VIEW`, `ASSET_MAINTENANCE_VIEW`, `ASSET_MAINTENANCE_MANAGE`, `SUPPLIER_VIEW` |
| `SCM_AMC_MANAGER` | `ASSET_VIEW`, `AMC_CONTRACT_VIEW`, `AMC_CONTRACT_MANAGE`, `SUPPLIER_VIEW` |
| `SCM_ASSET_AUDITOR` | `ASSET_VIEW`, `ASSET_REQUEST_VIEW`, `ASSET_MAINTENANCE_VIEW`, `AMC_CONTRACT_VIEW` |
| `SCM_SYSTEM_ADMIN` | All active asset permissions |

`SCM_DEPARTMENT_USER` receives requester/acknowledgement permissions in addition to its department responsibilities. Corporate `SCM_AUDITOR` and `SCM_FINANCE_USER` receive read-only asset visibility. Scripts `056` and `057` add supplier lookup context to maintenance and AMC managers without supplier-maintenance authority.

The `ASSET_CUSTODIAN` role may exist from earlier configuration, but the separated model uses `SCM_ASSET_REQUESTER` or authorised department access for new assignments. Verify and migrate existing users before retiring any locally configured custodian role.

### Approval And Audit

| Role | Intended Responsibility |
|---|---|
| `SCM_APPROVER` | Common workflow-action permission; actual action remains assignment-driven |
| Domain approver roles | Read the relevant document while acting on assigned workflow tasks |
| `SCM_AUDITOR` | Broad read-only SCM visibility |
| Domain auditor roles | Read-only visibility limited to purchasing, inventory, payables or assets |

## Permission Families

| Domain | Representative Permissions |
|---|---|
| Foundation | `REFERENCE_VALUE_MANAGE`, `BUSINESS_UNIT_MANAGE`, `CALENDAR_VIEW`, `CALENDAR_MANAGE` |
| Item/master data | `UOM_VIEW`, `UOM_MANAGE`, `ITEM_VIEW`, `ITEM_CREATE`, `ITEM_UPDATE`, `SUPPLIER_VIEW` |
| Purchasing | `PR_VIEW`, `PR_CREATE`, `PR_UPDATE`, `PR_SUBMIT`, `PO_VIEW`, `PO_CREATE`, `PO_UPDATE`, `PO_SUBMIT`, `PO_AMEND`, `PO_ISSUE` |
| Receiving/inventory | `GRN_VIEW`, `GRN_CREATE`, `INVENTORY_STOCK_VIEW`, `STOCK_REQUEST_*`, `INVENTORY_TRANSFER_*`, `INVENTORY_ADJUSTMENT_*`, `PHYSICAL_COUNT_*` |
| Assets | `ASSET_VIEW`, `ASSET_REGISTER`, `ASSET_ASSIGN`, `ASSET_ACCEPT`, `ASSET_REQUEST_*`, `ASSET_MAINTENANCE_*`, `AMC_CONTRACT_*` |
| Payables | `INVOICE_VIEW`, `INVOICE_CREATE`, `INVOICE_SUBMIT`, `PAYMENT_UPDATE` |
| Workflow | `WORKFLOW_APPROVE`, `APPROVAL_RULE_*`, `APPROVAL_REGISTRY_*` |
| Security/menu | `SECURITY_*`, `SCM_MENU_VIEW`, `SCM_MENU_MANAGE` |

A `*_VIEW` permission normally supports read-only access. It must not be treated as permission to create, submit, post, assign, approve or update.

## Menu And Route Permission Matrix

The table records the current intended visibility rules. A deployed environment may contain additional active historical bindings until explicitly cleaned up.

### Dashboard

| Menu | Route | Intended Visibility Permission |
|---|---|---|
| Inventory Dashboard | `/inventory` | `INVENTORY_STOCK_VIEW` |
| Supplier Summary | `/supplier-summary` | `SUPPLIER_VIEW` |
| Department User Dashboard | `/dashboard/department` | `STOCK_REQUEST_CREATE` or `ASSET_REQUEST_CREATE` |

Script `054` moves Inventory Dashboard under Dashboard and grants stock visibility to store operator/manager roles. Script `058` moves Supplier Summary under Dashboard without changing `SUPPLIER_VIEW` access.

### Foundation And Administration

| Menu | Route | Intended Visibility Permission(s) |
|---|---|---|
| Reference Data | `/reference-data` | `REFERENCE_VALUE_MANAGE` |
| Business Units | `/business-units` | `BUSINESS_UNIT_MANAGE` |
| Document Numbering | `/document-numbering-rules` | `BUSINESS_UNIT_MANAGE` |
| Manage Calendar | `/manage-calendar` | `CALENDAR_VIEW` or `CALENDAR_MANAGE` |
| UOM Administration | `/uoms` | `UOM_VIEW` or `UOM_MANAGE` |
| Item Categories | `/item-categories` | `ITEM_CATEGORY_VIEW` or `ITEM_CATEGORY_MANAGE` |
| Item Code Rules | `/item-code-rules` | `ITEM_CODE_RULE_VIEW` or `ITEM_CODE_RULE_MANAGE` |
| Inventory Setup | `/inventory/setup` | `INVENTORY_SETUP_VIEW` or `INVENTORY_SETUP_MANAGE` |
| Security | `/security` | Applicable `SECURITY_*_READ` or `SECURITY_ACCESS_MANAGE` permission |
| Employee Directory | `/employee-directory` | `SECURITY_USER_READ` or `SECURITY_ACCESS_MANAGE` |
| Approval Workflow | `/approval-workflow` | `APPROVAL_RULE_VIEW` or `APPROVAL_RULE_MANAGE` |
| Approval Registry | `/approval-registry` | `APPROVAL_REGISTRY_VIEW` or `APPROVAL_REGISTRY_MANAGE` |
| Menu Administration | `/menu-administration` | `SCM_MENU_VIEW` or `SCM_MENU_MANAGE` |

Script `055` places Inventory Setup under Foundation and retires its former empty setup group.

### Masters And Purchasing

| Menu | Route | Intended Visibility Permission(s) |
|---|---|---|
| Items | `/item-master` | `ITEM_VIEW`, `ITEM_CREATE` or `ITEM_UPDATE` |
| Suppliers | `/supplier-master` | `SUPPLIER_VIEW`, `SUPPLIER_CREATE` or `SUPPLIER_UPDATE` |
| Supplier Item Mapping | `/supplier-items` | `SUPPLIER_ITEM_VIEW` or `SUPPLIER_ITEM_MANAGE` |
| Purchase Requisitions | `/purchasing/requisitions` | Any active `PR_*` view/command permission bound to the menu |
| Purchase Orders | `/purchasing/orders` | Any active `PO_*` view/command permission bound to the menu |

### Inventory

| Menu | Route | Intended Visibility Permission(s) |
|---|---|---|
| Goods Receipts | `/inventory/goods-receipts` | `GRN_VIEW` or `GRN_CREATE` |
| Stock Requests | `/inventory/stock-requests` | `STOCK_REQUEST_VIEW`, `STOCK_REQUEST_CREATE` or approval permission where active |
| Stock Request Fulfilment | `/inventory/stock-request-fulfillment` | `STOCK_REQUEST_FULFILL` |
| Transfers | `/inventory/transfers` | `INVENTORY_TRANSFER_VIEW` or create/legacy transfer permission |
| Stock Adjustments | `/inventory/stock-adjustments` | `INVENTORY_ADJUSTMENT_VIEW` or create/legacy adjustment permission |
| Physical Stock Count | `/inventory/physical-counts` | `PHYSICAL_COUNT_VIEW`, `PHYSICAL_COUNT_CREATE` or `PHYSICAL_COUNT_ADJUST` |
| Stock On Hand | `/inventory/stock-on-hand` | `INVENTORY_STOCK_VIEW` |
| Item Ledger | `/inventory/item-ledger` | `INVENTORY_STOCK_VIEW` |
| Issue History | `/inventory/issue-history` | `INVENTORY_ISSUE_VIEW` |

### Asset Management

| Menu | Route | Intended Visibility Permission(s) |
|---|---|---|
| Asset Register | `/assets/register` | `ASSET_VIEW` or `ASSET_REGISTER` |
| Asset Requests | `/assets/requests` | `ASSET_REQUEST_VIEW` or `ASSET_REQUEST_CREATE` |
| Asset Request Fulfilment | `/assets/request-fulfillment` | `ASSET_REQUEST_FULFILL` |
| Asset Custody | `/assets/assignments` | `ASSET_VIEW` or `ASSET_ASSIGN` |
| Asset Maintenance | `/assets/maintenance` | `ASSET_MAINTENANCE_VIEW` or `ASSET_MAINTENANCE_MANAGE` |
| AMC Contracts | `/assets/amc-contracts` | `AMC_CONTRACT_VIEW` or `AMC_CONTRACT_MANAGE` |
| Asset Acknowledgements | `/assets/acknowledgements` | `ASSET_ACCEPT` |

`ASSET_REGISTER` additionally controls the **Pending Asset Stock** tab and registration action. `ASSET_VIEW` alone opens the registered-asset view and does not grant registration authority.

### Payables And Approvals

| Menu | Route | Intended Visibility Permission(s) |
|---|---|---|
| Supplier Invoices | `/payables/invoices` | `INVOICE_VIEW`, `INVOICE_CREATE`, `INVOICE_SUBMIT` or `PAYMENT_UPDATE` |
| Payables by Supplier | `/payables/by-supplier` | `INVOICE_VIEW` |
| Supplier Payment Statement | `/payables/supplier-statement` | `INVOICE_VIEW` |
| My Approvals | `/approvals/my-tasks` | `WORKFLOW_APPROVE` |

Scripts `050` and `051` add the two supplier reporting pages under Payables without granting invoice creation or payment-update authority.

## Navigation Resolution

Navigation is derived from active menu rows and active menu-permission bindings. The same source data produces both the visible menu tree and route-access response.

### Page Visibility Rules

```mermaid
flowchart TB
  PAGE[Active PAGE Menu Item]
  BINDINGS{Has Active Permission Bindings?}
  PUBLIC{public_flag = Y?}
  MATCH{Any Bound Permission Effective?}
  SHOW[Page Is Visible/Allowed]
  HIDE[Page Is Hidden/Denied]

  PAGE --> BINDINGS
  BINDINGS -->|No| PUBLIC
  PUBLIC -->|Yes| SHOW
  PUBLIC -->|No| HIDE
  BINDINGS -->|Yes| MATCH
  MATCH -->|Yes| SHOW
  MATCH -->|No| HIDE
```

Multiple permissions bound to one page use **OR** semantics: any matching effective permission makes the page visible. A page with no permission bindings is visible only when `public_flag = 'Y'`.

A `GROUP` does not require a direct permission. It appears only when at least one descendant page remains visible after permission filtering. Empty groups are removed from the user menu.

### Route Match Types

| Match Type | Frontend Behavior | Appropriate Use |
|---|---|---|
| `EXACT` | Current path must equal the configured route | List or single fixed page |
| `PREFIX` | Exact path or any child path below it matches | A page family intentionally sharing one access rule |
| `PATTERN` | Colon segments match one non-slash path value | Detail route such as `/assets/register/:id` |

The backend validates that:

- menu type is `GROUP` or `PAGE`;
- page items have a route;
- group items do not retain a route;
- active page routes are unique;
- match type is `EXACT`, `PREFIX` or `PATTERN`; and
- a `PATTERN` route contains at least one colon parameter.

`/api/scm/navigation/route-access` returns active page routes with an `allowed` flag. `ProtectedRoute` normalises trailing slashes and evaluates the configured strategy. The presence of a route row is not itself permission; `allowed` must be true.

### Administrative Preview

Security and Menu Administration expose preview operations for:

- a role's effective menu and routes;
- a user's effective menu and routes; and
- a permission's active menu bindings and route effects.

Use preview before deploying a broad permission reassignment. It reveals accidental access to unrelated pages without requiring administrators to impersonate the target user.

## Frontend Access Cache And Invalidation

The frontend caches access-related server state:

| Query | Key | Freshness |
|---|---|---|
| Current SCM profile | `["security", "me"]` | Five minutes |
| Route access | `["navigation", "route-access"]` | Five minutes |
| Dynamic menu | `["navigation-menu"]` | Five minutes |
| User preferences | `["user-preferences"]` | Five minutes |

Menu Administration currently invalidates its administration tree, dynamic menu and route-access queries after menu changes.

Security Administration currently invalidates security user, role and permission administration lists after assignments. It does not automatically invalidate every affected signed-in user's current profile, menu and route cache in another browser session.

!!! warning "Access changes may not appear immediately"
    After changing a user's roles or a role's permissions, the target user's browser may retain prior access state until cache expiry, explicit refetch, page refresh or a new sign-in. Backend permission checks read current database state and can reject a command before the stale UI catches up.

For future security mutation work, invalidate at least the current profile, dynamic menu and route-access keys when the changed principal is the signed-in user. Cross-session revocation still requires short cache windows, refresh/re-authentication, or a server-driven invalidation strategy.

## Page-Level Action Controls

| Page | Permission-Controlled Action |
|---|---|
| Purchase Requisitions | Create, update and submit use `PR_CREATE`, `PR_UPDATE`, `PR_SUBMIT` |
| Purchase Orders | Create, update, submit, amend and issue use their respective `PO_*` permissions |
| Goods Receipts | Create/post workflow begins with `GRN_CREATE`; view-only users cannot create |
| Stock Transfers | New transfer requires transfer-create/legacy create permission |
| Stock Adjustments | New adjustment requires adjustment-create/legacy create permission |
| Physical Count | Create and variance-adjust actions are separate permissions |
| Asset Register | Pending stock and registration require `ASSET_REGISTER` |
| Asset Custody | Assignment, transfer, return and retirement require `ASSET_ASSIGN` |
| Asset Maintenance | Create/process actions require `ASSET_MAINTENANCE_MANAGE` |
| AMC Contracts | Create/update actions require `AMC_CONTRACT_MANAGE` |
| Supplier Invoices | Create, submit and payment update are three separate authorities |
| Security/Menu pages | Read permissions expose data; manage permissions expose mutation actions |

## Data Scope

Permission answers **what** a user may do; scope answers **where** they may do it.

| Scope | Typical Effect |
|---|---|
| Business unit | Restricts master and transaction access to assigned organisational units |
| Warehouse/location | Restricts receiving, stock, transfer, adjustment and count operations |
| Department | Restricts requester visibility and department demand |
| Approval authority | Restricts tasks by transaction type, assignment, amount or organisational boundary |

A permission without the required scope may still produce an empty lookup, hidden option or `403 Forbidden` response.

## Approval Permission And Authority

Approval access has four distinct concepts:

| Concept | Purpose |
|---|---|
| Domain view permission | Allows the approver to inspect the underlying PR, PO, invoice or inventory document |
| `WORKFLOW_APPROVE` | Binds My Approvals navigation to users intended to perform approval work |
| User approval authority | Configures module, transaction type, optional BU/department/warehouse, amount and currency boundary |
| Runtime task assignment | Identifies the exact approver allowed to action a pending task |

```mermaid
flowchart TB
  VIEW[Domain View Permission]
  MENU[WORKFLOW_APPROVE Menu Access]
  AUTHORITY[Configured Approval Authority]
  RULE[Active Rule And Criteria]
  TASK[Runtime Task Assigned To User]
  LEVEL[Earlier Levels Complete]
  PENDING[Task And Instance Pending]
  ACTION[Approve, Pushback Or Reject]

  VIEW --> MENU
  MENU --> AUTHORITY
  AUTHORITY --> RULE
  RULE --> TASK
  TASK --> LEVEL
  LEVEL --> PENDING
  PENDING --> ACTION
```

### Current Runtime Enforcement

`ApprovalTaskServiceImpl` protects actions by requiring:

1. an existing approval task;
2. exact assignment to the current principal;
3. pending task and approval-instance state; and
4. no lower approval level remaining pending.

Transaction approval-trail reads separately require the underlying domain view permission and business-unit access.

!!! warning "Current permission boundary"
    In the current implementation, `WORKFLOW_APPROVE` controls My Approvals menu visibility, but approval task endpoints do not call `requirePermission("WORKFLOW_APPROVE")`. The task assignment and task state are the final backend action guards. If policy requires removing `WORKFLOW_APPROVE` to revoke action capability immediately, add and test an explicit backend permission check rather than relying only on navigation.

Approval authority should be treated as configuration used to create the correct tasks, not as a substitute for runtime task assignment. A broad authority record does not allow a user to action a task assigned to somebody else.

## Functional Administration

| Task | Required Permission |
|---|---|
| View SCM users | `SECURITY_USER_READ` |
| View roles | `SECURITY_ROLE_READ` |
| View permissions | `SECURITY_PERMISSION_READ` |
| Assign roles and data scope | `SECURITY_ACCESS_MANAGE` |
| View menu configuration | `SCM_MENU_VIEW` |
| Change menu configuration | `SCM_MENU_MANAGE` |

Assign the narrow functional role first. Reserve `SCM_SYSTEM_ADMIN` for SCM platform administration and controlled support.

## Adding Or Changing Access Safely

Treat a new permission as a cross-layer contract rather than a database label.

```mermaid
flowchart TB
  REQUIREMENT[Define One Business Capability]
  CODE[Choose Stable Permission Code]
  BACKEND[Add Backend Enforcement]
  CATALOG[Create Permission Definition]
  ROLE[Grant To Narrow Functional Role]
  MENU[Bind Relevant Menu And Route]
  FRONTEND[Guard Tabs And Commands]
  SCOPE[Define Required Data Scope]
  MIGRATION[Create Ordered Idempotent SQL]
  TEST[Run Positive And Negative Tests]
  DOCS[Update Matrices, API And User Guidance]

  REQUIREMENT --> CODE
  CODE --> BACKEND
  BACKEND --> CATALOG
  CATALOG --> ROLE
  ROLE --> MENU
  MENU --> FRONTEND
  FRONTEND --> SCOPE
  SCOPE --> MIGRATION
  MIGRATION --> TEST
  TEST --> DOCS
```

### Step-By-Step Procedure

1. Define the smallest capability: view, create, update, submit, post, fulfill, assign, manage or approve.
2. Select a stable uppercase permission code aligned with its domain and transaction type.
3. Add `requirePermission(...)` at every backend service command or sensitive read that needs the capability.
4. Add data-scope checks close to the target business data.
5. Create or reactivate the permission definition with module, category and transaction metadata.
6. Grant it to the narrowest functional role; avoid expanding broad operational roles for convenience.
7. Bind only the pages that the permission should reveal.
8. Add the frontend visibility check for relevant actions, tabs or fields.
9. Add an ordered SQL script for environment promotion, including reactivation logic where reruns are intended.
10. Include verification queries for roles, permissions, menus and routes.
11. Test one permitted user and several denied variations.
12. Update this matrix, the API reference and affected user-manual pages.

### Permission Naming Guidance

| Capability | Preferred Shape | Example |
|---|---|---|
| Read | `<DOMAIN>_VIEW` | `ASSET_VIEW` |
| Create | `<DOMAIN>_CREATE` | `PR_CREATE` |
| Update | `<DOMAIN>_UPDATE` | `PO_UPDATE` |
| Submit | `<DOMAIN>_SUBMIT` | `INVOICE_SUBMIT` |
| Specific command | `<DOMAIN>_<ACTION>` | `PO_ISSUE`, `ASSET_ACCEPT` |
| Broad setup maintenance | `<DOMAIN>_MANAGE` | `UOM_MANAGE` |

Do not overload one permission merely because two controls currently share a page. Separate permissions when actions represent different responsibilities or segregation-of-duties boundaries.

## Access-Control Anti-Patterns

| Anti-Pattern | Risk | Corrective Pattern |
|---|---|---|
| Checking only `hasRole(...)` in React | Role bundle may change while code remains hard-coded | Check stable permission codes and enforce backend permission |
| Hiding a button without backend protection | Direct API caller can bypass UI | Add service-level `requirePermission(...)` |
| Granting a manage permission to solve a missing lookup | Unnecessary mutation authority | Grant the narrow view permission required by the lookup |
| Adding an operating permission to a broad store/purchasing role | Breaks separation of duties | Create or use a function-specific role |
| Binding a page only to a command permission | View-only users cannot inspect records | Include the intended view permission where appropriate |
| Binding one permission to unrelated pages | Permission creates surprising navigation access | Preview permission impact and split bindings |
| Assuming role removal revokes a duplicated permission | Another active role may still grant it | Inspect distinct effective permissions |
| Treating an empty list as “no data” | Scope may be missing | Test explicit scoped lookup/API behavior |
| Editing production rows without an ordered script | Environments drift and cannot be reproduced | Use reviewed migration SQL and verification queries |
| Reusing a route path | Ambiguous protected-route behavior | Keep active page routes unique |

## Migration Summary

| Script | Security/Navigation Effect |
|---|---|
| `039` | Separates inventory setup, store operator/manager and inventory audit; retires broad Store User |
| `040` | Separates purchasing buyer/manager, approvers and audit; retires broad Purchasing User |
| `043` | Aligns GRN creation with store operations and read-only traceability roles |
| `045` | Separates invoice creation/submission, invoice approval visibility, finance payment update and payables audit |
| `050` | Adds Payables by Supplier |
| `051` | Adds Supplier Payment Statement |
| `052` | Adds Item Ledger with stock-view permission |
| `053` | Separates Asset Management responsibilities and removes asset operations from store roles |
| `054` | Moves Inventory Dashboard under Dashboard and aligns it with stock visibility |
| `055` | Moves Inventory Setup under Foundation |
| `056` | Adds supplier lookup access for Asset Maintenance Manager |
| `057` | Adds supplier lookup access for AMC Manager |
| `058` | Moves Supplier Summary under Dashboard |

## Migration Execution Discipline

Security and navigation scripts are operational changes. Apply them with the same control as schema migrations.

### Before Execution

1. Confirm the target database and current highest applied script.
2. verify prerequisite roles, permissions and menu codes exist;
3. review which existing grants the script activates or deactivates;
4. identify users who depend on a legacy role being retired;
5. capture current role-permission and menu-permission state; and
6. test the script against a representative non-production copy.

### Idempotency Expectations

Do not assume every statement is repeatable merely because a file is labelled manual.

| Pattern | Expected Behavior |
|---|---|
| `INSERT IGNORE` | Avoids a duplicate insert when the unique key already exists |
| Follow-up activation `UPDATE` | Reactivates an intended mapping that already exists but is disabled |
| Cleanup `UPDATE ... active_flag = 'N'` | Removes unintended effective authority without deleting history |
| Conditional DDL using `information_schema` | Adds structure only when absent |
| Plain `INSERT` or state-sensitive update | Requires explicit rerun review |

A skipped `INSERT IGNORE` does not update stale descriptive metadata or reactivate an existing inactive row. This is why later scripts often include explicit normalisation and activation updates.

### Rollback Strategy

Most access scripts do not have an automatic down migration. Prepare a compensating plan before production execution:

- restore previous `active_flag` values for affected assignments;
- restore previous menu parent, sort order, route and bindings;
- reassign users temporarily removed from a legacy role if migration must be reversed;
- avoid deleting security history or system definitions; and
- use the pre-execution snapshot to generate exact corrective updates.

After execution, run the script's verification queries and the representative role tests below. Record the target environment, execution time, script checksum/version and verification result in the deployment evidence.

## Deployment Verification

After running manual scripts, verify the effective database state rather than assuming success:

```sql
SELECT r.role_code, p.permission_code, rp.active_flag
FROM scm_role_permission rp
JOIN scm_role r ON r.role_id = rp.role_id
JOIN scm_permission p ON p.permission_id = rp.permission_id
WHERE r.active_flag = 'Y'
ORDER BY r.role_code, p.permission_code;
```

```sql
SELECT parent.menu_code AS parent_menu_code,
       child.menu_code,
       child.route_path,
       child.sort_order,
       p.permission_code,
       mp.active_flag
FROM scm_menu_item child
LEFT JOIN scm_menu_item parent ON parent.menu_item_id = child.parent_menu_item_id
LEFT JOIN scm_menu_permission mp ON mp.menu_item_id = child.menu_item_id
LEFT JOIN scm_permission p ON p.permission_id = mp.permission_id
WHERE child.active_flag = 'Y'
ORDER BY parent.sort_order, child.sort_order, p.permission_code;
```

Also test representative users through `/api/scm/security/me`, `/api/scm/navigation/menu` and `/api/scm/navigation/route-access`, then call at least one allowed and one forbidden backend operation per role.

## Developer Verification Matrix

Test access as a matrix, not only as the intended role.

| Scenario | Expected Result |
|---|---|
| Active user, active role, active permission and valid scope | Page/action/API succeeds |
| Valid JWT without `ROLE_SCM_USER` | SCM API rejected at platform security layer |
| `ROLE_SCM_USER` but no active SCM user | SCM profile and protected business APIs rejected |
| Active user with no qualifying role grant | Permission absent from `/security/me`; command rejected |
| Permission granted through two roles, one removed | Permission remains through the second role |
| View permission without command permission | Page/read succeeds; command control hidden and direct command rejected |
| Command permission without required scope | Explicit scoped command rejected or list filtered empty |
| Menu binding absent but backend permission present | Page hidden/route denied; direct API may still succeed if backend permits |
| Menu visible but backend permission absent | UI may render, but backend command must reject |
| Inactive role-permission link | Permission absent from effective profile |
| Assigned approval task for another user | Action rejected |
| Assigned task already actioned or earlier level pending | Conflict response |
| Transaction in wrong lifecycle state | Domain service rejects action |

### Minimum Role Test Pack

For each function-specific role, verify:

- expected menus are present;
- unrelated menus are absent;
- expected route is allowed;
- one representative read succeeds;
- one representative command succeeds where applicable;
- a prohibited command returns `403` or the appropriate business rejection;
- out-of-scope business-unit/warehouse/department data is hidden or rejected; and
- `/api/scm/security/me` contains only intended effective permissions.

## Access Diagnostics

```mermaid
flowchart TB
  ISSUE[User Reports Access Problem]
  HTTP{HTTP Result?}
  AUTH[Check Session, JWT And ROLE_SCM_USER]
  PROFILE[Check Active SCM Profile]
  PERM[Check Effective Permission]
  MENU[Check Menu Binding And Route Access]
  SCOPE[Check Data Scope And Ownership]
  STATE[Check Transaction State Or Task Assignment]
  CACHE[Refresh Security/Menu/Route Cache]
  RESOLVE[Correct Configuration Or Code]

  ISSUE --> HTTP
  HTTP -->|401| AUTH
  HTTP -->|403 platform| AUTH
  HTTP -->|403 SCM message| PROFILE
  HTTP -->|Page/menu missing| PERM
  HTTP -->|Empty data| SCOPE
  PROFILE --> PERM
  PERM --> MENU
  MENU --> SCOPE
  SCOPE --> STATE
  STATE --> CACHE
  CACHE --> RESOLVE
```

| Symptom | First Check | Then Check |
|---|---|---|
| `401 Unauthorized` | Gateway session and authentication redirect | JWT issuer/expiry |
| `403` with insufficient authority | JWT contains `ROLE_SCM_USER` | Gateway token relay |
| `Missing SCM permission: X` | `X` in `/api/scm/security/me` | Complete active grant chain |
| User not active/configured | `scm_user_security_status` | Principal username mapping |
| Menu missing | Effective permission and menu binding | Active parent/child rows and cache |
| Direct URL denied | `/navigation/route-access` allowed flag | Route path and match type |
| Button/tab missing | Page-level permission check | Cached current profile |
| Lookup empty | BU/warehouse/department access | Supporting lookup permission |
| Approval action denied | Task assignee and state | Earlier level and domain context |
| Access changed but UI unchanged | Five-minute query caches | Refresh, refetch or new sign-in |

## Security Evidence Sources

| Concern | Source |
|---|---|
| Platform API gate and JWT authority extraction | `config/SecurityConfig.java` |
| Current principal name | `security/CurrentUserProvider.java` |
| Active profile and permission checks | `service/impl/ScmAuthorizationServiceImpl.java` |
| Effective permission and data-scope SQL | `mapper/ScmSecurityMapper.java` |
| Security administration and audit | `service/impl/ScmSecurityAdminServiceImpl.java` |
| Dynamic menu and route derivation | `service/impl/NavigationMenuServiceImpl.java` |
| Menu SQL and active bindings | `mapper/NavigationMenuMapper.java` |
| Frontend profile cache | `src/security/ScmSecurityContext.tsx` |
| Frontend route matching | `src/security/ProtectedRoute.tsx` |
| Menu/query invalidation | `SecurityAdminPage.tsx`, `MenuAdministrationPageContent.tsx` |
| Approval task enforcement | `service/impl/ApprovalTaskServiceImpl.java` |
| Security API contracts | [Security APIs](security-apis.md) |
| Migration intent | `src/main/resources/sql/039...058` |

## Related Pages

- [SCM Overview](../overview.md)
- [Frontend Development](frontend.md)
- [Security APIs](security-apis.md)
- [User Role-Based Access](../user-manual/role-based-access.md)
- [Navigation Guide](../user-manual/navigation-guide.md)
