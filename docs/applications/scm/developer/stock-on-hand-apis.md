# Stock On Hand APIs

## Permission Notes

Stock On Hand and shared Item Ledger reporting use `InventoryStockController` with base path `/api/scm/inventory`.

| Operation | Accepted Backend Permission | Scope Behavior |
|---|---|---|
| List or page stock balances | `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW` | A supplied BU is validated; otherwise results are filtered to accessible BUs. |
| Read unfiltered or non-issue ledger data | `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW` | A supplied BU is validated; otherwise rows are filtered to accessible BUs. |
| Read ledger with `transactionTypeCode=ISSUE` | `INVENTORY_ISSUE_VIEW`, `INVENTORY_STOCK_VIEW`, or `INVENTORY_SETUP_VIEW` | Issue-only permission is accepted only when the normalized filter is exactly `ISSUE`. |
| Read item-ledger summary | Same permission decision as stock ledger | The summary query receives the caller's accessible BU IDs when no BU is selected. |

Active menu evidence maps `/inventory/stock-on-hand` to `INVENTORY_STOCK_VIEW` and `/inventory/issue-history` to `INVENTORY_ISSUE_VIEW`. Active role evidence grants stock view to Auditor, Finance User, Inventory Auditor, Store Manager, Store Operator, and SCM System Admin.

!!! info "Item Ledger route status"
    The pushed frontend contains `/inventory/item-ledger` and actively calls the ledger and summary APIs. The current active menu evidence has no separate Item Ledger menu entry, so this page documents the implemented API without claiming that Item Ledger is currently menu-visible.

!!! warning "Scope enforcement boundary"
    `InventoryStockServiceImpl` enforces business-unit access but does not call warehouse, sub-inventory, or locator access checks. Supplying an accessible BU plus another warehouse/location ID is constrained by SQL relationships, not by the user's configured warehouse access.

## Read Model at a Glance

=== "Current balance"

    `scm_stock_balance` holds one active current-state row per item and stock location, including quantity on hand, moving average unit cost, stock value, and last movement timestamp.

=== "Movement ledger"

    `scm_stock_ledger` is the posted movement history. Receipts, issues, transfers, adjustments, and opening movements contribute signed quantity and value changes with before/after snapshots.

=== "Ledger summary"

    The summary groups filtered ledger rows by BU, item, warehouse, sub-inventory, and locator. It derives opening state from each group's first row and closing state from its last row.

```mermaid
sequenceDiagram
    participant UI as SCM UI
    participant API as InventoryStockController
    participant AUTH as SCM Authorization
    participant SVC as InventoryStockService
    participant DB as Stock Balance / Ledger

    UI->>API: GET balances, ledger, or summary
    API->>SVC: Pass normalized query inputs
    SVC->>AUTH: Check view permission and optional BU access
    SVC->>DB: Execute filtered read query
    DB-->>SVC: Balance rows, latest ledger rows, or aggregate
    opt No BU on balance/ledger rows
        SVC->>AUTH: Filter each row by accessible BU
    end
    SVC-->>UI: Read-only API response
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>4</strong> endpoints</span>
<span><strong>4</strong> GET</span>
<span><strong>0</strong> write operations</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-package-variant-closed: **Current Stock**  
<small>Current quantity and moving-average valuation</small>
</div>
<a class="api-directory-link" href="#list-stock-balances"><span class="api-method" data-method="GET">GET</span><span><strong>List Stock Balances</strong><code>/api/scm/inventory/stock-balances</code></span></a>
<a class="api-directory-link" href="#page-stock-balances"><span class="api-method" data-method="GET">GET</span><span><strong>Page Stock Balances</strong><code>/api/scm/inventory/stock-balances/page</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-chart-timeline-variant: **Movement Reporting**  
<small>Detailed ledger rows and aggregate movement state</small>
</div>
<a class="api-directory-link" href="#list-stock-ledger"><span class="api-method" data-method="GET">GET</span><span><strong>List Stock Ledger</strong><code>/api/scm/inventory/stock-ledger</code></span></a>
<a class="api-directory-link" href="#get-item-ledger-summary"><span class="api-method" data-method="GET">GET</span><span><strong>Get Item Ledger Summary</strong><code>/api/scm/inventory/item-ledger/summary</code></span></a>
</section>

</div>

## Current Stock

### List Stock Balances

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-balances</code>
</div>

!!! success "Access requirement"
    Accepted permissions: `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `stockBalances`
    - **Service:** `InventoryStockServiceImpl.getStockBalances`
    - **Mapper:** `InventoryStockMapper.findStockBalances`
    - **Frontend:** `getStockBalances(params?)` in transfer, adjustment, and stock-request fulfillment workflows

??? info "Database impact"
    Read only. Reads active `scm_stock_balance` joined to business unit, item, optional category, primary UOM, warehouse, sub-inventory, and optional locator.

!!! abstract "Query parameters"

    | Parameter | Type | Behavior |
    |---|---|---|
    | `businessUnitId` | `Long` | Optional; explicit BU access is required when supplied |
    | `warehouseId` | `Long` | Optional warehouse filter |
    | `subInventoryId` | `Long` | Optional sub-inventory filter |
    | `locatorId` | `Long` | Optional locator filter |
    | `itemId` | `Long` | Optional item filter |
    | `itemTypeCode` | `String` | Optional; trimmed and uppercased |
    | `itemCategoryId` | `Long` | Optional category filter |
    | `positiveOnly` | `String` | Only normalized `Y` applies `quantity_on_hand > 0`; every other value removes this filter |
    | `searchText` | `String` | Optional; trimmed before querying |

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-balances?businessUnitId=10&warehouseId=3&positiveOnly=Y&itemTypeCode=CONSUMABLE&searchText=paper
    Authorization: Bearer <access-token>
    ```

!!! tip "Search and ordering"
    Search checks item code/name, warehouse code, sub-inventory code, and locator code. Results are ordered by item code, warehouse code, sub-inventory code, and locator code.

??? note "Service processing logic"
    1. Accepts either stock-view or inventory-setup-view permission.
    2. Requires access when `businessUnitId` is supplied.
    3. Uppercases `itemTypeCode`, converts only `positiveOnly=Y` to an active SQL filter, and trims search text.
    4. Queries all matching active balances. When BU is omitted, removes rows whose `businessUnitId` is outside the current user's BU profile after the query returns.

    **Rejects when:** neither accepted permission is present, explicit BU access fails, or a returned BU identifier cannot be interpreted as a number. Invalid non-`Y` positive-only values are silently treated as no filter.

!!! success "Successful response"
    Data: `List<StockBalance>`.

### Page Stock Balances

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-balances/page</code>
</div>

!!! success "Access requirement"
    Accepted permissions: `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `stockBalancesPage`
    - **Service:** `InventoryStockServiceImpl.getStockBalancesPage`
    - **Mapper:** `countStockBalances`, `findStockBalancesPage`
    - **Frontend:** `getStockBalancesPage(params?)` in `InventoryStockPage`

??? info "Database impact"
    Read only. Counts and pages active `scm_stock_balance` rows with the same item and location joins as the list endpoint.

!!! abstract "Query parameters"
    Accepts all List Stock Balances filters plus `page` and `size`. Page defaults to `0` when missing or negative. Size defaults to `25` when missing/non-positive and is capped at `100`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-balances/page?businessUnitId=10&positiveOnly=Y&page=0&size=25
    Authorization: Bearer <access-token>
    ```

!!! info "Current frontend behavior"
    Stock On Hand initially sends `positiveOnly=Y`. Selecting **All** sends `N`, which the service converts to no positive-only filter. The four page metrics are calculated from the current page content, not the complete filtered result set.

!!! warning "Current pagination behavior"
    Without `businessUnitId`, the database count and page query run across all business units before service-level BU filtering. The response then uses the filtered current-page row count as `totalElements`. This can produce short pages, incorrect totals, and inaccessible rows displacing accessible rows from the requested page.

??? note "Service processing logic"
    1. Performs the same permission, optional BU, and filter normalization as the list endpoint.
    2. Bounds page and size, counts matching database rows, and fetches one ordered page.
    3. If BU is omitted, filters that page to accessible BUs after pagination.
    4. Returns the database total only when BU is supplied; otherwise it reports the filtered current-page size and calculates `totalPages` from that value.

    **Rejects when:** neither accepted permission is present or explicit BU access fails. Invalid `positiveOnly` values do not cause rejection.

!!! success "Successful response"
    Data: `PagedResponse<StockBalance>` with `content`, `pageNumber`, `pageSize`, `totalElements`, and `totalPages`.

## Movement Reporting

### List Stock Ledger

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-ledger</code>
</div>

!!! success "Access requirement"
    For normalized `transactionTypeCode=ISSUE`: `INVENTORY_ISSUE_VIEW`, `INVENTORY_STOCK_VIEW`, or `INVENTORY_SETUP_VIEW`. For every other filter, including no movement filter: `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `stockLedger`
    - **Service:** `InventoryStockServiceImpl.getStockLedger`
    - **Mapper:** `InventoryStockMapper.findStockLedger`
    - **Frontend:** `getStockLedger(params?)` in Stock On Hand, Item Ledger, Issue History, Stock Request Fulfillment, and Stock Transfer

??? info "Database impact"
    Read only. Reads active `scm_stock_ledger` joined to BU, item, primary UOM, warehouse, sub-inventory, optional locator, department, and room. SQL returns at most 500 latest rows.

!!! abstract "Query parameters"

    | Parameter | Type | Behavior |
    |---|---|---|
    | `businessUnitId` | `Long` | Optional; explicit BU access required when supplied |
    | `warehouseId`, `subInventoryId`, `locatorId` | `Long` | Optional location filters |
    | `itemId`, `departmentId` | `Long` | Optional item and destination department filters |
    | `transactionTypeCode` | `String` | Optional; trimmed/uppercased and also controls permission selection |
    | `sourceDocumentTypeCode` | `String` | Optional; trimmed/uppercased |
    | `sourceDocumentId` | `Long` | Optional source transaction ID |
    | `dateFrom`, `dateTo` | `LocalDate` | Optional inclusive filters on `DATE(transaction_date)` |
    | `searchText` | `String` | Optional; item, document, warehouse, and department search |

??? example "Stock On Hand detail request"

    ```http
    GET /api/scm/inventory/stock-ledger?itemId=501&warehouseId=3&subInventoryId=8&locatorId=21
    Authorization: Bearer <access-token>
    ```

??? example "Source-document request"

    ```http
    GET /api/scm/inventory/stock-ledger?businessUnitId=10&transactionTypeCode=TRANSFER_IN&sourceDocumentTypeCode=TRANSFER&sourceDocumentId=7001&dateFrom=2026-07-01&dateTo=2026-07-10
    Authorization: Bearer <access-token>
    ```

!!! warning "500-row and BU-filter interaction"
    SQL applies `ORDER BY transaction_date DESC, stock_ledger_id DESC LIMIT 500` before service-level BU filtering when no BU is supplied. Inaccessible rows can consume the limit, so the response may contain fewer than 500 rows and omit older accessible movements.

??? note "Service processing logic"
    1. Uppercases the movement type before selecting permission. Exact `ISSUE` permits issue-view; blank or any other type requires stock/setup view.
    2. Validates an explicitly supplied BU, normalizes source type, and trims search.
    3. Queries active ledger rows with all filters, latest first, capped at 500.
    4. When BU is omitted, removes inaccessible BU rows after the capped query.

    **Rejects when:** required view permission or explicit BU access fails. The service does not validate movement/source codes against reference values, does not validate `dateFrom <= dateTo`, and does not enforce warehouse-level access.

!!! success "Successful response"
    Data: `List<StockLedger>`.

### Get Item Ledger Summary

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/item-ledger/summary</code>
</div>

!!! success "Access requirement"
    Uses the same movement-sensitive permission decision as List Stock Ledger.

??? abstract "Implementation mapping"
    - **Controller:** `itemLedgerSummary`
    - **Service:** `InventoryStockServiceImpl.getItemLedgerSummary`
    - **Mapper:** `InventoryStockMapper.summarizeItemLedger`
    - **Frontend:** `getItemLedgerSummary(params?)` in `ItemLedgerPage`

??? info "Database impact"
    Read only. Uses CTEs and window functions over active `scm_stock_ledger` to aggregate distinct items, locations, documents, movement count, opening/in/out quantities and values, and closing quantity/value.

!!! abstract "Query parameters"
    Accepts the same filters as List Stock Ledger.

??? example "Example request"

    ```http
    GET /api/scm/inventory/item-ledger/summary?businessUnitId=10&warehouseId=3&dateFrom=2026-07-01&dateTo=2026-07-10
    Authorization: Bearer <access-token>
    ```

!!! tip "Summary calculation"
    Each item/location partition is ordered by transaction date and ledger ID. Opening quantity/value comes from the first row's before state; closing quantity/value comes from the last row's after state. Positive quantity/value contributes inward totals, while negative quantity/value contributes absolute outward totals.

!!! warning "Summary and detail can differ"
    The summary aggregates all matching ledger rows, while `/stock-ledger` returns only the latest 500. Item Ledger summary cards can therefore cover more movements than the visible table.

??? note "Service processing logic"
    1. Normalizes movement type and applies the same permission rules as stock ledger.
    2. With an explicit BU, verifies access and queries that BU.
    3. Without a BU, obtains accessible BU IDs from the current user profile and passes them into SQL. If none exist, returns a complete twelve-field zero summary without querying.
    4. The mapper filters movements, ranks the first/last row per item/location, and returns aggregate counts, quantities, and values.

    **Rejects when:** required permission or explicit BU access fails. It does not validate date order or warehouse-level access.

!!! success "Successful response"
    Data: `ItemLedgerSummary`.

## Response Models

??? abstract "StockBalance"
    | Field group | Exact fields |
    |---|---|
    | Identity and BU | `stockBalanceId`, `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Item | `itemId`, `itemCode`, `itemName`, `itemTypeCode`, `itemCategoryId`, `categoryCode`, `categoryName`, `uomCode` |
    | Location | `warehouseId`, `warehouseCode`, `warehouseName`, `subInventoryId`, `subInventoryCode`, `subInventoryName`, `locatorId`, `locatorCode`, `locatorName` |
    | Balance and audit | `quantityOnHand`, `averageUnitCost`, `stockValue`, `lastTransactionAt`, `activeFlag` |

??? abstract "StockLedger"
    | Field group | Exact fields |
    |---|---|
    | Identity and transaction | `stockLedgerId`, `businessUnitId`, `businessUnitCode`, `businessUnitName`, `transactionTypeCode`, `transactionNumber`, `transactionDate` |
    | Source | `sourceDocumentTypeCode`, `sourceDocumentId`, `sourceDocumentLineId` |
    | Item and location | `itemId`, `itemCode`, `itemName`, `uomCode`, `warehouseId`, `warehouseCode`, `warehouseName`, `subInventoryId`, `subInventoryCode`, `subInventoryName`, `locatorId`, `locatorCode`, `locatorName` |
    | Destination | `departmentId`, `departmentCode`, `departmentName`, `roomId`, `roomCode`, `roomName` |
    | Quantity and value | `quantityChange`, `unitCost`, `transactionValue`, `quantityBefore`, `quantityAfter`, `averageCostBefore`, `averageCostAfter`, `stockValueBefore`, `stockValueAfter` |
    | Audit | `remarks`, `createdBy`, `createdAt`, `activeFlag` |

??? abstract "ItemLedgerSummary"
    `itemCount`, `locationCount`, `documentCount`, `movementCount`, `openingQuantity`, `openingValue`, `inQuantity`, `inValue`, `outQuantity`, `outValue`, `closingQuantity`, and `closingValue`.

## Functional Behavior

=== "Read-only boundary"

    None of these endpoints mutates stock. GRN posting, stock-request fulfillment, transfer posting, adjustment posting, and opening processes create or update balances and ledger rows.

=== "Valuation"

    Stock On Hand returns persisted `average_unit_cost` and `stock_value`; it does not recalculate valuation at read time. Ledger rows preserve before/after cost and value snapshots from posting.

=== "Location identity"

    A balance and ledger stream are identified by business unit, item, warehouse, sub-inventory, and optional locator. Summary SQL treats a missing locator as `0` only for grouping identity.

=== "Consumer workflows"

    Transfer, adjustment, and fulfillment screens use the non-paged balance endpoint for source selection. Stock On Hand uses the paged endpoint and ledger drill-down. Issue History and Item Ledger reuse the stock-ledger endpoint with different filters.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Four controller routes and HTTP parameters | `InventoryStockController.java` |
| Permission selection, normalization, BU filtering, and paging | `InventoryStockServiceImpl.java` |
| Balance, ledger, limit, and summary SQL | `InventoryStockMapper.java` |
| Exact frontend response fields | `src/types/inventory.ts` |
| Active API calls and screen behavior | `src/api/scm/inventory.ts`, `InventoryStockPage.tsx`, `ItemLedgerPage.tsx`, and other inventory consumers |
| Active menu and role permissions | Internal SCM active menu and role evidence |

| Repository | Reviewed baseline |
|---|---|
| `UNIF_SCM_Service` | `origin/main` at `e4cd160` |
| `z7_unif_scm_ui` | `origin/main` at `1576ed6` |

## Documentation Rule

Treat these as read-only inventory reporting APIs. Verify filters, permissions, limits, BU scoping, response fields, and consuming screens against the pushed source before updating this page. Do not imply that viewing balances or ledger rows performs inventory posting.
