# Goods Receipt Note APIs

Goods Receipt Note APIs capture physical receipt against an issued Purchase Order, separate accepted and rejected quantities, update PO receipt progress, and post accepted stock into inventory. The controller exposes **13 endpoints** under `/api/scm/goods-receipts`; receipt capture and inventory posting are intentionally separate transactions.

!!! warning "Transaction boundary"
    Creating a GRN records physical receipt and updates PO progress, but does not change stock. Posting the GRN creates stock balance and ledger effects. Supplier invoice matching, quality disposition, return-to-supplier and payment remain outside this controller.

## Runtime Context

| Concern | Implementation |
|---|---|
| Controller | `GrnController` |
| Service | `GrnServiceImpl` |
| Mapper | `GrnMapper` |
| Base route | `/api/scm/goods-receipts` |
| Numbering context | Module `INVENTORY`, transaction `GOODS_RECEIPT` |
| GRN tables | `scm_grn_header`, `scm_grn_line`, `scm_grn_attachment`, `scm_grn_status_history` |
| Upstream tables | Current-version PO header and active PO lines |
| Inventory tables | `scm_stock_balance`, `scm_stock_ledger` |
| Posting source codes | Transaction `RECEIPT`, source document `GRN` |
| File namespace | `goods-receipts/{grnId}` |
| Posted indicator | Derived from active GRN stock-ledger rows, not from GRN status |

```mermaid
flowchart TB
    Client[SCM UI or API client] --> Controller[GrnController]
    Controller --> Service[GrnServiceImpl]
    Service --> Auth[GRN permission and BU access]
    PO[Issued current PO and receivable lines] --> Service
    Service --> GRN[(GRN header, lines and history)]
    Service --> POStatus[PO receipt progress and history]
    Service --> Location[Default item receipt location]
    Service --> Balance[(Stock balance)]
    Service --> Ledger[(Stock ledger)]
    Service --> Storage[Configured attachment storage]
    GRN --> Invoice[Supplier invoice matching]
```

## Recommended Caller Sequence

1. List issued or partially received current-version POs.
2. Fetch receivable lines immediately before constructing the receipt.
3. Submit each PO line at most once with received, accepted and rejected quantities.
4. Inspect the returned PO progress through PO APIs; GRN creation does not post inventory.
5. Upload delivery challan, inspection or other support while the GRN is unposted.
6. Request inventory-posting preview and resolve every warning.
7. Post the GRN once; accepted quantities are sent to the configured default receipt locations.
8. Verify `inventoryPostedFlag=Y`, stock ledger entries and stock-on-hand balances.
9. Use the posted GRN in downstream supplier-invoice matching.

## Goods Receipt Note Permission Notes

Goods Receipt Note APIs use `GrnController` with base path `/api/scm/goods-receipts`.

| Operation | Backend Permission | Additional Scope / UI Behavior |
|---|---|---|
| Create GRN | `GRN_CREATE`; response reload also requires `GRN_VIEW` | Requires BU access to the parent PO. UI shows New GRN only with `GRN_CREATE`. |
| Fetch receivable PO lines | `GRN_CREATE` | Parent PO must be current, active and either `ISSUED` or `PARTIALLY_RECEIVED`. |
| Post GRN to inventory | `GRN_CREATE`; response reload also requires `GRN_VIEW` | Only active `RECEIVED` GRNs can be posted; UI enables the button only when preview checks pass. |
| Upload/delete GRN attachments | `GRN_CREATE` | Allowed only while GRN is active, `RECEIVED`, and not yet inventory-posted. |
| View/list/summary/history/preview/download | `GRN_VIEW` | Requires BU access to the GRN or supplied BU filter. |

!!! warning "HTTP status and response envelope"
    Create places `201` in `ApiResponse.status`, but the controller does not declare `(HttpStatus.CREATED)` and does not return `ResponseEntity`. The current HTTP response status is therefore `200 OK`. Clients should distinguish the HTTP status from the envelope status.

Active menu evidence for `/inventory/goods-receipts` maps the page to `GRN_CREATE` and `GRN_VIEW`. Active role evidence shows Store Manager, Store Operator and SCM System Admin can create/post GRNs; finance, audit, invoice and inventory-auditor roles generally hold `GRN_VIEW` only.

## Lifecycle at a Glance

=== "Physical receipt"

    Creation records quantities received, accepted and rejected against receivable PO lines. The GRN starts and remains in `RECEIVED`; inventory is not changed during capture.

=== "Purchase-order progress"

    After GRN creation, the parent PO becomes `PARTIALLY_RECEIVED` unless every active PO line is fully received, in which case it becomes `FULLY_RECEIVED`.

=== "Inventory posting"

    Posting processes accepted quantities only. It updates stock balances using weighted-average cost, creates GRN receipt ledger rows, and records `POST_INVENTORY` history. The derived `inventoryPostedFlag` becomes `Y`.

```mermaid
sequenceDiagram
    participant UI as SCM UI
    participant GRN as GRN Service
    participant PO as Purchase Order
    participant INV as Inventory

    UI->>GRN: Create goods receipt
    GRN->>PO: Validate current receivable PO
    GRN->>GRN: Store RECEIVED header and lines
    GRN->>PO: Update receipt progress status
    UI->>GRN: Request posting preview
    GRN-->>UI: Locations, unit costs and warnings
    UI->>GRN: Post accepted quantities
    GRN->>INV: Update or insert stock balances
    GRN->>INV: Insert GRN receipt ledger rows
    GRN-->>UI: RECEIVED with inventoryPostedFlag Y
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>13</strong> endpoints</span>
<span><strong>9</strong> GET</span>
<span><strong>3</strong> POST</span>
<span><strong>1</strong> DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-package-variant-closed-check: **Receipt Capture**  
<small>PO eligibility and physical receipt</small>

</div>

<a class="api-directory-link" href="#get-receivable-po-lines"><span class="api-method" data-method="GET">GET</span><span><strong>Get Receivable PO Lines</strong><code>/api/scm/goods-receipts/purchase-orders/{poId}/receivable-lines</code></span></a>
<a class="api-directory-link" href="#create-goods-receipt"><span class="api-method" data-method="POST">POST</span><span><strong>Create Goods Receipt</strong><code>/api/scm/goods-receipts</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-warehouse: **Inventory Posting**  
<small>Readiness checks and stock mutation</small>

</div>

<a class="api-directory-link" href="#get-inventory-posting-preview"><span class="api-method" data-method="GET">GET</span><span><strong>Get Posting Preview</strong><code>/api/scm/goods-receipts/{grnId}/inventory-posting-preview</code></span></a>
<a class="api-directory-link" href="#post-grn-to-inventory"><span class="api-method" data-method="POST">POST</span><span><strong>Post GRN to Inventory</strong><code>/api/scm/goods-receipts/{grnId}/post-inventory</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-database-search-outline: **Queries and Dashboard**  
<small>Detail, lists, pages and summary</small>

</div>

<a class="api-directory-link" href="#get-goods-receipt-by-id"><span class="api-method" data-method="GET">GET</span><span><strong>Get Goods Receipt</strong><code>/api/scm/goods-receipts/{grnId}</code></span></a>
<a class="api-directory-link" href="#list-goods-receipts"><span class="api-method" data-method="GET">GET</span><span><strong>List Goods Receipts</strong><code>/api/scm/goods-receipts</code></span></a>
<a class="api-directory-link" href="#list-goods-receipts-page"><span class="api-method" data-method="GET">GET</span><span><strong>Page Goods Receipts</strong><code>/api/scm/goods-receipts/page</code></span></a>
<a class="api-directory-link" href="#get-goods-receipt-summary"><span class="api-method" data-method="GET">GET</span><span><strong>Get GRN Summary</strong><code>/api/scm/goods-receipts/summary</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-paperclip: **Attachments**  
<small>Metadata, upload and file access</small>

</div>

<a class="api-directory-link" href="#get-grn-attachments"><span class="api-method" data-method="GET">GET</span><span><strong>Get Attachments</strong><code>/api/scm/goods-receipts/{grnId}/attachments</code></span></a>
<a class="api-directory-link" href="#upload-grn-attachment"><span class="api-method" data-method="POST">POST</span><span><strong>Upload Attachment</strong><code>/api/scm/goods-receipts/{grnId}/attachments</code></span></a>
<a class="api-directory-link" href="#download-grn-attachment"><span class="api-method" data-method="GET">GET</span><span><strong>Download Attachment</strong><code>/api/scm/goods-receipts/attachments/{attachmentId}/download</code></span></a>
<a class="api-directory-link" href="#delete-grn-attachment"><span class="api-method" data-method="DELETE">DELETE</span><span><strong>Delete Attachment</strong><code>/api/scm/goods-receipts/attachments/{attachmentId}</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-history: **History**  
<small>Receipt and posting audit trail</small>

</div>

<a class="api-directory-link" href="#get-grn-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/goods-receipts/{grnId}/status-history</code></span></a>

</section>

</div>

## Receipt and Posting

### Create Goods Receipt

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/goods-receipts</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_CREATE`; response reload also requires `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `GrnServiceImpl.create`
    - **Frontend:** `createGoodsReceipt(payload)` from `GoodsReceiptPage`

??? info "Database impact"
    Reads parent PO and receivable PO lines; reads/increments `scm_document_number_rule`; inserts `scm_grn_header`, `scm_grn_line`, `scm_grn_status_history`; updates parent `scm_po_header.status_code` to `PARTIALLY_RECEIVED` or `FULLY_RECEIVED`; inserts PO status history action `RECEIVE`

!!! abstract "Request contract"
    Body: `CreateGrnRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `poId` | `Long` | Required; PO must be current, active and status `ISSUED` or `PARTIALLY_RECEIVED` |
| `grnDate` | `LocalDate` | Optional; defaults to current date |
| `remarks` | `String` | Optional, max 1000 |
| `lines` | `List<CreateGrnLineRequest>` | Required non-empty list |

Line request fields:

| Field | Type | Validation / Behavior |
|---|---|---|
| `poLineId` | `Long` | Required; line must belong to selected PO and still have pending quantity |
| `receivedQuantity` | `BigDecimal` | Required, minimum `0.0001`; cannot exceed pending quantity |
| `acceptedQuantity` | `BigDecimal` | Required, minimum `0.0000` |
| `rejectedQuantity` | `BigDecimal` | Required, minimum `0.0000` |
| `rejectionReason` | `String` | Optional, max 500 |
| `remarks` | `String` | Optional, max 500 |

!!! tip "Workflow behavior"
    Accepted plus rejected quantity must exactly equal received quantity. Create always stores GRN status as `RECEIVED` and records the current user as `receivedBy`. Inventory is not updated by this endpoint.

??? example "Example request"

    ```json
    {
      "poId": 9001,
      "grnDate": "2026-07-08",
      "remarks": "Received against delivery challan DC-1045",
      "lines": [
        {
          "poLineId": 7001,
          "receivedQuantity": 10,
          "acceptedQuantity": 9,
          "rejectedQuantity": 1,
          "rejectionReason": "One unit damaged in transit",
          "remarks": "Accepted after physical verification"
        }
      ]
    }
    ```


??? note "Service processing logic"

    1. Requires `GRN_CREATE`, loads the parent PO, and accepts it only when it is active, current-version, and `ISSUED` or `PARTIALLY_RECEIVED`; BU access is then enforced.
    2. Defaults `grnDate` to today and loads receivable PO lines with their ordered, previously received and pending quantities.
    3. Generates the GRN number from the active `INVENTORY` / `GOODS_RECEIPT` numbering rule and creates an active `RECEIVED` header with the PO business unit, supplier and current user as receiver.
    4. For each submitted line, verifies that the PO line is receivable and belongs to the selected PO. Received quantity must be positive, accepted plus rejected must equal received, and received cannot exceed pending.
    5. Inserts the header and lines, writes `CREATE` status history, and recalculates PO receipt progress. The PO becomes `FULLY_RECEIVED` only when every active line is fully received; otherwise it becomes `PARTIALLY_RECEIVED`.
    6. Reloads through `get(...)`, which also requires `GRN_VIEW` and BU access. No stock balance or ledger mutation occurs during creation.

    **Rejects when:** command or response-view permission fails; the PO is missing, inactive, non-current or not receivable; no pending lines exist; quantities are inconsistent or excessive; a submitted line is not receivable; or no active GRN numbering rule exists.

!!! success "Successful response"
    Data: `GrnResponse`.

### Post GRN To Inventory

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/goods-receipts/{grnId}/post-inventory</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_CREATE`; response reload also requires `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `postToInventory`
    - **Service:** `GrnServiceImpl.postToInventory`
    - **Frontend:** `postGoodsReceiptToInventory(grnId)` after `getGoodsReceiptInventoryPostingPreview(grnId)` passes

??? info "Database impact"
    Reads GRN lines, PO line unit cost, default receipt item locations and stock balance; inserts or updates `scm_stock_balance`; inserts `scm_stock_ledger` rows with source `GRN`; inserts `scm_grn_status_history` action `POST_INVENTORY`

!!! abstract "Path parameters"
    `grnId`.

!!! tip "Workflow behavior"
    GRN must be active, status `RECEIVED`, have at least one accepted quantity line, and must not already have active stock ledger rows. Every accepted line must have exactly one active default receipt location in a receivable sub-inventory. Posting creates receipt ledger rows and recalculates weighted average stock cost.

!!! abstract "Request contract"
    Body: none.


??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      "https://<host>/api/scm/goods-receipts/1001/post-inventory"
    ```

??? note "Service processing logic"

    1. Requires `GRN_CREATE`, loads the GRN, and verifies BU access.
    2. Requires an active `RECEIVED` GRN with no existing active GRN stock-ledger rows and at least one active line.
    3. Skips lines whose accepted quantity is zero. For each accepted line, verifies that the line has not already been posted and resolves exactly one active default receipt location.
    4. Reads PO line unit price as receipt unit cost, calculates transaction value, and locks/loads the matching stock balance.
    5. Calculates quantity after and stock value after, then derives weighted average cost as `stockValueAfter / quantityAfter`; quantities and values use scale 4 and unit/average costs use scale 6.
    6. Inserts a new stock balance or updates the existing one, then inserts a GRN receipt ledger row containing before/after quantity, cost and value.
    7. Requires at least one posted line, writes `POST_INVENTORY` history while keeping GRN status `RECEIVED`, and reloads through `get(...)`, which also requires `GRN_VIEW`.

    **Rejects when:** the GRN is inactive, not received or already posted; no accepted quantity exists; a line was already posted; a default receipt location is missing or duplicated; or command, response-view or BU access fails.

!!! success "Successful response"
    Data: `GrnResponse`.

## Queries and Dashboard

### Get Goods Receipt By ID

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/{grnId}</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `GrnServiceImpl.get`
    - **Frontend:** selected row detail view in `GoodsReceiptPage`

??? info "Database impact"
    Reads `scm_grn_header`, `scm_business_unit`, `scm_po_header`, `scm_supplier`, active `scm_grn_line`, `scm_item_master`, `scm_uom`; checks `scm_stock_ledger` to derive `inventoryPostedFlag`

!!! warning "Data visibility"
    Requires BU access to the GRN.


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, loads the GRN header, and verifies access to its business unit.
    2. Loads active GRN lines and maps header and line fields.
    3. Derives `inventoryPostedFlag` as `Y` when any active stock-ledger row exists for the GRN; otherwise it returns `N`.

    **Rejects when:** the GRN does not exist or BU access is denied.

!!! success "Successful response"
    Data: `GrnResponse`.

### List Goods Receipts

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `GrnServiceImpl.getAll`
    - **Frontend:** `getGoodsReceipts(params?)`; current page mainly uses paged endpoint

??? info "Database impact"
    Reads active `scm_grn_header`; joins BU, PO and supplier; loads active lines for returned headers

!!! abstract "Query parameters"
    Optional `businessUnitId`, `poId`, `supplierId`, `statusCode`, `searchText`. Supplied BU requires BU access; otherwise service filters by accessible BUs. Search matches GRN number, PO number or supplier name.


??? note "Service processing logic"

    1. Requires `GRN_VIEW` and validates access when a business-unit filter is supplied.
    2. Normalizes status to uppercase, trims search text, and queries active headers by optional BU, PO, supplier, status and search filters.
    3. When no BU filter is supplied, removes rows outside the current user BU scope.
    4. Loads active lines and derives `inventoryPostedFlag` for each visible GRN.

    **Rejects when:** view permission is missing or the selected BU is inaccessible. The service does not validate the supplied status against reference data before querying.

!!! success "Successful response"
    Data: `List<GrnResponse>`.

### List Goods Receipts Page

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/page</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `GrnServiceImpl.getPage`
    - **Frontend:** `getGoodsReceiptsPage(params?)` in `GoodsReceiptPage`

??? info "Database impact"
    Counts and reads active `scm_grn_header`; optionally filters posted/unposted using active `scm_stock_ledger`; loads active lines for returned headers

!!! abstract "Query parameters"
    Optional `businessUnitId`, `poId`, `supplierId`, `statusCode`, `inventoryPostedFlag`, `searchText`, `page`, `size`. `inventoryPostedFlag` must be `Y` or `N` when supplied. Page defaults to `0`; size defaults to `25` and is capped at `100`.

!!! warning "Current pagination behavior"
    When no business unit is supplied, database pagination happens before BU-access filtering. The response total is then set to the filtered current-page size, not the complete accessible result count.


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, validates an optional BU, normalizes status and `inventoryPostedFlag`, and trims search text.
    2. Accepts only `Y` or `N` for `inventoryPostedFlag`. Page defaults to `0`; size defaults to `25` and is capped at `100`.
    3. Runs database count and page queries using BU, PO, supplier, status, posted flag and search filters.
    4. When no BU is supplied, filters inaccessible rows after database pagination and reports the filtered page content size as total; this may produce a short page and does not represent the full accessible result count.
    5. Loads active lines and derives the posted flag for each returned GRN.

    **Rejects when:** view permission or BU access fails, or the inventory-posted filter is not `Y` or `N`.

!!! success "Successful response"
    Data: `PagedResponse<GrnResponse>`.

### Get Goods Receipt Summary

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/summary</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getSummary`
    - **Service:** `GrnServiceImpl.getSummary`
    - **Frontend:** `getGoodsReceiptSummary(params?)` for GRN dashboard cards

??? info "Database impact"
    Reads receivable current POs, today's received GRNs, pending inventory-post GRNs, rejected GRN lines and active stock ledger state

!!! abstract "Query parameters"
    Optional `businessUnitId`, `searchText`. Supplied BU requires BU access; otherwise service sums only accessible BU rows.


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, validates an optional BU filter, and trims search text.
    2. Reads grouped PO receipt-status counts and separates `ISSUED`, `PARTIALLY_RECEIVED` and `FULLY_RECEIVED` totals.
    3. Reads received-today, pending-inventory-post and rejected-line summary rows.
    4. When no BU is selected, includes only rows from business units accessible to the current user.
    5. Returns the six dashboard counters in `GrnSummaryResponse`.

    **Rejects when:** view permission is missing or the selected BU is inaccessible.

!!! success "Successful response"
    Data: `GrnSummaryResponse` with `readyToReceivePoCount`, `partiallyReceivedPoCount`, `fullyReceivedPoCount`, `receivedTodayCount`, `pendingInventoryPostCount`, `rejectedLineCount`.

### Get Receivable PO Lines

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/purchase-orders/{poId}/receivable-lines</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `getReceivablePoLines`
    - **Service:** `GrnServiceImpl.getReceivablePoLines`
    - **Frontend:** `getReceivablePoLines(poId)` when a PO is selected in the create drawer

??? info "Database impact"
    Reads active PO lines and non-cancelled GRN lines to calculate previously received and pending quantity

!!! abstract "Path parameters"
    `poId`.

!!! tip "Workflow behavior"
    Parent PO must be current, active and status `ISSUED` or `PARTIALLY_RECEIVED`. Only lines with pending quantity greater than zero are returned.


??? note "Service processing logic"

    1. Requires `GRN_CREATE`, loads the parent PO, and verifies that it is active, current and `ISSUED` or `PARTIALLY_RECEIVED`.
    2. Verifies access to the PO business unit.
    3. Reads active PO lines and subtracts non-cancelled received quantities to derive previously received and pending values.
    4. Returns only lines that still have positive pending quantity.

    **Rejects when:** the PO is missing, inactive, non-current, not in a receivable status, or outside the caller BU scope.

!!! success "Successful response"
    Data: `List<GrnLineResponse>`.

### Get Inventory Posting Preview

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/{grnId}/inventory-posting-preview</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getInventoryPostingPreview`
    - **Service:** `GrnServiceImpl.getInventoryPostingPreview`
    - **Frontend:** `getGoodsReceiptInventoryPostingPreview(grnId)` before enabling post to inventory

??? info "Database impact"
    Reads GRN header/lines, PO line unit cost, active default receipt item locations, and active `scm_stock_ledger` existence


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, loads the GRN, and verifies BU access.
    2. Adds warnings when the GRN is inactive, not `RECEIVED`, or already has active stock-ledger rows.
    3. Loads accepted-quantity preview lines with PO unit cost and default receipt-location counts; an empty result adds a no-accepted-quantity warning.
    4. For every preview line, adds a warning when no default receipt location exists or when more than one default exists.
    5. Returns `readyToPost=true` only when the warnings list is empty; validation findings are returned as data rather than thrown.

    **Rejects when:** the GRN is missing or permission/BU access fails. Posting-readiness problems are returned in `warnings`.

!!! success "Successful response"
    Data: `GrnInventoryPostingPreviewResponse` with `readyToPost`, `warnings` and posting preview lines. Warnings are returned when the GRN is inactive, not `RECEIVED`, already posted, has no accepted quantity, has no default receipt location, or has multiple default receipt locations for an item.

## Attachments

### Get GRN Attachments

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/{grnId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getAttachments`
    - **Service:** `GrnServiceImpl.getAttachments`
    - **Frontend:** `getGoodsReceiptAttachments(grnId)`

??? info "Database impact"
    Reads parent GRN and active `scm_grn_attachment` rows


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, loads the parent GRN, and verifies BU access.
    2. Returns active attachment metadata ordered newest first.

    **Rejects when:** the GRN does not exist or BU access is denied.

!!! success "Successful response"
    Data: `List<GrnAttachmentResponse>`.

### Upload GRN Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/goods-receipts/{grnId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `uploadAttachment`
    - **Service:** `GrnServiceImpl.uploadAttachment`
    - **Frontend:** `uploadGoodsReceiptAttachment(grnId, file, description?)`

??? info "Database impact"
    Stores file under `goods-receipts/{grnId}` using `FileStorageService`; inserts `scm_grn_attachment`

!!! abstract "Request contract"
    Body: `multipart/form-data` with part `file` and optional request parameter `description`.


??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      -F "file=@delivery-challan.pdf" \
      -F "description=Supplier delivery challan" \
      "https://<host>/api/scm/goods-receipts/1001/attachments"
    ```

!!! tip "Workflow behavior"
    Attachments can be changed only for active `RECEIVED` GRNs before inventory posting.


??? note "Service processing logic"

    1. Requires `GRN_CREATE`, loads the GRN, and verifies BU access.
    2. Allows attachment changes only while the GRN is active, status `RECEIVED`, and has no active inventory-posting ledger rows.
    3. Stores the file under `goods-receipts/{grnId}` through `FileStorageService`.
    4. Inserts attachment metadata with object key, MIME type, size, trimmed description and audit values.
    5. Reloads attachments ordered newest first and returns the first row.

    **Rejects when:** the GRN is inactive, not received, already posted, inaccessible, or file storage fails.

!!! success "Successful response"
    Data: `GrnAttachmentResponse`.

### Download GRN Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/attachments/{attachmentId}/download</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `downloadAttachment`
    - **Service:** `GrnServiceImpl.getAttachment`
    - **Frontend:** `getGoodsReceiptAttachmentDownloadUrl(attachmentId)` for preview/download

??? info "Database impact"
    Reads `scm_grn_attachment` and parent GRN; loads binary file from configured storage


??? note "Service processing logic"

    1. Requires `GRN_VIEW` and loads attachment metadata by identifier.
    2. Treats missing or inactive attachment metadata as not found.
    3. Loads the parent GRN and verifies BU access.
    4. Loads the stored object by object key and returns it with persisted filename and MIME type.

    **Rejects when:** the attachment or parent GRN is missing, the attachment is inactive, or BU access is denied.

!!! success "Successful response"
    Body: binary `Resource` with attachment `Content-Disposition` and stored MIME type.

### Delete GRN Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="DELETE">DELETE</span>
  <code>/api/scm/goods-receipts/attachments/{attachmentId}</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `deleteAttachment`
    - **Service:** `GrnServiceImpl.deleteAttachment`
    - **Frontend:** `deleteGoodsReceiptAttachment(attachmentId)`

??? info "Database impact"
    Marks `scm_grn_attachment.active_flag=N`; deletes file from configured storage

!!! tip "Workflow behavior"
    Delete is allowed only for active `RECEIVED` GRNs before inventory posting.


??? note "Service processing logic"

    1. Requires `GRN_CREATE` and loads active attachment metadata.
    2. Loads the parent GRN, verifies BU access, and applies the same editable checks used by upload.
    3. Reads the object key, marks attachment metadata inactive, and deletes the stored file.

    **Rejects when:** the attachment is missing/inactive; the GRN is inactive, not `RECEIVED` or already posted; or BU access fails.

!!! success "Successful response"
    Data: `null`.

## History

### Get GRN Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/goods-receipts/{grnId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `GRN_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getStatusHistory`
    - **Service:** `GrnServiceImpl.getStatusHistory`
    - **Frontend:** `getGoodsReceiptStatusHistory(grnId)`

??? info "Database impact"
    Reads parent GRN and active `scm_grn_status_history` rows


??? note "Service processing logic"

    1. Requires `GRN_VIEW`, loads the parent GRN, and verifies BU access.
    2. Returns active history rows in reverse chronological order, including `CREATE` and `POST_INVENTORY` actions.

    **Rejects when:** the GRN does not exist or BU access is denied.

!!! success "Successful response"
    Data: `List<GrnStatusHistoryResponse>`.

## Response Model

??? example "GrnResponse field reference"

    | Field | Type | Notes |
    |---|---|---|
    | `grnId`, `grnNumber` | `Long`, `String` | Primary key and generated GRN number |
    | `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Owning business unit inherited from PO |
    | `poId`, `poNumber` | `Long`, `String` | Parent purchase order |
    | `supplierId`, `supplierCode`, `supplierName` | `Long`, `String`, `String` | Supplier inherited from PO |
    | `grnDate`, `receivedBy`, `statusCode` | `LocalDate`, `String`, `String` | Receipt date, receiving user and workflow status |
    | `inventoryPostedFlag` | `String` | Derived as `Y` when active stock ledger rows exist for the GRN, otherwise `N` |
    | `remarks`, `activeFlag` | `String`, `String` | Header remarks and logical active flag |
    | `lines` | `List<GrnLineResponse>` | Active GRN lines |
    
    Line response fields: `grnLineId`, `grnId`, `grnLineNumber`, `poLineId`, `itemId`, `itemCode`, `itemName`, `uomId`, `uomCode`, `orderedQuantity`, `previouslyReceivedQuantity`, `pendingQuantity`, `receivedQuantity`, `acceptedQuantity`, `rejectedQuantity`, `rejectionReason`, `remarks`, `activeFlag`.
    
## Goods Receipt Note Functional Behavior

=== "Receipt capture"

    - **Number generation:** Uses the active `INVENTORY` / `GOODS_RECEIPT` rule and composes its configured prefix, year, month and sequence.
    - **Physical receipt:** Stores accepted and rejected quantities as `RECEIVED`; stock is not changed during creation.
    - **Quantity integrity:** Accepted plus rejected must equal received, and received cannot exceed the PO line pending quantity.
    - **PO progress:** The parent PO moves to `PARTIALLY_RECEIVED` or `FULLY_RECEIVED` according to all active PO-line receipt totals.

=== "Inventory posting"

    - **Accepted quantity only:** Rejected quantity never enters stock.
    - **Receipt location:** Exactly one active default receipt location is required for each accepted item.
    - **Stock valuation:** Posting adds PO unit-cost value and recalculates weighted average cost from resulting stock value and quantity.
    - **Audit:** Stock ledger rows retain before/after quantity, average cost and stock value; GRN history records `POST_INVENTORY`.

=== "Visibility and documents"

    - **BU scope:** Detail, lists, summaries and posting operations enforce business-unit access.
    - **Posted flag:** `inventoryPostedFlag` is derived from active GRN stock-ledger rows rather than GRN status.
    - **Attachments:** Files are external; attachment metadata stores object keys and becomes immutable after posting.
    - **Dashboard:** Summary counts receivable POs, today receipts, pending posting and rejected lines with BU-aware aggregation.

## Status And Effect Ownership

| Event | Owning service | GRN effect | PO effect | Inventory effect |
|---|---|---|---|---|
| Create GRN | GRN | Creates active `RECEIVED` header and lines | Becomes `PARTIALLY_RECEIVED` or `FULLY_RECEIVED` | None |
| Upload/delete attachment | GRN | Metadata and external file change while unposted | None | None |
| Post inventory | GRN | Status remains `RECEIVED`; `POST_INVENTORY` history added | None | Accepted quantities update balances and create ledgers |
| Read posted state | GRN | `inventoryPostedFlag=Y` when any active GRN ledger exists | None | Read-only derivation |
| Supplier invoice matching | Payables | No GRN status change in this controller | None | None |

!!! note "No GRN correction or cancellation API"
    This controller has no update, cancel, deactivate, reverse-posting or delete endpoint. Once created, receipt quantities are immutable through this API. Once posted, stock effects cannot be reversed here. Operational correction therefore requires a separately controlled adjustment or future reversal workflow.

## Receipt Quantity Contract

```text
receivedQuantity > 0
acceptedQuantity >= 0
rejectedQuantity >= 0
acceptedQuantity + rejectedQuantity = receivedQuantity
receivedQuantity <= current PO-line pending quantity

previouslyReceived = sum(receivedQuantity from active, non-cancelled GRNs)
pendingQuantity = orderedQuantity - previouslyReceived
```

- PO progress is based on **received quantity**, not accepted quantity. Rejected units consume PO pending quantity and can contribute to `FULLY_RECEIVED`.
- Rejected quantity never enters inventory during posting.
- `rejectionReason` remains optional even when rejected quantity is positive.
- `grnDate` defaults to today but is not validated against PO date, current date or another accounting period.
- A receipt may contain only rejected quantity. It can be created, but inventory posting then fails because no accepted quantity exists.
- The service copies item, UOM and ordered quantity from the selected PO line; clients cannot override them.
- Receipt quantities use the submitted decimal values directly during capture; posting normalizes inventory quantities to scale 4.

!!! danger "Duplicate line and concurrent receipt risk"
    The service does not reject the same `poLineId` appearing more than once in one request, and `scm_grn_line` has no unique constraint on `(grn_id, po_line_id)`. Each duplicate is checked independently against the same pending quantity, so their sum can exceed pending quantity. Concurrent GRN creation for the same PO line has a similar read-before-write race. Clients must de-duplicate lines and serialize receipt capture per PO until backend locking and aggregate validation are added.

## PO Progress Semantics

After every GRN creation, the service counts all active PO lines and identifies lines whose cumulative active, non-cancelled **received** quantity is at least ordered quantity.

- If every active PO line is fully received, PO becomes `FULLY_RECEIVED`.
- Otherwise PO becomes `PARTIALLY_RECEIVED`, even when only one line was submitted.
- The GRN service writes PO status-history action `RECEIVE` only when PO status actually changes.
- PO progress is updated during receipt capture, before inventory posting. A PO can therefore be fully received while one or more GRNs remain unposted.

## Posting Readiness And Location Resolution

```mermaid
flowchart TB
    Preview[Request posting preview] --> Active{GRN active and RECEIVED?}
    Active -->|no| Warn[readyToPost false with warnings]
    Active -->|yes| Posted{Any active GRN ledger?}
    Posted -->|yes| Warn
    Posted -->|no| Accepted{Accepted lines exist?}
    Accepted -->|no| Warn
    Accepted -->|yes| Location{Exactly one default receipt location per item?}
    Location -->|no| Warn
    Location -->|yes| Ready[readyToPost true]
    Ready --> Post[Post inventory command revalidates all conditions]
```

A valid default location requires:

- active item-location row with `default_receipt_flag=Y` and status `ACTIVE`;
- item belonging to the GRN business unit;
- active warehouse;
- active sub-inventory with `receivable_flag=Y`;
- optional locator that is active when present.

Exactly one matching location is required for every accepted item. The posting request has no warehouse, sub-inventory or locator override. The preview exposes the resolved location and count, but it does not reserve that configuration; posting re-queries it and can fail if setup changes after preview.

## Inventory Valuation Contract

For each accepted line, receipt cost is the persisted PO-line `unit_price`. PO tax, header charges, discounts and landed-cost allocation are not included.

```text
transactionValue = acceptedQuantity * poLineUnitPrice
quantityAfter = quantityBefore + acceptedQuantity
stockValueAfter = stockValueBefore + transactionValue
averageCostAfter = stockValueAfter / quantityAfter
```

| Stored measure | Scale and rounding |
|---|---|
| Quantity before/change/after | Scale 4, `HALF_UP` |
| Transaction and stock value | Scale 4, `HALF_UP` |
| Unit and average cost | Scale 6, `HALF_UP` |

The stock ledger stores transaction number, item and location, quantity/value change, and before/after quantity, average cost and stock value. Department and room are null for GRN receipts. Existing stock balance is selected `FOR UPDATE` before recalculation.

!!! warning "Cost boundary"
    Weighted average uses the existing stored stock value plus PO base unit price. It is not a tax-inclusive or landed-cost valuation. Any later freight, tax or invoice variance capitalization requires a separate valuation design and is outside the current scope.

## Posting Idempotency And Concurrency

The service checks for an active GRN ledger before posting and checks each accepted line again. In a normal serial request, a second post returns `409 Conflict`. All balance and ledger mutations run in one database transaction, so a failure on any accepted line rolls back the whole posting.

However, there is no unique stock-ledger constraint for `(source_document_type_code, source_document_line_id)` and no explicit GRN row lock. Two concurrent post requests can both pass the pre-check. Existing balance rows are locked, but creation of a new balance relies on the stock-balance unique key; nullable locator keys also need careful database testing because MySQL permits multiple nulls in unique indexes. Clients must disable repeated posting and serialize the command per GRN.

## Response And Derived-Field Semantics

- `inventoryPostedFlag` is derived each time from active stock ledger rows. GRN status remains `RECEIVED` before and after posting.
- `previouslyReceivedQuantity` and `pendingQuantity` are populated by the receivable-PO-lines query. Normal saved-GRN detail lines are loaded from `scm_grn_line` and may return those two derived fields as null.
- Posting preview contains accepted lines only. Rejected-only lines do not appear.
- `readyToPost` means the current preview has no warnings; it is not a transactional guarantee.
- Status history is reverse chronological and currently contains `CREATE` and `POST_INVENTORY`.

## Authorization And Query Semantics

| Operation | Permission and scope |
|---|---|
| Create, receivable lines, post, attachment upload/delete | `GRN_CREATE` plus owning PO/GRN BU access |
| Detail, list, page, summary, preview, attachment read/download and history | `GRN_VIEW` plus BU access |
| Create and post response reload | Command permission plus `GRN_VIEW` |

List search matches GRN number, PO number and supplier name. Summary search also matches supplier code and source PR number for PO-status metrics. The service normalizes a status filter but does **not** validate it against active `GRN_STATUS` reference values.

Pagination defaults page to `0`, size to `25`, and caps size at `100`. When no BU filter is supplied, mapper count includes all matching BUs, page content is filtered afterward, and returned `totalElements` is set to the accessible rows in the current page rather than the full accessible result set. Consumers should not treat that total as globally accurate across BUs until paging is fixed.

## Summary Metric Semantics

| Field | What is counted |
|---|---|
| `readyToReceivePoCount` | Current active POs in `ISSUED` |
| `partiallyReceivedPoCount` | Current active POs in `PARTIALLY_RECEIVED` |
| `fullyReceivedPoCount` | Current active POs in `FULLY_RECEIVED` |
| `receivedTodayCount` | Active `RECEIVED` GRN headers whose `grn_date=CURRENT_DATE()` |
| `pendingInventoryPostCount` | Active `RECEIVED` GRNs with no active GRN stock ledger |
| `rejectedLineCount` | Active GRN lines with rejected quantity greater than zero |

`rejectedLineCount` counts lines, not rejected units or GRN documents. Pending-post count can include rejected-only GRNs that cannot actually post. All metrics are filtered by accessible BU when no BU is explicitly supplied.

## Number Generation

GRN creation requires an effective number rule for the PO business unit, module `INVENTORY` and transaction `GOODS_RECEIPT`. The service increments its sequence through `LAST_INSERT_ID`, then composes prefix, optional year, optional month and zero-padded sequence.

!!! danger "Retry discipline"
    The API has no idempotency key. After an uncertain create response, search by PO and receipt context before retrying. Blind retries can create another GRN and consume PO pending quantity again.

## Attachment And File Consistency

Attachments can change only while the GRN is active, status `RECEIVED`, and no active GRN ledger exists. There is no creator/receiver ownership restriction beyond permission and BU access. Upload accepts any MIME type through `storeAny`; default maximum is **5,242,880 bytes (5 MiB)** and default local root is `/var/lib/unif-scm/uploads`.

File storage is outside the database transaction. Upload stores the file before metadata insert, so database failure can leave an orphan. Delete deactivates metadata and deletes the object before commit, so a later commit failure can leave active metadata pointing to a missing file.

## Error And Retry Guide

| HTTP outcome | Typical causes | Recommended handling |
|---|---|---|
| `400 Bad Request` | Validation, non-receivable PO/line, inconsistent quantities, no accepted stock, missing/duplicate default location, invalid posted filter | Correct data or setup; do not retry unchanged |
| `401 Unauthorized` | Missing or invalid bearer token | Reauthenticate |
| `403 Forbidden` | Missing `GRN_CREATE`/`GRN_VIEW` or inaccessible BU | Refresh profile and verify grants |
| `404 Not Found` | Missing PO, GRN, attachment or stored file | Refresh source data |
| `409 Conflict` | Missing effective number rule or already-posted GRN | Resolve configuration or reload posting state |
| `500 Internal Server Error` | Storage, stock-balance uniqueness or unexpected persistence failure | Capture context and inspect service logs before retry |

## Integration Verification Matrix

| Scenario | Expected verification |
|---|---|
| Partial receipt | GRN `RECEIVED`; PO `PARTIALLY_RECEIVED`; no stock change |
| Final received quantity | PO `FULLY_RECEIVED` even when part of receipt is rejected |
| Rejected-only GRN | Creation succeeds; preview warns no accepted quantity; posting fails |
| Duplicate PO line in request | Client rejects locally; current backend lacks aggregate duplicate protection |
| Concurrent GRN capture | Client serialization prevents over-receipt |
| Preview with no default location | `readyToPost=false` with item warning |
| Preview with multiple defaults | `readyToPost=false` with configuration warning |
| Successful posting | One ledger per accepted line, balance updated and flag `Y` |
| Repeated serial posting | `409 Conflict`; no second stock movement |
| Posting failure on later line | Entire inventory transaction rolls back |
| Attachment after posting | Upload and delete rejected |
| Page across multiple BUs | Validate known total limitation before using paginator |
| Create without `GRN_VIEW` | Transaction rolls back when response reload is forbidden |

## Related Documentation

- [Transaction API Index](transaction-apis.md)
- [Purchase Order APIs](purchase-order-apis.md)
- [Supplier Invoice APIs](supplier-invoice-apis.md)
- [Stock On Hand APIs](stock-on-hand-apis.md)
- [Foundation APIs](foundation-apis.md)
- [Goods Receipts User Manual](../user-manual/receiving-inventory/goods-receipts.md)

## Verification Evidence

??? quote "Evidence sources"

    | Evidence | Source |
    |---|---|
    | GRN endpoints | `GrnController.java` |
    | GRN permissions, validation, PO receipt updates and inventory posting | `GrnServiceImpl.java` |
    | GRN SQL and DB impact | `GrnMapper.java` |
    | GRN request/response DTOs | `dto/grn/*.java` |
    | PO receipt status integration | `PurchaseOrderMapper.java` |
    | Stock balance, ledger and location schema | `018_scm_inventory_foundation_manual.sql` |
    | Attachment storage behavior and limits | `LocalFileStorageService.java`, `ScmStorageProperties.java` |
    | GRN frontend API usage | `src/api/scm/goodsReceipts.ts` |
    | GRN frontend workflow and UI permissions | `src/pages/GoodsReceiptPage.tsx`, `src/types/grn.ts` |
    | Verified implementation snapshot | Local `UNIF_SCM_Service` workspace (verified 2026-07-19) |
    | Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
    
!!! warning "Documentation rule"
    Do not add transaction endpoints here from inventory alone. Verify each endpoint from backend controller, service, mapper, DTOs, frontend usage and active permissions before documenting it.

    Every request-bearing endpoint, including no-body commands, must include an example matching the pushed controller and DTO contract.

    Every endpoint must include service-processing logic verified against the pushed service and mapper implementation, including actual validation, calculations, visibility, status changes, persistence and rejection conditions.
