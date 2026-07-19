# Supplier Invoice APIs

## Permission Notes

Supplier Invoice APIs use `SupplierInvoiceController` with base path `/api/scm/payables/invoices`.

| Operation | Backend Permission | Additional Scope / Behavior |
|---|---|---|
| Create or update invoice | `INVOICE_CREATE`; command response also requires `INVOICE_VIEW` | Requires PO/invoice BU access. Update is limited to `MATCHED` and `PUSHBACK`. |
| Submit invoice | `INVOICE_SUBMIT`; command response also requires `INVOICE_VIEW` | Starts approval when a matching configured route exists; otherwise approves immediately. |
| Cancel invoice | `INVOICE_CREATE`; command response also requires `INVOICE_VIEW` | Blocked for pending approval, paid, partially paid, and cancelled invoices. |
| Record payment | `PAYMENT_UPDATE`; command response also requires `INVOICE_VIEW` | Only `APPROVED` and `PARTIALLY_PAID` invoices can receive payment. |
| Upload/delete payment proof | `PAYMENT_UPDATE` | Requires the payment invoice BU access. |
| View, list, report, history, payment, and download | `INVOICE_VIEW` | Requires invoice or selected BU access. |
| Upload/delete invoice attachments | `INVOICE_CREATE` | Invoice must be active and `MATCHED` or `PUSHBACK`. |

!!! warning "Command-response permission"
    Create, update, submit, mark-paid, and cancel finish by calling `get(...)`. A caller holding only the command permission can complete the database transaction but fail while the response is reloaded unless it also holds `INVOICE_VIEW`.

Active menu evidence for `/payables/invoices` maps the page to `INVOICE_CREATE`, `INVOICE_SUBMIT`, `INVOICE_VIEW`, and `PAYMENT_UPDATE`.

## Lifecycle at a Glance

=== "Matching"

    An invoice is matched to posted GRN quantities for one current, active PO. It starts in `MATCHED`; corrections replace active lines and adjustments while it remains `MATCHED` or `PUSHBACK`.

=== "Approval"

    Submit evaluates the effective `SCM` / `SUPPLIER_INVOICE` approval rule. A matching path with steps creates an approval instance and tasks and sets `PENDING_APPROVAL`; no usable route sets `APPROVED` directly.

=== "Payment"

    Payments are separate entries. A payment below the remaining balance sets `PARTIALLY_PAID`; settlement sets `PAID`. Each payment may carry one replaceable proof file.

```mermaid
sequenceDiagram
    participant UI as SCM UI
    participant INV as Supplier Invoice Service
    participant GRN as Posted GRN Lines
    participant APR as Approval Runtime
    participant PAY as Payment Ledger
    participant PO as Purchase Order

    UI->>INV: Create invoice against PO
    INV->>GRN: Validate posted, uninvoiced quantity
    INV->>INV: Store MATCHED invoice and totals
    INV->>PO: Recalculate invoice progress
    UI->>INV: Submit invoice
    INV->>APR: Resolve rule, path, and approvers
    alt Approval route exists
        APR-->>INV: Create pending tasks
        INV-->>UI: PENDING_APPROVAL
    else No usable route
        INV-->>UI: APPROVED
    end
    UI->>INV: Record payment
    INV->>PAY: Insert payment entry
    INV-->>UI: PARTIALLY_PAID or PAID
```

## Endpoint Directory

<div class="api-directory-summary">
<span><strong>22</strong> endpoints</span>
<span><strong>13</strong> GET</span>
<span><strong>6</strong> POST</span>
<span><strong>1</strong> PUT</span>
<span><strong>2</strong> DELETE</span>
</div>

<div class="api-directory" markdown>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-file-document-edit-outline: **Create and Maintain**  
<small>PO/GRN matching and corrections</small>
</div>
<a class="api-directory-link" href="#create-supplier-invoice"><span class="api-method" data-method="POST">POST</span><span><strong>Create Invoice</strong><code>/api/scm/payables/invoices</code></span></a>
<a class="api-directory-link" href="#update-supplier-invoice"><span class="api-method" data-method="PUT">PUT</span><span><strong>Update Invoice</strong><code>/api/scm/payables/invoices/{invoiceId}</code></span></a>
<a class="api-directory-link" href="#get-invoiceable-po-lines"><span class="api-method" data-method="GET">GET</span><span><strong>Get Invoiceable PO Lines</strong><code>/api/scm/payables/invoices/purchase-orders/{poId}/invoiceable-lines</code></span></a>
<a class="api-directory-link" href="#get-editable-invoice-lines"><span class="api-method" data-method="GET">GET</span><span><strong>Get Editable Lines</strong><code>/api/scm/payables/invoices/{invoiceId}/editable-lines</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-transit-connection-variant: **Workflow Actions**  
<small>Approval submission and cancellation</small>
</div>
<a class="api-directory-link" href="#submit-supplier-invoice"><span class="api-method" data-method="POST">POST</span><span><strong>Submit Invoice</strong><code>/api/scm/payables/invoices/{invoiceId}/submit</code></span></a>
<a class="api-directory-link" href="#cancel-supplier-invoice"><span class="api-method" data-method="POST">POST</span><span><strong>Cancel Invoice</strong><code>/api/scm/payables/invoices/{invoiceId}/cancel</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-cash-check: **Payments**  
<small>Settlement history and evidence</small>
</div>
<a class="api-directory-link" href="#mark-supplier-invoice-paid"><span class="api-method" data-method="POST">POST</span><span><strong>Record Payment</strong><code>/api/scm/payables/invoices/{invoiceId}/mark-paid</code></span></a>
<a class="api-directory-link" href="#get-supplier-invoice-payments"><span class="api-method" data-method="GET">GET</span><span><strong>Get Payments</strong><code>/api/scm/payables/invoices/{invoiceId}/payments</code></span></a>
<a class="api-directory-link" href="#upload-payment-proof"><span class="api-method" data-method="POST">POST</span><span><strong>Upload Payment Proof</strong><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof</code></span></a>
<a class="api-directory-link" href="#download-payment-proof"><span class="api-method" data-method="GET">GET</span><span><strong>Download Payment Proof</strong><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof/download</code></span></a>
<a class="api-directory-link" href="#delete-payment-proof"><span class="api-method" data-method="DELETE">DELETE</span><span><strong>Delete Payment Proof</strong><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-database-search-outline: **Queries and Reporting**  
<small>Invoice views, dashboard, balances, and statement</small>
</div>
<a class="api-directory-link" href="#get-supplier-invoice-by-id"><span class="api-method" data-method="GET">GET</span><span><strong>Get Invoice</strong><code>/api/scm/payables/invoices/{invoiceId}</code></span></a>
<a class="api-directory-link" href="#list-supplier-invoices"><span class="api-method" data-method="GET">GET</span><span><strong>List Invoices</strong><code>/api/scm/payables/invoices</code></span></a>
<a class="api-directory-link" href="#list-supplier-invoices-page"><span class="api-method" data-method="GET">GET</span><span><strong>Page Invoices</strong><code>/api/scm/payables/invoices/page</code></span></a>
<a class="api-directory-link" href="#get-supplier-invoice-summary"><span class="api-method" data-method="GET">GET</span><span><strong>Get Summary</strong><code>/api/scm/payables/invoices/summary</code></span></a>
<a class="api-directory-link" href="#get-supplier-payable-balances"><span class="api-method" data-method="GET">GET</span><span><strong>Get Supplier Balances</strong><code>/api/scm/payables/invoices/supplier-balances</code></span></a>
<a class="api-directory-link" href="#get-supplier-payment-statement"><span class="api-method" data-method="GET">GET</span><span><strong>Get Supplier Statement</strong><code>/api/scm/payables/invoices/supplier-statement</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-paperclip: **Invoice Attachments**  
<small>Supplier bill supporting files</small>
</div>
<a class="api-directory-link" href="#get-supplier-invoice-attachments"><span class="api-method" data-method="GET">GET</span><span><strong>Get Attachments</strong><code>/api/scm/payables/invoices/{invoiceId}/attachments</code></span></a>
<a class="api-directory-link" href="#upload-supplier-invoice-attachment"><span class="api-method" data-method="POST">POST</span><span><strong>Upload Attachment</strong><code>/api/scm/payables/invoices/{invoiceId}/attachments</code></span></a>
<a class="api-directory-link" href="#download-supplier-invoice-attachment"><span class="api-method" data-method="GET">GET</span><span><strong>Download Attachment</strong><code>/api/scm/payables/invoices/attachments/{attachmentId}/download</code></span></a>
<a class="api-directory-link" href="#delete-supplier-invoice-attachment"><span class="api-method" data-method="DELETE">DELETE</span><span><strong>Delete Attachment</strong><code>/api/scm/payables/invoices/attachments/{attachmentId}</code></span></a>
</section>

<section class="api-directory-group" markdown>
<div class="api-directory-group__heading" markdown>
:material-history: **History**  
<small>Invoice lifecycle audit trail</small>
</div>
<a class="api-directory-link" href="#get-supplier-invoice-status-history"><span class="api-method" data-method="GET">GET</span><span><strong>Get Status History</strong><code>/api/scm/payables/invoices/{invoiceId}/status-history</code></span></a>
</section>
</div>

## Create and Maintain

### Create Supplier Invoice

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE`; response reload also requires `INVOICE_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `create`
    - **Service:** `SupplierInvoiceServiceImpl.create`
    - **Frontend:** `createSupplierInvoice(payload)` from `SupplierInvoicePage`

??? info "Database impact"
    Reads the current PO, posted GRN/stock-ledger lines, prior effective invoice quantities, supplier invoice uniqueness, and numbering rule; inserts header, lines, adjustments, and `CREATE` history; increments the number rule and recalculates PO invoice status.

!!! abstract "Request contract"
    Body: `CreateSupplierInvoiceRequest`.

| Field | Type | Validation / Behavior |
|---|---|---|
| `poId` | `Long` | Required; current active PO with posted GRN quantity pending invoice |
| `supplierInvoiceNumber` | `String` | Required, max 100; uppercased and unique for the supplier |
| `supplierInvoiceDate` | `LocalDate` | Required |
| `invoiceDate` | `LocalDate` | Optional; defaults to today |
| `chargeAmount` | `BigDecimal` | Optional legacy charge; used as non-taxable `OTHER` only when adjustments are empty |
| `adjustments` | `List<SupplierInvoiceAdjustmentRequest>` | Optional charges and discounts |
| `remarks` | `String` | Optional, max 1000 |
| `lines` | `List<CreateSupplierInvoiceLineRequest>` | Required, non-empty |

Line fields are exactly `grnLineId`, `invoiceQuantity`, and `remarks`. Adjustment fields are exactly `adjustmentTypeCode`, `chargeCode`, `description`, `amount`, `taxableFlag`, `cgstRate`, `sgstRate`, `igstRate`, and `remarks`.

??? example "Example request"

    ```json
    {
      "poId": 9001,
      "supplierInvoiceNumber": "SUP-INV-2026-0145",
      "supplierInvoiceDate": "2026-07-08",
      "invoiceDate": "2026-07-08",
      "chargeAmount": 0,
      "adjustments": [
        {
          "adjustmentTypeCode": "CHARGE",
          "chargeCode": "FREIGHT",
          "description": "Freight as per supplier invoice",
          "amount": 250,
          "taxableFlag": "N",
          "cgstRate": 0,
          "sgstRate": 0,
          "igstRate": 0,
          "remarks": "Delivery charge"
        }
      ],
      "remarks": "Matched with posted receipt",
      "lines": [
        {
          "grnLineId": 8101,
          "invoiceQuantity": 9,
          "remarks": "Accepted quantity invoiced"
        }
      ]
    }
    ```

??? note "Service processing logic"
    1. Requires `INVOICE_CREATE`, loads a current active PO having posted GRN quantity pending invoice, and enforces BU access.
    2. Uppercases the supplier invoice number, rejects a supplier duplicate, and generates the internal number from the active `INVOICING` / `SUPPLIER_INVOICE` rule.
    3. Matches every `grnLineId` to posted invoiceable quantity, verifies positive quantity within balance, and inherits PO price and tax rates.
    4. Builds charge/discount rows, calculates line tax and header totals, and rejects a negative total after discounts.
    5. Inserts a `MATCHED` invoice, writes `CREATE` history, recalculates parent PO status, and reloads through `get(...)`.

    **Rejects when:** permissions or BU access fail; PO or numbering rule is unavailable; supplier invoice number is duplicated; a line is unposted, unrelated, exhausted, non-positive, or excessive; adjustment type/amount is invalid; no line exists; total becomes negative; or response-view permission is missing.

!!! success "Successful response"
    HTTP `201`; data: `SupplierInvoiceResponse`.

### Update Supplier Invoice

<div class="api-endpoint-route"><span class="api-method" data-method="PUT">PUT</span><code>/api/scm/payables/invoices/{invoiceId}</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE`; response reload also requires `INVOICE_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `update`
    - **Service:** `SupplierInvoiceServiceImpl.update`
    - **Frontend:** `updateSupplierInvoice(invoiceId, payload)`

??? info "Database impact"
    Updates the header; deactivates active lines and adjustments; inserts replacement rows and `UPDATE` history; recalculates PO invoice status.

!!! abstract "Request contract"
    Path: `invoiceId`. Body: `CreateSupplierInvoiceRequest`; `poId` must equal the existing PO.

??? example "Example request"

    ```json
    {
      "poId": 9001,
      "supplierInvoiceNumber": "SUP-INV-2026-0145-R1",
      "supplierInvoiceDate": "2026-07-08",
      "invoiceDate": "2026-07-09",
      "chargeAmount": 0,
      "adjustments": [],
      "remarks": "Corrected quantity after review",
      "lines": [
        {
          "grnLineId": 8101,
          "invoiceQuantity": 8,
          "remarks": "Corrected accepted quantity"
        }
      ]
    }
    ```

??? note "Service processing logic"
    1. Requires `INVOICE_CREATE`, loads the invoice, verifies BU access, and permits only `MATCHED` or `PUSHBACK`.
    2. Rejects a PO change and duplicate supplier invoice number, then loads editable posted GRN lines while excluding the current invoice from prior quantity.
    3. Revalidates quantities/totals, updates the header, deactivates previous lines/adjustments, and inserts replacements.
    4. Writes `UPDATE` history without changing status, recalculates PO status, and reloads through `get(...)`.

    **Rejects when:** invoice/PO is missing; status is not editable; PO changes; duplicate supplier number exists; no editable balance exists; line or adjustment validation fails; total is negative; or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceResponse`.

### Get Invoiceable PO Lines

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/purchase-orders/{poId}/invoiceable-lines</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE` and PO BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getInvoiceableLines`
    - **Service:** `SupplierInvoiceServiceImpl.getInvoiceableLines`
    - **Frontend:** `getInvoiceablePoLines(poId)` in invoice creation

??? info "Database impact"
    Reads current PO, received GRN lines, active stock-ledger receipts, existing non-cancelled invoice lines, item, UOM, PO price, and tax rates.

??? note "Service processing logic"
    Loads a current active PO, requires posted GRN balance, verifies BU access, and returns lines with positive accepted quantity remaining after effective invoices.

    **Rejects when:** PO is missing/inactive/non-current, no posted uninvoiced quantity exists, or permission/BU access fails.

!!! success "Successful response"
    Data: `List<SupplierInvoiceLineResponse>`.

### Get Editable Invoice Lines

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/{invoiceId}/editable-lines</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE` and invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getEditableLines`
    - **Service:** `SupplierInvoiceServiceImpl.getEditableLines`
    - **Frontend:** `getEditableSupplierInvoiceLines(invoiceId)`

??? info "Database impact"
    Reads invoice, posted GRN/stock-ledger lines, PO line details, and prior invoice quantity excluding the current invoice.

??? note "Service processing logic"
    Loads the invoice, verifies BU access and editable status, then returns posted GRN lines available for correction with the current invoice quantity restored to availability.

    **Rejects when:** invoice is missing, status is not `MATCHED`/`PUSHBACK`, or permission/BU access fails.

!!! success "Successful response"
    Data: `List<SupplierInvoiceLineResponse>`.

## Workflow Actions

### Submit Supplier Invoice

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices/{invoiceId}/submit</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_SUBMIT`; response reload also requires `INVOICE_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `submit`
    - **Service:** `SupplierInvoiceServiceImpl.submit`
    - **Frontend:** `submitSupplierInvoice(invoiceId, payload)`

??? info "Database impact"
    Reads invoice lines and effective approval configuration; cancels prior runtime; may insert approval instance/tasks; updates status and inserts `SUBMIT` or `RESUBMIT` history.

!!! abstract "Request contract"
    Body: `SubmitSupplierInvoiceRequest`; submission uses `remarks` and ignores payment fields.

??? example "Example request"

    ```json
    {
      "remarks": "Verified and submitted for approval",
      "paymentDate": null,
      "paymentModeCode": null,
      "paymentReferenceNumber": null,
      "paymentAmount": null
    }
    ```

??? note "Service processing logic"
    1. Requires `INVOICE_SUBMIT`, loads the invoice, verifies BU access, editable submission status, and at least one active line.
    2. Cancels prior approval runtime and resolves an effective rule by invoice date, then a matching path and steps.
    3. Creates approval tasks and sets `PENDING_APPROVAL` when routing exists; otherwise sets `APPROVED`.
    4. Writes `SUBMIT` or `RESUBMIT` history and reloads through `get(...)`.

    **Rejects when:** status is not `MATCHED`/`PUSHBACK`; no line exists; a role step has no active users; approver type is unsupported; or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceResponse`.

### Cancel Supplier Invoice

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices/{invoiceId}/cancel</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE`; response reload also requires `INVOICE_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `cancel`
    - **Service:** `SupplierInvoiceServiceImpl.cancel`
    - **Frontend:** `cancelSupplierInvoice(invoiceId, payload)`

??? info "Database impact"
    Cancels approval runtime, updates status to `CANCELLED`, inserts `CANCEL` history, and recalculates PO invoice status.

??? example "Example request"

    ```json
    {
      "remarks": "Supplier issued a replacement bill",
      "paymentDate": null,
      "paymentModeCode": null,
      "paymentReferenceNumber": null,
      "paymentAmount": null
    }
    ```

??? note "Service processing logic"
    Verifies permission and BU access; blocks paid, partially paid, pending-approval, and already cancelled invoices; cancels approval runtime, marks the invoice cancelled, writes history, recalculates the PO, and reloads the response.

    **Rejects when:** invoice is missing or in a blocked status, or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceResponse`.

## Payments

### Mark Supplier Invoice Paid

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices/{invoiceId}/mark-paid</code></div>

!!! success "Access requirement"
    Required permission: `PAYMENT_UPDATE`; response reload also requires `INVOICE_VIEW`.

??? abstract "Implementation mapping"
    - **Controller:** `markPaid`
    - **Service:** `SupplierInvoiceServiceImpl.markPaid`
    - **Frontend:** `markSupplierInvoicePaid(invoiceId, payload)` from invoice and payables views

??? info "Database impact"
    Reads active payment total; inserts `scm_supplier_invoice_payment`; updates invoice status; inserts `PAY` history.

!!! abstract "Request contract"
    Optional body: `SubmitSupplierInvoiceRequest`. `paymentDate` defaults to today, `paymentModeCode` to `BANK_TRANSFER`, and missing/non-positive `paymentAmount` to remaining balance.

??? example "Example request"

    ```json
    {
      "remarks": "Paid through bank transfer",
      "paymentDate": "2026-07-10",
      "paymentModeCode": "BANK_TRANSFER",
      "paymentReferenceNumber": "UTR-20260710-00451",
      "paymentAmount": 12500.00
    }
    ```

??? note "Service processing logic"
    1. Requires `PAYMENT_UPDATE`, loads the invoice, verifies BU access, and accepts only `APPROVED` or `PARTIALLY_PAID`.
    2. Calculates remaining balance from invoice total less active payments and validates the requested amount.
    3. Inserts the payment, sets `PAID` when cumulative payment reaches total or `PARTIALLY_PAID` otherwise, and writes detailed `PAY` history.
    4. Reloads through `get(...)`.

    **Rejects when:** invoice is not payable/already settled; amount is non-positive or exceeds balance; or permission, BU, or response-view access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceResponse`.

### Get Supplier Invoice Payments

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/{invoiceId}/payments</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getPayments`
    - **Service:** `SupplierInvoiceServiceImpl.getPayments`
    - **Frontend:** `getSupplierInvoicePayments(invoiceId)` in Payment History and payables views

??? info "Database impact"
    Reads parent invoice and active payment entries, including proof metadata.

??? note "Service processing logic"
    Verifies the invoice and BU scope, then returns active payment rows in mapper-defined order.

    **Rejects when:** invoice is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `List<SupplierInvoicePaymentResponse>`.

### Upload Payment Proof

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof</code></div>

!!! success "Access requirement"
    Required permission: `PAYMENT_UPDATE` and payment invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `uploadPaymentProof`
    - **Service:** `SupplierInvoiceServiceImpl.uploadPaymentProof`
    - **Frontend:** `uploadSupplierInvoicePaymentProof(invoicePaymentId, file)`

??? info "Database impact"
    Stores under `supplier-invoices/{invoiceId}/payments/{invoicePaymentId}`; updates payment proof metadata; deletes the previous object after replacement.

!!! abstract "Request contract"
    `multipart/form-data` with required part `file`.

??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      -F "file=@payment-advice.pdf" \
      "https://<host>/api/scm/payables/invoices/payments/501/proof"
    ```

??? note "Service processing logic"
    Loads an active payment and its invoice, verifies BU access, stores the file, updates filename/object key/MIME/size/uploader metadata, deletes the replaced object, and returns the refreshed payment.

    **Rejects when:** payment or invoice is missing, storage rejects/fails for the file, or permission/BU access fails.

!!! success "Successful response"
    Data: `SupplierInvoicePaymentResponse`.

### Download Payment Proof

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof/download</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and payment invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `downloadPaymentProof`
    - **Service:** `SupplierInvoiceServiceImpl.getPaymentProof`
    - **Frontend:** `getSupplierInvoicePaymentProofDownloadUrl(invoicePaymentId)`

??? info "Database impact"
    Reads proof metadata and parent invoice; loads binary content from configured file storage.

??? note "Service processing logic"
    Verifies active payment, invoice, BU scope, and complete proof metadata, then returns the stored resource with MIME type and attachment filename.

    **Rejects when:** payment, invoice, proof metadata, or stored object is missing, or permission/BU access fails.

!!! success "Successful response"
    Binary `Resource` with attachment `Content-Disposition`.

### Delete Payment Proof

<div class="api-endpoint-route"><span class="api-method" data-method="DELETE">DELETE</span><code>/api/scm/payables/invoices/payments/{invoicePaymentId}/proof</code></div>

!!! success "Access requirement"
    Required permission: `PAYMENT_UPDATE` and payment invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `deletePaymentProof`
    - **Service:** `SupplierInvoiceServiceImpl.deletePaymentProof`
    - **Frontend:** `deleteSupplierInvoicePaymentProof(invoicePaymentId)`

??? info "Database impact"
    Clears proof metadata on the payment row and deletes the stored file object.

??? note "Service processing logic"
    Verifies active payment, invoice, BU scope, and an existing proof object key; clears metadata first and then deletes the object.

    **Rejects when:** payment/invoice/proof is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `null`.

## Queries and Reporting

### Get Supplier Invoice By ID

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/{invoiceId}</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `get`
    - **Service:** `SupplierInvoiceServiceImpl.get`
    - **Frontend:** `getSupplierInvoice(invoiceId)` for detail and document chain

??? info "Database impact"
    Reads header, BU, PO, supplier, active lines, GRN/item/UOM details, adjustments, and cumulative active payments.

??? note "Service processing logic"
    Loads the invoice, verifies BU scope, loads active lines, adjustments, and paid amount, and maps the complete response.

    **Rejects when:** invoice is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceResponse`.

### List Supplier Invoices

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getAll`
    - **Service:** `SupplierInvoiceServiceImpl.getAll`
    - **Frontend:** `getSupplierInvoices(params?)`; main screen usually uses paging

??? info "Database impact"
    Reads active headers joined to BU, PO, and supplier, then loads lines, adjustments, and paid totals.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `poId`, `supplierId`, `statusCode`, `searchText`.

??? note "Service processing logic"
    Normalizes status, trims search, queries matching active invoices, filters inaccessible BUs when no BU is supplied, and enriches each visible invoice.

    **Rejects when:** view permission or selected BU access fails. Status is not validated against reference data before query.

!!! success "Successful response"
    Data: `List<SupplierInvoiceResponse>`.

### List Supplier Invoices Page

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/page</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getPage`
    - **Service:** `SupplierInvoiceServiceImpl.getPage`
    - **Frontend:** `getSupplierInvoicesPage(params?)` in invoice and payables views

??? info "Database impact"
    Counts and pages active headers, then loads lines, adjustments, and paid totals for returned rows.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `poId`, `supplierId`, `statusCode`, `searchText`, `page`, `size`. Page defaults to `0`; size defaults to `25` and is capped at `100`.

!!! warning "Current pagination behavior"
    Without `businessUnitId`, database pagination occurs before BU-access filtering. `totalElements` is then the filtered current-page size, not the full accessible result count; pages can appear short or omit accessible rows displaced by inaccessible rows.

??? note "Service processing logic"
    Validates optional BU, normalizes filters and bounds paging; runs database count/page queries; filters inaccessible rows after paging when BU is absent; reports current filtered size as total in that case; then enriches visible invoices.

    **Rejects when:** view permission or selected BU access fails.

!!! success "Successful response"
    Data: `PagedResponse<SupplierInvoiceResponse>`.

### Get Supplier Invoice Summary

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/summary</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getSummary`
    - **Service:** `SupplierInvoiceServiceImpl.getSummary`
    - **Frontend:** `getSupplierInvoiceSummary(params?)` for dashboard cards

??? info "Database impact"
    Aggregates active invoices and payments for matched, pending approval, approved unpaid, paid-this-month, and overdue unpaid measures.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `searchText`.

??? note "Service processing logic"
    Verifies optional BU access, trims search, and returns mapper aggregation. Unlike list methods, the service does not post-filter summary rows by BU when no BU is supplied.

    **Rejects when:** view permission or selected BU access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceSummaryResponse`.

### Get Supplier Payable Balances

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/supplier-balances</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW`; supplied BU requires BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getSupplierPayableBalances`
    - **Service:** `SupplierInvoiceServiceImpl.getSupplierPayableBalances`
    - **Frontend:** `getSupplierPayableBalances(params?)` in `PayablesBySupplierPage`

??? info "Database impact"
    Aggregates invoices and payments by BU, supplier, and currency, including open count, invoice total, paid, outstanding, overdue, and oldest invoice date.

!!! abstract "Query parameters"
    Optional `businessUnitId`, `searchText`.

??? note "Service processing logic"
    Validates optional BU, trims search, runs supplier/currency aggregation, and filters rows to accessible BUs when no BU is selected.

    **Rejects when:** view permission or selected BU access fails.

!!! success "Successful response"
    Data: `List<SupplierPayableBalanceResponse>`.

### Get Supplier Payment Statement

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/supplier-statement</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and selected BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getSupplierPaymentStatement`
    - **Service:** `SupplierInvoiceServiceImpl.getSupplierPaymentStatement`
    - **Frontend:** `getSupplierPaymentStatement(params)` in `SupplierPaymentStatementPage`

??? info "Database impact"
    Reads invoice debit and payment credit rows for one BU, supplier, and currency through `toDate`, then calculates opening, displayed totals, and running balance in memory.

!!! abstract "Query parameters"
    Required `businessUnitId`, `supplierId`, `currencyCode`; optional ISO dates `fromDate`, `toDate`.

??? note "Service processing logic"
    1. Requires all identity parameters, uppercases currency, and verifies BU access.
    2. Loads chronological invoice/payment rows through `toDate` and accumulates debit minus credit.
    3. Rows before `fromDate` contribute to opening balance but are omitted from entries and displayed period totals.
    4. Returns invoice debit total, payment credit total, closing running balance, and dated entries.

    **Rejects when:** required identity parameters are missing or permission/BU access fails. The service does not independently reject `fromDate` later than `toDate`.

!!! success "Successful response"
    Data: `SupplierPaymentStatementResponse`.

## Invoice Attachments

### Get Supplier Invoice Attachments

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/{invoiceId}/attachments</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getAttachments`
    - **Service:** `SupplierInvoiceServiceImpl.getAttachments`
    - **Frontend:** `getSupplierInvoiceAttachments(invoiceId)`

??? info "Database impact"
    Reads parent invoice and active attachment metadata.

??? note "Service processing logic"
    Verifies invoice and BU access, then returns active attachment rows.

    **Rejects when:** invoice is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `List<SupplierInvoiceAttachmentResponse>`.

### Upload Supplier Invoice Attachment

<div class="api-endpoint-route"><span class="api-method" data-method="POST">POST</span><code>/api/scm/payables/invoices/{invoiceId}/attachments</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE` and invoice BU access; invoice must be active and editable.

??? abstract "Implementation mapping"
    - **Controller:** `uploadAttachment`
    - **Service:** `SupplierInvoiceServiceImpl.uploadAttachment`
    - **Frontend:** `uploadSupplierInvoiceAttachment(invoiceId, file, description?)`

??? info "Database impact"
    Stores under `supplier-invoices/{invoiceId}` and inserts attachment metadata/object key.

!!! abstract "Request contract"
    `multipart/form-data`: required `file`; optional `description`.

??? example "Example request"

    ```bash
    curl -X POST \
      -H "Authorization: Bearer <access-token>" \
      -F "file=@supplier-invoice.pdf" \
      -F "description=Supplier tax invoice" \
      "https://<host>/api/scm/payables/invoices/1001/attachments"
    ```

??? note "Service processing logic"
    Loads invoice, verifies BU access and active `MATCHED`/`PUSHBACK` state, stores the file, inserts metadata, and returns the first attachment from the refreshed list.

    **Rejects when:** invoice is missing/inactive/non-editable, storage fails, or permission/BU access fails.

!!! success "Successful response"
    Data: `SupplierInvoiceAttachmentResponse`.

### Download Supplier Invoice Attachment

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/attachments/{attachmentId}/download</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and parent invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `downloadAttachment`
    - **Service:** `SupplierInvoiceServiceImpl.getAttachment`
    - **Frontend:** `getSupplierInvoiceAttachmentDownloadUrl(attachmentId)`

??? info "Database impact"
    Reads attachment metadata and parent invoice; loads binary content from configured storage.

??? note "Service processing logic"
    Requires an active attachment, loads its invoice to verify BU access, then returns the object with stored MIME type and filename.

    **Rejects when:** attachment/invoice/object is missing or permission/BU access fails.

!!! success "Successful response"
    Binary `Resource` with attachment `Content-Disposition`.

### Delete Supplier Invoice Attachment

<div class="api-endpoint-route"><span class="api-method" data-method="DELETE">DELETE</span><code>/api/scm/payables/invoices/attachments/{attachmentId}</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_CREATE` and parent invoice BU access; invoice must be active and editable.

??? abstract "Implementation mapping"
    - **Controller:** `deleteAttachment`
    - **Service:** `SupplierInvoiceServiceImpl.deleteAttachment`
    - **Frontend:** `deleteSupplierInvoiceAttachment(attachmentId)`

??? info "Database impact"
    Sets attachment `active_flag=N` and deletes the stored object.

??? note "Service processing logic"
    Requires an active attachment, verifies its invoice is active and `MATCHED`/`PUSHBACK`, deactivates metadata, then deletes the object.

    **Rejects when:** attachment/invoice is missing, invoice is inactive/non-editable, or permission/BU access fails.

!!! success "Successful response"
    Data: `null`.

## History

### Get Supplier Invoice Status History

<div class="api-endpoint-route"><span class="api-method" data-method="GET">GET</span><code>/api/scm/payables/invoices/{invoiceId}/status-history</code></div>

!!! success "Access requirement"
    Required permission: `INVOICE_VIEW` and invoice BU access.

??? abstract "Implementation mapping"
    - **Controller:** `getStatusHistory`
    - **Service:** `SupplierInvoiceServiceImpl.getStatusHistory`
    - **Frontend:** `getSupplierInvoiceStatusHistory(invoiceId)`

??? info "Database impact"
    Reads parent invoice and active status-history rows.

??? note "Service processing logic"
    Verifies invoice and BU scope, then returns lifecycle records including create, update, submit/resubmit, payment, cancellation, and approval-driven changes recorded by the application.

    **Rejects when:** invoice is missing or permission/BU access fails.

!!! success "Successful response"
    Data: `List<SupplierInvoiceStatusHistoryResponse>`.

## Response Models

??? abstract "SupplierInvoiceResponse"
    - Identity: `invoiceId`, `invoiceNumber`, `businessUnitId`, `businessUnitCode`, `businessUnitName`
    - Source: `poId`, `poNumber`, `supplierId`, `supplierCode`, `supplierName`
    - Document: `supplierInvoiceNumber`, `supplierInvoiceDate`, `invoiceDate`, `currencyCode`, `statusCode`
    - Amounts: `taxableAmount`, `cgstAmount`, `sgstAmount`, `igstAmount`, `chargeAmount`, `discountAmount`, `totalAmount`, `paidAmount`
    - Other: `remarks`, `activeFlag`, `adjustments`, `lines`

??? abstract "SupplierInvoicePaymentResponse"
    `invoicePaymentId`, `invoiceId`, `paymentDate`, `paymentModeCode`, `paymentReferenceNumber`, `paymentAmount`, `remarks`, `proofFileName`, `proofMimeType`, `proofFileSize`, `proofUploadedBy`, `proofUploadedAt`, `createdBy`, `createdAt`, `activeFlag`.

??? abstract "SupplierPayableBalanceResponse"
    `businessUnitId`, `businessUnitCode`, `businessUnitName`, `supplierId`, `supplierCode`, `supplierName`, `currencyCode`, `openInvoiceCount`, `invoiceTotalAmount`, `paidAmount`, `totalPaidAmount`, `outstandingAmount`, `overdueAmount`, `oldestInvoiceDate`.

??? abstract "SupplierPaymentStatementResponse"
    Header/totals: `businessUnitId`, `businessUnitCode`, `businessUnitName`, `supplierId`, `supplierCode`, `supplierName`, `currencyCode`, `fromDate`, `toDate`, `openingBalance`, `totalInvoiceAmount`, `totalPaymentAmount`, `closingBalance`.

    Each `entries` row contains `transactionDate`, `transactionTypeCode`, `documentNumber`, `referenceNumber`, `invoiceId`, `invoicePaymentId`, `poNumber`, `statusCode`, `debitAmount`, `creditAmount`, `runningBalance`, and `remarks`.

## Functional Behavior

=== "Quantity and totals"

    Only accepted quantities from `RECEIVED` GRNs represented by active stock-ledger rows can be invoiced. Line amounts use inherited PO unit price and tax rates. Taxed charges add to total; discounts and their tax reduce it.

=== "PO status"

    PO status becomes `FULLY_INVOICED` when no invoiceable lines remain, `FULLY_RECEIVED` when no effective invoice lines remain, and `PARTIALLY_INVOICED` otherwise. Create, update, and cancel trigger recalculation.

=== "Approval"

    Approval selection uses invoice BU, transaction date, criteria, path, and steps. Role steps expand to active users. Missing rule/path/steps means direct approval; a configured role with no active users is an error.

=== "Payment evidence"

    Payment entries remain separate from invoice attachments. Each payment supports one replaceable proof object. Invoice attachments are editable only before the invoice leaves `MATCHED`/`PUSHBACK`; payment proof is governed by payment permission.

## Evidence and Baseline

| Evidence | Source |
|---|---|
| Controller routes and HTTP contracts | `SupplierInvoiceController.java` |
| Permission, validation, approval, payment, file, and PO impact | `SupplierInvoiceServiceImpl.java` |
| Queries and database impact | `SupplierInvoiceMapper.java` |
| Exact request and response fields | `dto/invoice/*.java` |
| Active frontend calls and workflows | `src/api/scm/supplierInvoices.ts`, `SupplierInvoicePage.tsx`, `PayablesBySupplierPage.tsx`, `SupplierPaymentStatementPage.tsx` |
| Active menu and role mappings | Internal SCM active menu/role evidence |

| Repository | Reviewed baseline |
|---|---|
| `UNIF_SCM_Service` | `origin/main` at `e4cd160` |
| `z7_unif_scm_ui` | `origin/main` at `1576ed6` |

## Documentation Rule

Verify every change against the pushed controller, service, mapper, DTO, frontend usage, and active permission evidence. Keep route, exact contract, processing logic, database impact, response, and rejection conditions together; do not infer behavior from endpoint names alone.
