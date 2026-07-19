# Stock Request APIs

## Permission Notes

Stock Request APIs use `StockRequestController` with base path `/api/scm/inventory/stock-requests`.

| Operation | Primary Permission | Additional Access Rules |
|---|---|---|
| Create, update, or submit | `STOCK_REQUEST_CREATE` | BU and department scope apply. Update/submit also require requester ownership. Response detail normally requires `STOCK_REQUEST_VIEW`. |
| Direct approve | `STOCK_REQUEST_APPROVE` | BU access applies. Response detail requires `STOCK_REQUEST_VIEW` unless the actor is an assigned approver. |
| Fulfill | `STOCK_REQUEST_FULFILL` | BU access applies. Response detail normally also requires `STOCK_REQUEST_VIEW`. |
| List or page requests | `STOCK_REQUEST_VIEW` | Visibility is restricted to own requests and headed departments unless bypass permission applies. |
| Detail and history | `STOCK_REQUEST_VIEW`, or an assigned approval task | BU access always applies. Normal callers must satisfy request visibility; an assigned approver bypasses normal requester/department visibility for that request. |
| Fulfillment page | `STOCK_REQUEST_FULFILL` | Defaults to approved, partially issued, and issued requests. |

Active menu evidence maps `/inventory/stock-requests` to `STOCK_REQUEST_APPROVE`, `STOCK_REQUEST_CREATE`, and `STOCK_REQUEST_VIEW`; `/inventory/stock-request-fulfillment` maps to `STOCK_REQUEST_FULFILL`.

Active role evidence assigns:

- Department User: create and view
- Auditor and Inventory Auditor: view
- Store Manager and Store Operator: fulfill and view
- SCM System Admin: approve, create, fulfill, and view

!!! warning "Command-response access"
    Create, update, submit, direct approve, and fulfill return data by calling `get(...)` inside the transaction. Normal create/fulfill callers therefore need `STOCK_REQUEST_VIEW` as well as the command permission. An assigned approver can pass detail access without `STOCK_REQUEST_VIEW`.

## Lifecycle at a Glance

=== "Request capture"

    The requester creates a `DRAFT` for an assigned department and consumable inventory items. Only the original requester can edit or submit a `DRAFT` or `PUSHBACK` request.

=== "Approval"

    Submit always sets `SUBMITTED`. When a matching approval rule, path, and steps exist, runtime tasks are created. Approval tasks can approve, push back, or reject; no usable route leaves the request in `SUBMITTED`.

=== "Store issue"

    An `APPROVED` or `PARTIALLY_ISSUED` request can be fulfilled from selected stock locations. Each issue locks and reduces stock balance, writes a negative `ISSUE` ledger row, and advances line/header status.

```mermaid
sequenceDiagram
    participant USER as Department User
    participant SR as Stock Request Service
    participant APR as Approval Runtime
    participant STORE as Store User
    participant INV as Stock Balance and Ledger

    USER->>SR: Create DRAFT request
    USER->>SR: Submit request
    SR->>APR: Resolve rule, path, and approvers
    alt Approval tasks exist
        APR-->>SR: APPROVED, PUSHBACK, or REJECTED
    else No usable route
        SR-->>USER: Remains SUBMITTED
    end
    STORE->>SR: Fulfill approved quantities
    SR->>INV: Lock selected balances
    SR->>INV: Reduce quantity/value and insert ISSUE rows
    SR-->>STORE: PARTIALLY_ISSUED or ISSUED
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>10</strong> endpoints</span>
<span><strong>5</strong> GET</span>
<span><strong>4</strong> POST</span>
<span><strong>1</strong> PUT</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-file-document-edit-outline: **Capture and Submit**  
<small>Department request creation and correction</small>
</div>
<a class="api-directory-link" href="#create-stock-request"><span class="api-method" data-method="POST">POST</span><span><strong>Create Stock Request</strong><code>/api/scm/inventory/stock-requests</code></span></a>
<a class="api-directory-link" href="#update-stock-request"><span class="api-method" data-method="PUT">PUT</span><span><strong>Update Stock Request</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}</code></span></a>
<a class="api-directory-link" href="#submit-stock-request"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Stock Request</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}/submit</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-check-decagram-outline: **Approval**  
<small>Direct administrative approval endpoint</small>
</div>
<a class="api-directory-link" href="#approve-stock-request"><span class="api-method" data-method="POST">POST</span><span><strong>Approve Stock Request</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}/approve</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-package-variant-closed-check: **Fulfillment**  
<small>Approved request queue and inventory issue</small>
</div>
<a class="api-directory-link" href="#list-stock-requests-for-fulfillment"><span class="api-method" data-method="GET">GET</span><span><strong>Page Fulfillment Queue</strong><code>/api/scm/inventory/stock-requests/fulfillment/page</code></span></a>
<a class="api-directory-link" href="#fulfill-stock-request"><span class="api-method" data-method="POST">POST</span><span><strong>Fulfill Stock Request</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}/fulfill</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-database-search-outline: **Queries**  
<small>Detail, full list, and paged request views</small>
</div>
<a class="api-directory-link" href="#get-stock-request-by-id"><span class="api-method" data-method="GET">GET</span><span><strong>Get Stock Request</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}</code></span></a>
<a class="api-directory-link" href="#list-stock-requests"><span class="api-method" data-method="GET">GET</span><span><strong>List Stock Requests</strong><code>/api/scm/inventory/stock-requests</code></span></a>
<a class="api-directory-link" href="#page-stock-requests"><span class="api-method" data-method="GET">GET</span><span><strong>Page Stock Requests</strong><code>/api/scm/inventory/stock-requests/page</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-history: **History**  
<small>Request and issue lifecycle audit</small>
</div>
<a class="api-directory-link" href="#get-stock-request-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/inventory/stock-requests/{stockRequestId}/status-history</code></span></a>
</section>

</div>

## Capture and Submit

### Create Stock Request

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-requests</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_CREATE`; response detail normally also requires `STOCK_REQUEST_VIEW`. Requires BU access and assigned department access unless bypass applies.

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `StockRequestServiceImpl.create`
    - **Frontend:** `createStockRequest(payload)` from `StockRequestPage`

??? info "Database impact"
    Reads active BU, department, room, item/UOM, and document-number rule; increments the rule; inserts `scm_stock_request_header`, active request lines, and `CREATE` history.

!!! abstract "Request contract"

    | Field | Type | Validation / Behavior |
    |---|---|---|
    | `businessUnitId` | `number` | Required; BU must be active and accessible |
    | `requestingDepartmentId` | `number` | Required; active under selected BU and within department scope unless bypass applies |
    | `requestingRoomId` | `number` | Optional; active under selected BU and department |
    | `requiredDate` | ISO date string | Optional; cannot be before the server's current date |
    | `purpose` | `string` | Optional; trimmed; blank becomes `null` |
    | `lines` | array | Required and non-empty |

    Each line uses exactly `itemId`, `requestedQuantity`, and `remarks`.

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "requestingDepartmentId": 205,
      "requestingRoomId": 5012,
      "requiredDate": "2026-07-15",
      "purpose": "Stationery for admissions desk",
      "lines": [
        {
          "itemId": 7001,
          "requestedQuantity": 20,
          "remarks": "A4 paper bundles"
        }
      ]
    }
    ```

??? note "Service processing logic"
    1. Requires create permission, validates an active BU and BU access, then validates department/room relationships and department scope.
    2. Defaults request date to today, generates the number from the active `INVENTORY` / `STOCK_REQUEST` rule, records the current username as requester, and creates a `DRAFT` header.
    3. Requires at least one line. Each quantity must be positive; each item must be active, inventory-enabled, non-asset, non-fixed-asset, and owned by the selected BU.
    4. Copies the item's primary UOM, initializes approved/issued quantities to zero, inserts lines and `CREATE` history, then reloads through detail access.

    **Rejects when:** command or response-detail access fails; BU, department, room, item, or numbering rule is invalid; required date is past; lines are missing; quantity is non-positive; or an item is not an eligible consumable inventory item.

!!! success "Successful response"
    HTTP `201`; data: `StockRequest`.

### Update Stock Request

<div class="api-endpoint-route">
  <span class="api-method" data-method="PUT">PUT</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_CREATE`; actor must be the original requester; response detail normally also requires `STOCK_REQUEST_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `update`
    - **Service:** `StockRequestServiceImpl.update`
    - **Frontend:** `updateStockRequest(stockRequestId, payload)`

??? info "Database impact"
    Updates editable header fields, deactivates existing active lines, inserts replacement lines, and inserts `UPDATE` history while preserving status.

!!! abstract "Request contract"
    Path: `stockRequestId`. Body uses the same exact fields as create. The service ignores a changed `businessUnitId` by overwriting it with the existing request BU.

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "requestingDepartmentId": 205,
      "requestingRoomId": 5012,
      "requiredDate": "2026-07-18",
      "purpose": "Corrected stationery requirement",
      "lines": [
        {
          "itemId": 7001,
          "requestedQuantity": 15,
          "remarks": "Reduced after stock review"
        },
        {
          "itemId": 7002,
          "requestedQuantity": 5,
          "remarks": "Added marker packs"
        }
      ]
    }
    ```

??? note "Service processing logic"
    1. Loads the request, requires BU access, `DRAFT` or `PUSHBACK`, and requester ownership.
    2. Retains the existing BU, revalidates required date, department/room, and department scope.
    3. Revalidates every replacement line using create-time item rules, deactivates old lines, and inserts new zero-approved/zero-issued lines with the unchanged header status.
    4. Writes `UPDATE` history and reloads detail.

    **Rejects when:** request is missing, not editable, or owned by another user; scope or response-detail access fails; or header/line validation fails.

!!! success "Successful response"
    Data: `StockRequest`.

### Submit Stock Request

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}/submit</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_CREATE`; actor must be the original requester and within department scope; response detail normally also requires `STOCK_REQUEST_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `StockRequestServiceImpl.submit`
    - **Frontend:** `submitStockRequest(stockRequestId, remarks?)`

??? info "Database impact"
    Updates header submission fields/status, updates active line statuses, inserts `SUBMIT` or `RESUBMIT` history, cancels prior approval runtime, and may insert a new approval instance/tasks.

!!! abstract "Request contract"
    Optional JSON body with exact field `remarks`.

??? example "Example request"

    ```json
    {
      "remarks": "Requirement verified and submitted"
    }
    ```

??? note "Service processing logic"
    1. Requires create permission, BU access, requester ownership, department scope, `DRAFT`/`PUSHBACK`, and at least one active line.
    2. Sets header and lines to `SUBMITTED`, records submitter/time, and writes `SUBMIT` or `RESUBMIT` history.
    3. Cancels prior runtime and selects the first effective active `INVENTORY` / `STOCK_REQUEST` rule for request date.
    4. If criteria find a path with steps, creates tasks for configured user, active role users, or the active requesting department's configured head.
    5. Reloads detail. A missing rule, path, or step simply leaves the request `SUBMITTED` without tasks.

    **Rejects when:** actor is not requester; request is not submittable or has no lines; department head is missing; role has no active users; approver source is unsupported; or permission/scope/response-detail access fails.

!!! success "Successful response"
    Data: `StockRequest`.

## Approval

### Approve Stock Request

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}/approve</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_APPROVE` and BU access. Active role evidence assigns this permission to SCM System Admin.

??? abstract "Implementation mapping"
    - **Controller:** `approve`
    - **Service:** `StockRequestServiceImpl.approve`
    - **Frontend client:** `approveStockRequest(stockRequestId, remarks?)` is exported, but no pushed page invokes it
    - **Normal UI approval:** common `/api/scm/approvals/tasks/{taskId}/approve`

??? info "Database impact"
    Updates header to `APPROVED` with approver/time, sets every active line's approved quantity to requested quantity and status to `APPROVED`, and inserts `APPROVE` history.

!!! abstract "Request contract"
    Optional JSON body with exact field `remarks`.

??? example "Example request"

    ```json
    {
      "remarks": "Approved for issue by store"
    }
    ```

!!! warning "Direct approval and approval runtime"
    This endpoint does not action or complete existing `scm_approval_task` or `scm_approval_instance` rows. When a runtime task exists, use the common approval-task endpoint so task, instance, header, lines, and history remain synchronized.

??? note "Service processing logic"
    Loads the request, requires approve permission and BU access, and accepts only `SUBMITTED`. It sets the header and all active lines to `APPROVED`, copies each requested quantity to approved quantity, writes history, and reloads detail.

    **Rejects when:** request is missing/not submitted, permission or BU access fails, or response detail is not visible. It does not require requester, department-head, or assigned-task identity beyond the explicit permission.

!!! success "Successful response"
    Data: `StockRequest`.

## Fulfillment

### List Stock Requests For Fulfillment

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-requests/fulfillment/page</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_FULFILL`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getFulfillmentPage`
    - **Service:** `StockRequestServiceImpl.getFulfillmentPage`
    - **Frontend:** `getStockRequestFulfillmentPage(params?)` in `StockRequestFulfillmentPage`

??? info "Database impact"
    Counts and pages active request headers in fulfillment statuses, joins BU/department/room, and loads active lines for returned headers.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `departmentId`, `statusCode`, `searchText`, `page`, and `size`. Page defaults to `0`; size defaults to `25` and is capped at `100`. Without status, the exact set is `APPROVED`, `PARTIALLY_ISSUED`, and `ISSUED`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-requests/fulfillment/page?businessUnitId=10&statusCode=APPROVED&page=0&size=25
    Authorization: Bearer <access-token>
    ```

!!! warning "Current no-BU pagination behavior"
    When BU is omitted, SQL count and paging occur before service-level BU filtering, but `totalElements` remains the unfiltered database total. Inaccessible requests can occupy page positions and make content shorter than the reported total.

??? note "Service processing logic"
    Requires fulfill permission, validates optional BU, normalizes optional status, applies the default three-status set when absent, bounds paging, and executes count/page queries. It filters returned content to accessible BUs only after paging and enriches rows with lines.

    **Rejects when:** fulfill permission or explicit BU access fails. Department access and status reference validity are not checked by this method.

!!! success "Successful response"
    Data: `PagedResponse<StockRequest>`.

### Fulfill Stock Request

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}/fulfill</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_FULFILL`; response detail normally also requires `STOCK_REQUEST_VIEW`. Requires request BU access.

??? abstract "Implementation mapping"
    - **Controller:** `fulfill`
    - **Service:** `StockRequestServiceImpl.fulfill`
    - **Frontend:** `fulfillStockRequest(stockRequestId, payload)` from `StockRequestFulfillmentPage`

??? info "Database impact"
    Locks selected active `scm_stock_balance` rows with `FOR UPDATE`; updates quantity, value, last transaction, and audit data; inserts negative `ISSUE` rows into `scm_stock_ledger`; increments line issued quantities/statuses; updates header status; inserts `ISSUE` history.

!!! abstract "Request contract"
    Body fields are exactly `remarks` and `lines`. Each line uses exactly `stockRequestLineId`, `issueQuantity`, `warehouseId`, `subInventoryId`, `locatorId`, and `remarks`.

    The frontend selects a `stockBalanceId` locally, but sends its warehouse/sub-inventory/locator IDs; `stockBalanceId` is not part of the backend request contract.

??? example "Example request"

    ```json
    {
      "remarks": "Issued against approved department request",
      "lines": [
        {
          "stockRequestLineId": 4101,
          "issueQuantity": 12,
          "warehouseId": 3,
          "subInventoryId": 8,
          "locatorId": 21,
          "remarks": "Issued from stationery rack"
        },
        {
          "stockRequestLineId": 4102,
          "issueQuantity": 5,
          "warehouseId": 3,
          "subInventoryId": 8,
          "locatorId": null,
          "remarks": null
        }
      ]
    }
    ```

!!! warning "One row per request line"
    Send each `stockRequestLineId` at most once. The service does not deduplicate request rows, while open approved quantity is calculated from a pre-loop line snapshot. Duplicate positive rows for one line can each pass validation and cumulatively issue more than the approved quantity.

!!! warning "Warehouse scope boundary"
    The service enforces request BU access but does not call warehouse-access checks for the selected source. The balance lookup verifies BU, item, and exact location IDs, not the caller's configured warehouse scope.

??? note "Service processing logic"
    1. Requires fulfill permission, loads the request, verifies BU access, and accepts only `APPROVED` or `PARTIALLY_ISSUED`.
    2. Requires a non-empty line array. Unknown request-line IDs fail; zero/negative issue quantities are skipped, and at least one positive row must remain.
    3. Validates each positive quantity against the line's open approved quantity, then locks the exact active BU/item/location balance.
    4. Rejects insufficient stock. It values the issue at current average cost, reduces quantity/value, preserves average cost, and forces value to zero when quantity becomes zero.
    5. Inserts a negative `ISSUE` / `STOCK_REQUEST` ledger row carrying destination department/room and before/after snapshots, then increments issued quantity and line status.
    6. Sets the header to `ISSUED` only when no active line remains below approved quantity; otherwise `PARTIALLY_ISSUED`. It writes `ISSUE` history and reloads detail.

    **Rejects when:** request is not fulfillable; rows are missing/invalid; no positive issue exists; quantity exceeds open approval or stock; balance is missing; or permission, BU, or response-detail access fails.

!!! success "Successful response"
    Data: `StockRequest`.

## Queries

### Get Stock Request By ID

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}</code>
</div>

!!! success "Access requirement"
    Requires BU access plus either `STOCK_REQUEST_VIEW` with visible-request scope, or an assigned approval task for this request.

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `StockRequestServiceImpl.get`
    - **Frontend:** `getStockRequest(stockRequestId)` API client; selected list rows already contain lines in current pages

??? info "Database impact"
    Reads active request header with BU/department/room and active lines with item/UOM details; checks approval-task assignment for detail access.

!!! tip "Visible-request scope"
    A request is visible when the actor has a bypass permission, is the original requester, or is configured as head of the requesting department in an accessible BU. Bypass permissions are `STOCK_REQUEST_FULFILL`, `INVENTORY_SETUP_MANAGE`, and `SECURITY_ACCESS_MANAGE`.

??? note "Service processing logic"
    Loads the active header, validates BU access, checks normal visibility or assigned-approver exception, then loads active lines and calculated `openQuantity = approvedQuantity - issuedQuantity`.

    **Rejects when:** request is missing, BU access fails, or neither normal visibility nor assigned-task access applies.

!!! success "Successful response"
    Data: `StockRequest`.

### List Stock Requests

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-requests</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_VIEW`. Supplied BU requires BU access; supplied department requires assigned/head scope unless bypass applies.

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `StockRequestServiceImpl.getAll`
    - **Frontend:** `getStockRequests(params?)`; operational screens mainly use paging

??? info "Database impact"
    Reads active headers joined to BU/department/room and loads active lines for visible rows.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `departmentId`, `statusCode`, `requestedBy`, and `searchText`. Search matches request number, purpose, or department name.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-requests?businessUnitId=10&departmentId=205&statusCode=SUBMITTED
    Authorization: Bearer <access-token>
    ```

??? note "Service processing logic"
    Requires view permission, validates optional BU/department filters, normalizes status, trims requester/search, queries active headers, filters inaccessible BUs and invisible requests in memory, and loads lines for survivors.

    **Rejects when:** view permission, explicit BU access, or department scope fails. Status is not validated against reference data.

!!! success "Successful response"
    Data: `List<StockRequest>`.

### Page Stock Requests

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-requests/page</code>
</div>

!!! success "Access requirement"
    Required permission: `STOCK_REQUEST_VIEW`. Optional BU and department filters use the same access rules as the list endpoint.

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `StockRequestServiceImpl.getPage`
    - **Frontend:** `getStockRequestsPage(params?)` in `StockRequestPage` and summary-card queries

??? info "Database impact"
    Counts/pages active headers with requester/department-head visibility embedded in SQL when bypass is absent, then loads active lines.

!!! abstract "Query parameters"
    List filters plus `page` and `size`. Page defaults to `0`; size defaults to `25` and is capped at `100`.

??? example "Example request"

    ```http
    GET /api/scm/inventory/stock-requests/page?businessUnitId=10&statusCode=DRAFT&page=0&size=25
    Authorization: Bearer <access-token>
    ```

!!! warning "Current no-BU pagination behavior"
    SQL enforces requester/head visibility but does not receive accessible BU IDs when BU is omitted. Service-level BU filtering occurs after paging, while `totalElements` remains the SQL count. This is most visible for bypass users and can produce short pages or inflated totals.

??? note "Service processing logic"
    1. Validates optional filters, bounds paging, and determines whether department visibility can be bypassed.
    2. Without bypass, SQL restricts rows to current requester or departments where the actor is configured as head.
    3. Counts and pages matching headers, then filters the returned page by BU access when no BU is supplied.
    4. Loads active lines and returns the original SQL total.

    **Rejects when:** view permission, explicit BU access, or department scope fails.

!!! success "Successful response"
    Data: `PagedResponse<StockRequest>`.

## History

### Get Stock Request Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/inventory/stock-requests/{stockRequestId}/status-history</code>
</div>

!!! success "Access requirement"
    Uses the same BU and detail visibility rules as Get Stock Request, including assigned-approver access.

??? abstract "Implementation mapping"
    - **Controller:** `history`
    - **Service:** `StockRequestServiceImpl.getStatusHistory`
    - **Frontend:** `getStockRequestStatusHistory(stockRequestId)` in request detail

??? info "Database impact"
    Reads parent request for access control and active `scm_stock_request_status_history` rows newest first.

??? note "Service processing logic"
    Loads the header, validates BU and normal/assigned-approver detail access, then returns active history ordered by creation time and history ID descending.

    **Rejects when:** request is missing or BU/detail access fails.

!!! success "Successful response"
    Data: `List<StockRequestStatusHistory>`.

## Response Models

??? abstract "StockRequest"
    | Field group | Exact fields |
    |---|---|
    | Identity and BU | `stockRequestId`, `stockRequestNumber`, `businessUnitId`, `businessUnitCode`, `businessUnitName` |
    | Destination | `requestingDepartmentId`, `requestingDepartmentCode`, `requestingDepartmentName`, `requestingRoomId`, `requestingRoomCode`, `requestingRoomName` |
    | Request | `requestedBy`, `requestDate`, `requiredDate`, `purpose`, `statusCode` |
    | Workflow | `submittedBy`, `submittedAt`, `approvedBy`, `approvedAt` |
    | Audit | `createdBy`, `createdAt`, `updatedBy`, `updatedAt`, `activeFlag` |
    | Children | `lines` |

??? abstract "StockRequestLine"
    `stockRequestLineId`, `stockRequestId`, `lineNumber`, `itemId`, `itemCode`, `itemName`, `uomId`, `uomCode`, `uomName`, `requestedQuantity`, `approvedQuantity`, `issuedQuantity`, `openQuantity`, `remarks`, `statusCode`, and `activeFlag`.

??? abstract "StockRequestStatusHistory"
    `stockRequestStatusHistoryId`, `stockRequestId`, `oldStatusCode`, `newStatusCode`, `actionCode`, `remarks`, `createdBy`, and `createdAt`.

## Functional Behavior

=== "Department scope"

    Create/update/submit require an assigned department unless the actor has fulfill, inventory-setup-manage, or security-access-manage permission. View also includes own requests and departments where the actor is configured as department head.

=== "Approval outcomes"

    Common approval tasks set header and lines to `APPROVED`, `PUSHBACK`, or `REJECTED` and write matching history. Approval copies requested quantity to approved quantity. Pushback/reject update line status without changing quantities.

=== "Inventory issue"

    Issue quantity/value are negative in the stock ledger. Average cost is unchanged by issue. The destination department and optional room come from the request, while source warehouse/sub-inventory/locator come from each fulfillment row.

=== "Frontend behavior"

    Stock Request uses paged list and separate status-card page queries. Fulfillment combines its queue with positive stock balances, presents a confirmation preview, posts source location IDs, invalidates request/balance/ledger caches, and retains a printable last-issue slip client-side.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Ten controller routes and raw map contracts | `StockRequestController.java` |
| Permissions, ownership, visibility, approval setup, validation, and fulfillment | `StockRequestServiceImpl.java` |
| Header/line/history SQL, balance lock, and issue ledger mutation | `StockRequestMapper.java` |
| Task-driven approval outcomes | `ApprovalTaskServiceImpl.java` |
| Exact frontend fields and calls | `src/types/inventory.ts`, `src/api/scm/inventory.ts` |
| Screen behavior | `StockRequestPage.tsx`, `StockRequestFulfillmentPage.tsx` |
| Active menu and role permissions | Internal SCM active menu and role evidence |

| Repository | Reviewed baseline |
|---|---|
| `UNIF_SCM_Service` | `origin/main` at `e4cd160` |
| `z7_unif_scm_ui` | `origin/main` at `1576ed6` |

## Documentation Rule

Verify every Stock Request change against the pushed controller, service, mapper, approval-task integration, frontend payload construction, active menus, and active role permissions. Keep exact request fields, response visibility, state transitions, inventory impact, and rejection conditions with each endpoint.
