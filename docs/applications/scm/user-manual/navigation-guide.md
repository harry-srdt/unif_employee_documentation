# Navigation Guide

SCM navigation is generated from the current user's active access. The application supports both sidebar and top-ribbon layouts, while breadcrumbs, header shortcuts and task links provide faster movement between related work areas.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Find Your Way Around SCM</p>
    <h2>Choose a menu layout, follow the breadcrumb and open the page that owns the next action</h2>
    <p>Your menu reflects your responsibilities. This guide maps every current work area and explains how to move between dashboards, setup, transactions, reports, assets, payables and approvals.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Navigation Principle</span>
    <strong>Area → Page → Record → Action</strong>
    <span>Only authorised entries are displayed</span>
  </div>
</div>

## SCM In One Minute

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: [Dashboard](#dashboard)
Inventory, supplier and department summaries relevant to your role.
</div>

<div class="manual-card" markdown>
### :material-tune-variant: [Foundation](#foundation)
Organisational, item, inventory, security and workflow configuration.
</div>

<div class="manual-card" markdown>
### :material-package-variant: [Masters](#masters)
Items, suppliers and supplier-item relationships.
</div>

<div class="manual-card" markdown>
### :material-cart-arrow-right: [Purchasing](#purchasing)
Purchase requisitions and purchase orders.
</div>

<div class="manual-card" markdown>
### :material-package-variant-closed-check: [Inventory](#inventory)
Receiving, internal demand, movements, counts and stock reports.
</div>

<div class="manual-card" markdown>
### :material-barcode-scan: [Asset Management](#asset-management)
Registration, requests, custody, maintenance, AMC and acknowledgements.
</div>

<div class="manual-card" markdown>
### :material-receipt-text-check: [Payables](#payables)
Supplier invoices, outstanding balances and payment statements.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: [My Approvals](#my-approvals)
Pending tasks and previously handled approval history.
</div>

</div>

## The Navigation Shell

### Application Header

The fixed header remains available while you move through SCM.

| Header Control | What It Does |
|---|---|
| SCM identity | Shows **UNIF Supply Chain Management** and the signed-in display name. |
| Menu-layout controls | Switch between Sidebar and Top Ribbon on supported screen widths. |
| Home | Returns to the configured UNIF Employee home application. |
| My Approvals bell | Opens pending/history approval work and displays a pending-task count when available. |
| User name | Confirms which account is currently active. |
| Logout | Ends the current authenticated session. |

!!! tip "SCM landing and UNIF Home are different"
    The header **Home** button returns to the configured UNIF Employee home. The small Home icon in the SCM breadcrumb returns to the SCM landing page.

### Choose A Menu Layout

<div class="manual-two-column" markdown>

<div class="manual-note manual-card--accent" markdown>
### :material-menu: Sidebar
Use the sidebar when you prefer a persistent navigation tree beside the page. It can be collapsed to preserve working space.
</div>

<div class="manual-note manual-card--success" markdown>
### :material-view-dashboard-outline: Top Ribbon
Use the top ribbon when you prefer main work areas across the top. Selecting a group opens its child pages in a navigation panel.
</div>

</div>

SCM stores the selected layout as a user preference. Changing it does not change your role or available pages.

| Interaction | Sidebar | Top Ribbon |
|---|---|---|
| Open an area | Expand its tree entry. | Select its top-level ribbon item. |
| Open a child group | Expand the nested group. | Select the group in the open panel. |
| Open a page | Select the page label. | Select the page in the panel. |
| Close navigation | Collapse the tree or move into the page. | Select a page, click outside the panel or press `Esc`. |
| Identify current area | Active entries are highlighted. | Active ribbon and child entries are highlighted. |

On smaller screens, navigation adapts to the available width. Labels may wrap or move into a compact menu while page access remains unchanged.

### Use Breadcrumbs

The breadcrumb above each protected page shows the active hierarchy.

```mermaid
flowchart TB
  HOME[SCM Landing] --> AREA[Main Work Area]
  AREA --> GROUP[Optional Child Group]
  GROUP --> PAGE[Current Page]
```

Use it to:

- confirm that you opened the intended page;
- return to a navigable parent;
- open sibling/child pages from a breadcrumb group where provided; and
- understand where a page belongs even when you reached it through a dashboard link.

The last breadcrumb label is the current page and is not a Back button.

### Move Between A List And A Record

Most SCM pages keep you on the same route while opening a record in a right-side drawer.

| Need | Preferred Action |
|---|---|
| Inspect a row | Use its View action; the list remains behind the drawer. |
| Edit a permitted record | Use its Edit action and complete the drawer footer command. |
| Return to the list | Close the drawer with **X**, Cancel or `Esc`. |
| Review status movement | Use the row History action to open Status History. |
| Follow a linked document | Use the provided document-chain link or open the owning page and search by number. |

Avoid using the browser Back button merely to close a drawer or modal. Use the control inside the open interface so focus and page state are restored correctly.

## Why Menus Differ Between Users

```mermaid
flowchart TB
  PROFILE[Active SCM User] --> ROLES[Assigned Active Roles]
  ROLES --> PERMS[Combined Permissions]
  PERMS --> MENU[Visible Menu Entries]
  MENU --> ROUTE[Allowed Page Routes]
  ROUTE --> ACTIONS[Page-Specific Actions]
  ACTIONS --> SCOPE[Scoped Records And Lookups]
```

Two users may therefore have different navigation even when both can open SCM.

| Difference | Example |
|---|---|
| Different role | Store Operator sees fulfilment and transfers; Invoice User sees Supplier Invoices. |
| Different permission | Asset-view user sees registered assets; Asset Registrar also sees Pending Asset Stock. |
| Different scope | Two store users open the same page but see different warehouses. |
| Different task assignment | Only the assigned approver sees a particular Pending task. |
| Different document state | A user sees a record but its Edit or Submit action is no longer available. |

Read [Role-Based Access](role-based-access.md) for role, action and scope details.

## Complete Menu Map

The following is the intended navigation after manual SQL scripts `001` through `058` are applied. Your menu contains only the entries available to your effective permissions.

## Dashboard

Dashboard contains summary pages. Current ordering is intentional.

| Order | Screen | Use It For | Typical Visibility |
|---|---|---|---|
| 1 | **Inventory Dashboard** | Review stock availability, movement, activity and operational exceptions. | Inventory stock-view users, including Store Operator and Store Manager. |
| 2 | **Supplier Summary** | Review supplier-level summary information and open supplier context. | Users with supplier-view access. |
| 3 | **Department User Dashboard** | Review the current user's department stock and asset demand. | Department/requester users with relevant request access. |

!!! info "These pages moved"
    Inventory Dashboard was moved from Inventory to Dashboard. Supplier Summary was moved from Masters to Dashboard. Their access permissions did not become general dashboard access merely because their menu position changed.

## Foundation

Foundation contains controlled configuration rather than daily transactions.

### Organisation And Control

| Screen | Use It For |
|---|---|
| **Reference Data** | Maintain controlled statuses, types, reasons, modes and actions. |
| **Business Units** | Maintain organisational units and related setup. |
| **Document Numbering Rules** | Configure document prefixes, sequences and numbering behavior. |
| **Manage Calendar** | Maintain business calendars and working dates. |

### Item And Inventory Setup

| Screen | Use It For |
|---|---|
| **UOM Administration** | Maintain units of measure and related controlled setup. |
| **Item Categories** | Maintain item classifications. |
| **Item Code Rules** | Configure item-code generation behavior. |
| **Inventory Setup** | Maintain warehouses, sub-inventories, locators, rooms and item-location setup. |

Inventory Setup is under Foundation because it defines the inventory structure used by transactions; it is not a stock transaction page.

### Security, Workflow And Navigation

| Screen | Use It For |
|---|---|
| **Security** | Maintain SCM users, roles, permissions and organisational scope. Use **Users → BU access** to assign business units to a user; the Business Units master only maintains the units themselves. |
| **Employee Directory** | Find employees used in user, custodian and responsibility assignment. |
| **Approval Workflow** | Configure approval rules, criteria and stages. |
| **Approval Transaction Registry** | Register supported transaction types with the approval framework. |
| **Menu Administration** | Maintain menu hierarchy, routes and permission bindings. |

!!! warning "Foundation changes affect other users"
    Foundation pages are administrative. Changes to references, security, workflows or navigation can alter transaction behavior and access, so use them only under the relevant administrative responsibility.

## Masters

| Screen | Use It For | Common Next Step |
|---|---|---|
| **Items** | Maintain item identity, classification and purchasing/inventory attributes. | Select the item in PR, PO, stock, invoice or asset workflows. |
| **Suppliers** | Maintain supplier identity, addresses, tax and commercial information. | Select the supplier in PO, invoice, maintenance or AMC work. |
| **Supplier Item Mapping** | Relate supplier item references and terms to SCM items. | Use mapped supplier/item context during purchasing. |

Supplier Summary is not under Masters; it is an analytical page under Dashboard.

## Purchasing

| Screen | Use It For | Typical Handoff |
|---|---|---|
| **Purchase Requisitions** | Create, submit, review and track internal purchase demand. | Approved demand moves to Purchase Orders. |
| **Purchase Orders** | Prepare, submit, approve-context review, issue, amend and track supplier orders as authorised. | Issued orders become available to Goods Receipts. |

Use [Purchase Requisitions](purchasing/purchase-requisitions.md), [Purchase Orders](purchasing/purchase-orders.md) and [Procurement To Payment](key-workflows.md#procurement-to-payment).

## Inventory

Inventory is grouped by receiving, demand, movement/control and reporting.

### Receiving And Internal Demand

| Screen | Use It For | Typical User |
|---|---|---|
| **Goods Receipts** | Record PO material received, accepted/rejected and posted into inventory. | Store Operator or Store Manager. |
| **Stock Requests** | Request material from stores and track approval/fulfilment. | Department/requester user. |
| **Stock Request Fulfilment** | Allocate and issue approved requested material. | Store Operator or Store Manager. |

### Movement And Control

| Screen | Use It For | Stock Effect |
|---|---|---|
| **Inventory Transfers** | Move stock between authorised stores or locations. | Source decreases and destination increases after controlled posting. |
| **Stock Adjustments** | Correct stock for a known approved increase/decrease reason. | Balance changes after required approval/posting. |
| **Physical Stock Count** | Capture a snapshot, enter actual count and create variance adjustment drafts. | Count itself does not change stock; resulting adjustments do. |

### Reports And Traceability

| Screen | Use It For |
|---|---|
| **Stock On Hand** | Review current on-hand, reserved and available stock by location. |
| **Item Ledger** | Trace chronological item movement and running stock effect. |
| **Issue History** | Review material issued to departments and print issue slips. |

Use [Inventory Movement And Control](key-workflows.md#inventory-movement-and-control) for the relationship between these pages.

## Asset Management

| Screen | Use It For | Primary Responsibility |
|---|---|---|
| **Asset Register** | Review registered assets and register eligible Pending Asset Stock. | Asset Registrar for registration; other authorised users may have view access. |
| **Asset Requests** | Create and track demand for assets. | Asset Requester or authorised Department User. |
| **Asset Request Fulfilment** | Fulfil approved demand with specific available registered assets. | Asset Controller. |
| **Asset Custody** | Assign, transfer, return and retire assets. | Asset Controller. |
| **Asset Maintenance** | Create/process maintenance tickets and attachments. | Asset Maintenance Manager. |
| **AMC Contracts** | Maintain annual maintenance contracts and covered assets. | AMC Manager. |
| **Asset Acknowledgements** | Accept or reject an asset assigned to the current user. | Intended custodian/requester. |

The Asset Register changes by permission. **Pending Asset Stock** is available only to users with asset-registration authority.

Use [Asset Management](asset-management/index.md), [Stock To Registered Asset](key-workflows.md#stock-to-registered-asset) and [Asset Request To Custody](key-workflows.md#asset-request-to-custody).

## Payables

| Screen | Use It For | Important Boundary |
|---|---|---|
| **Supplier Invoices** | Create, submit, review and update invoice/payment status as authorised. | Invoice creation/submission and payment update are separate permissions. |
| **Payables by Supplier** | Review outstanding supplier balances and invoice composition. | Reporting does not grant invoice/payment maintenance. |
| **Supplier Payment Statement** | Review supplier invoice and payment activity over a selected period. | Reporting uses invoice-view access. |

Use [Supplier Invoices](payables/supplier-invoices.md) for detailed transaction guidance.

## My Approvals

My Approvals can be opened from the menu or the header bell.

| View | Use It For |
|---|---|
| **Pending** | Review tasks currently assigned to you, grouped by transaction type. |
| **History** | Review decisions and tasks previously handled by you. |

Opening a source document from My Approvals supplies review context; it does not grant document-edit permission. Available decisions depend on task assignment, authority and current state.

Use [My Approvals](approvals/my-approvals.md) and [Approval Decisions](key-workflows.md#approval-decisions).

## Task-Based Screen Finder

### Demand, Purchasing And Receiving

| Need | Open |
|---|---|
| Raise a purchase requirement | **Purchasing → Purchase Requisitions** |
| Create an order for a supplier | **Purchasing → Purchase Orders** |
| Receive material against an issued PO | **Inventory → Goods Receipts** |
| Ask stores for material | **Inventory → Stock Requests** |
| Issue approved requested material | **Inventory → Stock Request Fulfilment** |

### Inventory

| Need | Open |
|---|---|
| Review inventory health and exceptions | **Dashboard → Inventory Dashboard** |
| Check available quantity | **Inventory → Stock On Hand** |
| Trace every movement for an item | **Inventory → Item Ledger** |
| Review past department issues | **Inventory → Issue History** |
| Move stock between locations | **Inventory → Inventory Transfers** |
| Correct a known stock difference | **Inventory → Stock Adjustments** |
| Perform physical verification | **Inventory → Physical Stock Count** |
| Maintain warehouses/locators | **Foundation → Inventory Setup** |

### Assets

| Need | Open |
|---|---|
| Register eligible asset stock | **Asset Management → Asset Register → Pending Asset Stock** |
| Request an asset | **Asset Management → Asset Requests** |
| Fulfil an approved asset request | **Asset Management → Asset Request Fulfilment** |
| Assign, transfer, return or retire an asset | **Asset Management → Asset Custody** |
| Record repair activity | **Asset Management → Asset Maintenance** |
| Maintain service coverage | **Asset Management → AMC Contracts** |
| Accept an assigned asset | **Asset Management → Asset Acknowledgements** |

### Suppliers, Payables And Approvals

| Need | Open |
|---|---|
| Maintain supplier information | **Masters → Suppliers** |
| Review supplier analytics | **Dashboard → Supplier Summary** |
| Create a supplier bill | **Payables → Supplier Invoices** |
| Review total payable by supplier | **Payables → Payables by Supplier** |
| Review a supplier account period | **Payables → Supplier Payment Statement** |
| Act on an assigned approval | **My Approvals → Pending** |
| Review your previous decisions | **My Approvals → History** |

## Efficient Navigation Habits

- Use the breadcrumb to confirm context before creating or editing.
- Use the My Approvals bell for assigned decisions instead of searching source lists.
- Close drawers with their own controls rather than browser Back.
- Search by document number after moving to the owning page.
- Keep one menu layout long enough to build familiarity; switch only when the workspace size or task benefits.
- Use Status History to understand lifecycle movement rather than opening several related lists.
- Refresh after a completed action when a summary or count has not yet updated.
- Sign out and sign in again after an administrator changes your access.

## When A Menu Is Missing

Use this sequence:

1. confirm that your signed-in name is correct;
2. verify the expected menu location in this guide;
3. check whether the page belongs to another responsibility;
4. confirm your functional role and business-unit/warehouse/department scope;
5. sign out and sign in again if access was recently changed; and
6. ask the administrator to verify active role, permission, menu and route mappings.

| Symptom | Likely Explanation |
|---|---|
| Main area is absent | None of your effective menu permissions require that area. |
| Area exists but child page is absent | Your roles allow another page in the area, not this one. |
| Direct URL returns access denied | The route is not included in your active navigation access. |
| Page opens but required action is missing | You have page visibility but not the named action permission. |
| Page and action exist but records are missing | Filters or organisational scope exclude the records. |
| Approval bell opens but a task is absent | The task is not assigned to you or is no longer pending. |

!!! warning "Do not bypass navigation with an unlisted URL"
    Protected routes and backend services enforce the same access model. A copied URL is not a substitute for the required role, permission and scope.

## Continue Learning

| Need | Guide |
|---|---|
| Learn the shared workspace controls | [Getting Started](getting-started.md) |
| Understand what your role can do | [Role-Based Access](role-based-access.md) |
| Follow a process across pages | [Key Workflows](key-workflows.md) |
| Learn purchasing pages | [Purchase Requisitions](purchasing/purchase-requisitions.md) and [Purchase Orders](purchasing/purchase-orders.md) |
| Learn inventory pages | [Goods Receipts](receiving-inventory/goods-receipts.md), [Stock Requests](receiving-inventory/stock-requests.md) and [Stock On Hand](receiving-inventory/stock-on-hand.md) |
| Learn Asset Management | [Asset Management](asset-management/index.md) |
| Learn payables | [Supplier Invoices](payables/supplier-invoices.md) |
| Learn approvals | [My Approvals](approvals/my-approvals.md) |
