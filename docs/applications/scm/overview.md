# Supply Chain Management (SCM)

UNIF Supply Chain Management provides a controlled operational flow for purchasing, receiving, inventory, fixed-asset custody, supplier invoices and approvals. It is part of the wider UNIF Employee platform and uses the platform's common authentication, API Gateway and service-discovery infrastructure.

The application is designed for users who request goods or assets, purchasing teams, store operations, asset teams, finance users, approvers, auditors and functional administrators. What each user can see and do is determined by active SCM permissions and data-scope assignments.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">UNIF Employee Platform</p>
    <h2>One operational chain from requirement to receipt, stock, asset and payment tracking</h2>
    <p>SCM connects controlled demand, approvals, supplier ordering, receiving, inventory movements, asset custody and supplier invoice processing without relying on broad all-purpose operating roles.</p>
  </div>
</div>

## At A Glance

| Area | Current Responsibility |
|---|---|
| Dashboards | Department, inventory and supplier-oriented operational summaries |
| Foundation | Business units, reference data, calendars, numbering rules, units of measure, item classification and inventory setup |
| Master data | Items, suppliers and supplier-item relationships |
| Purchasing | Purchase requisitions, purchase orders, amendments, approvals and issue to supplier |
| Receiving | Goods receipt against eligible purchase-order lines |
| Inventory | Stock requests, fulfillment, transfers, adjustments, physical counts, stock balances, item ledger and issue history |
| Asset Management | Asset registration, requests, fulfillment, custody, acknowledgement, maintenance and AMC coverage |
| Payables | Supplier invoices, supporting adjustments, balances, payment updates and supplier statements |
| Approvals | Rule-driven approval tasks and transaction history |
| Administration | SCM security, employee access, approval configuration and menu administration |

## Business Objectives

SCM is intended to:

1. capture business requirements before procurement or stock issue;
2. separate request, approval, purchasing, receiving, custody and audit responsibilities;
3. preserve traceability from a request to its downstream documents and stock effects;
4. restrict users to assigned business units, warehouses, departments and approval authority;
5. maintain auditable status, ownership and transaction history;
6. provide operational visibility without granting unnecessary write authority; and
7. keep configurable values, permissions and menus in SCM configuration data rather than embedding business access in the UI.

## Functional Areas

### Dashboards

Dashboards provide role-relevant summaries and shortcuts rather than transaction entry.

| Dashboard | Primary Audience | Purpose |
|---|---|---|
| Department User Dashboard | Department users and requesters | Follow department demand and pending work |
| Inventory Dashboard | Store managers and store operators with stock visibility | Review inventory position, alerts and recent activity |
| Supplier Summary | Users with supplier visibility | Review supplier-related operational information |

Dashboard visibility is permission-based. Opening a dashboard does not grant permission to its underlying master or transaction APIs.

### Foundation And Master Data

Foundation configuration establishes the business units, reference values, calendars, numbering rules, units of measure, item classifications and inventory location structures required by transactions. Master data then defines items, suppliers and supplier-item relationships.

View and manage permissions are separated so operational users can use lookup data without being able to change its definition.

### Purchasing

Purchasing converts an approved requirement into a supplier commitment.

```mermaid
flowchart LR
  NEED[Business Requirement] --> PR[Purchase Requisition]
  PR --> PRAPP[PR Approval]
  PRAPP --> PO[Purchase Order]
  PO --> POAPP[PO Approval]
  POAPP --> ISSUE[Issue To Supplier]
```

Purchase requisitions record required items, quantities, need-by dates, estimated prices and justification. Purchase orders may be created from approved requisition demand or through an authorised direct-order flow. Approved orders can be issued to suppliers and, where permitted, amended with history retained.

See [Purchase Requisitions](user-manual/purchasing/purchase-requisitions.md) and [Purchase Orders](user-manual/purchasing/purchase-orders.md).

### Receiving And Inventory

Receiving confirms delivered material and creates the basis for stock and invoice processing.

```mermaid
flowchart LR
  PO[Issued Purchase Order] --> GRN[Goods Receipt]
  GRN --> POST[Post Receipt]
  POST --> STOCK[Stock On Hand]
  STOCK --> REQUEST[Stock Request]
  REQUEST --> APPROVAL[Approval]
  APPROVAL --> ISSUE[Stock Fulfillment]
  ISSUE --> LEDGER[Item Ledger And Issue History]
```

Inventory operations cover goods receipt, department stock requests, fulfillment, transfers, adjustments, physical counts, stock-on-hand reporting, item-ledger tracing and issue history. Posting is the point at which receiving and inventory documents affect stock balances and ledger records; a draft or submitted document does not necessarily represent posted stock.

Start with [Goods Receipts](user-manual/receiving-inventory/goods-receipts.md), [Stock Requests](user-manual/receiving-inventory/stock-requests.md) or [Stock On Hand](user-manual/receiving-inventory/stock-on-hand.md).

### Asset Management

Asset Management tracks individually identifiable fixed assets after eligible stock has been received.

```mermaid
flowchart LR
  STOCK[Eligible Asset Stock] --> REGISTER[Asset Registration]
  REQUEST[Asset Request] --> APPROVAL[Approval]
  APPROVAL --> FULFILL[Request Fulfillment]
  REGISTER --> FULFILL
  FULFILL --> ACK[Acknowledgement]
  ACK --> CUSTODY[Active Custody]
  CUSTODY --> MAINT[Maintenance]
  MAINT --> CUSTODY
  CUSTODY --> RETURN[Return Or Transfer]
  RETURN --> RETIRE[Retirement]
```

Responsibilities are deliberately separated:

| Responsibility | Functional Role Family |
|---|---|
| Register eligible fixed assets | Asset Registrar |
| Assign, transfer, return, retire and fulfill approved requests | Asset Controller |
| Raise requests and acknowledge custody | Asset Requester or authorised department user |
| Process maintenance tickets | Asset Maintenance Manager |
| Maintain AMC contracts and covered assets | AMC Manager |
| Review asset information without operating authority | Asset Auditor |

The **Pending Asset Stock** view is controlled by the `ASSET_REGISTER` permission. It is not a general store-management function.

See the [Asset Management guide](user-manual/asset-management/index.md).

!!! info "Current asset scope"
    Asset registration, request, custody, acknowledgement, maintenance, AMC coverage and retirement are in scope. Depreciation calculation, accounting valuation, revaluation, impairment and general-ledger posting are outside the current SCM scope.

### Supplier Invoices And Payables

```mermaid
flowchart LR
  PO[Purchase Order] --> GRN[Posted Goods Receipt]
  GRN --> INVOICE[Supplier Invoice]
  INVOICE --> APPROVAL[Invoice Approval]
  APPROVAL --> PAYMENT[Payment Update]
  PAYMENT --> STATEMENT[Supplier Statement]
```

Payables supports invoice creation, supporting adjustments and attachments, approval submission, supplier balance reporting, payment updates and supplier payment statements. It provides operational invoice and payment tracking; it is not a complete general-ledger or treasury system.

See [Supplier Invoices](user-manual/payables/supplier-invoices.md).

### Approvals

Approval rules route supported documents to authorised reviewers. **My Approvals** groups pending and historical tasks by transaction type and provides document context before approval, pushback or rejection.

Approval permission alone is not always sufficient. Assignment, business scope, amount authority and transaction state may also affect whether a user can act. See [My Approvals](user-manual/approvals/my-approvals.md).

## Role And Responsibility Model

SCM follows separation of duties. Users may have more than one role where organisational policy permits, but broad legacy roles should not replace function-specific access.

| Role Family | Typical Responsibilities |
|---|---|
| Department/requester | Raise purchase, stock or asset demand and follow its progress |
| Purchasing | Prepare requisitions and orders, submit, amend and issue within assigned authority |
| Approver | Review assigned PR, PO, invoice, stock or asset approval work |
| Store operations | Receive goods, fulfill stock requests and perform authorised inventory movements |
| Inventory setup | Maintain warehouse and location structures without routine stock-processing authority |
| Asset operations | Register assets, control custody, process maintenance or manage AMC coverage according to specialist role |
| Finance/payables | Review purchasing evidence, process invoices, update payments and inspect supplier balances |
| Auditor | Read-only operational and history visibility appropriate to the audit domain |
| Functional administrator | Maintain reference, master, workflow, security or menu configuration |
| System administrator | Full SCM administration and controlled support access |

Exact access is determined by effective permissions, not by a role name alone. Consult [Roles and Permissions](developer/roles-and-permissions.md) for the detailed model.

## Security And Data Scope

SCM uses two security layers.

```mermaid
flowchart TD
  LOGIN[Platform Sign-In] --> JWT[JWT With ROLE_SCM_USER]
  JWT --> GATEWAY[API Gateway And Token Relay]
  GATEWAY --> USER[Active SCM User]
  USER --> ROLES[Active SCM Roles]
  ROLES --> PERMS[Effective Permissions]
  PERMS --> MENU[Menu And Route Visibility]
  PERMS --> ACTION[Backend Action Checks]
  USER --> SCOPE[BU, Warehouse, Department And Approval Scope]
  SCOPE --> ACTION
```

1. The platform authenticates the user and issues a token.
2. SCM API access requires the platform authority `ROLE_SCM_USER`.
3. The SCM user, roles and role-permission links must be active.
4. Permissions control menu, route, tab, button and backend-operation access.
5. Business-unit, warehouse, department and approval-authority assignments restrict the data on which the user can operate.
6. Backend permission and scope checks remain authoritative even when a page or button is visible.

A user may therefore see a page but lack permission for a specific action, or have the correct permission but lack access to the selected business unit, warehouse or department.

## Navigation Model

The frontend defines valid application routes, while active menu items and menu-permission mappings are maintained in SCM data. The application combines both sources when deciding what a user can open.

The principal groups are Dashboard, Foundation, Masters, Purchasing, Inventory, Asset Management, Payables, Approvals and Security/Administration. Users see only entries allowed by effective permissions. Operational dashboards are grouped under **Dashboard**, while inventory setup is under **Foundation**.

Use the [Navigation Guide](user-manual/navigation-guide.md) and [Role-Based Access guide](user-manual/role-based-access.md) for screen-level guidance.

## Document And Transaction Principles

| Principle | Meaning |
|---|---|
| Draft before commitment | Users can prepare many documents before submission |
| Controlled submission | Submission validates required data and starts the configured next stage |
| Status-driven actions | Actions depend on both permission and current status |
| Approval history | Workflow actions retain reviewer, date, decision and remarks |
| Posting is consequential | Posted receiving or inventory documents update balances and ledger history |
| Active records | Configuration and master records use active/inactive control where appropriate |
| Audit fields | SCM records retain created/updated user and timestamp information |
| Reference-driven labels | Statuses, types, reasons and modes come from configuration/reference values |

## Runtime Architecture

| Component | Identity | Responsibility |
|---|---|---|
| Frontend | `React/z7_unif_scm_ui` | Pages, forms, lookups, navigation and permission-aware UI |
| API Gateway | `/api/scm/**` route | Browser-facing entry point and token relay |
| Discovery | Eureka | Resolves `lb://unif-scm-service` |
| Backend | `Java/UNIF_SCM_Service` / `unif-scm-service` | APIs, authorization, business rules and transactions |
| Database | MySQL | SCM configuration, master, workflow and transaction data |
| Authorization Server | Shared platform service | Authentication, JWT issuance and signing keys |

```mermaid
flowchart LR
  USER[Browser User] --> UI[SCM React UI]
  UI -->|/api/scm/**| GW[API Gateway]
  GW -->|TokenRelay| SCM[UNIF SCM Service]
  GW -. service lookup .-> EUREKA[Eureka]
  SCM --> DB[(SCM MySQL)]
  SCM -. JWT validation .-> AUTH[Authorization Server]
```

For ports, configuration, request flow and implementation layers, see [SCM Architecture](developer/architecture.md) and [SCM Configuration](developer/configuration.md).

## Integration And Traceability

SCM integrates with the Authorization Server, API Gateway, Eureka, employee identity/access, the approval engine, file storage and MySQL. Important document chains remain traceable from PR to PO, PO to GRN, GRN to stock and supplier invoice, stock request to issue, physical count to adjustment, eligible stock to asset registration, asset request to custody, and supplier invoice to payment updates.

## Scope Boundaries

| In Scope | Outside Current Scope |
|---|---|
| Purchase demand and supplier ordering | Strategic sourcing and tender/e-auction management |
| Goods receiving and stock movement | Transportation and fleet management |
| Physical counts and inventory corrections | Advanced demand forecasting and MRP |
| Asset identity, custody, maintenance and AMC | Asset depreciation, valuation and general-ledger accounting |
| Supplier invoice and payment-status tracking | Full accounts payable ledger, bank execution and treasury |
| Configurable approval workflows | Enterprise BPM outside supported SCM transaction types |

## Where To Go Next

=== "I Use SCM"

    - Start with the [SCM User Manual](user-manual/index.md).
    - Review [Getting Started](user-manual/getting-started.md).
    - Follow the [Key Workflows](user-manual/key-workflows.md).
    - Use the [Navigation Guide](user-manual/navigation-guide.md).
    - Check [Troubleshooting and FAQs](user-manual/troubleshooting-faqs.md).

=== "I Develop SCM"

    - Start with the [SCM Developer Guide](developer/index.md).
    - Review [SCM Architecture](developer/architecture.md).
    - Browse the [API Reference](developer/transaction-apis.md).
    - Review [Frontend Development](developer/frontend.md).
    - Review the [UNIF SCM Service](developer/services/unif-scm-service.md).

=== "I Configure Access"

    - Review [Roles and Permissions](developer/roles-and-permissions.md).
    - Review [Security APIs](developer/security-apis.md).
    - Use the user-facing [Role-Based Access guide](user-manual/role-based-access.md).

## Documentation Evidence

This overview was reconciled against the current local SCM frontend routes, backend role-separation SQL, runtime configuration and existing detailed SCM documentation on 17 July 2026.

For implementation or troubleshooting, use the linked API, role and workflow pages and verify the current source code and active database configuration.
