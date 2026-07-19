# Stock Transfer APIs

## Permission Notes

Stock Transfer APIs use `StockTransferController` with base path `/api/scm/inventory/stock-transfers`.

| Operation | Required Permission | Additional Access Rules |
|---|---|---|
| Create draft | `INVENTORY_TRANSFER_CREATE` | Requires an active, accessible BU. Response reload also requires `INVENTORY_TRANSFER_VIEW`. |
| Submit draft | `INVENTORY_TRANSFER_CREATE` | Requires transfer BU access. No creator-ownership check. Response reload also requires `INVENTORY_TRANSFER_VIEW`. |
| View, list, page, or history | `INVENTORY_TRANSFER_VIEW` | Requires transfer or selected BU access. |
| Approve, push back, or reject | Common approval-task ownership | Approval UI also needs `INVENTORY_TRANSFER_VIEW` to load transfer detail and approval-chain context. |
| View posted ledger rows | `INVENTORY_STOCK_VIEW` or `INVENTORY_SETUP_VIEW` | Uses the shared Stock Ledger API, not a transfer endpoint. |

Active menu evidence maps `/inventory/transfers` to `INVENTORY_TRANSFER`, `INVENTORY_TRANSFER_CREATE`, and `INVENTORY_TRANSFER_VIEW`.

Active role evidence assigns transfer view to Auditor, Finance User, Inventory Auditor, Store Manager, Store Operator, and SCM System Admin. Store Manager and Store Operator also have create; SCM System Admin has the broad, create, and view permissions.

!!! warning "Command-response permission"
    Create and submit finish by calling `get(...)`, which requires `INVENTORY_TRANSFER_VIEW`. A caller with create permission but without view permission cannot complete these transactional methods successfully.

!!! warning "Broad UI permission mismatch"
    The pushed frontend enables New Transfer and draft Submit when the user has either `INVENTORY_TRANSFER_CREATE` or the broad `INVENTORY_TRANSFER` permission. The backend accepts only `INVENTORY_TRANSFER_CREATE` for both commands. The broad permission alone can therefore expose an action that the API rejects. Current active role evidence assigns the broad permission only to SCM System Admin, which also has create permission.

!!! warning "Warehouse scope boundary"
    Transfer creation and posting enforce BU access and validate that source/destination locations are active under that BU, but they do not call configured warehouse-access checks.

## Lifecycle at a Glance

=== "Draft"

    Create validates the item, both locations, positive quantity, and current source availability, then saves a `DRAFT`. Draft stock validation is not a reservation; posting rechecks and locks stock later.

=== "Submit and approval"

    Submit changes `DRAFT` to `SUBMITTED`. An active approval rule creates user/role tasks using its default path or first path. When no active rule exists, submit auto-approves and posts immediately.

=== "Posting"

    Final task approval moves stock atomically: source quantity/value decrease, destination quantity/value increase, destination average cost is recalculated, and paired `TRANSFER_OUT`/`TRANSFER_IN` ledger rows are inserted.

```mermaid
sequenceDiagram
    participant USER as Store User
    participant TR as Stock Transfer Service
    participant APR as Approval Runtime
    participant SRC as Source Balance
    participant DST as Destination Balance
    participant LED as Stock Ledger

    USER->>TR: Create DRAFT transfer
    TR->>SRC: Validate current availability
    USER->>TR: Submit transfer
    alt Active approval rule exists
        TR->>APR: Create PENDING tasks
        APR->>TR: Final approve
    else No active approval rule
        TR->>TR: Auto-approve
    end
    TR->>SRC: Lock and reduce stock
    TR->>DST: Lock/create and increase stock
    TR->>LED: Insert TRANSFER_OUT and TRANSFER_IN
    TR-->>USER: POSTED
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
:material-swap-horizontal: **Draft and Submit**  
<small>Transfer definition and approval handoff</small>
</div>
<a class="api-directory-link" href="#create-stock-transfer"><span class="api-method" data-method="POST">POST</span><span><strong>Create Stock Transfer</strong><code>/api/scm/inventory/stock-transfers</code></span></a>
<a class="api-directory-link" href="#submit-stock-transfer"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Stock Transfer</strong><code>/api/scm/inventory/stock-transfers/{stockTransferId}/submit</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-database-search-outline: **Queries**  
<small>Detail, full list, and paged views</small>
</div>
<a class="api-directory-link" href="#get-stock-transfer-detail"><span class="api-method" data-method="GET">GET</span><span><strong>Get Stock Transfer</strong><code>/api/scm/inventory/stock-transfers/{stockTransferId}</code></span></a>
<a class="api-directory-link" href="#list-stock-transfers"><span class="api-method" data-method="GET">GET</span><span><strong>List Stock Transfers</strong><code>/api/scm/inventory/stock-transfers</code></span></a>
<a class="api-directory-link" href="#page-stock-transfers"><span class="api-method" data-method="GET">GET</span><span><strong>Page Stock Transfers</strong><code>/api/scm/inventory/stock-transfers/page</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-history: **History**  
<small>Draft, approval outcome, and posting audit</small>
</div>
<a class="api-directory-link" href="#get-stock-transfer-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/inventory/stock-transfers/{stockTransferId}/status-history</code></span></a>
</section>

</div>

## Draft and Submit

### Create Stock Transfer

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-transfers</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_CREATE`; response reload also requires `INVENTORY_TRANSFER_VIEW`. Requires active BU and BU access.

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `StockTransferServiceImpl.create`
    - **Frontend:** `createStockTransfer(payload)` from `InventoryTransferPage`

??? info "Database impact"
    Reads BU, item, source/destination setup, source stock, and numbering rule; increments the rule; inserts transfer header, lines, and `CREATE` history. Source stock is selected `FOR UPDATE` during validation but is not changed.

!!! abstract "Request contract"

    | Field | Type | Validation / Behavior |
    |---|---|---|
    | `businessUnitId` | `number` | Required; BU must be active and accessible |
    | `transferDate` | ISO date string | Optional; defaults to today; no past/future restriction |
    | `remarks` | `string` | Optional; trimmed; blank becomes `null` |
    | `lines` | array | Required and non-empty |

    Each line uses exactly `itemId`, `fromWarehouseId`, `fromSubInventoryId`, `fromLocatorId`, `toWarehouseId`, `toSubInventoryId`, `toLocatorId`, `transferQuantity`, and `remarks`.

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "transferDate": "2026-07-10",
      "remarks": "Move stock to admissions store",
      "lines": [
        {
          "itemId": 7001,
          "fromWarehouseId": 3,
          "fromSubInventoryId": 9,
          "fromLocatorId": 18,
          "toWarehouseId": 4,
          "toSubInventoryId": 12,
          "toLocatorId": null,
          "transferQuantity": 25,
          "remarks": "Urgent counter stock"
        }
      ]
    }
    ```

!!! info "Frontend behavior"
    The backend accepts multiple lines. The current UI selects one positive stock-balance row and creates exactly one transfer line.

!!! warning "Current response-message mismatch"
    The controller success message is currently **“Stock transfer posted”**, but this endpoint creates a `DRAFT` and performs no stock movement.

!!! warning "Current posted-audit mismatch"
    Header insert currently stores the creator/time in `posted_by` and `posted_at` even for a new `DRAFT`. Final posting overwrites those fields, but draft responses can misleadingly appear posted.

!!! warning "Combined source quantity is not reserved"
    Draft validation checks each line independently against current source stock and does not reserve quantity. Multiple lines using the same item/source can each pass even when their combined quantity exceeds stock; posting revalidates sequentially and rolls back the whole post when a later line is insufficient.

??? note "Service processing logic"
    1. Requires create permission, active BU, and BU access; defaults transfer date and generates the document number from `INVENTORY` / `STOCK_TRANSFER`.
    2. Requires at least one line and assigns line numbers.
    3. For each line, requires an active inventory-enabled item owned by the BU and active source/destination warehouse, sub-inventory, and optional locator relationships.
    4. Rejects identical source/destination and non-positive quantity, then locks/reads the exact active source balance and checks current quantity.
    5. Inserts a `DRAFT` header and lines with `unitCost=0` and `transferValue=0`, writes `CREATE` history, and reloads through the view endpoint.

    **Rejects when:** permissions or BU access fail; BU, item, location, source balance, or numbering rule is invalid; locations are identical; lines are absent; quantity is non-positive/excessive; date is malformed; or response-view permission is missing.

!!! success "Successful response"
    HTTP `201`; data: `StockTransfer` with actual status `DRAFT`.

### Submit Stock Transfer

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-transfers/{stockTransferId}/submit</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_CREATE`; response reload also requires `INVENTORY_TRANSFER_VIEW`. Requires transfer BU access.

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `StockTransferServiceImpl.submit`
    - **Frontend:** `submitStockTransfer(stockTransferId, remarks?)`

??? info "Database impact"
    Updates status to `SUBMITTED`, writes `SUBMIT` history, cancels prior approval runtime, and either inserts a new approval instance/tasks or performs complete stock posting in the same transaction.

!!! abstract "Request contract"
    Optional JSON body with exact field `remarks`.

??? example "Example request"

    ```json
    {
      "remarks": "Transfer checked and submitted"
    }
    ```

!!! tip "Approval path selection"
    The service does not evaluate transfer criteria paths. For the first effective active rule, it selects the path marked `defaultPathFlag=Y`; if none is default, it selects the first configured path.

??? note "Service processing logic"
    1. Requires create permission, loads the transfer, verifies BU access, and accepts only `DRAFT`.
    2. Sets status to `SUBMITTED`, writes history, and cancels prior active transfer approval runtime.
    3. If no effective active approval rule exists, immediately calls posting with supplied remarks or an auto-approval message.
    4. If a rule exists, requires at least one path and step, creates a pending instance, and expands `USER` or active `ROLE` approvers. The transfer remains `SUBMITTED`.
    5. Reloads through `get(...)`; auto-post returns `POSTED`, routed submission returns `SUBMITTED`.

    **Rejects when:** transfer is missing/not draft; a configured rule lacks paths/steps; role has no active users; approver source is unsupported; posting validation fails; or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `StockTransfer`.

## Approval and Posting Integration

Stock Transfer has no dedicated public approve endpoint. The common approval-task service calls internal transfer methods when the final task outcome is reached.

| Approval outcome | Transfer behavior | Inventory impact |
|---|---|---|
| Final approve | `approveAndPost(...)` changes `SUBMITTED` to `POSTED` | Revalidates and moves every line atomically |
| Pushback | `markApprovalOutcome(..., PUSHBACK, ...)` | No stock movement |
| Reject | `markApprovalOutcome(..., REJECTED, ...)` | No stock movement |

### Posting Algorithm

1. Final approval requires the transfer to still be `SUBMITTED`.
2. Each line revalidates item and location activity, source/destination difference, and positive quantity.
3. The exact source balance is locked. Quantity/value decrease at source average cost; source average cost stays unchanged.
4. The exact destination balance is locked, or an empty active balance is inserted and then loaded.
5. Destination quantity/value increase by the transfer amount. Destination average cost becomes `destination value after / destination quantity after`.
6. A negative `TRANSFER_OUT` row and positive `TRANSFER_IN` row are inserted with source type `TRANSFER`, transfer/line IDs, unit cost, and before/after snapshots.
7. Header becomes `POSTED`, posted actor/time are recorded, and `APPROVE_POST` history is inserted.

!!! warning "Current line-valuation persistence"
    Posting calculates `unitCost` and `transferValue` in memory and uses them in both ledger rows, but no mapper statement updates those fields on `scm_stock_transfer_line`. Reloaded transfer lines therefore remain at the zero values inserted during draft creation. The Stock Ledger is currently the reliable source for posted transfer valuation.

!!! info "Transactional approval"
    Common task approval and transfer posting execute in one transaction. A posting failure rolls back the approval-task change, approval-instance completion, balance updates, ledger inserts, and transfer status change.

## Queries

### Get Stock Transfer Detail

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-transfers/{stockTransferId}</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_VIEW` and transfer BU access.

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `StockTransferServiceImpl.get`
    - **Frontend:** `getStockTransfer(stockTransferId)` in My Approvals; transfer page list rows already include lines

??? info "Database impact"
    Reads active transfer header joined to BU and active lines joined to item/UOM and source/destination warehouse, sub-inventory, and locator.

??? note "Service processing logic"
    Requires view permission, loads the active header, validates BU access, and attaches active lines ordered by line number and ID.

    **Rejects when:** transfer is missing or permission/BU access fails. Assigned approval-task ownership does not bypass transfer-view permission.

!!! success "Successful response"
    Data: `StockTransfer`.

### List Stock Transfers

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-transfers</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `StockTransferServiceImpl.getAll`
    - **Frontend:** `getStockTransfers(params?)`; current transfer page uses paging

??? info "Database impact"
    Reads active transfer headers joined to BU and loads active lines for visible rows.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `statusCode`, and `searchText`. Status is trimmed/uppercased. Search matches transfer number or header remarks.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-transfers?businessUnitId=10&statusCode=SUBMITTED&searchText=admissions
    Authorization: Bearer <access-token>
    ```

??? note "Service processing logic"
    Requires view permission, validates optional BU, normalizes filters, queries matching active headers, removes inaccessible BUs in memory when no BU is selected, and attaches lines.

    **Rejects when:** view permission or explicit BU access fails. Status is not validated against reference data.

!!! success "Successful response"
    Data: `List<StockTransfer>`.

### Page Stock Transfers

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-transfers/page</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `StockTransferServiceImpl.getPage`
    - **Frontend:** `getStockTransfersPage(params?)` in `InventoryTransferPage`

??? info "Database impact"
    Counts and pages active transfer headers, then loads active lines for returned visible headers.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `statusCode`, `searchText`, `page`, and `size`. Page defaults to `0`; size defaults to `25` and is capped at `100`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-transfers/page?businessUnitId=10&statusCode=POSTED&page=0&size=25
    Authorization: Bearer <access-token>
    ```

!!! warning "Current no-BU pagination behavior"
    Without `businessUnitId`, SQL count/page runs across all BUs before service-level filtering. The service reports only the filtered current-page size as `totalElements`, so pages may be short and totals do not represent all accessible transfers.

!!! info "Current frontend status vocabulary"
    The pushed transfer page sends `DRAFT`, `SUBMITTED`, `POSTED`, or `REJECTED`. Pushback can also be produced by common approval tasks, although the current filter does not offer `PUSHBACK`.

??? note "Service processing logic"
    Bounds paging, normalizes status/search, counts and fetches one database page, filters inaccessible BU rows after paging when BU is absent, loads lines, and reports filtered page size as total in the no-BU case.

    **Rejects when:** view permission or explicit BU access fails.

!!! success "Successful response"
    Data: `PagedResponse<StockTransfer>`.

## History

### Get Stock Transfer Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-transfers/{stockTransferId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `INVENTORY_TRANSFER_VIEW` and transfer BU access.

??? abstract "Implementation mapping"
    - **Controller:** `history`
    - **Service:** `StockTransferServiceImpl.getStatusHistory`
    - **Frontend:** `getStockTransferStatusHistory(stockTransferId)` in transfer detail

??? info "Database impact"
    Reads parent transfer for access and active `scm_stock_transfer_status_history` rows newest first.

??? note "Service processing logic"
    Requires view permission, loads the transfer, verifies BU access, and returns active history ordered by creation time and history ID descending.

    **Rejects when:** transfer is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `List<StockTransferStatusHistory>`.

## Response Models

??? abstract "StockTransfer"
    | Field group | Exact fields |
    |---|---|
    | Identity and BU | `stockTransferId`, `stockTransferNumber`, `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Document | `transferDate`, `statusCode`, `remarks` |
    | Posting and audit | `postedBy`, `postedAt`, `createdBy`, `createdAt`, `activeFlag` |
    | Children | `lines` |

??? abstract "StockTransferLine"
    `stockTransferLineId`, `stockTransferId`, `lineNumber`, `itemId`, `itemCode`, `itemName`, `uomCode`, `fromWarehouseId`, `fromWarehouseCode`, `fromWarehouseName`, `fromSubInventoryId`, `fromSubInventoryCode`, `fromSubInventoryName`, `fromLocatorId`, `fromLocatorCode`, `fromLocatorName`, `toWarehouseId`, `toWarehouseCode`, `toWarehouseName`, `toSubInventoryId`, `toSubInventoryCode`, `toSubInventoryName`, `toLocatorId`, `toLocatorCode`, `toLocatorName`, `transferQuantity`, `unitCost`, `transferValue`, `remarks`, and `activeFlag`.

??? abstract "StockTransferStatusHistory"
    `stockTransferStatusHistoryId`, `stockTransferId`, `oldStatusCode`, `newStatusCode`, `actionCode`, `remarks`, `createdBy`, and `createdAt`.

## Functional Behavior

=== "No draft update API"

    The controller exposes create and submit but no update/delete endpoint. A draft cannot be corrected through this API family after creation.

=== "Cost conservation"

    Transfer value uses source moving-average cost. The source keeps its average cost; destination value is increased by the same amount and destination average cost is recalculated. Paired ledger values are equal and opposite.

=== "Approval outcomes"

    Final approval posts stock and produces `POSTED`. Pushback and reject only update transfer status/history. A configured rule without a usable path/step is an error; only complete absence of a rule triggers auto-posting.

=== "Ledger visibility"

    Transfer detail does not embed ledger rows. The UI separately calls `/api/scm/inventory/stock-ledger?sourceDocumentTypeCode=TRANSFER&sourceDocumentId=...` when the user has stock/setup view permission.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Six controller routes and raw map contracts | `StockTransferController.java` |
| Draft validation, approval selection, posting, costing, and access | `StockTransferServiceImpl.java` |
| Header/line/history SQL, balance locks, and paired ledger inserts | `StockTransferMapper.java` |
| Approval outcome integration and transactional posting | `ApprovalTaskServiceImpl.java` |
| Exact frontend fields and API calls | `src/types/inventory.ts`, `src/api/scm/inventory.ts` |
| Transfer and approval UI behavior | `InventoryTransferPage.tsx`, `MyApprovalsPage.tsx` |
| Active menu and role permissions | Internal SCM active menu and role evidence |

| Repository | Reviewed baseline |
|---|---|
| `UNIF_SCM_Service` | `origin/main` at `e4cd160` |
| `z7_unif_scm_ui` | `origin/main` at `1576ed6` |

## Documentation Rule

Verify every Stock Transfer change against the pushed controller, service, mapper, common approval integration, frontend payload/status behavior, active menus, and active role permissions. Keep real draft state, posting conditions, balance and ledger effects, persisted response fields, and known implementation discrepancies explicit.
