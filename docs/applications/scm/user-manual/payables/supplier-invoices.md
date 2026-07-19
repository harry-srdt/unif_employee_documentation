# Supplier Invoices

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Payables workflow</p>
    <h2>Match supplier bills, track approval and record payment</h2>
    <p>Use Supplier Invoices to record supplier bills against purchase orders and received goods. The page helps payables users match invoice quantities with accepted receipt quantities, submit invoices for approval and record payments after approval.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Matched Invoice</strong>
    <span>Approved as</span>
    <strong>Payable</strong>
    <span>Next step</span>
    <strong>Payment</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-file-document-plus-outline: Create
Create an invoice from a purchase order with posted goods receipt quantity.
</div>

<div class="manual-card" markdown>
### :material-scale-balance: Match
Review accepted, already invoiced and balance quantities before saving.
</div>

<div class="manual-card" markdown>
### :material-send-check-outline: Approve
Submit the invoice for approval after checking amount and attachments.
</div>

<div class="manual-card" markdown>
### :material-cash-check: Pay
Record full or partial payment after invoice approval.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[Select PO] --> Lines[Review GRN Lines]
    Lines --> Match[Enter Invoice Quantities]
    Match --> Adjust[Charges And Discounts]
    Adjust --> Save[Save Matched Invoice]
    Save --> Submit[Submit]
    Submit --> Approval[Approval]
    Approval --> Approved[Approved]
    Approval --> Pushback[Pushed Back]
    Pushback --> Correct[Correct Invoice]
    Correct --> Submit
    Approved --> Pay[Record Payment]
    Pay --> Partial{Balance?}
    Partial -->|Yes| PartPaid[Partially Paid]
    Partial -->|No| Paid[Paid]
```

!!! tip "Best practice"
    Match the supplier bill with the purchase order and goods receipt before submission. Attach the supplier bill copy so approvers and payables users can verify the invoice quickly.

## Opening The Screen

1. Open **Payables** from the SCM menu.
2. Select **Supplier Invoices**.
3. Use business unit, status and search filters to find invoices.

The page shows invoice number, supplier invoice number, purchase order, supplier, invoice dates, amount, paid amount, balance, status and available actions.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice list screen with status summary, filters, table and action buttons.  
File: `supplier-invoice-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Summary Cards
Review matched, pending approval, approved unpaid, paid this month and overdue unpaid values.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Filter invoices by business unit, status or search text.
</div>

<div class="manual-card" markdown>
### :material-table-search: Invoice List
Review invoice, purchase order, supplier, dates, amount, paid value and status.
</div>

<div class="manual-card" markdown>
### :material-gesture-tap-button: Actions
View, document chain, print, payment history, edit, submit, record payment or cancel depending on status and access.
</div>

</div>

## Create A Supplier Invoice

Click **Create Invoice** to open the invoice drawer. Supplier invoices are created from purchase orders that have posted goods receipt quantity available for invoicing.

<div class="manual-step-list" markdown>

1. Select the **Business Unit**.
2. Select a **Purchase Order** with posted goods receipt quantity.
3. Enter the **Supplier Invoice No.** exactly as printed on the supplier bill.
4. Select the **Supplier Invoice Date**.
5. Confirm the **Invoice Entry Date**.
6. Review the supplier, purchase order status, currency and invoice total.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice creation drawer with business unit, purchase order and supplier invoice fields.  
File: `supplier-invoice-create.png`
</div>

## Review Invoiceable GRN Lines

After selecting the purchase order, the page shows receipt lines that can still be invoiced.

<div class="manual-two-column" markdown>

<div markdown>
### :material-package-check: Quantity Columns
Check **Accepted**, **Invoiced**, **Balance** and **Invoice Qty**. The balance quantity is the maximum quantity that should be entered for the current invoice.
</div>

<div class="manual-note" markdown>
### :material-alert-circle-outline: Only Posted Receipts
Only goods receipt quantities that have been posted to inventory are available for supplier invoice creation.
</div>

</div>

<div class="manual-step-list" markdown>

1. Review the GRN number and item details.
2. Compare accepted quantity with previously invoiced quantity.
3. Enter invoice quantity only for the quantity being billed now.
4. Leave quantity blank or zero for lines that should not be included.
5. Review unit price, tax and calculated total.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Invoiceable GRN lines showing accepted, invoiced, balance and invoice quantity.  
File: `supplier-invoice-line-match.png`
</div>

## Charges, Discounts And Taxes

Invoice adjustments are used when the supplier bill includes extra charges or discounts. Purchase order adjustments may already appear in the invoice and can be reviewed before saving.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-cash-plus: Charges
Use charges for freight, packing, handling or any other additional supplier-billed amount.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-sale-outline: Discounts
Use discounts when the supplier bill reduces the payable amount.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-percent-outline: Taxable Adjustments
When an adjustment is taxable, enter the applicable tax rates before saving.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice line, charge, discount and tax review.  
File: `supplier-invoice-line-taxes.png`
</div>

## Save, Edit And Submit

Saving creates a matched supplier invoice. A matched or pushed back invoice can be edited and submitted for approval.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Matched
Save when invoice lines, quantities and amounts are ready for review.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit For Approval
Submit when the invoice is complete and supporting documents are attached.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-keyboard-return: Pushed Back
If an approver returns the invoice, correct the invoice and submit again.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Submit supplier invoice confirmation or action area.  
File: `supplier-invoice-submit-approval.png`
</div>

## Attach Supplier Bill Documents

Attachments can be added to a supplier invoice when the invoice is editable. Upload the supplier bill copy and any supporting documents required by the approval team.

<div class="manual-step-list" markdown>

1. Open the invoice in view or edit mode.
2. Go to **Attachments**.
3. Enter a short description if helpful.
4. Upload the file.
5. Download or remove files when allowed.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice attachment panel with upload, download and remove actions.  
File: `supplier-invoice-attachments.png`
</div>

## View Invoice Details

Use the view action to open invoice details. The detail view shows invoice header, line details, attachments, approval trail, status history and payment details.

<div class="manual-two-column" markdown>

<div markdown>
### :material-file-document-outline: Invoice Details
Review supplier invoice number, purchase order, supplier, business unit, invoice date, line quantities, taxes and total amount.
</div>

<div class="manual-note" markdown>
### :material-timeline-check-outline: Approval Trail
The approval trail shows the current route, pending level, approver actions and remarks.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice detail view with invoice details and approval trail.  
File: `supplier-invoice-detail.png`
</div>

## Document Chain

Use **Document Chain** to trace the complete procurement trail for the invoice.

```mermaid
flowchart LR
    PR[Purchase Requisition] --> PO[Purchase Order]
    PO --> GRN[Goods Receipt]
    GRN --> INV[Supplier Invoice]
```

The document chain shows the linked purchase requisition, purchase order, goods receipts and supplier invoice in one view. Direct purchase orders are shown without a source requisition.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Document Chain view showing PR, PO, GRN and Supplier Invoice.  
File: `supplier-invoice-document-chain.png`
</div>

## Print Supplier Invoice

Use the print action to review the printable supplier invoice layout. From the print preview, use the browser print option to print or save as PDF.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice print preview.  
File: `supplier-invoice-print-preview.png`
</div>

## Record Payment

Payment can be recorded only after the invoice is approved and still has a pending balance. Payment can be recorded as full payment or partial payment.

<div class="manual-step-list" markdown>

1. Open an approved invoice with pending balance.
2. Click **Record Payment**.
3. Select the **Payment Date**.
4. Select payment mode such as bank transfer, cheque, cash, adjustment or other.
5. Enter the reference number if available.
6. Enter the payment amount.
7. Add remarks if required.
8. Confirm **Record Payment**.

</div>

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-cash-check: Full Payment
When the payment amount clears the balance, the invoice moves to paid status.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-cash-clock: Partial Payment
When some balance remains, the invoice stays partially paid until the remaining amount is recorded.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-alert-circle-outline: Balance Limit
The payment amount cannot be greater than the remaining invoice balance.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Record Payment dialog with payment date, mode, reference and amount.  
File: `supplier-invoice-mark-paid.png`
</div>

## Payment History And Proof

Use **Payment History** to review previous payment entries for the invoice. Payment proof can be uploaded for each payment entry when allowed.

<div class="manual-step-list" markdown>

1. Open **Payment History** from the invoice row or invoice details.
2. Review payment date, mode, amount, reference, recorded by and remarks.
3. Upload payment proof if required.
4. Download existing proof when needed.
5. Remove incorrect proof when allowed and upload the correct file.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Payment history with uploaded proof and download action.  
File: `supplier-invoice-payment-history.png`
</div>

## Cancel An Invoice

A supplier invoice can be cancelled only when the action is available on the invoice row. Cancellation should be used when the invoice was created incorrectly or should no longer continue in the payable process.

!!! warning "Before cancellation"
    Confirm that the invoice should not be paid and that the cancellation reason is clear. Cancellation affects payable tracking and should not be used as a shortcut for correcting a normal pushed back invoice.

## Status Guide

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-file-check-outline: Matched
The invoice is saved and matched with purchase order and receipt lines.
</div>

<div class="manual-card" markdown>
### :material-timer-sand: Pending Approval
The invoice has been submitted and is waiting for approval.
</div>

<div class="manual-card" markdown>
### :material-keyboard-return: Pushed Back
An approver returned the invoice for correction.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Approved
The invoice is approved and can be paid.
</div>

<div class="manual-card" markdown>
### :material-cash-clock: Partially Paid
One or more payments have been recorded, but balance is still pending.
</div>

<div class="manual-card" markdown>
### :material-cash-check: Paid
The invoice balance has been fully paid.
</div>

<div class="manual-card" markdown>
### :material-close-circle-outline: Rejected
The invoice was rejected during approval.
</div>

<div class="manual-card" markdown>
### :material-cancel: Cancelled
The invoice was cancelled and is no longer active for payment processing.
</div>

</div>

## Status History

Use status history to review how the invoice moved between statuses, who performed each action and any remarks entered during the action.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Supplier Invoice status history panel with action remarks.  
File: `supplier-invoice-status-history.png`
</div>

## Common Issues

| Issue | What To Check |
|---|---|
| Purchase order is not available for invoice creation | Confirm the purchase order has posted goods receipt quantity pending for invoice. |
| No invoiceable lines appear | Confirm goods receipt was posted to inventory and the line has remaining uninvoiced quantity. |
| Invoice quantity is not accepted | Check the balance quantity and enter a value within the allowed balance. |
| Submit action is not visible | Confirm the invoice is matched or pushed back and you have access to submit invoices. |
| Payment action is not visible | Confirm the invoice is approved or partially paid and still has pending balance. |
| Payment amount is rejected | Confirm the amount is greater than zero and not more than the remaining balance. |
| Payment proof upload is not available | Confirm a payment entry exists and you have access to manage payment proof. |
