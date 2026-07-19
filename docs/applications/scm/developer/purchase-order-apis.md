# Purchase Order APIs

Purchase Order APIs manage supplier commitments from direct draft or approved Purchase Requisition lines through approval, controlled amendment, supplier issue and receiving handoff. The controller exposes **16 endpoints** under `/api/scm/purchasing/orders`; approval decisions and receipt posting are owned by separate shared services.

!!! warning "Transaction boundary"
    A Purchase Order records an approved commercial commitment. Creating or approving it does not receive stock, post a GRN, create a supplier invoice, make payment or send an email. Issue records the supplier-distribution event; downstream receiving and payables APIs own later operational effects.

## Runtime Context

| Concern | Implementation |
|---|---|
| Controller | `PurchaseOrderController` |
| Service | `PurchaseOrderServiceImpl` |
| Mapper | `PurchaseOrderMapper` |
| Base route | `/api/scm/purchasing/orders` |
| Transaction type | `PURCHASE_ORDER` |
| Approval module | `SCM` |
| Status reference type | `PO_STATUS` |
| Numbering context | Module `PURCHASING`, transaction `PURCHASE_ORDER` |
| Primary tables | `scm_po_header`, `scm_po_line`, `scm_po_adjustment`, `scm_po_attachment`, `scm_po_issue`, `scm_po_status_history` |
| Upstream source | Approved `scm_pr_line` rows when creating from PR |
| Downstream consumer | GRN processing for issued current-version POs |
| File namespace | `purchase-orders/{poId}` |

```mermaid
flowchart TB
    Client[SCM UI or API client] --> Controller[PurchaseOrderController]
    Controller --> Service[PurchaseOrderServiceImpl]
    Service --> Auth[Permission and BU authorization]
    Service --> Masters[Supplier, item, UOM, pricing and numbering]
    PR[Approved PR lines] --> Service
    Service --> PO[(PO versions, lines, adjustments and history)]
    Service --> Approval[(Approval rules, instances and tasks)]
    Service --> Storage[Configured attachment storage]
    ApprovalTask[Shared Approval Task APIs] --> Approval
    ApprovalTask --> PO
    PO --> GRN[Goods Receipt processing]
    PO --> Invoice[Supplier invoice matching]
```

## Recommended Caller Sequence

1. Load accessible business units, eligible suppliers, purchasing-enabled items and active UOMs.
2. Create a direct PO or select approved PR lines for conversion.
3. Inspect server-calculated prices, taxes, adjustments and totals in the returned response.
4. Upload supporting attachments while the PO is editable.
5. Update the complete line and adjustment set as required.
6. Submit and inspect the returned status; a missing approval route causes immediate approval.
7. Use shared Approval Task APIs when status is `PENDING_APPROVAL` or `AMENDMENT_PENDING_APPROVAL`.
8. Issue only the approved current version and record recipient information.
9. Use the issued PO in GRN processing.
10. For a controlled change, create an amendment from the current approved version, update the amendment draft, and submit it as a new version.

## Purchase Order Permission Notes

Purchase Order APIs use `PurchaseOrderController` with base path `/api/scm/purchasing/orders`.

| Operation | Backend Permission | Additional Scope / UI Behavior |
|---|---|---|
| Create PO | `PO_CREATE`; response reload also requires `PO_VIEW` | Requires BU access. UI shows Create PO only with `PO_CREATE`. |
| Update PO | `PO_UPDATE`; response reload also requires `PO_VIEW` | Only `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK` POs can be edited. UI shows edit/correction actions only for those statuses. |
| Create amendment | `PO_AMEND`; response reload also requires `PO_VIEW` | Only current-version `APPROVED` POs can be amended. UI shows amendment action when `statusCode=APPROVED` and `currentVersionFlag=Y`. |
| Submit PO | `PO_SUBMIT`; response reload also requires `PO_VIEW` | Only `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK` POs can be submitted or resubmitted. |
| Issue PO | `PO_ISSUE`; response reload also requires `PO_VIEW` | Only current-version `APPROVED` POs can be issued. |
| View/list PO | `PO_VIEW`; list is also allowed to `GRN_VIEW` or `GRN_CREATE` | Requires BU access. The shared list access supports downstream GRN screens that need issued PO lookup. |
| Attachments | `PO_VIEW` to read/download; `PO_UPDATE` to upload/delete | Upload/delete only while PO is `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`. |
| Issue and status history | `PO_VIEW` | Requires BU access to the parent PO. |

!!! warning "HTTP status and response envelope"
    The three create methods place `201` in `ApiResponse.status`, but the controller does not declare `(HttpStatus.CREATED)` and does not return `ResponseEntity`. Their actual HTTP response status is therefore `200 OK` in the current implementation. Clients should read both the HTTP status and the response envelope, and backend maintainers should align them before relying on HTTP `201`.

Active menu evidence for `/purchasing/orders` maps the page to `PO_AMEND`, `PO_CREATE`, `PO_ISSUE`, `PO_SUBMIT`, `PO_UPDATE` and `PO_VIEW`. Active role evidence shows purchasing admin, buyer, manager and system admin roles carry the edit/submit/issue/amend permissions, while approval, audit, finance and invoice-facing roles may carry `PO_VIEW`.


## Lifecycle at a Glance

=== "Direct purchase"

    A directly created purchase order starts in `DRAFT`. Submission sends it for approval when a matching approval route exists; otherwise it becomes `APPROVED` immediately.

=== "From requisition"

    Approved requisition lines are copied into a new `DRAFT` purchase order. Converted lines are marked `CONVERTED_TO_PO`, and the requisition is converted when all active lines have been used.

=== "Amendment"

    An `APPROVED` current version can create one open `AMENDMENT_DRAFT`. Once the amendment is approved, it becomes the current version and the previous version becomes `AMENDED`.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_APPROVAL: submit with approval route
    DRAFT --> APPROVED: submit without approval route
    PENDING_APPROVAL --> APPROVED: approve
    PENDING_APPROVAL --> PUSHBACK: push back
    PENDING_APPROVAL --> REJECTED: reject
    PUSHBACK --> PENDING_APPROVAL: correct and resubmit
    APPROVED --> ISSUED: issue
    APPROVED --> AMENDMENT_DRAFT: create amendment
    AMENDMENT_DRAFT --> AMENDMENT_PENDING_APPROVAL: submit amendment
    AMENDMENT_PENDING_APPROVAL --> APPROVED: approve amendment
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>16</strong> endpoints</span>
<span><strong>8</strong> GET</span>
<span><strong>6</strong> POST</span>
<span><strong>1</strong> PUT</span>
<span><strong>1</strong> DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-file-edit-outline: **Create and Maintain**  
<small>Draft and amendment commands</small>

</div>

<a class="api-directory-link" href="#create-purchase-order"><span class="api-method" data-method="POST">POST</span><span><strong>Create Purchase Order</strong><code>/api/scm/purchasing/orders</code></span></a>
<a class="api-directory-link" href="#create-purchase-order-from-pr"><span class="api-method" data-method="POST">POST</span><span><strong>Create From PR</strong><code>/api/scm/purchasing/orders/from-pr</code></span></a>
<a class="api-directory-link" href="#update-purchase-order"><span class="api-method" data-method="PUT">PUT</span><span><strong>Update Purchase Order</strong><code>/api/scm/purchasing/orders/{poId}</code></span></a>
<a class="api-directory-link" href="#create-purchase-order-amendment"><span class="api-method" data-method="POST">POST</span><span><strong>Create Amendment</strong><code>/api/scm/purchasing/orders/{poId}/amendments</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-transit-connection-variant: **Workflow Actions**  
<small>Approval and supplier issue</small>

</div>

<a class="api-directory-link" href="#submit-purchase-order"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Purchase Order</strong><code>/api/scm/purchasing/orders/{poId}/submit</code></span></a>
<a class="api-directory-link" href="#issue-purchase-order"><span class="api-method" data-method="POST">POST</span><span><strong>Issue Purchase Order</strong><code>/api/scm/purchasing/orders/{poId}/issue</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-database-search-outline: **Queries and Reporting**  
<small>Detail, lists and trend data</small>

</div>

<a class="api-directory-link" href="#get-purchase-order-by-id"><span class="api-method" data-method="GET">GET</span><span><strong>Get Purchase Order</strong><code>/api/scm/purchasing/orders/{poId}</code></span></a>
<a class="api-directory-link" href="#list-purchase-orders"><span class="api-method" data-method="GET">GET</span><span><strong>List Purchase Orders</strong><code>/api/scm/purchasing/orders</code></span></a>
<a class="api-directory-link" href="#list-purchase-orders-page"><span class="api-method" data-method="GET">GET</span><span><strong>Page Purchase Orders</strong><code>/api/scm/purchasing/orders/page</code></span></a>
<a class="api-directory-link" href="#get-issued-po-trend"><span class="api-method" data-method="GET">GET</span><span><strong>Get Issued PO Trend</strong><code>/api/scm/purchasing/orders/issued-trend</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-paperclip: **Attachments**  
<small>Metadata, upload and file access</small>

</div>

<a class="api-directory-link" href="#get-po-attachments"><span class="api-method" data-method="GET">GET</span><span><strong>Get Attachments</strong><code>/api/scm/purchasing/orders/{poId}/attachments</code></span></a>
<a class="api-directory-link" href="#upload-po-attachment"><span class="api-method" data-method="POST">POST</span><span><strong>Upload Attachment</strong><code>/api/scm/purchasing/orders/{poId}/attachments</code></span></a>
<a class="api-directory-link" href="#download-po-attachment"><span class="api-method" data-method="GET">GET</span><span><strong>Download Attachment</strong><code>/api/scm/purchasing/orders/attachments/{attachmentId}/download</code></span></a>
<a class="api-directory-link" href="#delete-po-attachment"><span class="api-method" data-method="DELETE">DELETE</span><span><strong>Delete Attachment</strong><code>/api/scm/purchasing/orders/attachments/{attachmentId}</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-history: **History**  
<small>Issue and status audit trails</small>

</div>

<a class="api-directory-link" href="#get-po-issue-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Issue History</strong><code>/api/scm/purchasing/orders/{poId}/issues</code></span></a>
<a class="api-directory-link" href="#get-po-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/purchasing/orders/{poId}/status-history</code></span></a>

</section>

</div>

## Create and Maintain

### Create Purchase Order

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `PurchaseOrderServiceImpl.create`
    - **Frontend:** `createPurchaseOrder(payload)`; also used before immediate submit in `createDirectSubmitMutation`

??? info "Database impact"
    Reads supplier, item, UOM, supplier-item pricing and document number rule; increments `scm_document_number_rule`; inserts `scm_po_header`, `scm_po_line`, optional `scm_po_adjustment`, and `scm_po_status_history`

!!! abstract "Request contract"
    Body: `CreatePurchaseOrderRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `businessUnitId` | `Long` | Required; current user must have BU access |
| `supplierId` | `Long` | Required; supplier must be active, procurement eligible and belong to the selected BU |
| `currencyCode` | `String` | Optional; defaults to `INR` when blank |
| `poDate` | `LocalDate` | Optional; defaults to current date |
| `chargeAmount` | `BigDecimal` | Legacy optional charge amount; converted to a non-taxable `OTHER` charge when no adjustment rows are supplied |
| `adjustments` | `List<PurchaseOrderAdjustmentRequest>` | Optional charges and discounts |
| `lines` | `List<PurchaseOrderLineRequest>` | Required non-empty list |

Line request fields: `itemId` required, `uomId` required, `quantity` required with minimum `0.0001`, optional `itemDescription`, optional `unitPrice`, optional tax rates, and optional `requiredDate`. Item must be active, purchasing enabled and in the selected BU. UOM must be active. Missing unit price is taken from active supplier-item pricing when available, otherwise zero.

Adjustment request fields: `adjustmentTypeCode`, `chargeCode` and `amount` are required. The service accepts only `CHARGE` or `DISCOUNT`; amount must be greater than zero. `taxableFlag=Y` enables `cgstRate`, `sgstRate` and `igstRate`; all other values are treated as non-taxable.

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "supplierId": 42,
      "currencyCode": "INR",
      "poDate": "2026-07-08",
      "lines": [
        {
          "itemId": 501,
          "itemDescription": "A4 paper pack",
          "uomId": 3,
          "quantity": 25,
          "unitPrice": 275.50,
          "cgstRate": 9,
          "sgstRate": 9,
          "requiredDate": "2026-07-15"
        }
      ],
      "adjustments": [
        {
          "adjustmentTypeCode": "CHARGE",
          "chargeCode": "FREIGHT",
          "description": "Supplier freight",
          "amount": 250,
          "taxableFlag": "N"
        }
      ]
    }
    ```


??? note "Service processing logic"

    1. Requires `PO_CREATE` and access to the requested business unit.
    2. Loads the supplier and verifies that it is active, procurement-enabled and owned by the selected business unit.
    3. Defaults `poDate` to the current date and `currencyCode` to `INR`, then generates a PO number from the active document-numbering rule. The new header starts as `DRAFT`, revision `0`, and the current version.
    4. For each line, validates the purchasable item and active UOM. A missing unit price uses active supplier-item pricing when available and otherwise becomes zero; a missing description uses the item description.
    5. Calculates line amount and CGST, SGST and IGST values. It validates charge/discount adjustments, calculates adjustment tax, and aggregates header taxable, tax, charge, discount and total amounts.
    6. Inserts the header, lines and adjustments, writes `CREATE` status history, then reloads the complete response.

    **Rejects when:** permission or BU access fails; the supplier, item or UOM is invalid; the supplier or item belongs to another BU; no active numbering rule exists; or an adjustment has an unsupported type or non-positive amount.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

### Create Purchase Order From PR

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders/from-pr</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `createFromPurchaseRequisition`
    - **Service:** `PurchaseOrderServiceImpl.createFromPurchaseRequisition`
    - **Frontend:** `createPurchaseOrderFromPr(payload)`; also used before immediate submit in `createFromPrSubmitMutation`

??? info "Database impact"
    Reads approved PR lines and supplier pricing; inserts PO header/lines/adjustments/status history; marks selected `scm_pr_line.status_code=CONVERTED_TO_PO`; marks `scm_pr_header.status_code=CONVERTED_TO_PO` when all active PR lines are converted

!!! abstract "Request contract"
    Body: `CreatePurchaseOrderFromPrRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `supplierId` | `Long` | Required; supplier must be active, procurement eligible and in the same BU as selected PR lines |
| `currencyCode` | `String` | Optional; defaults to `INR` when blank |
| `adjustments` | `List<PurchaseOrderAdjustmentRequest>` | Optional charges and discounts |
| `prLineIds` | `List<Long>` | Optional when `lines` is supplied; service de-duplicates IDs |
| `lines` | `List<PurchaseOrderFromPrLineRequest>` | Optional richer line selection with tax rates; takes precedence over `prLineIds` |

From-PR line fields: `prLineId` is required. Optional `cgstRate`, `sgstRate` and `igstRate` default to zero.


??? example "Example request"

    ```json
    {
      "supplierId": 42,
      "currencyCode": "INR",
      "adjustments": [
        {
          "adjustmentTypeCode": "CHARGE",
          "chargeCode": "FREIGHT",
          "description": "Supplier freight",
          "amount": 250,
          "taxableFlag": "N",
          "cgstRate": 0,
          "sgstRate": 0,
          "igstRate": 0,
          "remarks": "Delivery to central warehouse"
        }
      ],
      "lines": [
        {
          "prLineId": 9001,
          "cgstRate": 9,
          "sgstRate": 9,
          "igstRate": 0
        }
      ]
    }
    ```

!!! tip "Workflow behavior"
    Selected PR lines must exist, be active and have status `APPROVED`. Duplicate PR lines are rejected. Supplier, PR lines and current user BU access must align to the same BU.


??? note "Service processing logic"

    1. Requires `PO_CREATE`, loads an active procurement supplier, and checks access to the supplier business unit.
    2. Uses `lines` when supplied; otherwise it uses distinct `prLineIds`. The selection must be non-empty, unique and fully resolvable.
    3. Verifies that every PR line is `APPROVED` and belongs to the same business unit as the supplier. It records the source PR on the PO only when all selected lines come from one requisition.
    4. Creates a current-version `DRAFT` PO dated today. For each line, supplier-item pricing takes precedence over the PR estimated unit price; submitted tax rates default to zero.
    5. Builds adjustments and totals, inserts the PO, and verifies that non-zero submitted tax rates were persisted.
    6. Marks selected PR lines `CONVERTED_TO_PO`; a PR header is also converted when it has no remaining open lines. Finally, it reloads the PO response.

    **Rejects when:** no lines are selected; richer line entries contain duplicates; any line is missing or not approved; supplier and PR lines span different business units; or submitted tax rates cannot be verified after persistence.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

### Update Purchase Order

<div class="api-endpoint-route">
  <span class="api-method" data-method="PUT">PUT</span>
  <code>/api/scm/purchasing/orders/{poId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_UPDATE`

??? abstract "Implementation mapping"
    - **Controller:** `update`
    - **Service:** `PurchaseOrderServiceImpl.update`
    - **Frontend:** `updatePurchaseOrder(poId, payload)`; also used before immediate submit in `updateSubmitMutation`

??? info "Database impact"
    Reads existing PO; updates `scm_po_header`; deactivates old active `scm_po_line` and `scm_po_adjustment`; inserts replacement lines/adjustments; inserts `scm_po_status_history`

!!! abstract "Path parameters"
    `poId`.

!!! abstract "Request contract"
    Body: same as `CreatePurchaseOrderRequest`. The `businessUnitId` must match the existing PO and cannot be changed.

!!! tip "Workflow behavior"
    Only `DRAFT`, `AMENDMENT_DRAFT` and `PUSHBACK` POs can be updated. When updating a pushed-back PO, the service writes a correction summary to status history.


??? note "Service processing logic"

    1. Requires `PO_UPDATE`, loads the PO, and verifies access to its business unit.
    2. Allows editing only in `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`. The existing business unit cannot be changed, and the selected supplier must belong to it.
    3. Keeps the existing date or currency when the corresponding request value is absent. For a pushed-back PO, it compares old and new values to build a correction summary.
    4. Revalidates every item and UOM, resolves missing supplier pricing, and recalculates lines, taxes, adjustments and header totals.
    5. Updates the header, deactivates existing active lines and adjustments, inserts the submitted replacements, and writes `UPDATE` history without changing status.
    6. Reloads the complete PO response.

    **Rejects when:** the PO is missing or inaccessible; its status is not editable; the BU changes; the supplier belongs to another BU; or line and adjustment validation fails.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

### Create Purchase Order Amendment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders/{poId}/amendments</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_AMEND`

??? abstract "Implementation mapping"
    - **Controller:** `createAmendment`
    - **Service:** `PurchaseOrderServiceImpl.createAmendment`
    - **Frontend:** `createPurchaseOrderAmendment(poId, { amendmentReason })`

??? info "Database impact"
    Reads current PO version and its lines/adjustments; inserts new amendment `scm_po_header`, copied `scm_po_line`, copied `scm_po_adjustment`; inserts status history for source and amendment

!!! abstract "Request contract"
    Body: `CreatePurchaseOrderAmendmentRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `amendmentReason` | `String` | Required, max 1000 |


??? example "Example request"

    ```json
    {
      "amendmentReason": "Revise delivery schedule and commercial terms"
    }
    ```

!!! tip "Workflow behavior"
    Amendment is allowed only on the current version of an `APPROVED` PO. Only one open amendment can exist for a root PO. The new PO number is created as `{rootPoNumber}-A{revision}` and starts in `AMENDMENT_DRAFT`.


??? note "Service processing logic"

    1. Requires `PO_AMEND`, loads the source PO, and verifies business-unit access.
    2. Allows amendment only for the current `APPROVED` version. It resolves the root PO and confirms that no other amendment is open.
    3. Calculates the next revision and creates `{rootPoNumber}-A{revision}` with status `AMENDMENT_DRAFT`, current-version flag `N`, today as the document date, and the submitted reason.
    4. Copies commercial totals, source-PR linkage, active adjustments and all line values from the approved source version.
    5. Inserts the amendment and writes history on both the source PO and the new amendment before returning the new version.

    **Rejects when:** the source is not the current approved version or another open amendment already exists.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

## Workflow Actions

### Submit Purchase Order

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders/{poId}/submit</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_SUBMIT`

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `PurchaseOrderServiceImpl.submit`
    - **Frontend:** `submitPurchaseOrder(poId, payload)` for normal submit and resubmit after pushback

??? info "Database impact"
    Reads PO and active lines; cancels existing approval runtime; may insert approval instance/tasks; updates `scm_po_header.status_code`; may update PO version flags and previous version status; inserts `scm_po_status_history`

!!! abstract "Request contract"
    Body: `SubmitPurchaseOrderRequest` with optional `remarks`.


??? example "Example request"

    ```json
    {
      "remarks": "Submitted after commercial and tax review"
    }
    ```

#### Approval routing outcomes

| Condition | Resulting Status |
|---|---|
| Effective approval rule, matching path and steps exist for `SCM` / `PURCHASE_ORDER` | `PENDING_APPROVAL` or `AMENDMENT_PENDING_APPROVAL` |
| No approval rule/path/steps found | `APPROVED` |

!!! tip "Workflow behavior"
    Only `DRAFT`, `AMENDMENT_DRAFT` and `PUSHBACK` POs can be submitted. A PO must have at least one active line. When an amendment becomes approved without approval routing, it becomes the current version and the previous current version is marked `AMENDED`.


??? note "Service processing logic"

    1. Requires `PO_SUBMIT`, loads the PO, checks BU access, and accepts only `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK` documents with at least one active line.
    2. Cancels any existing approval runtime for the PO before evaluating a new route.
    3. Finds an effective approval rule for the PO date, evaluates a matching path, and loads its steps. When all three exist, it creates a pending approval instance and user- or role-based tasks.
    4. Moves a normal PO to `PENDING_APPROVAL` and an amendment to `AMENDMENT_PENDING_APPROVAL`. If no applicable route exists, it moves directly to `APPROVED`.
    5. When an amendment is approved directly, it makes that version current, marks other versions non-current, and changes the previous current version to `AMENDED` with history.
    6. Writes `SUBMIT` or `RESUBMIT` history with the request remarks, then reloads the response.

    **Rejects when:** status or BU access is invalid; the PO has no lines; a role approval step has no active users; or an approver source is unsupported.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

### Issue Purchase Order

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders/{poId}/issue</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_ISSUE`

??? abstract "Implementation mapping"
    - **Controller:** `issue`
    - **Service:** `PurchaseOrderServiceImpl.issue`
    - **Frontend:** `issuePurchaseOrder(poId, payload)` from the issue modal

??? info "Database impact"
    Inserts `scm_po_issue`; updates `scm_po_header.status_code=ISSUED`; inserts `scm_po_status_history`

!!! abstract "Request contract"
    Body: `IssuePurchaseOrderRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `issueDate` | `LocalDate` | Optional; defaults to current date |
| `recipientName` | `String` | Optional, max 150 |
| `recipientEmail` | `String` | Optional, email format, max 150 |
| `remarks` | `String` | Optional, max 1000 |
| `pdfAttachedFlag` | `String` | `Y` stores `Y`; all other values store `N` |


??? example "Example request"

    ```json
    {
      "issueDate": "2026-07-10",
      "recipientName": "Anita Sharma",
      "recipientEmail": "anita.sharma@example.com",
      "remarks": "Issued to supplier after approval",
      "pdfAttachedFlag": "Y"
    }
    ```

!!! tip "Workflow behavior"
    Only current-version `APPROVED` POs can be issued. Issue rows use the next issue number for the PO and delivery status `MANUAL`.


??? note "Service processing logic"

    1. Requires `PO_ISSUE`, loads the PO, and verifies business-unit access.
    2. Allows issue only for the current `APPROVED` version.
    3. Allocates the next issue number. A missing `issueDate` becomes today; names, email and remarks are trimmed; `pdfAttachedFlag` is stored as `Y` only when the request value is `Y`.
    4. Inserts an issue record with delivery status `MANUAL`, changes the PO status to `ISSUED`, and writes `ISSUE` history.
    5. Reloads and returns the PO.

    **Rejects when:** the PO is not the current approved version or the caller lacks permission or BU access.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

## Queries and Reporting

### Get Purchase Order By ID

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/{poId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `PurchaseOrderServiceImpl.get`
    - **Frontend:** `getPurchaseOrder(poId)` for view/edit loading

??? info "Database impact"
    Reads `scm_po_header`, `scm_business_unit`, `scm_supplier`, optional `scm_pr_header`, active `scm_po_line`, `scm_item_master`, `scm_uom`, and active `scm_po_adjustment`

!!! warning "Data visibility"
    Requires BU access to the PO.


??? note "Service processing logic"

    1. Requires `PO_VIEW` and loads the PO header by identifier.
    2. Verifies access to the owning business unit.
    3. Loads active lines; response assembly also loads active adjustments and maps the full header, line and adjustment contract.

    **Rejects when:** the PO does not exist or BU access is denied.

!!! success "Successful response"
    Data: `PurchaseOrderResponse`.

### List Purchase Orders

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`, or `GRN_VIEW`, or `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `PurchaseOrderServiceImpl.getAll`
    - **Frontend:** `getPurchaseOrders(params?)`; current PO page mainly uses paged endpoint

??? info "Database impact"
    Reads active `scm_po_header`; joins BU, supplier and optional source PR; loads active PO lines and adjustments for returned headers

!!! abstract "Query parameters"
    Optional `businessUnitId`, `supplierId`, `statusCode`, `searchText`. Supplied BU requires BU access; otherwise service filters by accessible BUs. `statusCode` is validated against active `PO_STATUS` reference values. Search matches PO number, supplier code/name or source PR number.


??? note "Service processing logic"

    1. Allows callers with `PO_VIEW`, `GRN_VIEW` or `GRN_CREATE` so downstream receiving screens can reuse the list.
    2. When `businessUnitId` is supplied, verifies access to it. A supplied status is normalized and validated against active `PO_STATUS` reference values; search text is trimmed.
    3. Queries matching headers. When no BU filter is supplied, removes rows outside the current user BU scope.
    4. Loads lines and adjustments for each visible header and maps the response list.

    **Rejects when:** none of the list permissions is present, the selected BU is inaccessible, or the status code is not an active PO status.

!!! success "Successful response"
    Data: `List<PurchaseOrderResponse>`.

### List Purchase Orders Page

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/page</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`, or `GRN_VIEW`, or `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `PurchaseOrderServiceImpl.getPage`
    - **Frontend:** `getPurchaseOrdersPage(params?)` in `PurchaseOrderPage`

??? info "Database impact"
    Counts and reads active `scm_po_header`; joins BU, supplier and optional source PR; loads active PO lines and adjustments for returned headers

!!! abstract "Pagination parameters"
    `page`, `size`. The service normalizes invalid page values to `0`, defaults size to `25`, and caps size at `100`.


??? note "Service processing logic"

    1. Uses the same list permission, BU, status and search validation as the non-paged endpoint.
    2. Normalizes negative or missing page to `0`; defaults invalid or missing size to `25`; and caps size at `100`.
    3. When a BU is selected, uses database count and paged queries.
    4. When no BU is selected, loads matching headers, filters them by accessible BUs, then applies offset and limit in memory so totals reflect only visible rows.
    5. Loads lines and adjustments for page content and returns `PagedResponse` metadata.

    **Rejects when:** list permission, BU access or active status validation fails.

!!! success "Successful response"
    Data: `PagedResponse<PurchaseOrderResponse>`.

### Get Issued PO Trend

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/issued-trend</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`, or `GRN_VIEW`, or `GRN_CREATE`

??? abstract "Implementation mapping"
    - **Controller:** `getIssuedTrend`
    - **Service:** `PurchaseOrderServiceImpl.getIssuedTrend`
    - **Frontend:** `getPurchaseOrderIssuedTrend(params?)` for the PO trend card

??? info "Database impact"
    Reads issued active POs from `scm_po_header`, active rows in `scm_po_issue`, supplier and optional source PR; aggregates total amount by issue month

!!! abstract "Query parameters"
    Optional `businessUnitId`, `supplierId`, `searchText`, `months`. `months` defaults to 5 and is constrained to 1 through 12.


??? note "Service processing logic"

    1. Uses the shared PO-list permission check and validates an optional business-unit filter.
    2. Defaults `months` to `5` and constrains it to `1` through `12`.
    3. Builds a month range from the first day of the earliest month to the first day after the current month and initializes every month with zero.
    4. Reads issued PO totals, removes inaccessible BU rows when no BU is selected, and adds values into the matching month buckets.
    5. Returns chronological month codes, English `MMM yy` labels and totals, including zero-value months.

    **Rejects when:** the caller lacks list access or requests an inaccessible business unit.

!!! success "Successful response"
    Data: `List<PurchaseOrderTrendResponse>` with `monthCode`, `monthLabel`, `totalAmount`.

## Attachments

### Get PO Attachments

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/{poId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getAttachments`
    - **Service:** `PurchaseOrderServiceImpl.getAttachments`
    - **Frontend:** `getPurchaseOrderAttachments(poId)`

??? info "Database impact"
    Reads parent PO and active `scm_po_attachment` rows


??? note "Service processing logic"

    1. Requires `PO_VIEW`, loads the parent PO, and verifies access to its business unit.
    2. Reads and returns active attachment metadata for that PO.

    **Rejects when:** the PO does not exist or BU access is denied.

!!! success "Successful response"
    Data: `List<PurchaseOrderAttachmentResponse>`.

### Upload PO Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/orders/{poId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_UPDATE`

??? abstract "Implementation mapping"
    - **Controller:** `uploadAttachment`
    - **Service:** `PurchaseOrderServiceImpl.uploadAttachment`
    - **Frontend:** `uploadPurchaseOrderAttachment(poId, file, description?)`

??? info "Database impact"
    Stores file under `purchase-orders/{poId}` using `FileStorageService`; inserts `scm_po_attachment`

!!! abstract "Request contract"
    Body: `multipart/form-data` with part `file` and optional request parameter `description`.


??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      -F "file=@purchase-order.pdf" \
      -F "description=Signed purchase order" \
      "https://<host>/api/scm/purchasing/orders/1001/attachments"
    ```

!!! tip "Workflow behavior"
    Upload is allowed only while PO status is `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`.


??? note "Service processing logic"

    1. Requires `PO_UPDATE`, loads the parent PO, and verifies business-unit access.
    2. Allows changes only while the PO is `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`.
    3. Stores the uploaded file under `purchase-orders/{poId}` through `FileStorageService`.
    4. Inserts attachment metadata including object key, MIME type, size, optional trimmed description and audit values.
    5. Reloads the attachment list and returns its first row.

    **Rejects when:** the PO is inaccessible or its status does not permit attachment changes; storage failures propagate from the file-storage service.

!!! success "Successful response"
    Data: `PurchaseOrderAttachmentResponse`.

### Download PO Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/attachments/{attachmentId}/download</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `downloadAttachment`
    - **Service:** `PurchaseOrderServiceImpl.getAttachment`
    - **Frontend:** `getPurchaseOrderAttachmentDownloadUrl(attachmentId)` for preview/download

??? info "Database impact"
    Reads `scm_po_attachment` and parent `scm_po_header`; loads binary file from configured storage


??? note "Service processing logic"

    1. Requires `PO_VIEW` and loads attachment metadata by identifier.
    2. Treats a missing or inactive attachment as not found.
    3. Loads the parent PO and verifies business-unit access.
    4. Resolves the stored object key and returns the resource with its persisted filename and MIME type.

    **Rejects when:** the attachment is missing or inactive, its parent PO is missing, or BU access is denied.

!!! success "Successful response"
    Body: binary `Resource` with attachment `Content-Disposition` and stored MIME type.

### Delete PO Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="DELETE">DELETE</span>
  <code>/api/scm/purchasing/orders/attachments/{attachmentId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_UPDATE`

??? abstract "Implementation mapping"
    - **Controller:** `deleteAttachment`
    - **Service:** `PurchaseOrderServiceImpl.deleteAttachment`
    - **Frontend:** `deletePurchaseOrderAttachment(attachmentId)`

??? info "Database impact"
    Marks `scm_po_attachment.active_flag=N`; deletes file from configured storage

!!! tip "Workflow behavior"
    Delete is allowed only while parent PO status is `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`.


??? note "Service processing logic"

    1. Requires `PO_UPDATE` and loads active attachment metadata.
    2. Loads the parent PO, verifies BU access, and allows deletion only in `DRAFT`, `AMENDMENT_DRAFT` or `PUSHBACK`.
    3. Reads the object key, marks the attachment inactive in the database, and deletes the stored file.

    **Rejects when:** the attachment is missing or inactive, the parent PO is inaccessible, or the PO status does not permit attachment changes.

!!! success "Successful response"
    Data: `null`.

## History

### Get PO Issue History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/{poId}/issues</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getIssues`
    - **Service:** `PurchaseOrderServiceImpl.getIssues`
    - **Frontend:** `getPurchaseOrderIssues(poId)`

??? info "Database impact"
    Reads parent PO and active `scm_po_issue` rows


??? note "Service processing logic"

    1. Requires `PO_VIEW`, loads the parent PO, and verifies access to its business unit.
    2. Returns active issue records for the PO, including issue number, recipient details, PDF flag and delivery status.

    **Rejects when:** the PO does not exist or BU access is denied.

!!! success "Successful response"
    Data: `List<PurchaseOrderIssueResponse>`.

### Get PO Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/orders/{poId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `PO_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getStatusHistory`
    - **Service:** `PurchaseOrderServiceImpl.getStatusHistory`
    - **Frontend:** `getPurchaseOrderStatusHistory(poId)`

??? info "Database impact"
    Reads parent PO and active `scm_po_status_history` rows


??? note "Service processing logic"

    1. Requires `PO_VIEW`, loads the parent PO, and verifies access to its business unit.
    2. Returns the PO status-history rows recorded by create, update, submit, amendment, issue and related lifecycle actions.

    **Rejects when:** the PO does not exist or BU access is denied.

!!! success "Successful response"
    Data: `List<PurchaseOrderStatusHistoryResponse>`.

## Response Model

??? example "PurchaseOrderResponse field reference"

    | Field | Type | Notes |
    |---|---|---|
    | `poId`, `poNumber` | `Long`, `String` | Primary key and generated PO number |
    | `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Owning business unit |
    | `supplierId`, `supplierCode`, `supplierName` | `Long`, `String`, `String` | Supplier selected for the PO |
    | `poDate`, `currencyCode`, `statusCode` | `LocalDate`, `String`, `String` | Document date, currency and workflow status |
    | `taxableAmount`, `cgstAmount`, `sgstAmount`, `igstAmount` | `BigDecimal` | Header taxable and tax totals |
    | `chargeAmount`, `discountAmount`, `totalAmount` | `BigDecimal` | Header commercial adjustment and final totals |
    | `sourcePrId`, `sourcePrNumber` | `Long`, `String` | Populated for single-source PR conversion |
    | `rootPoId`, `revisionNumber`, `currentVersionFlag` | `Long`, `Integer`, `String` | Amendment chain and current-version tracking |
    | `amendmentReason`, `activeFlag` | `String`, `String` | Amendment note and logical active flag |
    | `adjustments` | `List<PurchaseOrderAdjustmentResponse>` | Active charges and discounts |
    | `lines` | `List<PurchaseOrderLineResponse>` | Active PO lines |
    
    Line response fields: `poLineId`, `poId`, `lineNumber`, `prLineId`, `itemId`, `itemCode`, `itemName`, `itemDescription`, `uomId`, `uomCode`, `uomName`, `quantity`, `unitPrice`, `lineAmount`, `cgstRate`, `sgstRate`, `igstRate`, `cgstAmount`, `sgstAmount`, `igstAmount`, `totalAmount`, `requiredDate`, `activeFlag`.
    
    Issue response fields: `poIssueId`, `poId`, `issueNumber`, `issueDate`, `recipientName`, `recipientEmail`, `remarks`, `pdfAttachedFlag`, `deliveryStatusCode`, `createdBy`, `createdAt`, `activeFlag`.
    
    Attachment response fields: `poAttachmentId`, `poId`, `fileName`, `mimeType`, `fileSize`, `description`, `createdBy`, `createdAt`, `activeFlag`.
    
## Purchase Order Functional Behavior

=== "Creation and pricing"

    - **Number generation:** Uses the active `scm_document_number_rule` for `PURCHASING` / `PURCHASE_ORDER`, increments its sequence and composes the configured prefix, year, month and sequence.
    - **Direct creation:** Stores the PO as `DRAFT`, calculates line and header tax totals, and writes `CREATE` status history.
    - **PR conversion:** Copies approved PR line quantity, item, UOM and required date. Supplier pricing is applied when configured.
    - **Commercial adjustments:** Charges increase totals and discounts reduce them. Tax is calculated for taxable adjustment rows.

=== "Editing and approval"

    - **Editing:** Replaces active lines and adjustments by deactivating existing rows and inserting the submitted set.
    - **Submission:** Moves the PO to `PENDING_APPROVAL` or `AMENDMENT_PENDING_APPROVAL` when approval routing exists; otherwise it moves directly to `APPROVED`.
    - **Approval integration:** Cancels existing runtime, resolves the effective `SCM` / `PURCHASE_ORDER` rule, path and steps, then creates the approval instance and tasks.
    - **Amendments:** An approved current version can create an `AMENDMENT_DRAFT`. Approval makes the amendment current and supersedes the previous version.

=== "Issue, storage and visibility"

    - **Issue:** Creates an issue-history row, moves the PO to `ISSUED`, and exposes it to downstream receiving workflows.
    - **Attachments:** Stores files outside the database while `scm_po_attachment` retains metadata and the object key.
    - **List visibility:** Requires PO view or downstream GRN permission and then filters records by accessible business units.

## Status Ownership And Transitions

PO status is coordinated by Purchase Order, Approval Task and GRN services. Clients must use those business commands rather than updating status codes directly.

| Event | Owning service | Result | History action |
|---|---|---|---|
| Direct or from-PR creation | Purchase Order | `DRAFT` revision `0`, current version `Y` | `CREATE` |
| Draft correction | Purchase Order | Status unchanged; active lines and adjustments replaced | `UPDATE` |
| Standard submission with route | Purchase Order | `PENDING_APPROVAL` | `SUBMIT` or `RESUBMIT` |
| Amendment submission with route | Purchase Order | `AMENDMENT_PENDING_APPROVAL` | `SUBMIT` or `RESUBMIT` |
| Submission without route | Purchase Order | `APPROVED` | `SUBMIT` or `RESUBMIT` |
| Final approval | Approval Task | `APPROVED` | `APPROVE` |
| Pushback | Approval Task | `PUSHBACK` | `PUSHBACK` |
| Rejection | Approval Task | `REJECTED` | `REJECT` |
| Amendment creation | Purchase Order | New non-current `AMENDMENT_DRAFT`; source remains current | `AMENDMENT_CREATED` on source and `AMEND` on amendment |
| Amendment approval | Purchase Order or Approval Task | Amendment becomes current; previous version becomes `AMENDED` | `AMENDED` on superseded version plus approval or submit history on amendment |
| Supplier issue | Purchase Order | Current approved version becomes `ISSUED` | `ISSUE` |
| Partial receipt | GRN | `PARTIALLY_RECEIVED` | `RECEIVE` |
| Final receipt | GRN | `FULLY_RECEIVED` | `RECEIVE` |

!!! note "No cancellation or direct approval route"
    This controller has no cancel, close, delete or direct approve endpoint. Approval decisions belong to the shared Approval Task APIs. Receipt statuses are written by GRN processing.

## Approval Runtime Contract

```mermaid
sequenceDiagram
    participant B as Buyer
    participant PO as PO Service
    participant AR as Approval Runtime
    participant A as Approver
    participant AT as Approval Task Service

    B->>PO: POST /{poId}/submit
    PO->>AR: Cancel existing runtime
    PO->>AR: Resolve effective rule and matching path
    alt Rule, path and steps exist
        PO->>AR: Create pending instance and tasks
        PO-->>B: PENDING_APPROVAL or AMENDMENT_PENDING_APPROVAL
        A->>AT: Approve, push back or reject
        AT->>AR: Update task and instance
        AT->>PO: Apply PO status and version switch
    else Routing component is absent
        PO-->>B: APPROVED and switch version when amendment
    end
```

- Existing approval runtime is cancelled before route resolution, so every resubmission creates a fresh runtime when routing applies.
- The first active rule effective for the PO business unit and `poDate` is evaluated.
- Missing rule, matching path or steps means **approval is not required** and produces immediate `APPROVED`.
- `USER` steps create one task. `ROLE` steps expand to every active user assigned to the role; no active users blocks submission. Other approver sources are rejected.
- The shared service enforces assigned user, pending task and instance state, and completion of lower approval levels. `ANY_ONE` skips peer tasks at the same level after one approval.
- Pushback and rejection skip remaining tasks and set the PO to `PUSHBACK` or `REJECTED`.
- Final amendment approval performs the same current-version switch as immediate no-route approval.

See [Approval APIs](approval-apis.md) for task discovery and action endpoints.

## Amendment Version Contract

```mermaid
flowchart TB
    V0[Original PO revision 0 current Y APPROVED] --> Create[Create amendment]
    Create --> A1[Revision 1 current N AMENDMENT_DRAFT]
    A1 --> Pending[AMENDMENT_PENDING_APPROVAL]
    Pending -->|push back| Correct[PUSHBACK]
    Correct --> Pending
    Pending -->|approve| Switch[Atomic version switch]
    Switch --> Old[Revision 0 current N AMENDED]
    Switch --> New[Revision 1 current Y APPROVED]
```

- Only an `APPROVED` current version can be amended. An `ISSUED`, partially received or fully received PO cannot start an amendment through this API.
- Only one open amendment is allowed for the root chain according to the current status query.
- The amendment receives number `{rootPoNumber}-A{revision}`, current date, incremented revision, `currentVersionFlag=N` and the supplied reason.
- Active lines and commercial adjustments are copied. Attachments and issue-history rows are **not** copied.
- The source PO remains current and approved while the amendment is drafted or pending.
- On approval, every version is marked non-current, the amendment is marked current, and the previously current version becomes `AMENDED`.
- Update of an amendment uses the ordinary `PUT /{poId}` replacement contract.

## PR Conversion Contract

| Concern | Current behavior |
|---|---|
| Eligible source | Active PR lines whose line status is exactly `APPROVED` |
| Business unit | Every selected line must belong to the supplier BU |
| Multiple PRs | Allowed when all lines share the supplier BU |
| `sourcePrId` | Set only when every selected line belongs to one PR; otherwise null |
| `lines` versus `prLineIds` | Non-empty detailed `lines` takes precedence |
| Duplicate IDs | Plain `prLineIds` are silently de-duplicated; duplicate detailed lines are rejected |
| PO quantity and dates | Copied from PR lines; partial quantity conversion is not supported |
| Pricing | Effective supplier-item price wins; PR estimated unit price is fallback |
| Taxes | Detailed line rates are used; ID-only selection defaults all tax rates to zero |
| Source update | Selected PR lines become `CONVERTED_TO_PO`; PR header follows when no open active lines remain |
| PR audit | Conversion currently writes no PR status-history row |

!!! danger "Concurrent conversion"
    Eligibility is checked before conversion updates and there is no optimistic version or conditional status update. Two concurrent conversions can both read the same approved PR line before either marks it converted. Clients must serialize conversion and the backend should eventually add a locking or compare-and-set safeguard.

## Pricing, Tax And Adjustment Semantics

### Price precedence

| Creation mode | First choice | Fallback | Final fallback |
|---|---|---|---|
| Direct PO | Request `unitPrice` | Effective supplier-item offered price | Zero |
| From PR | Effective supplier-item offered price | PR estimated unit price | Zero |

Supplier pricing must match supplier, item and purchase UOM, be active and effective on `poDate`. Preferred mapping sorts first, followed by latest effective date and identifier.

### Calculation formulas

```text
lineAmount = quantity * unitPrice
lineTax = lineAmount * taxRate / 100
lineTotal = lineAmount + CGST + SGST + IGST

chargeBase = sum(CHARGE adjustment amounts)
discountBase = sum(DISCOUNT adjustment amounts)
taxableAmount = sum(lineAmount) + chargeBase - discountBase
headerTax = sum(line taxes) + charge taxes - discount taxes
totalAmount = taxableAmount + header CGST + header SGST + header IGST
```

- Taxable adjustments calculate tax on their own amount. Non-taxable adjustments force all three rates to zero.
- `chargeAmount` and `discountAmount` in the response exclude adjustment tax.
- A positive legacy `chargeAmount` becomes one non-taxable `CHARGE` / `OTHER` row only when `adjustments` is empty. When adjustment rows are supplied, the legacy field is ignored.
- Adjustment amount must be greater than zero even though DTO validation permits zero.
- The service does not enforce a maximum tax rate, mutual exclusion between CGST/SGST and IGST, currency precision or explicit rounding.
- Currency is trimmed and uppercased. Direct and from-PR creation default blank currency to `INR`; the service does not validate a currency reference or use BU default currency.
- Required date is optional and not validated against `poDate` or current date.
- UOM must be active, but the service does not validate that it is the item primary UOM or configured alternate UOM.

!!! warning "Update is full replacement"
    `PUT /{poId}` deactivates all active lines and adjustments and inserts the submitted sets. Omitted rows do not remain active, and replacement lines receive new identifiers. Business unit cannot change, but supplier may change to another eligible supplier in the same BU.

## Supplier Issue Semantics

Issue is an auditable manual distribution event, not a delivery engine.

- Only the `APPROVED` current version can be issued.
- `issueDate` defaults to the current date and has no past/future validation.
- Recipient name and remarks are optional; recipient email is optional but validated when supplied.
- `pdfAttachedFlag` is normalized to `Y` only for case-insensitive `Y`; all other values become `N`. The service does not verify that a PDF attachment exists.
- `deliveryStatusCode` is always stored as `MANUAL`. No email, PDF generation, webhook or supplier acknowledgement is performed.
- Issue number is calculated as current maximum plus one for the PO. After insertion, PO status becomes `ISSUED`.
- Issue history is returned in descending issue-number order.

## Authorization And Query Semantics

| Operation | Permission and scope |
|---|---|
| Detail, attachments, issue/status history | `PO_VIEW` plus parent BU access |
| List, page and issued trend | Any of `PO_VIEW`, `GRN_VIEW`, `GRN_CREATE`, then BU filtering |
| Create/update/amend/submit/issue | Command permission plus BU access; response reload additionally requires `PO_VIEW` |
| Attachment change | `PO_UPDATE`, BU access and editable status; no creator/owner restriction |

List filters accept BU, supplier, active `PO_STATUS` and search text. Search matches PO number, supplier code/name and source PR number. Page defaults to `0` and size `25`, caps size at `100`, and computes visible totals in memory when BU is omitted.

Issued trend defaults to five months and clamps the range to one through twelve. It groups issued PO total amount by issue month, returns zero-value months, applies supplier/search filters, and filters inaccessible BUs in service when no BU is selected.

## Number Generation

Direct and from-PR creation require an effective number rule for the BU, module `PURCHASING` and transaction `PURCHASE_ORDER`. The sequence is incremented through `LAST_INSERT_ID`, then composed from prefix, optional year, optional month and zero-padded sequence. Amendments derive their number from the root PO and do not consume the document-number sequence.

!!! danger "Retry discipline"
    The API has no idempotency key. After an uncertain create response, search before retrying. Blind retries can create duplicate POs even though generated PO numbers remain unique.

## Transaction And Storage Consistency

| Operation | Transactional database work | External or concurrency concern |
|---|---|---|
| Create | Number sequence, header, lines, adjustments and history | No idempotency key |
| From PR | PO creation plus PR line/header conversion | Concurrent conversion can duplicate source usage |
| Update | Header and full child replacement | No optimistic-lock version; last committed replacement can win |
| Create amendment | Copy version, children and history | Open-amendment check is not protected by explicit locking |
| Submit | Runtime cancellation/creation, status, version switch and history | Missing route auto-approves |
| Issue | Issue row, status and history | `MAX + 1` issue numbering and status check are not explicitly locked |
| Upload attachment | File store followed by metadata insert | Database failure can leave orphan file |
| Delete attachment | Metadata deactivation followed by file deletion before commit | Commit failure can leave active metadata for a deleted file |

Attachments use `storeAny`, accepting any MIME type within configured size. Default maximum is **5,242,880 bytes (5 MiB)** and default local root is `/var/lib/unif-scm/uploads`; deployments can override both.

## Status History Contract

PO status history is returned newest first. Expected action codes include `CREATE`, `UPDATE`, `SUBMIT`, `RESUBMIT`, `APPROVE`, `PUSHBACK`, `REJECT`, `AMENDMENT_CREATED`, `AMEND`, `AMENDED`, `ISSUE` and downstream `RECEIVE`. Approval-task history remains the source for level-by-level approver actions.

## Error And Retry Guide

| HTTP outcome | Typical causes | Recommended handling |
|---|---|---|
| `400 Bad Request` | Bean validation, invalid status, ineligible supplier/item/UOM, invalid adjustment, unsupported approver source or invalid lifecycle action | Correct input or configuration; do not retry unchanged |
| `401 Unauthorized` | Missing or invalid bearer token | Reauthenticate |
| `403 Forbidden` | Missing permission or inaccessible BU | Refresh security profile and verify role grants |
| `404 Not Found` | Missing PO, supplier, item, UOM, attachment or stored file | Refresh source data |
| `409 Conflict` | Missing effective number rule or approval task state conflict | Resolve configuration or reload workflow state |
| `500 Internal Server Error` | Storage or unexpected persistence failure | Capture request context and inspect service logs before retry |

## Integration Verification Matrix

| Scenario | Expected verification |
|---|---|
| Direct create with explicit price | Request price wins supplier mapping; totals match formulas |
| Direct create with null price | Effective supplier mapping used, otherwise zero |
| From-PR detailed conversion | Tax rates persist and selected PR lines convert |
| Multi-PR conversion | PO `sourcePrId` is null; every source line converts |
| Create response without `PO_VIEW` | Transaction rolls back when response reload is forbidden |
| Submit with approval route | Correct standard or amendment pending status and tasks |
| Submit without route | Immediate approval; amendment version switch occurs |
| Amendment creation | Lines and adjustments copied; files/issues not copied |
| Final amendment approval | New version current and old version `AMENDED` |
| Issue without actual PDF | Flag is metadata only; no file verification or delivery occurs |
| PO list with GRN permission only | List/page/trend allowed, but PO detail endpoint still requires `PO_VIEW` |
| Partial and final GRN | PO becomes `PARTIALLY_RECEIVED`, then `FULLY_RECEIVED` |
| Concurrent edit/conversion/issue | Client serialization required because no optimistic version check |

## Related Documentation

- [Transaction API Index](transaction-apis.md)
- [Purchase Requisition APIs](purchase-requisition-apis.md)
- [Approval APIs](approval-apis.md)
- [Goods Receipt Note APIs](goods-receipt-note-apis.md)
- [Supplier Invoice APIs](supplier-invoice-apis.md)
- [Master Data APIs](master-data-apis.md)
- [Purchase Orders User Manual](../user-manual/purchasing/purchase-orders.md)

## Verification Evidence

??? quote "Evidence sources"

    | Evidence | Source |
    |---|---|
    | PO endpoints | `PurchaseOrderController.java` |
    | PO permissions, validation, workflow and approval integration | `PurchaseOrderServiceImpl.java` |
    | PO SQL and DB impact | `PurchaseOrderMapper.java` |
    | PO request/response DTOs | `dto/purchasing/*PurchaseOrder*.java`, `SubmitPurchaseOrderRequest.java`, `IssuePurchaseOrderRequest.java` |
    | Shared approval actions and amendment version switch | `ApprovalTaskServiceImpl.java` |
    | Downstream receipt statuses and history | `GrnServiceImpl.java`, `GrnMapper.java` |
    | Attachment storage behavior and limits | `LocalFileStorageService.java`, `ScmStorageProperties.java` |
    | PO frontend API usage | `src/api/scm/purchaseOrders.ts` |
    | PO frontend workflow and UI permissions | `src/pages/PurchaseOrderPage.tsx`, `src/types/purchaseOrder.ts` |
    | Verified implementation snapshot | Local `UNIF_SCM_Service` workspace (verified 2026-07-19) |
    | Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
    
!!! warning "Documentation rule"
    Do not add transaction endpoints here from inventory alone. Verify each endpoint from backend controller, service, mapper, DTOs, frontend usage and active permissions before documenting it.

    Every `POST` endpoint must include an example request. JSON property names must match the backend request DTO exactly; multipart part and parameter names must match the controller signature.

    Every endpoint must include a service-processing explanation verified against the pushed service and mapper implementation. Document actual validation, defaults, status transitions, persistence flow and rejection conditions without inferring unimplemented behavior.
