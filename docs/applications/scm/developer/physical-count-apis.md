# Physical Stock Count APIs

Physical Stock Count APIs create a point-in-time inventory snapshot, record observed quantities, calculate variances, and hand those variances to the Stock Adjustment workflow. The controller base path is `/api/scm/inventory/physical-counts`.

## Permission Notes

| Operation | Required Permission | Additional Access Rules |
|---|---|---|
| Create a count plan | `PHYSICAL_COUNT_CREATE` | Requires an active, accessible business unit and active warehouse hierarchy. Response reload also requires `PHYSICAL_COUNT_VIEW`. |
| Enter count quantities | `PHYSICAL_COUNT_CREATE` | Requires count BU access. Response reload also requires `PHYSICAL_COUNT_VIEW`. |
| Create adjustment drafts | `PHYSICAL_COUNT_ADJUST` | Also invokes permissions required by Stock Adjustment creation; see the warning below. |
| View, list, page, or history | `PHYSICAL_COUNT_VIEW` | Requires count or selected BU access. |

Active menu evidence maps `/inventory/physical-counts` to `PHYSICAL_COUNT_ADJUST`, `PHYSICAL_COUNT_CREATE`, and `PHYSICAL_COUNT_VIEW`. Active Store Manager and SCM System Admin roles have all three permissions. Auditor, Finance User, and Inventory Auditor have view permission only.

!!! warning "Command-response permission"
    Create and count-entry commands finish by calling the physical-count `get(...)` service, which requires `PHYSICAL_COUNT_VIEW`. A caller holding only `PHYSICAL_COUNT_CREATE` cannot complete these methods successfully.

!!! warning "Adjustment permission chain"
    Adjustment generation first requires `PHYSICAL_COUNT_ADJUST`. Each nested stock-adjustment create also requires `INVENTORY_ADJUSTMENT_CREATE` and reloads through `INVENTORY_ADJUSTMENT_VIEW`; the final physical-count reload requires `PHYSICAL_COUNT_VIEW`. Active Store Manager and SCM System Admin roles contain this complete chain.

!!! warning "Location scope boundary"
    Plan creation validates BU access and the active warehouse, sub-inventory, and optional locator hierarchy. It does not call configured warehouse-access checks. Access is therefore bounded by BU in this service.

## Lifecycle at a Glance

=== "Plan and snapshot"

    Create a `DRAFT` count for one warehouse and sub-inventory, optionally narrowed to a locator. The service copies every positive stock balance in scope into immutable snapshot fields on count lines.

=== "Count entry"

    Submit observed quantities. Each submitted line receives `varianceQuantity = countedQuantity - systemQuantity` and `varianceValue = varianceQuantity * snapshotAverageUnitCost`; the header becomes `COUNTED`.

=== "Adjustment handoff"

    Positive variances become one `INCREASE` adjustment draft and negative variances become one `DECREASE` draft. The count becomes `ADJUSTMENT_CREATED`; stock changes only when those drafts are later submitted and posted.

```mermaid
sequenceDiagram
    participant USER as Store User
    participant COUNT as Physical Count Service
    participant BAL as Stock Balance
    participant ADJ as Stock Adjustment Service
    participant APR as Approval Runtime

    USER->>COUNT: Create count plan
    COUNT->>BAL: Read positive balance snapshot
    COUNT-->>USER: DRAFT with count lines
    USER->>COUNT: Enter counted quantities
    COUNT->>COUNT: Calculate quantity and value variances
    COUNT-->>USER: COUNTED
    USER->>COUNT: Create adjustment drafts
    COUNT->>ADJ: Create INCREASE and/or DECREASE draft
    COUNT-->>USER: ADJUSTMENT_CREATED
    USER->>ADJ: Submit generated draft(s)
    ADJ->>APR: Approval workflow or auto-post
    APR->>BAL: Apply approved stock correction
```

!!! warning "Snapshot is not an inventory freeze"
    Creating a plan does not reserve or freeze inventory. `systemQuantity` and `averageUnitCost` remain the creation-time snapshot even when receipts, issues, or transfers later change the live balance. A generated decrease draft can therefore fail creation or posting when current on-hand is no longer sufficient.

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>7</strong> endpoints</span>
<span><strong>4</strong> GET</span>
<span><strong>2</strong> POST</span>
<span><strong>1</strong> PUT</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-clipboard-text-outline: **Planning**  
<small>Create the count and capture the balance snapshot</small>
</div>
<a class="api-directory-link" href="#create-physical-count-plan"><span class="api-method" data-method="POST">POST</span><span><strong>Create Physical Count Plan</strong><code>/api/scm/inventory/physical-counts</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-counter: **Count and Variance**  
<small>Record observations and generate correction drafts</small>
</div>
<a class="api-directory-link" href="#enter-count-quantities"><span class="api-method" data-method="PUT">PUT</span><span><strong>Enter Count Quantities</strong><code>/api/scm/inventory/physical-counts/{physicalCountId}/counts</code></span></a>
<a class="api-directory-link" href="#create-variance-adjustment-drafts"><span class="api-method" data-method="POST">POST</span><span><strong>Create Variance Adjustment Drafts</strong><code>/api/scm/inventory/physical-counts/{physicalCountId}/create-adjustments</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-database-search-outline: **Queries**  
<small>Detail, full list, and paged operational views</small>
</div>
<a class="api-directory-link" href="#get-physical-count-detail"><span class="api-method" data-method="GET">GET</span><span><strong>Get Physical Count Detail</strong><code>/api/scm/inventory/physical-counts/{physicalCountId}</code></span></a>
<a class="api-directory-link" href="#list-physical-counts"><span class="api-method" data-method="GET">GET</span><span><strong>List Physical Counts</strong><code>/api/scm/inventory/physical-counts</code></span></a>
<a class="api-directory-link" href="#page-physical-counts"><span class="api-method" data-method="GET">GET</span><span><strong>Page Physical Counts</strong><code>/api/scm/inventory/physical-counts/page</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-history: **History**  
<small>Count creation, entry, and adjustment audit</small>
</div>
<a class="api-directory-link" href="#get-physical-count-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/inventory/physical-counts/{physicalCountId}/status-history</code></span></a>
</section>

</div>

## Planning

### Create Physical Count Plan

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/physical-counts</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_CREATE`; response reload also requires `PHYSICAL_COUNT_VIEW`. The business unit must be active and accessible.

??? abstract "Implementation mapping"
    - **Controller:** `PhysicalStockCountController.create`
    - **Service:** `PhysicalStockCountServiceImpl.create`
    - **Frontend:** `createPhysicalStockCount(payload)` from `PhysicalStockCountPage`

??? info "Database impact"
    Reads the active BU and location hierarchy, active document-number rule, and positive `scm_stock_balance` rows. Increments `scm_document_number_rule`; inserts one `scm_physical_stock_count_header`, one line per balance into `scm_physical_stock_count_line`, and one `CREATE` status-history row.

!!! abstract "Request contract"

    | Field | Type | Validation / Behavior |
    |---|---|---|
    | `businessUnitId` | `number` | Required; active and accessible |
    | `countDate` | ISO date string | Optional; defaults to the server's current date; past and future dates are not explicitly rejected |
    | `warehouseId` | `number` | Required; active under the selected BU |
    | `subInventoryId` | `number` | Required; active under the selected warehouse |
    | `locatorId` | `number` or `null` | Optional; when present, active under the selected sub-inventory |
    | `remarks` | `string` or `null` | Optional; trimmed; blank becomes `null` |

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "countDate": "2026-07-10",
      "warehouseId": 3,
      "subInventoryId": 9,
      "locatorId": 18,
      "remarks": "Monthly stationery stock count"
    }
    ```

!!! info "Snapshot scope"
    With `locatorId`, only that locator is captured. Without it, the query captures positive balances across every locator value in the selected sub-inventory. Zero and negative balances are excluded. The service does not reject another active count plan for the same location or date.

??? note "Service processing logic"
    1. Requires create permission, active BU, BU access, and a valid active warehouse hierarchy.
    2. Defaults the date, generates a number using `INVENTORY` / `PHYSICAL_STOCK_COUNT`, and inserts a `DRAFT` header.
    3. Reads every active balance in scope where `quantity_on_hand > 0`, ordered by item code.
    4. Creates lines with snapshot `systemQuantity` at scale 4 and `averageUnitCost` at scale 6. `countedQuantity` is `null`; both variance fields start at zero.
    5. Writes `CREATE` history and reloads the complete count through the view service.

    **Rejects when:** permission or BU access fails; BU/location hierarchy is missing or inactive; date parsing fails; no effective number rule exists; no positive stock is found; or response-view permission is missing.

!!! success "Successful response"
    HTTP `201`; message `Physical count created`; data: `PhysicalStockCount` with status `DRAFT` and its snapshot lines.

## Count and Variance

### Enter Count Quantities

<div class="api-endpoint-route">
  <span class="api-method" data-method="PUT">PUT</span>
  <code>/api/scm/inventory/physical-counts/{physicalCountId}/counts</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_CREATE`; response reload also requires `PHYSICAL_COUNT_VIEW`. Requires access to the count's BU.

??? abstract "Implementation mapping"
    - **Controller:** `updateCounts`
    - **Service:** `PhysicalStockCountServiceImpl.updateCounts`
    - **Frontend:** `updatePhysicalStockCount(physicalCountId, payload)` from the count drawer

??? info "Database impact"
    Reads the header and all active lines. Updates each submitted `scm_physical_stock_count_line`, sets the header status to `COUNTED`, and inserts an `ENTER_COUNT` history row.

!!! abstract "Request contract"

    | Field | Type | Validation / Behavior |
    |---|---|---|
    | `remarks` | `string` or `null` | Optional; stored only on status history |
    | `lines` | array | Required and non-empty; the backend does not require every stored line to be included |

    Each line uses exactly `physicalCountLineId`, `countedQuantity`, and `remarks`.

    | Line field | Type | Validation / Behavior |
    |---|---|---|
    | `physicalCountLineId` | `number` | Required; must belong to the selected count |
    | `countedQuantity` | `number` | Non-negative; missing, `null`, or blank is converted to zero |
    | `remarks` | `string` or `null` | Optional; trimmed; blank becomes `null` |

??? example "Example request"

    ```json
    {
      "remarks": "Count entered by store team",
      "lines": [
        {
          "physicalCountLineId": 901,
          "countedQuantity": 48.0000,
          "remarks": "Two units short"
        },
        {
          "physicalCountLineId": 902,
          "countedQuantity": 25.0000,
          "remarks": null
        }
      ]
    }
    ```

!!! warning "Partial-update trap"
    The backend accepts a subset of lines and still changes the header to `COUNTED`. Omitted lines retain `countedQuantity = null`, so adjustment generation then fails with **“All lines must be counted before creating adjustments.”** Send every count line in one request. The standard frontend does this.

!!! warning "Blank values become zero"
    Both backend decimal conversion and the current frontend turn an empty count into `0`. A blank field therefore records a zero physical quantity; it does not remain uncounted when sent by the UI.

??? note "Service processing logic"
    1. Requires create permission, loads the count, checks BU access, and accepts only `DRAFT` or `COUNTED` status.
    2. Builds a map of the count's active lines and validates every submitted line ID against it.
    3. Scales counted quantity to four decimals and rejects a negative value.
    4. Calculates `varianceQuantity = countedQuantity - systemQuantity` and `varianceValue = varianceQuantity * averageUnitCost`, both at scale 4.
    5. Updates submitted lines, changes the header to `COUNTED`, writes `ENTER_COUNT` history, and reloads detail.

    **Rejects when:** permissions or BU access fail; the count is missing or outside `DRAFT`/`COUNTED`; `lines` is empty; a line ID is missing or does not belong to the count; quantity is negative or non-numeric; or response-view permission is missing.

!!! success "Successful response"
    HTTP `200`; message `Physical count entered`; data: updated `PhysicalStockCount` with status `COUNTED`.

### Create Variance Adjustment Drafts

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/physical-counts/{physicalCountId}/create-adjustments</code>
</div>

!!! success "Access requirement"
    Requires `PHYSICAL_COUNT_ADJUST`, count BU access, `INVENTORY_ADJUSTMENT_CREATE`, `INVENTORY_ADJUSTMENT_VIEW`, and `PHYSICAL_COUNT_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `createAdjustments`
    - **Service:** `PhysicalStockCountServiceImpl.createAdjustments`
    - **Nested service:** `StockAdjustmentServiceImpl.create`
    - **Frontend:** `createPhysicalStockCountAdjustments(physicalCountId, remarks?)`

??? info "Database impact"
    Reads count header and lines. Through Stock Adjustment creation, increments its number rule and inserts one or two adjustment headers, their lines, and adjustment history. Updates the physical-count header with linked adjustment IDs and `ADJUSTMENT_CREATED`; inserts `CREATE_ADJUSTMENT` history. No stock balance or ledger is changed here.

!!! abstract "Request contract"
    The body is optional. When present, it contains only `remarks`; blank or omitted remarks defaults to `Physical count variance: {physicalCountNumber}`.

??? example "Example request"

    ```json
    {
      "remarks": "Adjustment drafts from July cycle count"
    }
    ```

??? note "Service processing logic"
    1. Requires adjust permission, loads the count, checks BU access, and requires `COUNTED` status.
    2. Requires every stored line to have a counted quantity; ignores zero-variance lines.
    3. Builds one positive-variance list and one negative-variance list. Quantities become absolute values and reason is `AUDIT_CORRECTION`.
    4. Creates at most one `INCREASE` and one `DECREASE` adjustment draft, dated with the physical count's `countDate`.
    5. Links created IDs to the count, changes it to `ADJUSTMENT_CREATED`, writes history, and returns the count plus transient `adjustments` data.

    **Rejects when:** any permission in the nested chain or BU access fails; status is not `COUNTED`; any count line remains uncounted; all variances are zero; nested adjustment validation fails; or current stock is insufficient for a generated decrease draft.

!!! info "Valuation handoff"
    Generated increase lines carry the count's snapshot average unit cost into the adjustment draft. Generated decrease drafts are created against current stock availability, and their eventual posting uses the then-current balance average cost. Review the [Stock Adjustment APIs](stock-adjustment-apis.md) for approval, valuation, and ledger behavior.

!!! warning "Drafts do not correct inventory"
    This endpoint does not submit or post the generated adjustments. Users must process each linked draft through the Stock Adjustment workflow before balances and ledger rows change.

!!! success "Successful response"
    HTTP `200`; message `Physical count adjustments created`; data: `PhysicalStockCount` with status `ADJUSTMENT_CREATED`, linked adjustment numbers, and an `adjustments` array for this response.

## Queries

### Get Physical Count Detail

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/physical-counts/{physicalCountId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_VIEW`; requires access to the count's BU.

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `PhysicalStockCountServiceImpl.get`
    - **Frontend client:** `getPhysicalStockCount(physicalCountId)`; the current page normally opens detail already returned by the paged query

??? info "Database impact"
    Reads the active header with BU/location and linked-adjustment joins, then reads all active count lines with item/UOM/location joins.

??? note "Service processing logic"
    Requires view permission, finds the active count, checks BU access, attaches ordered active lines, and returns the result.

    **Rejects when:** view permission or BU access fails, or the count does not exist/is inactive.

!!! success "Successful response"
    HTTP `200`; message `Physical count fetched`; data: one `PhysicalStockCount`.

### List Physical Counts

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/physical-counts</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_VIEW`. A supplied `businessUnitId` must be accessible; otherwise inaccessible BU rows are removed after the database query.

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `PhysicalStockCountServiceImpl.getAll`
    - **Frontend client:** `getPhysicalStockCounts(params?)`; the current page uses the paged endpoint

??? info "Database impact"
    Reads matching active headers, then runs one active-line query per returned header.

!!! abstract "Query parameters"

    | Parameter | Type | Behavior |
    |---|---|---|
    | `businessUnitId` | `number` | Optional exact BU filter |
    | `warehouseId` | `number` | Optional exact warehouse filter |
    | `subInventoryId` | `number` | Optional exact sub-inventory filter |
    | `statusCode` | `string` | Optional; trimmed and uppercased |
    | `searchText` | `string` | Optional contains-search over count number, remarks, warehouse code, or sub-inventory code |

??? example "Example request"

    ```http
    GET /api/scm/inventory/physical-counts?businessUnitId=10&warehouseId=3&statusCode=COUNTED&searchText=PHY
    ```

??? note "Service processing logic"
    Requires view permission, validates an explicit BU filter, normalizes status/search, queries newest count date and ID first, post-filters inaccessible BUs when no BU is supplied, and attaches lines to each row.

    **Rejects when:** view permission fails or an explicit BU is inaccessible.

!!! success "Successful response"
    HTTP `200`; message `Physical counts fetched`; data: `List<PhysicalStockCount>`.

### Page Physical Counts

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/physical-counts/page</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_VIEW`. A supplied `businessUnitId` must be accessible.

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `PhysicalStockCountServiceImpl.getPage`
    - **Frontend:** `getPhysicalStockCountsPage(params?)` from `PhysicalStockCountPage`

??? info "Database impact"
    Counts matching active headers, reads one page, then runs one active-line query per retained header.

!!! abstract "Query parameters"
    Uses the five list filters plus `page` and `size`. `page` defaults to `0` and negative values become `0`; `size` defaults to `20`, values below `1` become `20`, and values above `100` are capped at `100`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/physical-counts/page?businessUnitId=10&statusCode=DRAFT&page=0&size=20
    ```

!!! info "Frontend status tabs"
    The current screen maps **Count Entry** to `DRAFT`, **Variance Review** to `COUNTED`, and **Posted Counts** to `ADJUSTMENT_CREATED`. The last label means adjustment drafts were created; it does not prove those adjustments are posted.

!!! warning "No-BU pagination metadata"
    Without `businessUnitId`, SQL pagination happens before inaccessible rows are removed. The service then reports `totalElements` as the retained content size, so totals and page continuity can be misleading. Supply an accessible BU for stable paging.

??? note "Service processing logic"
    Requires view permission, validates an explicit BU, normalizes filters, counts and fetches the page, removes inaccessible BU rows when needed, attaches lines, and wraps the result in `PagedResponse`.

    **Rejects when:** view permission fails or an explicit BU is inaccessible.

!!! success "Successful response"
    HTTP `200`; message `Physical counts fetched`; data: `PagedResponse<PhysicalStockCount>`.

## History

### Get Physical Count Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/physical-counts/{physicalCountId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `PHYSICAL_COUNT_VIEW`; requires access to the count's BU.

??? abstract "Implementation mapping"
    - **Controller:** `history`
    - **Service:** `PhysicalStockCountServiceImpl.getStatusHistory`
    - **Frontend:** `getPhysicalStockCountStatusHistory(physicalCountId)` in the detail drawer

??? info "Database impact"
    Reads the active parent header for access control, then active history ordered newest first.

??? note "Service processing logic"
    Requires view permission, confirms the count exists, checks BU access, and returns status history ordered by creation time and history ID descending.

    **Rejects when:** view permission or BU access fails, or the count is missing/inactive.

!!! success "Successful response"
    HTTP `200`; message `Physical count history fetched`; data: `List<PhysicalStockCountStatusHistory>`.

## Response Models

=== "PhysicalStockCount"

    | Field group | Exact fields |
    |---|---|
    | Identity | `physicalCountId`, `physicalCountNumber` |
    | Business unit | `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Count context | `countDate`, `statusCode`, `remarks` |
    | Location | `warehouseId`, `warehouseCode`, `warehouseName`, `subInventoryId`, `subInventoryCode`, `subInventoryName`, `locatorId`, `locatorCode`, `locatorName` |
    | Adjustment links | `increaseAdjustmentId`, `increaseAdjustmentNumber`, `decreaseAdjustmentId`, `decreaseAdjustmentNumber` |
    | Audit | `createdBy`, `createdAt`, `activeFlag` |
    | Children | `lines`; `adjustments` is added only by create-adjustments response |

=== "PhysicalStockCountLine"

    `physicalCountLineId`, `physicalCountId`, `lineNumber`, `stockBalanceId`, `itemId`, `itemCode`, `itemName`, `uomCode`, `warehouseId`, `warehouseCode`, `warehouseName`, `subInventoryId`, `subInventoryCode`, `subInventoryName`, `locatorId`, `locatorCode`, `locatorName`, `systemQuantity`, `countedQuantity`, `varianceQuantity`, `averageUnitCost`, `varianceValue`, `remarks`, `activeFlag`.

=== "Status History"

    `physicalCountStatusHistoryId`, `physicalCountId`, `oldStatusCode`, `newStatusCode`, `actionCode`, `remarks`, `createdBy`, `createdAt`.

## Functional Behavior

=== "Snapshot semantics"

    - Only active balances with positive on-hand are copied.
    - Quantities and average cost are stored on the count line and are not refreshed later.
    - No stock lock, reservation, inventory freeze, or duplicate-plan check is established.

=== "Count calculation"

    - Quantity fields use four decimal places; snapshot average cost uses six.
    - Variance value is signed: shortage is negative and excess is positive.
    - Re-entering counts is allowed in `COUNTED`, although the current UI exposes Save Count only for `DRAFT`.

=== "Adjustment integration"

    - Zero-variance lines create no adjustment line.
    - Positive and negative variances are separated into at most two drafts.
    - Both drafts use `AUDIT_CORRECTION`; neither is automatically submitted.
    - Physical-count history records draft creation, not eventual adjustment approval or posting.

=== "Frontend behavior"

    - **New Count** requires `PHYSICAL_COUNT_CREATE`.
    - **Save Count** is shown only for a selected `DRAFT` and submits all displayed lines.
    - **Create Adjustment** requires `PHYSICAL_COUNT_ADJUST` and a selected `COUNTED` record.
    - The detail screen displays linked adjustment numbers but does not establish their posted state.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Routes and HTTP responses | `PhysicalStockCountController.java` |
| Permissions, validation, calculations, lifecycle, and adjustment handoff | `PhysicalStockCountServiceImpl.java` |
| Snapshot, filters, joins, and database mutations | `PhysicalStockCountMapper.java` |
| Nested adjustment behavior | `StockAdjustmentServiceImpl.java`, [Stock Adjustment APIs](stock-adjustment-apis.md) |
| Frontend API contract and response types | `src/api/scm/inventory.ts`, `src/types/inventory.ts` |
| UI workflow and permission-gated actions | `src/pages/PhysicalStockCountPage.tsx` |
| Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md` |

Backend statements were verified against pushed `origin/main` commit `e4cd160`; frontend behavior was verified against pushed `origin/main` commit `1576ed6`.

## Documentation Rule

Document physical count as a snapshot and adjustment-draft handoff. Do not state that creating a count, entering quantities, or generating adjustment drafts changes inventory; balance and ledger impact occurs only through the subsequent Stock Adjustment posting workflow.
