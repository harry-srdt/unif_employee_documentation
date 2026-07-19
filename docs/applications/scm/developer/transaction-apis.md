# SCM API Reference

Find SCM endpoints by business domain. Each API page keeps the contract, permissions, workflow rules, implementation mapping and database impact close to the endpoint that performs the work.

<div class="api-domain-grid" markdown>

<div class="api-domain-card" markdown>

### :material-shield-account-outline: Security and Access

Current user, user administration, roles, permissions, assignments and data access.

[Browse Security APIs](security-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-cog-outline: Foundation and Setup

Reference data, business units, numbering, calendars, UOM and setup metadata.

[Browse Foundation APIs](foundation-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-database-outline: Master Data

Items, suppliers and supplier-item mappings.

[Browse Master Data APIs](master-data-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-cart-outline: Purchasing

Purchase requisitions and purchase orders from creation through approval and issue.

[Purchase Requisitions](purchase-requisition-apis.md) | [Purchase Orders](purchase-order-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-package-variant-closed-check: Receiving

Goods receipts, posting previews and inventory posting.

[Browse Goods Receipt APIs](goods-receipt-note-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-warehouse: Inventory

Stock requests, transfers, adjustments, physical counts, balances and issue history.

[Browse inventory workflows](#operational-workflow-map)

</div>

<div class="api-domain-card" markdown>

### :material-barcode-scan: Asset Management

Asset registration, requests, custody, acknowledgement, maintenance, AMC coverage and lifecycle.

[Browse Asset Management APIs](asset-management-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-receipt-text-outline: Payables

Supplier invoice capture, matching, approval and payment status.

[Browse Supplier Invoice APIs](supplier-invoice-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-check-decagram-outline: Approvals

Approval configuration and workflow actions shared by SCM documents. This section is still being completed.

[View planned Approval API coverage](approval-apis.md)

</div>

</div>

## Common Rules

| Area | Detail |
|---|---|
| Gateway prefix | `/api/scm` |
| Response wrapper | `ApiResponse<T>` with `statusCode`, `status`, `message`, `data` |
| Platform authority | `/api/scm/**` requires `ROLE_SCM_USER` |
| SCM authorization | Active SCM user, active role, active permission and BU/department scope checks are enforced inside `UNIF_SCM_Service` |
| Documentation style | Each endpoint page includes method, path, controller method, service method, request body, response body, permissions, frontend usage, workflow rules and database impact |

## Operational Workflow Map

| Functional Area | Workflow | Page | Primary UI Route | Primary Permission Theme |
|---|---|---|---|---|
| Purchasing | Purchase Requisition | [Purchase Requisition APIs](purchase-requisition-apis.md) | `/purchasing/requisitions` | `PR_*` |
| Purchasing | Purchase Order | [Purchase Order APIs](purchase-order-apis.md) | `/purchasing/orders` | `PO_*` |
| Receiving and Payables | Goods Receipt Note | [Goods Receipt Note APIs](goods-receipt-note-apis.md) | `/inventory/goods-receipts` | `GRN_*` |
| Receiving and Payables | Supplier Invoice | [Supplier Invoice APIs](supplier-invoice-apis.md) | `/payables/invoices` | `INVOICE_*`, `PAYMENT_UPDATE` |
| Inventory Operations | Stock Request | [Stock Request APIs](stock-request-apis.md) | `/inventory/stock-requests`, `/inventory/stock-request-fulfillment` | `STOCK_REQUEST_*` |
| Inventory Operations | Stock Transfer | [Stock Transfer APIs](stock-transfer-apis.md) | `/inventory/transfers` | `INVENTORY_TRANSFER*` |
| Inventory Operations | Stock Adjustment | [Stock Adjustment APIs](stock-adjustment-apis.md) | `/inventory/stock-adjustments` | `INVENTORY_ADJUSTMENT*` |
| Inventory Operations | Physical Count | [Physical Count APIs](physical-count-apis.md) | `/inventory/physical-counts` | `PHYSICAL_COUNT_*` |
| Inventory Reporting | Stock On Hand | [Stock On Hand APIs](stock-on-hand-apis.md) | `/inventory/stock-on-hand` | `INVENTORY_STOCK_VIEW` |
| Inventory Reporting | Issue History | [Issue History APIs](issue-history-apis.md) | `/inventory/issue-history` | `INVENTORY_ISSUE_VIEW` |
| Asset Management | Asset Register, Requests, Custody, Maintenance and AMC | [Asset Management APIs](asset-management-apis.md) | `/assets/*` | `ASSET_*`, `AMC_CONTRACT_*` |

## Reader Guide

| Reader | Start Here | Why |
|---|---|---|
| Backend developer | Workflow page for the API being changed | Endpoint contract, service method, validation, permission and DB impact are kept together. |
| Frontend developer | Workflow page matching the UI route | Each page lists the frontend API client function and screen using the endpoint. |
| Functional admin | Operational Workflow Map and permission notes inside each page | Active menu permissions and role implications are called out before endpoint details. |
| Support user | Related Workflows and the specific workflow lifecycle section | Shows where a document came from, what status means and what downstream records are created. |
| Tester | Endpoint sections inside each page | Request body, response data, validation rules and database impact are documented per endpoint. |

## Related Workflows

| If You Are Looking At | Also Read | Relationship |
|---|---|---|
| [Purchase Requisition APIs](purchase-requisition-apis.md) | [Purchase Order APIs](purchase-order-apis.md) | Purchase orders can be created from approved requisitions. |
| [Purchase Order APIs](purchase-order-apis.md) | [Goods Receipt Note APIs](goods-receipt-note-apis.md), [Supplier Invoice APIs](supplier-invoice-apis.md) | PO lines feed receiving and invoice matching. |
| [Goods Receipt Note APIs](goods-receipt-note-apis.md) | [Stock On Hand APIs](stock-on-hand-apis.md) | Posting a GRN updates stock balance and stock ledger. |
| [Stock Request APIs](stock-request-apis.md) | [Issue History APIs](issue-history-apis.md), [Stock On Hand APIs](stock-on-hand-apis.md) | Fulfillment issues stock, decreases stock balance and creates issue ledger rows. |
| [Stock Transfer APIs](stock-transfer-apis.md) | [Stock On Hand APIs](stock-on-hand-apis.md) | Posted transfers move stock between source and destination locations. |
| [Stock Adjustment APIs](stock-adjustment-apis.md) | [Stock On Hand APIs](stock-on-hand-apis.md) | Posted adjustments change stock quantity/value and create adjustment ledger rows. |
| [Physical Count APIs](physical-count-apis.md) | [Stock Adjustment APIs](stock-adjustment-apis.md) | Physical count variance creates stock adjustment drafts; adjustment posting changes stock. |
| [Stock On Hand APIs](stock-on-hand-apis.md) | [Issue History APIs](issue-history-apis.md) | Both read inventory stock/ledger state; Issue History is issue-specific. |

## Active Workflow Status

| Workflow | Active Menu Permissions | Documentation Status |
|---|---|---|
| Purchase Requisition | `PR_CREATE`, `PR_UPDATE`, `PR_SUBMIT`, `PR_VIEW` | Documented |
| Purchase Order | `PO_AMEND`, `PO_CREATE`, `PO_ISSUE`, `PO_SUBMIT`, `PO_UPDATE`, `PO_VIEW` | Documented |
| Goods Receipt Note | `GRN_CREATE`, `GRN_VIEW` | Documented |
| Supplier Invoice | `INVOICE_CREATE`, `INVOICE_SUBMIT`, `INVOICE_VIEW`, `PAYMENT_UPDATE` | Documented |
| Stock Request | `STOCK_REQUEST_APPROVE`, `STOCK_REQUEST_CREATE`, `STOCK_REQUEST_FULFILL`, `STOCK_REQUEST_VIEW` | Verified |
| Stock Transfer | `INVENTORY_TRANSFER`, `INVENTORY_TRANSFER_CREATE`, `INVENTORY_TRANSFER_VIEW` | Verified |
| Stock Adjustment | `INVENTORY_ADJUSTMENT`, `INVENTORY_ADJUSTMENT_CREATE`, `INVENTORY_ADJUSTMENT_VIEW` | Verified |
| Physical Count | `PHYSICAL_COUNT_ADJUST`, `PHYSICAL_COUNT_CREATE`, `PHYSICAL_COUNT_VIEW` | Verified |
| Stock On Hand | `INVENTORY_STOCK_VIEW` | Verified |
| Issue History | `INVENTORY_ISSUE_VIEW` | Verified |

## Inventory Slice Completion

The active Inventory transaction/reporting menus are documented for:

| Area | Coverage |
|---|---|
| Stock request and fulfillment | Create, update, submit, approve, fulfill, fulfillment list and issue impact |
| Stock transfer | Draft creation, submit, approval posting, source/destination stock updates and transfer ledger rows |
| Stock adjustment | Draft creation, submit, approval posting, increase/decrease valuation and adjustment ledger rows |
| Physical count | Count plan snapshot, count entry, variance calculation and stock adjustment draft creation |
| Stock on hand | Current stock balance and selected-balance movement history |
| Issue history | Issue-specific stock ledger reporting from stock request fulfillment |

### Verification Summary

The Inventory API slice was cross-checked against pushed backend commit `e4cd160` and frontend commit `1576ed6`.

| Controller / Consumer | Unique Backend Routes | Documentation Page |
|---|---:|---|
| `StockRequestController` | 10 | [Stock Request APIs](stock-request-apis.md) |
| `StockTransferController` | 6 | [Stock Transfer APIs](stock-transfer-apis.md) |
| `StockAdjustmentController` | 6 | [Stock Adjustment APIs](stock-adjustment-apis.md) |
| `PhysicalStockCountController` | 7 | [Physical Count APIs](physical-count-apis.md) |
| `InventoryStockController` | 4 | [Stock On Hand APIs](stock-on-hand-apis.md) |
| Issue History UI | Reuses 1 Inventory Stock route | [Issue History APIs](issue-history-apis.md) |

The five Inventory controllers expose **33 unique backend routes**. The six documentation pages contain 34 endpoint sections because Issue History intentionally documents the issue-specific contract of `GET /api/scm/inventory/stock-ledger`, which is also documented as a shared movement-reporting endpoint under Stock On Hand.

## Evidence Sources

| Evidence | Source |
|---|---|
| Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
| Transaction controllers, services, mappers and DTOs | `Java/UNIF_SCM_Service/src/main/java/in/co/srdt/unif/scm` |
| Transaction frontend pages, API clients and types | `React/z7_unif_scm_ui/src` |

## Documentation Rule

Do not add transaction endpoints from inventory alone. Verify each endpoint from backend controller, service, mapper, DTOs, frontend usage and active permissions before documenting it.
