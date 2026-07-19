# Purchase Requisition APIs

Purchase Requisition APIs manage demand capture from requester-owned draft through approval and downstream Purchase Order conversion. The controller exposes **12 endpoints** under `/api/scm/purchasing/requisitions`; approval decisions are deliberately handled by the shared Approval Task APIs rather than by this controller.

!!! warning "Transaction boundary"
    A Purchase Requisition expresses an internal requirement. It does not reserve stock, create a supplier commitment, post accounting, or move inventory. Those effects belong to downstream Purchase Order, receipt, invoice and inventory services.

## Runtime Context

| Concern | Implementation |
|---|---|
| Controller | `PurchaseRequisitionController` |
| Service | `PurchaseRequisitionServiceImpl` |
| Mapper | `PurchaseRequisitionMapper` |
| Base route | `/api/scm/purchasing/requisitions` |
| Transaction type | `PURCHASE_REQUISITION` |
| Approval module | `SCM` |
| Status reference type | `PR_STATUS` |
| Numbering context | Module `PURCHASING`, transaction `PURCHASE_REQUISITION` |
| Primary tables | `scm_pr_header`, `scm_pr_line`, `scm_pr_attachment`, `scm_pr_status_history` |
| Shared workflow tables | Approval rule, path, step, instance and task tables |
| File namespace | `purchase-requisitions/{prId}` |

```mermaid
flowchart TB
    Client[SCM UI or API client] --> Gateway[OAuth2 resource server and API gateway]
    Gateway --> Controller[PurchaseRequisitionController]
    Controller --> Service[PurchaseRequisitionServiceImpl]
    Service --> Auth[SCM permission and BU authorization]
    Service --> Master[BU, item, UOM, reference and numbering masters]
    Service --> PR[(PR header, lines and history)]
    Service --> Approval[(Approval rules, instances and tasks)]
    Service --> Storage[Configured attachment storage]
    ApprovalTask[Shared Approval Task APIs] --> Approval
    ApprovalTask --> PR
    PurchaseOrder[Purchase Order conversion] --> PR
```

## Recommended Caller Sequence

1. Load accessible business units and purchasing-enabled item lookups.
2. Create a `DRAFT` requisition with one or more lines.
3. Upload supporting attachments while the PR remains editable.
4. Update the draft as needed; each update replaces the active line set.
5. Submit the PR. Inspect the returned status instead of assuming approval is required.
6. When status is `PENDING_APPROVAL`, use the shared Approval Task APIs for approval, pushback or rejection.
7. On `PUSHBACK`, update and resubmit the PR.
8. Use status history and approval-task history for audit presentation.
9. Convert approved lines through the Purchase Order API; do not alter PR line status directly.

## Purchase Requisition Permission Notes

Purchase Requisition APIs use `PurchaseRequisitionController` with base path `/api/scm/purchasing/requisitions`.

| Operation | Backend Permission | Additional Scope / UI Behavior |
|---|---|---|
| Create PR | `PR_CREATE`; response reload also requires `PR_VIEW` | Requires active BU and current user BU access. UI shows New PR only with `PR_CREATE`. |
| Update PR | `PR_UPDATE`; response reload also requires `PR_VIEW` | Only requester can update; only `DRAFT` or `PUSHBACK` PRs can be edited. |
| Submit PR | `PR_SUBMIT`; response reload also requires `PR_VIEW` | Only requester can submit; only `DRAFT` or `PUSHBACK` PRs can be submitted. |
| View/list PR | `PR_VIEW` | Requires BU access. Non-bypass users see only their own PRs, except assigned approvers can view detail. |
| Attachments | `PR_VIEW` to read/download; `PR_UPDATE` to upload/delete | Upload/delete only by requester and only while PR is `DRAFT` or `PUSHBACK`. |
| Status history | `PR_VIEW` | Same detail visibility rules as PR detail. |

PR list visibility can be widened for system/admin/purchasing/auditor roles and selected PO/security permissions through the service's PR scope bypass logic.

## Lifecycle at a Glance

=== "Draft and correction"

    A new requisition starts in `DRAFT`. Only its requester can edit it. A pushed-back requisition remains editable and can be corrected before resubmission.

=== "Approval"

    Submission creates approval runtime when an effective rule, matching path and steps exist. Without an applicable route, the requisition becomes `APPROVED` immediately.

=== "Purchase-order conversion"

    Approved PR lines can be selected for PO creation. Individual lines become `CONVERTED_TO_PO`; the PR header is converted after no open lines remain.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_APPROVAL: submit with approval route
    DRAFT --> APPROVED: submit without approval route
    PENDING_APPROVAL --> APPROVED: approve
    PENDING_APPROVAL --> PUSHBACK: push back
    PENDING_APPROVAL --> REJECTED: reject
    PUSHBACK --> PENDING_APPROVAL: correct and resubmit
    APPROVED --> CONVERTED_TO_PO: all active lines converted
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>12</strong> endpoints</span>
<span><strong>7</strong> GET</span>
<span><strong>3</strong> POST</span>
<span><strong>1</strong> PUT</span>
<span><strong>1</strong> DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-file-edit-outline: **Create and Maintain**  
<small>Draft creation and requester correction</small>

</div>

<a class="api-directory-link" href="#create-purchase-requisition"><span class="api-method" data-method="POST">POST</span><span><strong>Create Requisition</strong><code>/api/scm/purchasing/requisitions</code></span></a>
<a class="api-directory-link" href="#update-purchase-requisition"><span class="api-method" data-method="PUT">PUT</span><span><strong>Update Requisition</strong><code>/api/scm/purchasing/requisitions/{prId}</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-transit-connection-variant: **Workflow Actions**  
<small>Submit and resubmit for approval</small>

</div>

<a class="api-directory-link" href="#submit-purchase-requisition"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Requisition</strong><code>/api/scm/purchasing/requisitions/{prId}/submit</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-database-search-outline: **Queries and Dashboard**  
<small>Detail, lists, pages and due dates</small>

</div>

<a class="api-directory-link" href="#get-due-soon-summary"><span class="api-method" data-method="GET">GET</span><span><strong>Get Due Soon</strong><code>/api/scm/purchasing/requisitions/due-soon</code></span></a>
<a class="api-directory-link" href="#get-purchase-requisition-by-id"><span class="api-method" data-method="GET">GET</span><span><strong>Get Requisition</strong><code>/api/scm/purchasing/requisitions/{prId}</code></span></a>
<a class="api-directory-link" href="#list-purchase-requisitions"><span class="api-method" data-method="GET">GET</span><span><strong>List Requisitions</strong><code>/api/scm/purchasing/requisitions</code></span></a>
<a class="api-directory-link" href="#list-purchase-requisitions-page"><span class="api-method" data-method="GET">GET</span><span><strong>Page Requisitions</strong><code>/api/scm/purchasing/requisitions/page</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-paperclip: **Attachments**  
<small>Metadata, upload and file access</small>

</div>

<a class="api-directory-link" href="#get-pr-attachments"><span class="api-method" data-method="GET">GET</span><span><strong>Get Attachments</strong><code>/api/scm/purchasing/requisitions/{prId}/attachments</code></span></a>
<a class="api-directory-link" href="#upload-pr-attachment"><span class="api-method" data-method="POST">POST</span><span><strong>Upload Attachment</strong><code>/api/scm/purchasing/requisitions/{prId}/attachments</code></span></a>
<a class="api-directory-link" href="#download-pr-attachment"><span class="api-method" data-method="GET">GET</span><span><strong>Download Attachment</strong><code>/api/scm/purchasing/requisitions/attachments/{attachmentId}/download</code></span></a>
<a class="api-directory-link" href="#delete-pr-attachment"><span class="api-method" data-method="DELETE">DELETE</span><span><strong>Delete Attachment</strong><code>/api/scm/purchasing/requisitions/attachments/{attachmentId}</code></span></a>

</section>

<section class="api-directory-group" markdown>

<div class="api-directory-group__heading" markdown>

:material-history: **History**  
<small>Requisition lifecycle audit trail</small>

</div>

<a class="api-directory-link" href="#get-pr-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/purchasing/requisitions/{prId}/status-history</code></span></a>

</section>

</div>

## Create and Maintain

### Create Purchase Requisition

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/requisitions</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_CREATE`; response reload also requires `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `PurchaseRequisitionServiceImpl.create`
    - **Frontend:** `createPurchaseRequisition(payload)`; also used before immediate submit in `createSubmitMut`

??? info "Database impact"
    Reads BU and document number rule; increments `scm_document_number_rule`; inserts `scm_pr_header`, `scm_pr_line`, `scm_pr_status_history`

!!! abstract "Request contract"
    Body: `CreatePurchaseRequisitionRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `businessUnitId` | `Long` | Required; BU must be active and current user must have BU access |
| `requiredDate` | `LocalDate` | Required; cannot be before PR date/current date |
| `currencyCode` | `String` | Optional, max 10; defaults to BU default currency when blank |
| `justification` | `String` | Optional, max 1000 |
| `lines` | `List<PurchaseRequisitionLineRequest>` | Required non-empty list |

Line request fields:

| Field | Type | Validation / Behavior |
|---|---|---|
| `itemId` | `Long` | Required; item must be active and purchasing enabled |
| `itemDescription` | `String` | Optional, max 500 |
| `uomId` | `Long` | Required; UOM must be active |
| `quantity` | `BigDecimal` | Required, minimum `0.0001` |
| `estimatedUnitPrice` | `BigDecimal` | Optional, minimum `0.0000`; missing price contributes zero to total |
| `requiredDate` | `LocalDate` | Required; cannot be before today |

??? example "Example request"

    ```json
    {
      "businessUnitId": 10,
      "requiredDate": "2026-07-15",
      "currencyCode": "INR",
      "justification": "Office supplies for July onboarding",
      "lines": [
        {
          "itemId": 501,
          "itemDescription": "A4 paper pack",
          "uomId": 3,
          "quantity": 25,
          "estimatedUnitPrice": 275.50,
          "requiredDate": "2026-07-15"
        }
      ]
    }
    ```


??? note "Service processing logic"

    1. Requires `PR_CREATE`, loads an active business unit, and verifies that the current user can access it.
    2. Uses the current date as `prDate` and rejects a header required date before that date. It records the current username as requester.
    3. Generates the PR number from the active `PURCHASING` / `PURCHASE_REQUISITION` numbering rule. A blank currency uses the business-unit default; justification is trimmed; status starts as `DRAFT`.
    4. Calculates the header total as quantity multiplied by estimated unit price for each line; a missing estimated price contributes zero.
    5. Inserts each line after validating an active purchasing-enabled item in the same BU, an active UOM, and a line required date that is not before today. Lines inherit `DRAFT` status.
    6. Writes `CREATE` status history and reloads the response through `get(...)`, which also enforces `PR_VIEW`, BU access and detail visibility.

    **Rejects when:** command or response-view permission fails; the BU, item or UOM is missing/inactive; an item belongs to another BU; a required date is invalid; or no active numbering rule exists.

!!! success "Successful response"
    Data: `PurchaseRequisitionResponse`.

### Update Purchase Requisition

<div class="api-endpoint-route">
  <span class="api-method" data-method="PUT">PUT</span>
  <code>/api/scm/purchasing/requisitions/{prId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_UPDATE`; response reload also requires `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `update`
    - **Service:** `PurchaseRequisitionServiceImpl.update`
    - **Frontend:** `updatePurchaseRequisition(prId, payload)`

??? info "Database impact"
    Reads `scm_pr_header` and active lines; updates header; deactivates old active lines; inserts replacement `scm_pr_line` rows; inserts `scm_pr_status_history`

!!! abstract "Path parameters"
    `prId`.

!!! abstract "Request contract"
    Body: `UpdatePurchaseRequisitionRequest`. Same as create except `businessUnitId` is not accepted. Existing PR business unit and PR number are retained.


??? example "Example request"

    ```json
    {
      "requiredDate": "2026-07-20",
      "currencyCode": "INR",
      "justification": "Updated requirement after approver feedback",
      "lines": [
        {
          "itemId": 501,
          "itemDescription": "A4 paper pack",
          "uomId": 3,
          "quantity": 30,
          "estimatedUnitPrice": 275.50,
          "requiredDate": "2026-07-20"
        }
      ]
    }
    ```

!!! tip "Workflow behavior"
    Only the requester can update, and only when status is `DRAFT` or `PUSHBACK`. When updating a pushed-back PR, the service writes a correction summary to status history.


??? note "Service processing logic"

    1. Requires `PR_UPDATE`, loads the PR, verifies BU access, and confirms that the current user is the original requester.
    2. Allows updates only in `DRAFT` or `PUSHBACK`. The header required date cannot precede the original PR date.
    3. Loads existing lines and calculates a detailed correction summary for pushed-back PRs; otherwise history uses a general correction message.
    4. Retains the existing currency when the request value is blank, trims justification, and recalculates the total from submitted lines.
    5. Updates the header, deactivates old lines, validates and inserts replacement lines with the unchanged PR status, and writes `UPDATE` history.
    6. Reloads through `get(...)`, which also requires `PR_VIEW` and detail access.

    **Rejects when:** the caller is not the requester; status is not editable; BU access fails; header or line dates are invalid; item/UOM validation fails; or final response visibility is unavailable.

!!! success "Successful response"
    Data: `PurchaseRequisitionResponse`.

## Workflow Actions

### Submit Purchase Requisition

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/requisitions/{prId}/submit</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_SUBMIT`; response reload also requires `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `PurchaseRequisitionServiceImpl.submit`
    - **Frontend:** `submitPurchaseRequisition(prId, payload)`; used for normal submit and resubmit after pushback

??? info "Database impact"
    Reads header, lines and approval rule/path/steps; cancels existing approval runtime; may insert approval instance/tasks; updates `scm_pr_header`, `scm_pr_line`, `scm_pr_status_history`

!!! abstract "Request contract"
    Body: `SubmitPurchaseRequisitionRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `remarks` | `String` | Optional, max 1000; stored in PR status history |

??? example "Example request"

    ```json
    {
      "remarks": "Submitted after reviewing quantities and required dates"
    }
    ```

#### Approval routing outcomes

| Condition | Resulting Status |
|---|---|
| Effective approval rule, matching path and steps exist | `PENDING_APPROVAL` |
| No approval rule/path/steps found | `APPROVED` |

!!! tip "Workflow behavior"
    Only requester can submit. PR must be `DRAFT` or `PUSHBACK`, and it must have at least one active line.


??? note "Service processing logic"

    1. Requires `PR_SUBMIT`, loads the PR, verifies BU access, and confirms that the caller is the requester.
    2. Allows submission only from `DRAFT` or `PUSHBACK` and requires at least one active line.
    3. Cancels existing approval runtime, finds an effective rule for the PR date, evaluates a matching path, and loads its steps.
    4. When routing exists, creates a pending approval instance and user- or role-based tasks; otherwise no approval runtime is created.
    5. Sets both header and active-line status to `PENDING_APPROVAL` when routing exists or directly to `APPROVED` when it does not.
    6. Writes `SUBMIT` or `RESUBMIT` history with trimmed remarks and reloads through `get(...)`, which also enforces `PR_VIEW` and detail access.

    **Rejects when:** the caller is not the requester; status or BU access is invalid; no active lines exist; a role step has no active users; an approver source is unsupported; or final response visibility fails.

!!! success "Successful response"
    Data: `PurchaseRequisitionResponse`.

## Queries and Dashboard

### Get Due Soon Summary

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/due-soon</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getDueSoon`
    - **Service:** `PurchaseRequisitionServiceImpl.getDueSoon`
    - **Frontend:** `getPurchaseRequisitionDueSoon(params?)` for dashboard card

??? info "Database impact"
    Reads active `scm_pr_header`; applies BU/requester visibility and due-date window aggregation in service

#### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `businessUnitId` | `Long` | No | Requires BU access when supplied |
| `searchText` | `String` | No | Same search as PR list |
| `days` | `Integer` | No | Defaults to 7, capped at 14 |


??? note "Service processing logic"

    1. Requires `PR_VIEW` and validates an optional business-unit filter.
    2. Defaults the window to `7` days, treats non-positive values as `7`, and caps the requested window at `14` days.
    3. Initializes every date from today through the end of the window with a zero count.
    4. Applies requester scope: bypass users may see the wider permitted set, while other users are forced to their own username.
    5. Filters active PR headers by BU access, requester visibility, required date in the window, and status; `REJECTED`, `CANCELLED` and `CLOSED` are excluded.
    6. Returns one row per date, including zero counts, with labels `Today`, `Tomorrow` or the short English weekday.

    **Rejects when:** `PR_VIEW` is missing or the selected business unit is inaccessible.

!!! success "Successful response"
    Data: `List<PurchaseRequisitionDueSoonResponse>` with `dueDate`, `dayLabel`, `count`.

### Get Purchase Requisition By ID

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/{prId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `PurchaseRequisitionServiceImpl.get`
    - **Frontend:** `getPurchaseRequisition(prId)`

??? info "Database impact"
    Reads `scm_pr_header`, `scm_business_unit`, `scm_pr_line`, `scm_item_master`, `scm_uom`


!!! warning "Data visibility"
    Requires BU access and either requester visibility, bypass scope, or assigned approval task visibility.


??? note "Service processing logic"

    1. Requires `PR_VIEW` and loads the PR header.
    2. Verifies access to the owning business unit.
    3. Allows detail when the caller has bypass scope, is the requester, or has an assigned approval task for this PR.
    4. Loads active lines and maps the complete response.

    **Rejects when:** the PR is missing, BU access is denied, or the caller is neither visible by scope nor an assigned approver.

!!! success "Successful response"
    Data: `PurchaseRequisitionResponse`.

### List Purchase Requisitions

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `PurchaseRequisitionServiceImpl.getAll`
    - **Frontend:** `getPurchaseRequisitions(params?)`; current page mainly uses paged endpoint

??? info "Database impact"
    Reads active `scm_pr_header`; loads active lines for returned headers

#### Query parameters

| Name | Type | Required | Notes |
|---|---|---|---|
| `businessUnitId` | `Long` | No | Requires BU access when supplied |
| `statusCode` | `String` | No | Validated against active `PR_STATUS` reference values |
| `requesterUserName` | `String` | No | Honored only when current user can bypass PR requester scope |
| `searchText` | `String` | No | Matches PR number, justification or BU code |


??? note "Service processing logic"

    1. Requires `PR_VIEW` and validates an optional business-unit filter.
    2. Normalizes a supplied status and validates it against active `PR_STATUS` reference values; search text is trimmed.
    3. Bypass users may supply a requester filter or leave it blank. Other users are always filtered to their own username, regardless of the requested value.
    4. Reads active headers, filters rows outside accessible BUs when no BU is supplied, and applies requester/bypass visibility. Assigned-approver access does not widen this list.
    5. Loads active lines for each visible header and maps the response list.

    **Rejects when:** view permission, BU access or active status validation fails.

!!! success "Successful response"
    Data: `List<PurchaseRequisitionResponse>`.

### List Purchase Requisitions Page

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/page</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `PurchaseRequisitionServiceImpl.getPage`
    - **Frontend:** `getPurchaseRequisitionsPage(params?)` in `PurchaseRequisitionPage`

??? info "Database impact"
    Counts and reads active `scm_pr_header`; loads active lines for returned headers

!!! abstract "Pagination parameters"
    `page`, `size`. The service normalizes invalid page values to `0`, defaults size to `25`, and caps size at `100`.


??? note "Service processing logic"

    1. Uses the same `PR_VIEW`, BU, status, requester-scope and search rules as the non-paged list.
    2. Normalizes a missing or negative page to `0`, defaults invalid or missing size to `25`, and caps size at `100`.
    3. When no BU is selected, loads matching headers, filters by BU and requester visibility, then applies pagination in memory so the total reflects visible rows.
    4. When a BU is selected, uses mapper count and page queries, then applies PR visibility to page content.
    5. Loads active lines and returns `PagedResponse` content and metadata.

    **Rejects when:** view permission, selected BU access or active status validation fails.

!!! success "Successful response"
    Data: `PagedResponse<PurchaseRequisitionResponse>`.

## Attachments

### Get PR Attachments

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/{prId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getAttachments`
    - **Service:** `PurchaseRequisitionServiceImpl.getAttachments`
    - **Frontend:** `getPurchaseRequisitionAttachments(prId)`

??? info "Database impact"
    Reads `scm_pr_header` and active `scm_pr_attachment` rows


??? note "Service processing logic"

    1. Requires `PR_VIEW`, loads the parent PR, and verifies BU access.
    2. Applies detail visibility, allowing bypass scope, requester ownership or assigned-approver access.
    3. Returns active attachment metadata ordered newest first.

    **Rejects when:** the PR is missing, BU access fails, or detail visibility is denied.

!!! success "Successful response"
    Data: `List<PurchaseRequisitionAttachmentResponse>`.

### Upload PR Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="POST">POST</span>
  <code>/api/scm/purchasing/requisitions/{prId}/attachments</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_UPDATE`

??? abstract "Implementation mapping"
    - **Controller:** `uploadAttachment`
    - **Service:** `PurchaseRequisitionServiceImpl.uploadAttachment`
    - **Frontend:** `uploadPurchaseRequisitionAttachment(prId, file, description?)`

??? info "Database impact"
    Stores file using `FileStorageService`; inserts `scm_pr_attachment`

!!! abstract "Request contract"
    Body: `multipart/form-data` with part `file` and optional request parameter `description`.


??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      -F "file=@requisition-support.pdf" \
      -F "description=Supporting requirement document" \
      "https://<host>/api/scm/purchasing/requisitions/1001/attachments"
    ```

!!! tip "Workflow behavior"
    Only requester can upload, and only while PR is `DRAFT` or `PUSHBACK`.


??? note "Service processing logic"

    1. Requires `PR_UPDATE`, loads the parent PR, verifies BU access, and confirms that the caller is the requester.
    2. Allows attachment changes only while the PR is `DRAFT` or `PUSHBACK`.
    3. Stores the file under `purchase-requisitions/{prId}` through `FileStorageService`.
    4. Inserts attachment metadata with object key, MIME type, size, trimmed description and audit values.
    5. Reloads attachments ordered newest first and returns the first row.

    **Rejects when:** requester ownership or BU access fails, status does not allow changes, or file storage fails.

!!! success "Successful response"
    Data: `PurchaseRequisitionAttachmentResponse`.

### Download PR Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/attachments/{attachmentId}/download</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `downloadAttachment`
    - **Service:** `PurchaseRequisitionServiceImpl.getAttachment`
    - **Frontend:** `getPurchaseRequisitionAttachmentDownloadUrl(attachmentId)`

??? info "Database impact"
    Reads `scm_pr_attachment` and parent `scm_pr_header`; loads binary file from configured storage


??? note "Service processing logic"

    1. Requires `PR_VIEW` and loads attachment metadata by identifier.
    2. Treats missing or inactive attachment metadata as not found.
    3. Loads the parent PR, verifies BU access, and applies requester, bypass or assigned-approver detail visibility.
    4. Loads the stored object by object key and returns it with the persisted filename and MIME type.

    **Rejects when:** the attachment or parent PR is missing, the attachment is inactive, BU access fails, or detail visibility is denied.

!!! success "Successful response"
    Body: binary `Resource` with attachment `Content-Disposition` and stored MIME type.

### Delete PR Attachment

<div class="api-endpoint-route">
  <span class="api-method" data-method="DELETE">DELETE</span>
  <code>/api/scm/purchasing/requisitions/attachments/{attachmentId}</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_UPDATE`

??? abstract "Implementation mapping"
    - **Controller:** `deleteAttachment`
    - **Service:** `PurchaseRequisitionServiceImpl.deleteAttachment`
    - **Frontend:** `deletePurchaseRequisitionAttachment(attachmentId)`

??? info "Database impact"
    Marks `scm_pr_attachment.active_flag=N`; deletes file from configured storage

!!! tip "Workflow behavior"
    Only requester can delete, and only while parent PR is `DRAFT` or `PUSHBACK`.


??? note "Service processing logic"

    1. Requires `PR_UPDATE` and loads active attachment metadata.
    2. Loads the parent PR, verifies BU access, confirms requester ownership, and permits deletion only in `DRAFT` or `PUSHBACK`.
    3. Reads the storage object key, marks the attachment inactive in the database, and deletes the stored file.

    **Rejects when:** the attachment is missing/inactive, the caller is not the requester, BU access fails, or status does not permit changes.

!!! success "Successful response"
    Data: `null`.

## History

### Get PR Status History

<div class="api-endpoint-route">
  <span class="api-method" data-method="GET">GET</span>
  <code>/api/scm/purchasing/requisitions/{prId}/status-history</code>
</div>

!!! success "Access requirement"
    Required permission: `PR_VIEW`

??? abstract "Implementation mapping"
    - **Controller:** `getStatusHistory`
    - **Service:** `PurchaseRequisitionServiceImpl.getStatusHistory`
    - **Frontend:** `getPurchaseRequisitionStatusHistory(prId)`

??? info "Database impact"
    Reads active `scm_pr_status_history` rows


??? note "Service processing logic"

    1. Requires `PR_VIEW`, loads the parent PR, and verifies BU access.
    2. Applies detail visibility, allowing bypass scope, requester ownership or assigned-approver access.
    3. Returns active status-history rows in reverse chronological order.

    **Rejects when:** the PR is missing, BU access fails, or detail visibility is denied.

!!! success "Successful response"
    Data: `List<PurchaseRequisitionStatusHistoryResponse>`.

## Response Model

??? example "PurchaseRequisitionResponse field reference"

    | Field | Type | Notes |
    |---|---|---|
    | `prId`, `prNumber` | `Long`, `String` | Primary key and generated PR number |
    | `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Owning business unit |
    | `requesterUserName` | `String` | User who created the PR |
    | `prDate`, `requiredDate` | `LocalDate` | PR date and header required date |
    | `currencyCode`, `justification` | `String` | Currency and business justification |
    | `statusCode` | `String` | PR workflow status |
    | `totalAmount` | `BigDecimal` | Sum of line quantity times estimated unit price |
    | `submittedBy`, `submittedAt` | `String`, `LocalDateTime` | Populated on submit |
    | `activeFlag` | `String` | Logical active flag |
    | `lines` | `List<PurchaseRequisitionLineResponse>` | Active PR lines |
    
    Line response fields: `prLineId`, `prId`, `lineNumber`, `itemId`, `itemCode`, `itemName`, `itemDescription`, `uomId`, `uomCode`, `uomName`, `quantity`, `estimatedUnitPrice`, `estimatedLineAmount`, `requiredDate`, `statusCode`, `activeFlag`.
    
## Purchase Requisition Functional Behavior

=== "Creation and editing"

    - **Number generation:** Uses the active `PURCHASING` / `PURCHASE_REQUISITION` rule and composes its configured prefix, year, month and sequence.
    - **Draft creation:** Records the current user as requester, calculates estimated total and stores header and lines as `DRAFT`.
    - **Requester correction:** Only the requester can edit `DRAFT` or `PUSHBACK`; old lines are deactivated and submitted lines are inserted as replacements.
    - **Date validation:** Header required date cannot precede the PR date, and line required dates cannot precede today.

=== "Approval and visibility"

    - **Submission:** Moves header and lines to `PENDING_APPROVAL` when routing exists or directly to `APPROVED` when it does not.
    - **Approval runtime:** Cancels existing runtime, resolves the effective rule and path, then creates user- or role-based tasks.
    - **List scope:** Non-bypass users see their own PRs; configured purchasing, audit, PO and security access can bypass requester scope.
    - **Detail scope:** Assigned approvers may open PR detail even when the PR is not visible in their list.

=== "Attachments and downstream use"

    - **Attachment changes:** Only the requester can upload or delete files while status is `DRAFT` or `PUSHBACK`.
    - **Storage:** Files live outside the database; `scm_pr_attachment` stores metadata and object key.
    - **Due soon:** Produces up to 14 daily buckets and excludes `REJECTED`, `CANCELLED` and `CLOSED`.
    - **PO conversion:** Approved lines are converted by Purchase Order processing; the PR header converts when no open lines remain.

## Status Ownership And Transitions

PR status is coordinated by three services. Clients must invoke business APIs instead of attempting direct status updates.

| Event | Owning service | Header result | Active-line result | PR history action |
|---|---|---|---|---|
| Create | Purchase Requisition | `DRAFT` | `DRAFT` | `CREATE` |
| Edit draft or pushback | Purchase Requisition | Unchanged | Replacement lines inherit header status | `UPDATE` |
| Submit with route | Purchase Requisition | `PENDING_APPROVAL` | `PENDING_APPROVAL` | `SUBMIT` or `RESUBMIT` |
| Submit without route | Purchase Requisition | `APPROVED` | `APPROVED` | `SUBMIT` or `RESUBMIT` |
| Final approval | Approval Task | `APPROVED` | `APPROVED` | `APPROVE` |
| Pushback | Approval Task | `PUSHBACK` | `PUSHBACK` | `PUSHBACK` |
| Rejection | Approval Task | `REJECTED` | `REJECTED` | `REJECT` |
| Convert selected line to PO | Purchase Order | Unchanged until every active line is converted | Selected lines become `CONVERTED_TO_PO` | No PR history row is currently inserted |
| Convert final open line | Purchase Order | `CONVERTED_TO_PO` | Converted lines remain `CONVERTED_TO_PO` | No PR history row is currently inserted |

!!! note "No PR cancel endpoint"
    The Purchase Requisition controller currently has no cancel, close, delete or direct approve endpoint. Although due-soon filtering recognizes `CANCELLED` and `CLOSED`, this controller does not create those transitions.

## Approval Runtime Contract

```mermaid
sequenceDiagram
    participant R as Requester
    participant PR as PR Service
    participant AR as Approval Runtime
    participant A as Approver
    participant AT as Approval Task Service

    R->>PR: POST /{prId}/submit
    PR->>AR: Cancel existing runtime
    PR->>AR: Resolve effective rule and matching path
    alt Rule, path and steps exist
        PR->>AR: Create instance and approver tasks
        PR-->>R: PENDING_APPROVAL
        A->>AT: Approve, push back or reject task
        AT->>AR: Update task and instance
        AT->>PR: Apply final PR header and line status
    else Any routing component is absent
        PR-->>R: APPROVED
    end
```

- The service resolves the first active, effective rule returned for the PR business unit and PR date.
- Existing runtime is cancelled before new route resolution. Resubmission therefore builds a fresh approval instance when routing applies.
- A missing effective rule, matching path or step list is treated as **approval not required**, not as a configuration error. The PR becomes `APPROVED` immediately.
- `USER` steps create one task for the configured username. `ROLE` steps expand to every active user assigned to the role. A role with no active users blocks submission. Other approver-source types are rejected.
- The shared Approval Task service enforces task ownership, pending state and earlier-level completion.
- In `ANY_ONE` mode, approval skips other pending tasks at the same level. Final PR approval occurs only when no pending tasks remain in the instance.
- Pushback or rejection skips remaining pending tasks, updates the approval instance and applies the same status to the PR header and active lines.

See [Approval APIs](approval-apis.md) for task discovery and action endpoints.

## Authorization And Visibility Semantics

Every operation combines permission checks with business-unit and record scope. A menu entry alone never grants API access.

| Caller condition | List visibility | Detail, attachments and history | Update, submit or attachment change |
|---|---|---|---|
| Requester with required permissions | Own PRs | Own PRs | Own `DRAFT` or `PUSHBACK` PRs |
| Assigned approver with `PR_VIEW` | Not added to ordinary PR list | Assigned PR detail, files and history | Not allowed unless also original requester |
| Bypass role or permission | Visible PRs across accessible BUs | Visible PRs across accessible BUs | Still requester-only for PR mutation |
| User without BU access | Hidden | Forbidden | Forbidden |

Bypass scope currently includes roles `SCM_SYSTEM_ADMIN`, `SCM_PURCHASING_BUYER`, `SCM_PURCHASING_MANAGER`, `SCM_PURCHASING_AUDITOR`, `SCM_PURCHASING_ADMIN`, `SCM_AUDITOR`; it also includes callers holding `PO_CREATE`, `PO_UPDATE`, `PO_SUBMIT`, `PO_VIEW` or `SECURITY_ACCESS_MANAGE`.

!!! warning "Command response permission"
    Create, update and submit call `get(...)` before returning. The caller therefore needs the command permission **and** `PR_VIEW`. A token with only `PR_CREATE`, `PR_UPDATE` or `PR_SUBMIT` can complete part of the service transaction only until response reload fails; because these methods are transactional, the database work is rolled back.

## Validation And Calculation Semantics

| Area | Current behavior |
|---|---|
| Business unit | Must exist, be active and be accessible to the caller |
| Item | Must exist, be active, have purchasing enabled and belong to the PR BU |
| UOM | Must exist and be active |
| Item-UOM relationship | The service does not currently reject a UOM different from the item primary UOM and does not apply alternate-UOM conversion |
| Header required date | Cannot be earlier than the PR date |
| Line required date | Cannot be earlier than the server current date; it is not compared with the header required date |
| Currency | Trimmed and uppercased; blank create value uses BU default; blank update value retains existing currency |
| Currency reference | The PR service does not validate currency against reference data |
| Estimated price | Optional; null contributes zero |
| Line amount | `quantity * estimatedUnitPrice`, with null price treated as zero |
| Header total | Sum of calculated line amounts |
| Rounding | No explicit currency-scale rounding is applied in this service |
| Update line identity | Existing active lines are deactivated and replacements receive new line identifiers and sequential line numbers |

!!! warning "Update is replacement, not patch"
    `PUT /{prId}` replaces the complete active line collection. Omitting an existing line removes it from the active set. Integrations must send every line that should remain.

## Number Generation

PR creation requires an effective document-number rule for the selected business unit, module `PURCHASING` and transaction `PURCHASE_REQUISITION`. The service increments the rule sequence with `LAST_INSERT_ID`, then composes the configured prefix, optional four-digit year, optional two-digit month and zero-padded sequence.

!!! danger "Configuration prerequisite"
    Missing numbering configuration returns `409 Conflict`. Clients must not generate PR numbers locally or retry creation blindly after an uncertain network result. Search by the intended business context before retrying because the API has no idempotency key.

## Transaction And Storage Consistency

| Operation | Database transaction | External side effect | Important consequence |
|---|---|---|---|
| Create | Header, lines, number sequence and history | None | Validation failure rolls back database changes |
| Update | Header, line deactivation/replacement and history | None | Concurrent edits have no optimistic version check |
| Submit | Runtime cancellation/creation, PR statuses and history | None | Route or approver expansion failure rolls back submission |
| Upload attachment | Attachment metadata insert | File is stored before metadata insert | A later database failure can leave an orphan file |
| Delete attachment | Metadata deactivation | File is deleted before transaction commit | A later commit failure can leave active metadata pointing to a missing file |

Attachment upload uses `storeAny`, so the service accepts any MIME type within the configured maximum file size. With default configuration, the limit is **5,242,880 bytes (5 MiB)** and local storage root is `/var/lib/unif-scm/uploads`. Deployments can override both values.

## Status History Contract

Status history is a PR lifecycle audit, not a complete approval-task audit. Rows are returned newest first.

| Action code | Producer | Meaning |
|---|---|---|
| `CREATE` | PR service | Draft created |
| `UPDATE` | PR service | Draft corrected or pushback changes recorded |
| `SUBMIT` | PR service | Initial submission |
| `RESUBMIT` | PR service | Submission after pushback |
| `APPROVE` | Approval Task service | Final approval completed |
| `PUSHBACK` | Approval Task service | Returned to requester |
| `REJECT` | Approval Task service | Rejected |

Use approval transaction tasks when level-by-level approver actions are required. The PR history does not currently record line or header conversion to PO.

## Error And Retry Guide

| HTTP outcome | Typical causes | Client response |
|---|---|---|
| `400 Bad Request` | Bean validation, invalid status reference, inactive or incompatible master, invalid date, empty lines, unsupported approver source | Correct request or configuration; do not retry unchanged |
| `401 Unauthorized` | Missing or invalid bearer token | Reauthenticate |
| `403 Forbidden` | Missing permission, inaccessible BU, requester restriction or invisible PR | Refresh profile and permission context; do not mask as not found |
| `404 Not Found` | Missing PR, attachment or stored file | Refresh list and attachment metadata |
| `409 Conflict` | Missing number rule or approval task state conflict | Resolve configuration or reload workflow state |
| `500 Internal Server Error` | Storage or unexpected persistence failure | Capture correlation details and inspect service logs before retry |

The API does not accept an idempotency key and PR rows have no optimistic-lock version field. Avoid parallel edits and duplicate create/upload retries. Submit is protected by lifecycle status, but a client should still disable repeated action while the first request is in flight.

## Integration Verification Matrix

| Scenario | Expected verification |
|---|---|
| Create with configured number rule | `201`, generated PR number, draft header/lines and `CREATE` history |
| Create without `PR_VIEW` | Command fails as a whole because response reload is unauthorized |
| Update pushed-back PR | Active lines replaced; `UPDATE` history contains correction summary |
| Submit with route | Pending instance/tasks created; header and lines become `PENDING_APPROVAL` |
| Submit without route | No runtime created; header and lines become `APPROVED` |
| Role step without users | Submission rejected and transactional changes rolled back |
| Approver detail access | Assigned approver can fetch detail but PR is not added to requester-scoped list |
| Due-soon default | Seven rows from today, including zero-count dates |
| Due-soon oversized window | Window capped at fourteen rows |
| Attachment after submission | Upload and delete rejected |
| Final approved line conversion | PR header and lines become `CONVERTED_TO_PO`; no PR conversion-history row |
| Concurrent update | Last committed replacement can win; client serialization is required |

## Related Documentation

- [Transaction API Index](transaction-apis.md)
- [Purchase Order APIs](purchase-order-apis.md)
- [Approval APIs](approval-apis.md)
- [Security APIs](security-apis.md)
- [Master Data APIs](master-data-apis.md)
- [Purchase Requisitions User Manual](../user-manual/purchasing/purchase-requisitions.md)

## Verification Evidence

??? quote "Evidence sources"

    | Evidence | Source |
    |---|---|
    | PR endpoints | `PurchaseRequisitionController.java` |
    | PR permissions, validation, workflow and approval integration | `PurchaseRequisitionServiceImpl.java` |
    | PR SQL and DB impact | `PurchaseRequisitionMapper.java` |
    | PR request/response DTOs | `dto/purchasing/*PurchaseRequisition*.java`, `PurchaseRequisitionLineRequest.java` |
    | Shared approval actions and final PR status | `ApprovalTaskServiceImpl.java` |
    | PR-to-PO conversion status | `PurchaseOrderServiceImpl.java`, `PurchaseOrderMapper.java` |
    | Attachment storage behavior and limits | `LocalFileStorageService.java`, `ScmStorageProperties.java` |
    | PR frontend API usage | `src/api/scm/purchaseRequisitions.ts` |
    | PR frontend workflow and UI permissions | `src/pages/PurchaseRequisitionPage.tsx`, `src/types/purchaseRequisition.ts` |
    | Verified implementation snapshot | Local `UNIF_SCM_Service` workspace (verified 2026-07-18) |
    | Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
    
!!! warning "Documentation rule"
    Do not add transaction endpoints here from inventory alone. Verify each endpoint from backend controller, service, mapper, DTOs, frontend usage and active permissions before documenting it.

    Every request-bearing endpoint must include an example whose JSON properties or multipart names match the pushed backend contract exactly.

    Every endpoint must include service-processing logic verified against the pushed service and mapper implementation, including actual validation, defaults, visibility, status transitions, persistence and rejection conditions.
