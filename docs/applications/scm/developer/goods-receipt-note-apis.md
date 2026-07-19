# Goods Receipt Note APIs

## Goods Receipt Note Permission Notes

Goods Receipt Note APIs use `GrnController` with base path `/api/scm/goods-receipts`.

| Operation | Backend Permission | Additional Scope / UI Behavior |
|---|---|---|
| Create GRN | `GRN_CREATE`; response reload also requires `GRN_VIEW` | Requires BU access to the parent PO. UI shows New GRN only with `GRN_CREATE`. |
| Fetch receivable PO lines | `GRN_CREATE` | Parent PO must be current, active and either `ISSUED` or `PARTIALLY_RECEIVED`. |
| Post GRN to inventory | `GRN_CREATE`; response reload also requires `GRN_VIEW` | Only active `RECEIVED` GRNs can be posted; UI enables the button only when preview checks pass. |
| Upload/delete GRN attachments | `GRN_CREATE` | Allowed only while GRN is active, `RECEIVED`, and not yet inventory-posted. |
| View/list/summary/history/preview/download | `GRN_VIEW` | Requires BU access to the GRN or supplied BU filter. |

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

## Verification Evidence

??? quote "Evidence sources"

    | Evidence | Source |
    |---|---|
    | GRN endpoints | `GrnController.java` |
    | GRN permissions, validation, PO receipt updates and inventory posting | `GrnServiceImpl.java` |
    | GRN SQL and DB impact | `GrnMapper.java` |
    | GRN request/response DTOs | `dto/grn/*.java` |
    | GRN frontend API usage | `src/api/scm/goodsReceipts.ts` |
    | GRN frontend workflow and UI permissions | `src/pages/GoodsReceiptPage.tsx`, `src/types/grn.ts` |
    | Verified backend baseline | `UNIF_SCM_Service` / `origin/main` / `e4cd160` (verified 2026-07-10) |
    | Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
    
!!! warning "Documentation rule"
    Do not add transaction endpoints here from inventory alone. Verify each endpoint from backend controller, service, mapper, DTOs, frontend usage and active permissions before documenting it.

    Every request-bearing endpoint, including no-body commands, must include an example matching the pushed controller and DTO contract.

    Every endpoint must include service-processing logic verified against the pushed service and mapper implementation, including actual validation, calculations, visibility, status changes, persistence and rejection conditions.
