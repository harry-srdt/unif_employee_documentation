# Stock Adjustment APIs

## Permission Notes

Stock Adjustment APIs use `StockAdjustmentController` with base path `/api/scm/inventory/stock-adjustments`.

| Operation | Required Permission | Additional Access Rules |
|---|---|---|
| Create draft | `INVENTORY_ADJUSTMENT_CREATE` | Requires active, accessible BU. Response reload also requires `INVENTORY_ADJUSTMENT_VIEW`. |
| Submit draft | `INVENTORY_ADJUSTMENT_CREATE` | Requires adjustment BU access. No creator-ownership check. Response reload also requires `INVENTORY_ADJUSTMENT_VIEW`. |
| View, list, page, or history | `INVENTORY_ADJUSTMENT_VIEW` | Requires adjustment or selected BU access. |
| Approve, push back, or reject | Common approval-task ownership | Approval UI also needs `INVENTORY_ADJUSTMENT_VIEW` to load detail and task context. |
| Create from physical count | `PHYSICAL_COUNT_ADJUST` plus nested adjustment permissions | See Physical Count Integration below. |

Active menu evidence maps `/inventory/stock-adjustments` to `INVENTORY_ADJUSTMENT`, `INVENTORY_ADJUSTMENT_CREATE`, and `INVENTORY_ADJUSTMENT_VIEW`.

Active role evidence assigns adjustment view to Auditor, Finance User, Inventory Auditor, Store Manager, and SCM System Admin. Store Manager has create/view; SCM System Admin has broad, create, and view permissions.

!!! warning "Command-response permission"
    Create and submit finish by calling `get(...)`, which requires `INVENTORY_ADJUSTMENT_VIEW`. A caller holding only create permission cannot complete these transactional methods successfully.

!!! warning "Broad UI permission mismatch"
    The pushed frontend enables New Adjustment and draft Submit when the user has either `INVENTORY_ADJUSTMENT_CREATE` or the broad `INVENTORY_ADJUSTMENT` permission. The backend accepts only `INVENTORY_ADJUSTMENT_CREATE` for both commands. The broad permission alone can therefore expose an action that the API rejects. Current active role evidence assigns the broad permission only to SCM System Admin, which also has create permission.

!!! warning "Location scope boundary"
    The service enforces BU access and requires an existing active balance for the exact item/location, but it does not validate current warehouse/sub-inventory/locator setup status or call configured warehouse-access checks.

## Lifecycle at a Glance

=== "Draft"

    Create validates type, reason presence, item eligibility, positive quantity, and an existing stock balance. A decrease also checks current quantity. The adjustment is saved as `DRAFT`; stock is not reserved or changed.

=== "Submit and approval"

    Submit changes `DRAFT` to `SUBMITTED`. An effective rule creates user/role tasks using its default path or first path. Complete absence of a rule triggers immediate auto-posting.

=== "Posting"

    Final approval locks each balance and applies a signed correction. Decrease uses current average cost; increase uses submitted unit cost and recalculates average cost. One signed `ADJUSTMENT` ledger row is inserted per line.

```mermaid
sequenceDiagram
    participant USER as Store User
    participant ADJ as Stock Adjustment Service
    participant APR as Approval Runtime
    participant BAL as Stock Balance
    participant LED as Stock Ledger

    USER->>ADJ: Create INCREASE or DECREASE draft
    ADJ->>BAL: Validate existing balance
    USER->>ADJ: Submit adjustment
    alt Active approval rule exists
        ADJ->>APR: Create PENDING tasks
        APR->>ADJ: Final approve
    else No active approval rule
        ADJ->>ADJ: Auto-approve
    end
    ADJ->>BAL: Lock and apply quantity/value correction
    ADJ->>LED: Insert signed ADJUSTMENT row
    ADJ-->>USER: POSTED
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>6</strong> endpoints</span>
<span><strong>4</strong> GET</span>
<span><strong>2</strong> POST</span>
<span><strong>0</strong> PUT/DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-clipboard-edit-outline: **Draft and Submit**  
<small>Correction definition and approval handoff</small>
</div>
<a class="api-directory-link" href="#create-stock-adjustment"><span class="api-method" data-method="POST">POST</span><span><strong>Create Stock Adjustment</strong><code>/api/scm/inventory/stock-adjustments</code></span></a>
<a class="api-directory-link" href="#submit-stock-adjustment"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Stock Adjustment</strong><code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/submit</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-database-search-outline: **Queries**  
<small>Detail, full list, and paged views</small>
</div>
<a class="api-directory-link" href="#get-stock-adjustment-detail"><span class="api-method" data-method="GET">GET</span><span><strong>Get Stock Adjustment</strong><code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}</code></span></a>
<a class="api-directory-link" href="#list-stock-adjustments"><span class="api-method" data-method="GET">GET</span><span><strong>List Stock Adjustments</strong><code>/api/scm/inventory/stock-adjustments</code></span></a>
<a class="api-directory-link" href="#page-stock-adjustments"><span class="api-method" data-method="GET">GET</span><span><strong>Page Stock Adjustments</strong><code>/api/scm/inventory/stock-adjustments/page</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-history: **History**  
<small>Draft, approval outcome, and posting audit</small>
</div>
<a class="api-directory-link" href="#get-stock-adjustment-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/status-history</code></span></a>
</section>

</div>

## Draft and Submit

### Create Stock Adjustment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-adjustments</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_CREATE`; response reload also requires `INVENTORY_ADJUSTMENT_VIEW`. Requires active BU and BU access.

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `StockAdjustmentServiceImpl.create`
    - **Frontend:** `createStockAdjustment(payload)` from `StockAdjustmentPage`
    - **Internal caller:** `PhysicalStockCountServiceImpl.createAdjustments`

??? info "Database impact"
    Reads active BU, item, exact active stock balance, and numbering rule; increments the rule; inserts adjustment header, lines, and `CREATE` history. Balance is selected `FOR UPDATE` during draft validation but is not changed.

!!! abstract "Request contract"

    | Field | Type | Validation / Behavior |
    |---|---|---|
    | `businessUnitId` | `number` | Required; BU must be active and accessible |
    | `adjustmentDate` | ISO date string | Optional; defaults to today; no past/future restriction |
    | `adjustmentTypeCode` | `string` | Required; trimmed/uppercased; exactly `INCREASE` or `DECREASE` |
    | `reasonCode` | `string` | Required and non-blank; trimmed/uppercased but not backend-validated against reference values |
    | `remarks` | `string` | Optional; trimmed; blank becomes `null` |
    | `lines` | array | Required and non-empty |

    Each line uses exactly `itemId`, `warehouseId`, `subInventoryId`, `locatorId`, `adjustmentQuantity`, `unitCost`, and `remarks`.

??? example "Decrease example"

    ```json
    {
      "businessUnitId": 10,
      "adjustmentDate": "2026-07-10",
      "adjustmentTypeCode": "DECREASE",
      "reasonCode": "DAMAGE",
      "remarks": "Damaged during handling",
      "lines": [
        {
          "itemId": 7001,
          "warehouseId": 3,
          "subInventoryId": 9,
          "locatorId": 18,
          "adjustmentQuantity": 2,
          "unitCost": null,
          "remarks": "Two damaged units"
        }
      ]
    }
    ```

??? example "Increase example"

    ```json
    {
      "businessUnitId": 10,
      "adjustmentDate": "2026-07-10",
      "adjustmentTypeCode": "INCREASE",
      "reasonCode": "AUDIT_CORRECTION",
      "remarks": "Correction after physical verification",
      "lines": [
        {
          "itemId": 7001,
          "warehouseId": 3,
          "subInventoryId": 9,
          "locatorId": 18,
          "adjustmentQuantity": 3,
          "unitCost": 125.50,
          "remarks": "Three units found during recount"
        }
      ]
    }
    ```

!!! info "Reference-data behavior"
    The UI loads types from `STOCK_ADJUSTMENT_TYPE` and reasons from `STOCK_ADJUSTMENT_REASON`. Backend validates the two type values directly but only requires non-blank reason text; an unknown reason code can be stored by an external client.

!!! warning "Current response-message mismatch"
    The controller success message is **“Stock adjustment posted”**, but this endpoint creates a `DRAFT` and does not change stock.

!!! warning "Current posted-audit mismatch"
    Header insert stores creator/time in `posted_by` and `posted_at` for a new `DRAFT`. Final posting overwrites them, but draft responses can misleadingly appear posted.

!!! warning "Draft unit-cost timing"
    Negative increase unit cost is not rejected during create; it is stored on the draft and rejected only during posting. Decrease input unit cost is ignored and stored as zero because posting must use the then-current balance average cost.

!!! warning "Combined decrease quantity is not reserved"
    Each decrease line checks current on-hand independently. Multiple lines targeting the same item/location can each pass while their sum exceeds stock; posting revalidates sequentially and rolls back the complete post when a later line is insufficient.

??? note "Service processing logic"
    1. Requires create permission, active BU, and BU access; validates type, defaults date, uppercases reason, and generates a number from `INVENTORY` / `STOCK_ADJUSTMENT`.
    2. Requires at least one line and an active inventory-enabled item owned by the BU.
    3. Requires positive quantity and an existing active balance for the exact BU/item/location. A decrease must fit current on-hand.
    4. Stores decrease unit cost as zero; stores scaled increase unit cost (including a negative value at this stage); initializes `adjustmentValue=0`.
    5. Inserts a `DRAFT`, writes `CREATE` history, and reloads through the view endpoint.

    **Rejects when:** permission or BU access fails; BU, item, balance, numbering rule, type, reason, lines, quantity, or date is invalid; decrease exceeds stock; or response-view permission is missing.

!!! success "Successful response"
    HTTP `201`; data: `StockAdjustment` with actual status `DRAFT`.

### Submit Stock Adjustment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/submit</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_CREATE`; response reload also requires `INVENTORY_ADJUSTMENT_VIEW`. Requires adjustment BU access.

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `StockAdjustmentServiceImpl.submit`
    - **Frontend:** `submitStockAdjustment(stockAdjustmentId, remarks?)`

??? info "Database impact"
    Updates status to `SUBMITTED`, writes `SUBMIT` history, cancels prior approval runtime, and either inserts a pending approval instance/tasks or performs complete stock posting in the same transaction.

!!! abstract "Request contract"
    Optional JSON body with exact field `remarks`.

??? example "Example request"

    ```json
    {
      "remarks": "Adjustment checked and submitted"
    }
    ```

!!! tip "Approval path selection"
    The service does not evaluate adjustment criteria paths. For the first effective active rule, it selects the default path; if no path is default, it selects the first configured path.

??? note "Service processing logic"
    1. Requires create permission, loads the adjustment, verifies BU access, and accepts only `DRAFT`.
    2. Sets `SUBMITTED`, writes history, and cancels prior active adjustment runtime.
    3. With no effective active rule, immediately auto-posts using supplied remarks or the generated auto-approval message.
    4. With a rule, requires a path and steps, creates a pending instance, and expands `USER` or active `ROLE` approvers. The adjustment remains `SUBMITTED`.
    5. Reloads detail; auto-post returns `POSTED`, routed submission returns `SUBMITTED`.

    **Rejects when:** adjustment is missing/not draft; configured rule lacks path/steps; role has no active users; approver source is unsupported; posting validation fails; or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `StockAdjustment`.

## Approval and Posting Integration

Stock Adjustment has no dedicated public approve endpoint. The common approval-task service calls internal adjustment methods after the final task action.

| Approval outcome | Adjustment behavior | Stock impact |
|---|---|---|
| Final approve | `approveAndPost(...)` changes `SUBMITTED` to `POSTED` | Locks and applies every line atomically |
| Pushback | `markApprovalOutcome(..., PUSHBACK, ...)` | No stock movement |
| Reject | `markApprovalOutcome(..., REJECTED, ...)` | No stock movement |

### Posting Algorithm

=== "Decrease"

    - Rechecks positive quantity and sufficient on-hand stock.
    - Uses the locked balance's current average unit cost.
    - Applies negative quantity and negative transaction value.
    - Keeps average cost unchanged; forces stock value to zero when quantity reaches zero.

=== "Increase"

    - Uses the draft line unit cost and rejects it if negative.
    - Applies positive quantity and positive transaction value.
    - Recalculates average cost as `stockValueAfter / quantityAfter`.

For either type, posting updates the existing balance and inserts one `scm_stock_ledger` row with both `transaction_type_code='ADJUSTMENT'` and `source_document_type_code='ADJUSTMENT'`. Direction is represented by signed `quantityChange` and `transactionValue`; there are no `ADJUSTMENT_IN` or `ADJUSTMENT_OUT` codes in this implementation.

!!! warning "Current line-valuation persistence"
    Posting calculates final `unitCost` and signed `adjustmentValue` in memory and writes them to the ledger, but no mapper statement updates `scm_stock_adjustment_line`. Reloaded lines keep draft values: decreases retain zero cost/value; increases retain submitted cost but zero value. The adjustment UI and My Approvals read these line fields and do not load adjustment ledger rows, so displayed posted valuation can be incomplete.

!!! info "Transactional approval"
    Common task approval and adjustment posting run in one transaction. A posting failure rolls back task/instance completion, balance updates, ledger inserts, and adjustment status.

## Physical Count Integration

Physical Count's **Create Adjustments** operation groups positive variance into one `INCREASE` draft and negative variance into one `DECREASE` draft:

- Adjustment date is the physical count date.
- Reason is fixed to `AUDIT_CORRECTION`.
- Quantity is absolute variance.
- Increase cost uses the count-line average-cost snapshot.
- Decrease draft cost is replaced with current balance average cost during posting.
- Created adjustment IDs are stored back on the physical-count header.

!!! warning "Nested permission chain"
    The physical-count endpoint first requires `PHYSICAL_COUNT_ADJUST`, then calls this create service, which requires `INVENTORY_ADJUSTMENT_CREATE` and response `INVENTORY_ADJUSTMENT_VIEW`. Its final physical-count reload also requires `PHYSICAL_COUNT_VIEW`. Active Store Manager and SCM System Admin roles contain this complete chain.

## Queries

### Get Stock Adjustment Detail

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_VIEW` and adjustment BU access.

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `StockAdjustmentServiceImpl.get`
    - **Frontend:** `getStockAdjustment(stockAdjustmentId)` in My Approvals; adjustment page list rows already include lines

??? info "Database impact"
    Reads active adjustment header joined to BU and active lines joined to item/UOM and warehouse, sub-inventory, and locator.

??? note "Service processing logic"
    Requires view permission, loads the active header, verifies BU access, and attaches active lines ordered by line number and ID.

    **Rejects when:** adjustment is missing or permission/BU access fails. Assigned approval-task ownership does not bypass adjustment-view permission.

!!! success "Successful response"
    Data: `StockAdjustment`.

### List Stock Adjustments

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-adjustments</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `StockAdjustmentServiceImpl.getAll`
    - **Frontend:** `getStockAdjustments(params?)`; current adjustment page uses paging

??? info "Database impact"
    Reads active adjustment headers joined to BU and loads active lines for visible rows.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `statusCode`, `adjustmentTypeCode`, `reasonCode`, and `searchText`. Code filters are trimmed/uppercased. Search matches adjustment number or header remarks.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-adjustments?businessUnitId=10&adjustmentTypeCode=DECREASE&reasonCode=DAMAGE
    Authorization: Bearer <access-token>
    ```

??? note "Service processing logic"
    Requires view permission, validates optional BU, normalizes code/search filters, queries active headers, filters inaccessible BUs in memory when BU is absent, and attaches lines.

    **Rejects when:** view permission or explicit BU access fails. Status, type, and reason filters are not validated against reference data.

!!! success "Successful response"
    Data: `List<StockAdjustment>`.

### Page Stock Adjustments

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-adjustments/page</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `StockAdjustmentServiceImpl.getPage`
    - **Frontend:** `getStockAdjustmentsPage(params?)` in `StockAdjustmentPage`

??? info "Database impact"
    Counts and pages active adjustment headers, then loads active lines for returned visible headers.

!!! abstract "Query parameters"
    List filters plus `page` and `size`. Page defaults to `0`; size defaults to `25` and is capped at `100`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-adjustments/page?businessUnitId=10&statusCode=SUBMITTED&page=0&size=25
    Authorization: Bearer <access-token>
    ```

!!! warning "Current no-BU pagination behavior"
    Without `businessUnitId`, SQL count/page spans all BUs before service-level filtering. The service reports only filtered current-page size as `totalElements`, so pages may be short and totals do not represent all accessible adjustments.

!!! warning "Current frontend status mismatch"
    The pushed adjustment page offers `PENDING_APPROVAL`, but submit stores `SUBMITTED`. Filtering by Pending Approval does not return submitted adjustments. Common approval pushback can also produce `PUSHBACK`, which the current filter does not offer.

??? note "Service processing logic"
    Bounds paging, normalizes filters, counts/fetches one database page, filters inaccessible BUs after paging when BU is absent, loads lines, and uses filtered page size as total in the no-BU case.

    **Rejects when:** view permission or explicit BU access fails.

!!! success "Successful response"
    Data: `PagedResponse<StockAdjustment>`.

## History

### Get Stock Adjustment Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_ADJUSTMENT_VIEW` and adjustment BU access.

??? abstract "Implementation mapping"
    - **Controller:** `history`
    - **Service:** `StockAdjustmentServiceImpl.getStatusHistory`
    - **Frontend:** `getStockAdjustmentStatusHistory(stockAdjustmentId)`

??? info "Database impact"
    Reads parent adjustment for access and active `scm_stock_adjustment_status_history` rows newest first.

??? note "Service processing logic"
    Requires view permission, loads the adjustment, verifies BU access, and returns active history ordered by creation time and history ID descending.

    **Rejects when:** adjustment is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `List<StockAdjustmentStatusHistory>`.

## Response Models

??? abstract "StockAdjustment"
    | Field group | Exact fields |
    |---|---|
    | Identity and BU | `stockAdjustmentId`, `stockAdjustmentNumber`, `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Document | `adjustmentDate`, `adjustmentTypeCode`, `reasonCode`, `statusCode`, `remarks` |
    | Posting and audit | `postedBy`, `postedAt`, `createdBy`, `createdAt`, `activeFlag` |
    | Children | `lines` |

??? abstract "StockAdjustmentLine"
    `stockAdjustmentLineId`, `stockAdjustmentId`, `lineNumber`, `itemId`, `itemCode`, `itemName`, `uomCode`, `warehouseId`, `warehouseCode`, `warehouseName`, `subInventoryId`, `subInventoryCode`, `subInventoryName`, `locatorId`, `locatorCode`, `locatorName`, `adjustmentQuantity`, `unitCost`, `adjustmentValue`, `remarks`, and `activeFlag`.

??? abstract "StockAdjustmentStatusHistory"
    `stockAdjustmentStatusHistoryId`, `stockAdjustmentId`, `oldStatusCode`, `newStatusCode`, `actionCode`, `remarks`, `createdBy`, and `createdAt`.

## Functional Behavior

=== "No draft update API"

    The controller exposes create and submit but no update/delete endpoint. A draft cannot be corrected through this API family after creation.

=== "Existing balance only"

    Both increase and decrease require an existing active `scm_stock_balance` row. An increase cannot establish a brand-new item/location balance.

=== "Signed ledger"

    Every posted line creates one `ADJUSTMENT` movement. Direction is determined from signed quantity/value, while reason and line remarks provide business context.

=== "Approval outcomes"

    Final approval posts stock and produces `POSTED`. Pushback/reject only update status/history. A configured rule without a usable path/step is an error; only absence of a rule triggers auto-posting.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Six controller routes and raw map contracts | `StockAdjustmentController.java` |
| Draft validation, approval selection, posting, valuation, and access | `StockAdjustmentServiceImpl.java` |
| Header/line/history SQL, balance lock, and signed ledger insert | `StockAdjustmentMapper.java` |
| Approval outcome integration and transactional posting | `ApprovalTaskServiceImpl.java` |
| Physical-count variance draft integration | `PhysicalStockCountServiceImpl.java` |
| Exact frontend fields and API calls | `src/types/inventory.ts`, `src/api/scm/inventory.ts` |
| Adjustment and approval UI behavior | `StockAdjustmentPage.tsx`, `MyApprovalsPage.tsx` |
| Active menu and role permissions | Internal SCM active menu and role evidence |

| Repository | Reviewed baseline |
|---|---|
| `UNIF_SCM_Service` | `origin/main` at `e4cd160` |
| `z7_unif_scm_ui` | `origin/main` at `1576ed6` |

## Documentation Rule

Verify every Stock Adjustment change against the pushed controller, service, mapper, approval integration, physical-count caller, frontend payload/status behavior, active menus, and active permissions. Keep signed movement semantics, valuation timing, persisted response fields, and known implementation discrepancies explicit.
