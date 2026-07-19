# Purchase Orders

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Purchasing workflow</p>
    <h2>Create, approve and issue supplier purchase orders</h2>
    <p>Use Purchase Orders to formalize procurement from suppliers. A purchase order can be created directly or from approved purchase requisition lines, then submitted for approval and issued to the supplier.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Draft PO</strong>
    <span>Approved as</span>
    <strong>Ready to Issue</strong>
    <span>Next step</span>
    <strong>Goods Receipt</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-cart-plus: Create
Create a purchase order directly or from approved requisition lines.
</div>

<div class="manual-card" markdown>
### :material-calculator-variant-outline: Price And Tax
Review item price, taxes, charges and discounts before saving.
</div>

<div class="manual-card" markdown>
### :material-send-check-outline: Submit
Send the completed purchase order for approval.
</div>

<div class="manual-card" markdown>
### :material-email-check-outline: Issue
Issue an approved purchase order to the supplier.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[Create PO] --> Source{Source}
    Source --> Direct[Direct PO]
    Source --> FromPR[From Approved PR]
    Direct --> Draft[Save Draft]
    FromPR --> Draft
    Draft --> Submit[Submit]
    Submit --> Approval[Approval]
    Approval --> Approved[Approved]
    Approval --> Pushback[Pushed Back]
    Pushback --> Correct[Correct Details]
    Correct --> Submit
    Approved --> Issue[Issue PO]
    Issue --> GRN[Ready For GRN]
```

!!! tip "Best practice"
    Review supplier, line quantities, taxes, charges, discounts and attachments before submitting. A clean purchase order moves faster through approval and supplier issue.

## Opening The Screen

1. Open **Purchasing** from the SCM menu.
2. Select **Purchase Orders**.
3. Use the status cards and filters to find draft, pending, pushed back, approved or issued purchase orders.

The page shows purchase order number, supplier, business unit, source, lines, amount, status and available actions.

<figure class="manual-screenshot" markdown>
![Purchase Orders list screen](../../../../assets/images/scm/user-manual/purchase-order-list.png)
<figcaption>Purchase Orders list with status cards, filters, issued trend summary and action buttons.</figcaption>
</figure>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Status Cards
Quickly filter draft, pending approval, pushed back, ready to issue and issued purchase orders.
</div>

<div class="manual-card" markdown>
### :material-chart-line: Issued Trend
Review recent issued purchase order value trends.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Narrow the list by business unit, supplier, status or search text.
</div>

<div class="manual-card" markdown>
### :material-gesture-tap-button: Actions
View, print, edit, submit, amend or issue depending on status and access.
</div>

</div>

## Create A Purchase Order

Click **Create PO** to open the purchase order wizard. The wizard guides you through source, business unit, supplier, lines and review.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-file-plus-outline: Direct PO
Use this option when the purchase order is not based on an approved requisition.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-file-document-check-outline: From PR
Use this option to create a purchase order from approved purchase requisition lines.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-circle-outline: Same Business Unit
The supplier and selected requisition lines must belong to the same business unit.
</div>

</div>

## Direct PO

Use a direct purchase order when the buying process does not start from a requisition.

<div class="manual-step-list" markdown>

1. Choose **Direct PO** as the source.
2. Select the **Business Unit**.
3. Select the **Supplier**.
4. Add one or more purchasable item lines.
5. Enter quantity, unit price, required date and tax rates.
6. Add charges or discounts if applicable.
7. Save as draft, or submit if ready for approval.

</div>

<figure class="manual-screenshot" markdown>
![Direct Purchase Order creation wizard](../../../../assets/images/scm/user-manual/purchase-order-create-direct.png)
<figcaption>Direct purchase order creation wizard for selecting business unit, supplier and item lines.</figcaption>
</figure>

## Create From Approved PR

Use this option when a purchase requisition has already been approved.

<div class="manual-step-list" markdown>

1. Choose **From PR** as the source.
2. Select the **Business Unit**.
3. Select the **Supplier**.
4. Select the approved requisition.
5. Choose the requisition lines to convert.
6. Review prices, quantities and tax rates.
7. Add charges or discounts if applicable.
8. Save as draft, or submit if ready for approval.

</div>

Only approved requisition lines can be converted into a purchase order. After conversion, those requisition lines are marked as converted and are no longer treated as open requisition demand.

<figure class="manual-screenshot" markdown>
![Create Purchase Order from approved requisition lines](../../../../assets/images/scm/user-manual/purchase-order-create-from-pr.png)
<figcaption>Create purchase order from approved requisition lines.</figcaption>
</figure>

## Review Lines, Taxes And Adjustments

<div class="manual-two-column" markdown>

<div markdown>
### :material-format-list-checks: Line Review

Check each item, quantity, unit of measure, unit price, required date and tax rate. Supplier item pricing may be used where configured.
</div>

<div class="manual-note" markdown>
### :material-cash-plus: Charges And Discounts
Use adjustments to add extra charges or discounts. Taxable adjustments can include tax rates.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Purchase Order lines taxes and adjustments](../../../../assets/images/scm/user-manual/purchase-order-line-taxes.png)
<figcaption>Purchase order line, tax and adjustment review before saving or submission.</figcaption>
</figure>

## Save Draft And Submit

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Draft
Use draft when the purchase order still needs price, tax, attachment or supplier review.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit For Approval
Submit when the purchase order is complete and ready for approval.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-keyboard-return: Pushed Back
If an approver pushes the order back, correct the details and resubmit.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Submit Purchase Order for approval](../../../../assets/images/scm/user-manual/purchase-order-submit-approval.png)
<figcaption>Submit purchase order for approval after completing supplier, line, tax and adjustment details.</figcaption>
</figure>

## Attach Supporting Documents

Attachments can be added while the purchase order is editable.

1. Open the purchase order in edit mode.
2. Go to the **Attachments** section.
3. Enter a short description if helpful.
4. Upload the supporting file.

Attachments can be changed only while the purchase order is draft, amendment draft or pushed back.

<figure class="manual-screenshot" markdown>
![Purchase Order attachment panel](../../../../assets/images/scm/user-manual/purchase-order-attachments.png)
<figcaption>Purchase order attachment panel with upload, preview, download and remove actions.</figcaption>
</figure>

## View And Print Purchase Order

Use the view action to open the purchase order details. The details panel shows header details, line details, attachments, approval trail, status history and issue history.

Use **Print Preview** to review the printable purchase order layout. From the print preview, use the browser print option to print or save as PDF.

<figure class="manual-screenshot" markdown>
![Purchase Order detail view](../../../../assets/images/scm/user-manual/purchase-order-detail.png)
<figcaption>Purchase order detail view with header, line details, approval trail, attachments and history.</figcaption>
</figure>

<figure class="manual-screenshot" markdown>
![Purchase Order print preview](../../../../assets/images/scm/user-manual/purchase-order-print-preview.png)
<figcaption>Purchase order print preview used for printing or saving the PO as PDF.</figcaption>
</figure>

## Issue An Approved PO

A purchase order can be issued only after it is approved. Issuing records supplier dispatch details and moves the PO into issued status.

<div class="manual-step-list" markdown>

1. Open an approved purchase order.
2. Click the **Issue PO** action.
3. Review the issue readiness checklist.
4. Confirm the issue date.
5. Select or enter recipient name and email.
6. Add remarks if required.
7. Click **Issue PO**.

</div>

<figure class="manual-screenshot" markdown>
![Issue Purchase Order modal](../../../../assets/images/scm/user-manual/purchase-order-issue.png)
<figcaption>Issue PO modal with readiness checklist, issue date, recipient details and remarks.</figcaption>
</figure>

## Amend A Purchase Order

An approved current purchase order can be amended when a correction is required after approval.

1. Open the approved purchase order.
2. Use the amendment action.
3. Enter the amendment reason.
4. Correct the purchase order details.
5. Submit the amendment for approval.

After an amendment is approved, the previous current version is marked as amended and the approved amendment becomes the current version.

<figure class="manual-screenshot" markdown>
![Purchase Order amendment draft](../../../../assets/images/scm/user-manual/purchase-order-amendment.png)
<figcaption>Purchase order amendment draft created from the current approved PO.</figcaption>
</figure>

## Status Guide

<div class="manual-card-grid manual-card-grid--five" markdown>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: Draft
The purchase order is saved but not submitted.
</div>

<div class="manual-card" markdown>
### :material-timer-sand: Pending Approval
The purchase order is waiting for approval.
</div>

<div class="manual-card" markdown>
### :material-keyboard-return: Pushed Back
An approver returned the order for correction.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Approved
The purchase order is approved and ready to issue.
</div>

<div class="manual-card" markdown>
### :material-email-check-outline: Issued
The purchase order has been issued to the supplier.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Purchase Order status history panel](../../../../assets/images/scm/user-manual/purchase-order-status-history.png)
<figcaption>Status history panel showing purchase order movement, remarks and user details.</figcaption>
</figure>

## What Happens After Issue

After a purchase order is issued, receiving users can create goods receipts against eligible issued PO lines. Finance users can later match supplier invoices against PO and receipt data.

## Common Issues

| Situation | What To Check |
|---|---|
| **Create PO** is not visible | Your user may not have access to create purchase orders. |
| Supplier is not available | Confirm the supplier is active and belongs to the selected business unit. |
| Approved PR is not listed | The requisition may not be approved, may belong to another business unit or its lines may already be converted. |
| Line price is missing | Supplier pricing may not be configured; enter the price manually if allowed. |
| Submit action is not visible | The purchase order may already be submitted, approved, issued or not editable by you. |
| Attachments cannot be changed | Attachments can be changed only while the order is draft, amendment draft or pushed back. |
| Issue action is not visible | The purchase order must be approved and current before it can be issued. |
| Amendment cannot be created | Only the current approved purchase order can be amended, and only one amendment can be open at a time. |
