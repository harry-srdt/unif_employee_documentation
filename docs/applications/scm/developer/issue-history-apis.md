# Issue History APIs

Issue History is a read-only reporting view over posted inventory issue rows in `scm_stock_ledger`. It uses the shared Inventory Stock endpoint but always requests the normalized movement type `ISSUE`.

## Permission Notes

The active frontend route is `/inventory/issue-history`, mapped to `INVENTORY_ISSUE_VIEW`. The API is implemented by `InventoryStockController` under `/api/scm/inventory`.

| API request | Accepted Permission | Additional Access Rule |
|---|---|---|
| `transactionTypeCode=ISSUE` | `INVENTORY_ISSUE_VIEW`, `INVENTORY_STOCK_VIEW`, or `INVENTORY_SETUP_VIEW` | Explicit BU filter requires BU access; without it, inaccessible BU rows are removed after the query. |
| Missing or any non-`ISSUE` movement type | `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW` | `INVENTORY_ISSUE_VIEW` alone is insufficient. |

Active roles with `INVENTORY_ISSUE_VIEW` are Auditor, Finance User, Inventory Auditor, Store Manager, Store Operator, and SCM System Admin.

!!! warning "The filter controls permission selection"
    The service trims and uppercases `transactionTypeCode` before checking access. A caller that has only `INVENTORY_ISSUE_VIEW` must send exactly `ISSUE`; omitting or misspelling the filter switches the request to the broader stock-ledger permission branch.

!!! warning "BU scope, not warehouse or department scope"
    The service checks BU access only. It does not call configured warehouse-access checks or department-scope checks for ledger reads. `warehouseId` and `departmentId` are database filters, not additional authorization boundaries.

## Data Flow at a Glance

=== "Issue posting"

    Approved Stock Requests are fulfilled through the Stock Request service. Fulfillment locks and decreases the selected balance, then inserts one signed `ISSUE` ledger row for every processed issue line.

=== "History query"

    Issue History calls the shared stock-ledger endpoint with `transactionTypeCode=ISSUE`. The backend returns the latest 500 matching rows after SQL filters and then removes inaccessible BUs when no BU was supplied.

=== "Frontend reporting"

    The screen calculates document count, row count, issued quantity, and issue value from the returned rows. Detail and print views group currently loaded rows by `transactionNumber`.

```mermaid
sequenceDiagram
    participant USER as Store Operator
    participant REQ as Stock Request Service
    participant BAL as Stock Balance
    participant LED as Stock Ledger
    participant UI as Issue History UI

    USER->>REQ: Fulfill approved Stock Request
    REQ->>BAL: Lock and decrease on-hand
    REQ->>LED: Insert signed ISSUE row per processed line
    UI->>LED: GET stock-ledger with transactionTypeCode=ISSUE
    LED-->>UI: Latest matching rows (maximum 500)
    UI->>UI: Calculate cards and group by transactionNumber
    UI-->>USER: List, detail drawer, and printable slip
```

!!! info "Read-only reporting"
    Issue History does not create an issue, update a balance, or insert a ledger row. Inventory issue posting belongs to [Stock Request fulfillment](stock-request-apis.md).

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>1</strong> endpoint</span>
<span><strong>1</strong> GET</span>
<span><strong>0</strong> POST/PUT/DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-package-variant-minus: **Issue Reporting**  
<small>Posted issue movements, source locations, destinations, and valuation</small>
</div>
<a class="api-directory-link" href="#list-inventory-issue-ledger-rows"><span class="api-method" data-method="GET">GET</span><span><strong>List Inventory Issue Ledger Rows</strong><code>/api/scm/inventory/stock-ledger</code></span></a>
</section>

</div>

## Issue Reporting

### List Inventory Issue Ledger Rows

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-ledger</code>
</div>

!!! success "Access requirement"
    For normalized `transactionTypeCode=ISSUE`: `INVENTORY_ISSUE_VIEW`, `INVENTORY_STOCK_VIEW`, or `INVENTORY_SETUP_VIEW`. The Issue History screen always supplies `ISSUE`.

??? abstract "Implementation mapping"
    - **Controller:** `InventoryStockController.stockLedger`
    - **Service:** `InventoryStockServiceImpl.getStockLedger`
    - **Mapper:** `InventoryStockMapper.findStockLedger`
    - **Frontend API:** `getStockLedger(params?)`
    - **Frontend screen:** `InventoryIssueHistoryPage`

??? info "Database impact"
    Read only. Reads active `scm_stock_ledger` rows joined to business unit, item, primary UOM, warehouse, sub-inventory, optional locator, department, and room. Results are ordered newest first and capped at 500 rows.

!!! abstract "Query parameters"

    | Parameter | Type | Backend behavior | Issue History UI |
    |---|---|---|---|
    | `businessUnitId` | `number` | Optional exact filter; requires BU access | Exposed |
    | `warehouseId` | `number` | Optional exact filter | Exposed |
    | `subInventoryId` | `number` | Optional exact filter | Not exposed |
    | `locatorId` | `number` | Optional exact filter | Not exposed |
    | `itemId` | `number` | Optional exact filter | Not exposed |
    | `departmentId` | `number` | Optional exact destination-department filter | Exposed |
    | `transactionTypeCode` | `string` | Optional; trimmed/uppercased; controls permission branch | Always `ISSUE` |
    | `sourceDocumentTypeCode` | `string` | Optional; trimmed/uppercased | Not exposed |
    | `sourceDocumentId` | `number` | Optional exact source transaction ID | Not exposed |
    | `dateFrom` | ISO date | Optional inclusive `DATE(transaction_date) >= dateFrom` | Exposed |
    | `dateTo` | ISO date | Optional inclusive `DATE(transaction_date) <= dateTo` | Exposed |
    | `searchText` | `string` | Optional trimmed contains-search | Exposed |

??? example "Issue History screen request"

    ```http
    GET /api/scm/inventory/stock-ledger?businessUnitId=10&warehouseId=3&departmentId=205&transactionTypeCode=ISSUE&dateFrom=2026-07-01&dateTo=2026-07-10&searchText=SR-2026
    Authorization: Bearer <access-token>
    ```

??? example "Source-document investigation"

    ```http
    GET /api/scm/inventory/stock-ledger?businessUnitId=10&transactionTypeCode=ISSUE&sourceDocumentTypeCode=STOCK_REQUEST&sourceDocumentId=7401
    Authorization: Bearer <access-token>
    ```

!!! info "Search coverage"
    Search checks item code, item name, transaction number, warehouse code, department code, and department name. It does not search sub-inventory or locator codes on this endpoint.

!!! warning "500-row result window"
    This endpoint is not paged. SQL returns only the latest 500 matching rows, so the response and every Issue History metric represent the loaded result window rather than a guaranteed complete historical total.

!!! warning "No-BU filtering happens after the limit"
    When `businessUnitId` is omitted, SQL applies its 500-row limit before the service removes inaccessible BU rows. Inaccessible records can consume the window, producing fewer than 500 returned rows and excluding older accessible issues.

!!! warning "Date range is not cross-validated"
    Spring parses each date, but the service does not reject `dateFrom > dateTo`. Such a range normally returns no rows rather than a validation error.

??? note "Service processing logic"
    1. Trims and uppercases the movement type, then selects the issue-specific or general ledger permission branch.
    2. Requires access to an explicitly supplied BU.
    3. Uppercases source-document type, trims search text, and forwards all optional filters to the mapper.
    4. Queries active rows newest first with `LIMIT 500`.
    5. When BU is omitted, removes rows whose BU is not accessible to the current user.

    **Rejects when:** the selected permission branch is not satisfied; an explicit BU is inaccessible; numeric/date parameters cannot be parsed; or a downstream database error occurs. Unknown movement/source codes and reversed date ranges are not explicitly rejected.

!!! success "Successful response"
    HTTP `200`; message `Stock ledger fetched`; data: `List<StockLedger>`.

## StockLedger Response Model

=== "Document and source"

    | Field group | Exact fields |
    |---|---|
    | Ledger identity | `stockLedgerId`, `activeFlag` |
    | Business unit | `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Movement | `transactionTypeCode`, `transactionNumber`, `transactionDate` |
    | Source document | `sourceDocumentTypeCode`, `sourceDocumentId`, `sourceDocumentLineId` |
    | Audit | `remarks`, `createdBy`, `createdAt` |

=== "Item and location"

    | Field group | Exact fields |
    |---|---|
    | Item | `itemId`, `itemCode`, `itemName`, `uomCode` |
    | Warehouse | `warehouseId`, `warehouseCode`, `warehouseName` |
    | Sub-inventory | `subInventoryId`, `subInventoryCode`, `subInventoryName` |
    | Locator | `locatorId`, `locatorCode`, `locatorName` |
    | Issue destination | `departmentId`, `departmentCode`, `departmentName`, `roomId`, `roomCode`, `roomName` |

=== "Quantity and valuation"

    | Meaning | Exact fields |
    |---|---|
    | Signed movement | `quantityChange`, `unitCost`, `transactionValue` |
    | Quantity state | `quantityBefore`, `quantityAfter` |
    | Cost state | `averageCostBefore`, `averageCostAfter` |
    | Value state | `stockValueBefore`, `stockValueAfter` |

    For Stock Request issues, `quantityChange` and `transactionValue` are negative. The frontend applies `Math.abs(...)` when presenting issued quantity and value.

## Source of Issue Rows

Stock Request fulfillment creates the issue rows currently shown by this screen:

| Ledger field | Fulfillment value |
|---|---|
| `transactionTypeCode` | Constant `ISSUE` |
| `transactionNumber` | Stock Request number |
| `transactionDate` | Fulfillment timestamp |
| `sourceDocumentTypeCode` | Constant `STOCK_REQUEST` |
| `sourceDocumentId` | Stock Request ID |
| `sourceDocumentLineId` | Stock Request line ID |
| Destination | Requesting department and optional room |
| `quantityChange` | Negative fulfilled quantity |
| `unitCost` | Locked balance average cost |
| `transactionValue` | Negative fulfilled quantity times average cost |
| Before/after fields | Balance quantity, average cost, and stock value surrounding the issue |

!!! info "Partial fulfillment"
    The same Stock Request number can produce ledger rows across multiple fulfillment actions. The Issue History detail drawer intentionally groups currently loaded rows with the selected `transactionNumber`.

## Frontend Presentation Contract

=== "Filters and cards"

    - Filters: Business Unit, Warehouse, Department, From, To, and Search.
    - **Issue Documents:** distinct `transactionNumber` values in the response.
    - **Issue Rows:** response array length.
    - **Quantity Issued:** sum of absolute `quantityChange`.
    - **Issue Value:** sum of absolute `transactionValue`.

=== "List and detail"

    - List columns show date, document/source, item, source location, destination, absolute quantity/value, issuer, and detail action.
    - Selecting a row finds every currently loaded row with the same `transactionNumber`.
    - The drawer shows source/destination context plus line-level cost, value, and before/after quantities.

=== "Print slip"

    - Print is generated entirely in the browser; there is no issue-slip API or stored PDF.
    - The slip uses the selected issue and currently loaded grouped rows.
    - It displays document/date/issuer, destination, source reference, item/location lines, absolute quantity/value, and signature areas.
    - A popup blocker can prevent the print window from opening.

!!! warning "Transaction-number grouping boundary"
    Detail, document count, and print grouping use only `transactionNumber`, not BU or source-document ID. If two accessible BUs produce the same number and both are present in the response, the frontend can combine their rows. Supplying a BU filter avoids that collision.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Route, parameters, and response message | `InventoryStockController.java` |
| Permission branch, normalization, and BU filtering | `InventoryStockServiceImpl.java` |
| Response fields, SQL filters, ordering, and limit | `InventoryStockMapper.java` |
| Issue-row creation and signed valuation | `StockRequestServiceImpl.java`, `StockRequestMapper.java` |
| Frontend API and response types | `src/api/scm/inventory.ts`, `src/types/inventory.ts` |
| UI filters, metrics, grouping, drawer, and print | `src/pages/InventoryIssueHistoryPage.tsx` |
| Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md` |

Backend statements were verified against pushed `origin/main` commit `e4cd160`; frontend behavior was verified against pushed `origin/main` commit `1576ed6`.

## Documentation Rule

Document Issue History as a capped, read-only ledger report. Do not describe it as an issue-posting endpoint, a complete historical aggregate, or a backend-generated issue-slip service.
