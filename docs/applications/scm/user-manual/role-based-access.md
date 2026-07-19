# Role-Based Access

SCM access is organised around job responsibilities. Roles bundle permissions for a responsibility, while organisational scope and document state determine which records and actions are available at a particular moment.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Access And Responsibility</p>
    <h2>See the right work, perform the right action and stay within your assigned scope</h2>
    <p>A role does not simply unlock a page. Effective access combines your active SCM profile, functional roles, permissions, organisational scope, document status and, for approvals, task assignment.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Effective Access</span>
    <strong>Role + Scope + Status</strong>
    <span>Approval also requires an assigned task</span>
  </div>
</div>

## Start With Your Responsibility

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-account-arrow-right-outline: [Requester](#request-and-purchasing-roles)
Raise purchase, stock or asset demand and track it through approval and fulfilment.
</div>

<div class="manual-card" markdown>
### :material-cart-plus: [Purchasing](#request-and-purchasing-roles)
Prepare requisitions and orders, manage commercial details and issue approved POs.
</div>

<div class="manual-card" markdown>
### :material-package-variant-closed-check: [Stores And Inventory](#stores-and-inventory-roles)
Receive material, issue stock, transfer inventory and maintain controlled stock accuracy.
</div>

<div class="manual-card" markdown>
### :material-receipt-text-check: [Invoices And Finance](#supplier-invoice-and-payables-roles)
Record supplier invoices, review document chains and maintain payment progress.
</div>

<div class="manual-card" markdown>
### :material-barcode-scan: [Asset Management](#asset-management-roles)
Register assets, manage requests and custody, process maintenance and maintain AMC coverage.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: [Approver](#approval-and-audit-roles)
Review only assigned tasks and decide whether work may continue, needs correction or must stop.
</div>

<div class="manual-card" markdown>
### :material-chart-box-outline: [Auditor](#approval-and-audit-roles)
Review records, history and evidence without routine transaction-maintenance authority.
</div>

<div class="manual-card" markdown>
### :material-shield-check-outline: [Administrator](#administration-roles)
Maintain controlled foundation, master, workflow, security or navigation configuration.
</div>

</div>

## How SCM Decides Access

```mermaid
flowchart TB
  LOGIN[Authenticated UNIF User] --> PLATFORM{SCM Application Access?}
  PLATFORM -->|No| DENY1[SCM Is Unavailable]
  PLATFORM -->|Yes| PROFILE{Active SCM Profile?}
  PROFILE -->|No| DENY2[SCM Access Is Rejected]
  PROFILE -->|Yes| ROLES[Active Functional Roles]
  ROLES --> PERMS[Combined Active Permissions]
  PERMS --> MENU[Visible Menu And Allowed Route]
  MENU --> ACTION[Page And Action Permission]
  ACTION --> SCOPE[Business Unit / Warehouse / Department Scope]
  SCOPE --> STATE[Document Status And Business Rules]
  STATE --> TASK{Approval Action?}
  TASK -->|No| RESULT[Allow Or Reject Operation]
  TASK -->|Yes| ASSIGN[Assigned Task And Authority]
  ASSIGN --> RESULT
```

| Access Layer | What It Answers | User-Visible Effect |
|---|---|---|
| Platform access | May this signed-in account use SCM? | SCM opens or redirects/rejects access. |
| SCM profile | Is the user active inside SCM? | The workspace and effective access can load. |
| Role | Which job responsibilities are assigned? | Related permission bundles become available. |
| Permission | May the user view, create, update, submit or perform a named action? | Menus, pages and commands appear as appropriate. |
| Data scope | Which business unit, warehouse, location or department is authorised? | Lists, lookups and selectable records are restricted. |
| Document status | Is the action valid at this lifecycle stage? | Edit or process actions appear only when applicable. |
| Approval task | Is this decision assigned and within authority? | The task appears under My Approvals and can be decided. |

!!! important "Visible does not mean editable"
    A user may open a page for traceability while lacking create, submit, issue, payment, assignment or maintenance authority. The backend checks the requested operation again even when the page is visible.

## Role, Permission And Scope

These terms are related but not interchangeable.

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-account-check-outline: Role
A named job responsibility such as Store Operator, Purchasing Buyer or Asset Registrar.
</div>

<div class="manual-card" markdown>
### :material-gesture-tap-button: Permission
A specific capability such as View, Create, Submit, Fulfil, Assign, Manage or Approve.
</div>

<div class="manual-card" markdown>
### :material-office-building-outline: Scope
The business units, departments, warehouses or locations within which permissions apply.
</div>

<div class="manual-card" markdown>
### :material-file-document-check-outline: State
The document status and business conditions that determine whether an action is currently valid.
</div>

</div>

A user may have several roles. SCM combines the active permissions from all assigned roles, then applies scope and transaction rules.

## Operational Roles

### Request And Purchasing Roles

| Role | Main Work Areas | Key Actions | Normal Boundary |
|---|---|---|---|
| **Department User** (`SCM_DEPARTMENT_USER`) | Department dashboard, Purchase Requisitions, Stock Requests and Asset Requests where assigned | Create and track scoped demand; acknowledge own assigned assets where granted | Does not perform purchasing issue, store fulfilment or asset control. |
| **Purchasing Buyer** (`SCM_PURCHASING_BUYER`) | Purchase Requisitions and Purchase Orders | Create, update and submit PR/PO documents | Does not obtain approval merely by creating the document. |
| **Purchasing Manager** (`SCM_PURCHASING_MANAGER`) | Purchase Requisitions and Purchase Orders | Purchasing processing plus controlled PO amendment, issue and GST-related authority | Approval remains assignment-driven; it is not implied by manager status. |
| **PR Approver** (`SCM_PR_APPROVER`) | My Approvals and PR review context | Decide assigned PR tasks | Does not receive routine PR/PO operating authority from the approver role. |
| **PO Approver** (`SCM_PO_APPROVER`) | My Approvals and PO review context | Decide assigned PO tasks | Does not receive routine PO creation, amendment or issue authority. |
| **Purchasing Auditor** (`SCM_PURCHASING_AUDITOR`) | Purchasing lists, details and history | Read purchasing evidence | No routine create, submit, amend or issue authority. |

Use [Procurement To Payment](key-workflows.md#procurement-to-payment) to see the handoff between requester, buyer, approver, stores and finance.

### Stores And Inventory Roles

| Role | Main Work Areas | Key Actions | Normal Boundary |
|---|---|---|---|
| **Store Operator** (`SCM_STORE_OPERATOR`) | Inventory Dashboard, Goods Receipts, Stock Request Fulfilment, Transfers and stock views | Receive/post authorised goods, fulfil approved stock demand, transfer stock and review balances | Does not automatically receive adjustment, physical-count or Asset Management authority. |
| **Store Manager** (`SCM_STORE_MANAGER`) | Store Operator areas plus Stock Adjustments and Physical Stock Count | Manage store operations and controlled stock-correction work | Does not automatically register, assign or maintain assets. |
| **Inventory Setup Admin** (`SCM_INVENTORY_SETUP_ADMIN`) | Foundation → Inventory Setup | Maintain warehouses, sub-inventories, locators, rooms and item-location setup | Setup responsibility does not imply daily stock-operation authority. |
| **Inventory Auditor** (`SCM_INVENTORY_AUDITOR`) | Inventory transactions, balances, ledger, issues and setup views | Review inventory evidence | No routine receipt, fulfilment, transfer, adjustment or count action. |

!!! note "Store stock and registered assets are different responsibilities"
    Store roles control quantity-based inventory. Asset roles control individually registered assets and their custody lifecycle. Receiving an asset-enabled item does not authorise a store user to register or assign it.

Use [Inventory Movement And Control](key-workflows.md#inventory-movement-and-control) for transfer, adjustment and physical-count responsibilities.

### Supplier Invoice And Payables Roles

| Role | Main Work Areas | Key Actions | Normal Boundary |
|---|---|---|---|
| **Invoice User** (`SCM_INVOICE_USER`) | Supplier Invoices | Create, update and submit supplier invoices | Does not update payment status. |
| **Finance User** (`SCM_FINANCE_USER`) | Supplier Invoices and payables reports | Review document chains and update payment status/proof | Does not create or submit supplier invoices. |
| **Invoice Approver** (`SCM_INVOICE_APPROVER`) | My Approvals and invoice review context | Decide assigned invoice tasks | Does not gain invoice creation or payment-update authority. |
| **Payables Auditor** (`SCM_PAYABLES_AUDITOR`) | Supplier Invoices, Payables by Supplier and Supplier Payment Statement | Review invoice and payment evidence | No invoice or payment-maintenance authority. |

Purchasing roles may receive invoice-view access to trace PR, PO, GRN and invoice relationships. View access does not permit invoice submission or payment update.

Use [Supplier Invoices](payables/supplier-invoices.md) for the invoice lifecycle and [Procurement To Payment](key-workflows.md#procurement-to-payment) for the complete chain.

## Asset Management Roles

Asset Management deliberately separates registration, custody, requesting, maintenance, AMC management and audit.

| Role | Main Work Areas | Can Do | Does Not Normally Do |
|---|---|---|---|
| **Asset Registrar** (`SCM_ASSET_REGISTRAR`) | Asset Register, Pending Asset Stock and source traceability | View registered assets; register eligible asset stock; view PO, GRN and stock source context | Assign assets, fulfil requests, process maintenance or manage AMC contracts. |
| **Asset Controller** (`SCM_ASSET_CONTROLLER`) | Asset Register, Asset Request Fulfilment and Asset Custody | View assets; assign, transfer, return and retire custody; fulfil approved requests | Register assets, acknowledge personal custody, process maintenance or manage AMC contracts. |
| **Asset Requester** (`SCM_ASSET_REQUESTER`) | Asset Requests and Asset Acknowledgements | Create/view asset requests and accept or reject own custody assignment | Register, assign, transfer or fulfil assets. |
| **Asset Maintenance Manager** (`SCM_ASSET_MAINTENANCE_MANAGER`) | Asset Register and Asset Maintenance | View assets; create/process maintenance tickets; use supplier lookup context | Register/assign assets, fulfil requests or manage AMC contracts. |
| **AMC Manager** (`SCM_AMC_MANAGER`) | Asset Register and AMC Contracts | View assets; manage AMC contracts and covered assets; use supplier lookup context | Register/assign assets or process maintenance tickets. |
| **Asset Auditor** (`SCM_ASSET_AUDITOR`) | Asset Register, Requests, Maintenance and AMC Contracts | Review asset information and lifecycle evidence | Perform asset write or custody actions. |

!!! note "Pending Asset Stock"
    The **Pending Asset Stock** tab and **Register Assets** action require asset-registration permission. Asset-view permission alone opens registered assets but does not grant registration authority.

Department users may also receive request and acknowledgement access. Corporate auditors and finance users may receive read-only asset visibility. The final result is the combination of every active role assigned to the user.

Use [Stock To Registered Asset](key-workflows.md#stock-to-registered-asset), [Asset Request To Custody](key-workflows.md#asset-request-to-custody) and the [Asset Management guide](asset-management/index.md).

## Administration Roles

Administrative roles maintain controlled configuration. They should be assigned for the specific setup responsibility rather than used as a substitute for operational roles.

| Role | Main Responsibility | Typical Work Areas |
|---|---|---|
| **Reference Admin** (`SCM_REFERENCE_ADMIN`) | Controlled reference values | Foundation → Reference Data |
| **Business Unit Admin** (`SCM_BUSINESS_UNIT_ADMIN`) | Business units, calendars and related access setup | Business Units, Document Numbering and Manage Calendar as permitted |
| **Item Admin** (`SCM_ITEM_ADMIN`) | UOMs, categories, item rules and item masters | UOM Administration, Item Categories, Item Code Rules and Items |
| **Supplier Admin** (`SCM_SUPPLIER_ADMIN`) | Supplier and supplier-item information | Suppliers and Supplier Item Mapping |
| **Workflow Admin** (`SCM_WORKFLOW_ADMIN`) | Approval rules and criteria | Approval Workflow and related registry access as permitted |
| **System Admin** (`SCM_SYSTEM_ADMIN`) | Broad SCM security, configuration and controlled support | Security, Menu Administration and all required support areas |

A System Admin role is powerful and should not be the default solution for a missing operational permission.

## Approval And Audit Roles

| Role | Responsibility | Important Limit |
|---|---|---|
| **Approver** (`SCM_APPROVER`) | Supplies common workflow-action capability. | A task must still be assigned to the user and within authority. |
| **Domain approver roles** | Supply read context for PR, PO or invoice approval. | They do not automatically grant document-maintenance actions. |
| **Auditor** (`SCM_AUDITOR`) | Broad read-only SCM review. | Read access does not permit transaction processing. |
| **Domain auditors** | Purchasing, inventory, payables or asset-specific review. | Visibility remains limited to the assigned domain and data scope. |

Use [My Approvals](approvals/my-approvals.md) for pending/history behavior and [Approval Decisions](key-workflows.md#approval-decisions) for the decision process.

## Access By Work Area

This table is a user-oriented guide, not a substitute for the active deployed permission configuration.

| Work Area | Typical Visibility | Named Action Usually Requires |
|---|---|---|
| Inventory Dashboard | Store Operator, Store Manager or another stock-view user | Dashboard is primarily analytical; linked operational pages apply their own permissions. |
| Supplier Summary | Users with supplier-view access | Supplier maintenance requires separate create/update permission. |
| Department User Dashboard | Department/requester users | Creating demand requires the related stock/asset request permission. |
| Purchase Requisitions | Buyer, Manager, relevant Approver/Auditor and scoped requester | Separate Create, Update and Submit permissions. |
| Purchase Orders | Buyer, Manager and relevant Approver/Auditor | Separate Create, Update, Submit, Amend and Issue permissions. |
| Goods Receipts | Store roles and authorised read-context users | Receipt creation/posting requires GRN action authority. |
| Stock Requests | Department/requester, store and inventory review roles | Create, submit, approval and fulfilment are separate steps. |
| Transfers | Store Operator and Store Manager; auditors may view | Create/submit and approval/posting authority. |
| Stock Adjustments | Store Manager and authorised inventory users | Adjustment create/submit and assigned approval. |
| Physical Stock Count | Store Manager and authorised count users | Count creation, count entry and variance-draft authority. |
| Stock On Hand and Item Ledger | Inventory stock-view users | Movement actions occur on their transaction pages. |
| Issue History | Inventory issue-view users | Read-only reporting; fulfilment occurs elsewhere. |
| Supplier Invoices | Invoice, Finance, Approver and Audit roles as applicable | Create, Submit and Payment Update remain separate. |
| Payables reports | Invoice-view users | Reports do not grant invoice/payment maintenance. |
| Asset pages | Separated Asset Management roles | Registration, fulfilment, assignment, acknowledgement, maintenance and AMC management are separate. |
| My Approvals | Workflow approvers with assigned tasks | Decision requires task assignment, authority and pending state. |

## Viewing Versus Acting

```mermaid
flowchart TB
  VIEW[View Page And Scoped Records] --> CREATE[Create A New Record]
  CREATE --> UPDATE[Update While Editable]
  UPDATE --> SUBMIT[Submit To Workflow Or Processing]
  SUBMIT --> REVIEW[Assigned Review]
  REVIEW --> ACTION[Issue / Fulfil / Post / Assign / Pay]
  ACTION --> VERIFY[Verify Status And History]
```

The diagram shows a typical progression, not a permission inheritance chain. Receiving a later action permission does not automatically grant every earlier permission, and view permission never implies create or action authority.

| Capability | What It Usually Allows |
|---|---|
| View | Open the page and inspect records within scope. |
| Create | Start a new master or transaction. |
| Update or Manage | Change an allowed record while its status permits editing. |
| Submit | Send the document into approval or the next controlled stage. |
| Approve | Decide only an assigned task within authority. |
| Issue, Fulfil or Post | Apply a named operational effect. |
| Assign or Accept | Change or confirm asset custody responsibility. |
| Payment Update | Record payment status, reference and proof. |

## Multiple Roles And Separation Of Duties

A user may hold more than one role when the job genuinely includes multiple responsibilities. Each additional role expands effective permissions, so combinations must be reviewed deliberately.

### Combinations That Need Control Review

| Combination | Why It Needs Review |
|---|---|
| Request creator + Approver for the same transaction | The same person could originate and decide their own document unless workflow assignment prevents it. |
| Purchasing Buyer/Manager + PR or PO Approver | Purchasing preparation and independent approval may become concentrated. |
| Invoice User + Finance User | Invoice creation/submission and payment recording become combined. |
| Store Operator/Manager + Inventory Auditor | Operational and independent review responsibilities become blurred. |
| Asset Registrar + Asset Controller | Asset creation and custody assignment are combined. |
| Asset Maintenance Manager + AMC Manager | Ticket processing and contract/coverage management are combined. |
| Functional Administrator + Domain Auditor | Configuration changes and independent review are performed by the same user. |
| System Admin + routine operational roles | Broad support authority may be used for normal transactions. |

!!! warning "A combination is not automatically prohibited"
    Business size or staffing may require combined duties, but the access owner should document the reason, compensating review and approval. SCM permissions should not be broadened merely for convenience.

### Good Assignment Practice

- Start with the smallest functional role that supports the job.
- Add organisational scope only for the required business units and locations.
- Keep approver assignment independent where practical.
- Prefer read-only auditor roles for review work.
- Time-limit temporary or support access and review it afterward.
- Remove obsolete roles when a user changes responsibility.
- Periodically compare assigned roles with actual job duties.

## Data Scope

Even with the correct role, users see and operate only within assigned scope.

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-domain: Business Unit
Limits organisational transactions, masters and reporting context.
</div>

<div class="manual-card" markdown>
### :material-package-variant: Warehouse And Location
Limits inventory receiving, issue, transfer, count and balance selection.
</div>

<div class="manual-card" markdown>
### :material-office-building-outline: Department
Limits department requests and related custody/demand information where applicable.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: Approval Authority
Limits assigned decisions by transaction, amount, criteria and workflow stage.
</div>

</div>

A role can therefore be correct while a required record remains unavailable because the user's scope does not include it.

## Assign Business Units To A User

Business-unit assignment is performed from **Foundation → Security**, not from the **Business Units** master.

| Page | Purpose |
|---|---|
| **Foundation → Business Units** | Create, update, activate or deactivate business-unit master records. |
| **Foundation → Security** | Assign roles and organisational scope, including business units, to an SCM user. |
| **Foundation → Employee Directory** | Find an employee and review current SCM access; it does not provide the business-unit assignment command. |

!!! important "Administrator permission required"
    The administrator needs `SECURITY_USER_READ` to see the user and `SECURITY_ACCESS_MANAGE` to see and use the **BU access** action. Having `BUSINESS_UNIT_MANAGE` alone permits maintenance of the Business Units master; it does not permit assigning a business unit to a user.

### Before You Assign

Confirm that:

1. the employee has been enabled as an active SCM user;
2. every required business unit is active in **Foundation → Business Units**;
3. the user's functional role has already been identified and approved; and
4. any required warehouse or department restrictions are known.

Business-unit scope and functional roles solve different parts of access. Assigning a business unit does not grant page or action permissions, and assigning a role does not automatically grant access to every business unit.

### Assignment Procedure

1. Open **Foundation → Security**.
2. Select the **Users** tab.
3. Search for the employee by user name or employee/person number.
4. In the employee row, select the building icon labelled **BU access**.
5. In the **Assign Business Units** drawer, choose the approved **Access Type**:
   - **Read** for read-only scope;
   - **Write** for create and update scope;
   - **Approve** for approval/action scope; or
   - **Admin** for administrative scope.
6. Select every business unit the user must retain or receive.
7. Select **Assign**.
8. Wait for the confirmation message **Business Unit access assigned**.

!!! warning "Saving replaces the selected access set"
    The drawer opens with the user's current assignments selected. When **Assign** is used, SCM keeps the selected business units for that access type and deactivates assignments of that type that were left unselected. Review the complete selection before saving; do not select only the newly requested unit if existing units must remain.

The current screen requires at least one business unit. To remove all scope or perform an exceptional cleanup, use the approved security-administration process rather than leaving the checklist empty.

### Assign Related Scope Separately

The user-row actions are intentionally separate:

| Action | What It Controls |
|---|---|
| **Assign roles** | Functional permission bundles. |
| **BU access** | Business-unit data scope. |
| **Warehouse access** | Store and inventory scope within authorised operations. |
| **Department access** | Department-level request and operational scope. |
| **Approval authority** | Transaction, amount and organisational approval authority. |

For example, a Store Operator may need the correct role, Business Unit North and Warehouse WH-02. Business-unit assignment by itself does not make WH-02 selectable.

### Verify The Assignment

1. Remain on **Security → Users** and confirm the row's **Data Access** count shows the expected number of business units.
2. Open the **Access View** tab to review the user's business-unit, warehouse and department scope together.
3. Use **Effective permissions** on the user row to confirm the required functional permission is also present.
4. Ask the user to sign out and sign in again.
5. Confirm that the intended page and action are available.
6. Confirm that only approved business units and related records appear in filters and lookups.

### If The Business Unit Is Still Missing

| Symptom | Check |
|---|---|
| User is not listed on Security → Users | Enable or onboard the employee as an SCM user first. |
| **BU access** icon is absent | The administrator lacks `SECURITY_ACCESS_MANAGE`. |
| Required unit is absent from the drawer | The business unit is inactive or has not been created in the Business Units master. |
| Business unit is assigned but page is missing | Assign the correct role and verify its menu and view permission. |
| Page opens but create, submit or approve is unavailable | Verify the exact action permission, document status and approval assignment. Access Type alone does not replace these controls. |
| Warehouse or department records are missing | Assign the required warehouse or department scope separately and confirm those records belong to the selected business unit. |
| User still sees old access | Sign out and sign in again, then repeat the effective-access and scope checks. |

## Diagnose An Access Problem

| What You Observe | Most Likely Layer | What To Check |
|---|---|---|
| SCM does not open | Platform access or authentication | SCM application authority and current sign-in session. |
| Workspace cannot prepare | SCM user profile | User exists and is active in SCM. |
| Entire menu is missing | Role, permission or menu mapping | Correct functional role and active menu-permission binding. |
| Direct page URL is denied | Route access | The route is included in effective navigation access. |
| Page opens but Create is missing | Action permission | The role grants View but not Create. |
| Record or business unit is absent | Data scope or filters | Business-unit, department, warehouse and active filters. |
| Action was available earlier but is now absent | Document status | The record moved beyond the editable/actionable state. |
| Approval task is missing | Assignment or authority | Current task owner, pending state and authority criteria. |
| Action returns `403 Forbidden` | Backend permission or scope | Exact action permission, active user and organisational scope. |
| Asset register opens without Pending Asset Stock | Asset registration permission | Asset-view exists, but Asset Registrar authority does not. |

Use [Troubleshooting And FAQs](troubleshooting-faqs.md) for broader error handling.

## Requesting Access

A useful access request describes the work and scope, not only a role name.

### Include These Details

1. user name or employee number;
2. job responsibility and exact business task;
3. page or menu name;
4. required action, such as View, Create, Submit, Fulfil, Assign or Approve;
5. business unit, department, warehouse and location;
6. whether the access is permanent or temporary;
7. approving manager or access owner; and
8. any role combination that needs segregation-of-duties review.

<div class="manual-two-column" markdown>

<div class="manual-note manual-card--warning" markdown>
### :material-alert-circle-outline: Weak Request
“Give me Inventory access.”

This does not identify the page, action, warehouse or responsibility and may lead to excessive access.
</div>

<div class="manual-note manual-card--success" markdown>
### :material-check-circle-outline: Useful Request
“Please provide Stock Request Fulfilment access for employee `E1234` as Store Operator for Business Unit North and Warehouse WH-02. The user needs View and Fulfil actions, not Stock Adjustment or Physical Count authority. Manager approval is attached.”
</div>

</div>

### After Access Is Changed

1. sign out of UNIF and sign in again;
2. confirm the expected menu appears;
3. open the page and verify the intended action;
4. confirm only the approved business units/locations are visible; and
5. report any excess access as well as missing access.

## Continue Learning

| Need | Guide |
|---|---|
| Learn the SCM workspace and shared controls | [Getting Started](getting-started.md) |
| Follow cross-module responsibilities | [Key Workflows](key-workflows.md) |
| Find the current menu location | [Navigation Guide](navigation-guide.md) |
| Learn purchasing work | [Purchase Requisitions](purchasing/purchase-requisitions.md) and [Purchase Orders](purchasing/purchase-orders.md) |
| Learn store and inventory work | [Goods Receipts](receiving-inventory/goods-receipts.md), [Stock Requests](receiving-inventory/stock-requests.md) and [Stock On Hand](receiving-inventory/stock-on-hand.md) |
| Learn Asset Management | [Asset Management](asset-management/index.md) |
| Learn supplier invoice work | [Supplier Invoices](payables/supplier-invoices.md) |
| Learn approval decisions | [My Approvals](approvals/my-approvals.md) |
| Understand the technical configuration model | [Developer Roles, Permissions And Navigation](../developer/roles-and-permissions.md) |
