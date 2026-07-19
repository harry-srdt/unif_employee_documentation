# Goods Receipts

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Receiving workflow</p>
    <h2>Record received material and post accepted quantity to inventory</h2>
    <p>Use Goods Receipts to record material received against issued purchase orders. A goods receipt captures received, accepted and rejected quantities, then posts accepted quantity into inventory when receiving checks are complete.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts from</span>
    <strong>Issued PO</strong>
    <span>Recorded as</span>
    <strong>Received GRN</strong>
    <span>Inventory result</span>
    <strong>Stock Updated</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-truck-check-outline: Receive
Create a goods receipt against issued or partially received purchase orders.
</div>

<div class="manual-card" markdown>
### :material-scale-balance: Accept Or Reject
Enter received, accepted and rejected quantities for each line.
</div>

<div class="manual-card" markdown>
### :material-paperclip: Attach
Add delivery challan, invoice, packing slip or quality documents.
</div>

<div class="manual-card" markdown>
### :material-package-variant-plus: Post
Post accepted quantity to inventory after checks pass.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    IssuedPO[Issued PO] --> SelectPO[Select PO]
    SelectPO --> Lines[Enter Receipt Lines]
    Lines --> Validate{Accepted + Rejected = Received?}
    Validate -->|Yes| CreateGRN[Create GRN]
    Validate -->|No| Correct[Correct Quantities]
    Correct --> Lines
    CreateGRN --> Attach[Attach Documents]
    Attach --> Preview[Review Posting Preview]
    Preview --> Ready{Ready To Post?}
    Ready -->|Yes| Post[Post To Inventory]
    Ready -->|No| Setup[Fix Receipt Location]
    Setup --> Preview
    Post --> Stock[Stock Balance Updated]
```

!!! tip "Best practice"
    Upload supporting receiving documents before posting to inventory. Once inventory posting is complete, attachments cannot be changed from the goods receipt screen.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Select **Goods Receipts**.
3. Use the summary cards and filters to find receipt documents or pending inventory posting work.

The page shows GRN number, purchase order, supplier, business unit, receiver, quantities, receipt status, inventory posting status and available actions.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Goods Receipts list with summary cards, filters and action buttons.  
File: `goods-receipt-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Summary Cards
See ready to receive purchase orders, partial POs, pending posting, received today, fully received and rejected lines.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Filter by business unit, receipt status, inventory posting state or search text.
</div>

<div class="manual-card" markdown>
### :material-format-list-numbered: Receipt Table
Review received, accepted and rejected quantities for each goods receipt.
</div>

<div class="manual-card" markdown>
### :material-gesture-tap-button: Actions
View, print or post to inventory depending on the receipt status and access.
</div>

</div>

## Create A Goods Receipt

Click **New GRN** to open the goods receipt drawer.

<div class="manual-step-list" markdown>

1. Select the **Business Unit**.
2. Select an issued or partially received **Purchase Order**.
3. Confirm the **GRN Date**.
4. Review the receivable purchase order lines.
5. Enter received, accepted and rejected quantities.
6. Add line remarks or rejection reason where needed.
7. Click **Create GRN**.

</div>

A GRN number is assigned when the goods receipt is created.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Create Goods Receipt drawer with business unit, purchase order and GRN date.  
File: `goods-receipt-create.png`
</div>

## Select Receivable PO Lines

Only issued or partially received purchase orders are available for receiving. The selected purchase order shows lines that still have pending quantity.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-format-list-checks: Receivable Lines
Select lines that have pending quantity against the purchase order.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-playlist-check: Fill Pending
Use **Fill Pending** to quickly receive the full pending quantity for one line or all lines.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-circle-outline: Pending Limit
Received quantity cannot be greater than pending quantity.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Receivable PO line selection and Fill Pending controls.  
File: `goods-receipt-po-line-selection.png`
</div>

## Enter Quantities

Each entered line must satisfy this rule:

```text
Accepted Quantity + Rejected Quantity = Received Quantity
```

<div class="manual-two-column" markdown>

<div markdown>
### :material-check-circle-outline: Accepted Quantity
Accepted quantity is the usable quantity that can be posted into inventory.
</div>

<div class="manual-note" markdown>
### :material-close-circle-outline: Rejected Quantity
Rejected quantity is recorded for receiving visibility. Enter a rejection reason whenever rejected quantity is greater than zero.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Received, accepted and rejected quantity entry.  
File: `goods-receipt-line-quantities.png`
</div>

## Attach Receiving Documents

After the GRN is created, open the receipt details and upload supporting documents while the receipt is still editable.

1. Open the goods receipt.
2. Go to **Receiving Documents**.
3. Enter a short description.
4. Upload the file.

Receiving documents can be changed only while the goods receipt is active, received and not yet posted to inventory.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Goods receipt attachment panel.  
File: `goods-receipt-attachments.png`
</div>

## Review Inventory Posting Preview

Before posting, review the inventory posting preview. It checks whether the accepted lines can be posted and whether each item has exactly one default receipt location.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-map-marker-check-outline: Ready Location
The item has one default receipt location and can be posted.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-map-marker-alert-outline: Missing Location
Posting is blocked until a default receipt location is configured.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-map-marker-multiple-outline: Multiple Defaults
Posting is blocked until only one default receipt location remains.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Inventory posting preview with accepted quantity, value and receipt location checks.  
File: `goods-receipt-posting-preview.png`
</div>

## Post To Inventory

A goods receipt can be posted to inventory only when it is in **Received** status, has accepted quantity and has not already been posted.

<div class="manual-step-list" markdown>

1. Open the goods receipt.
2. Review the posting preview.
3. Confirm all warnings are resolved.
4. Click **Post to Inventory**.
5. Review the confirmation modal.
6. Click **Confirm Post**.

</div>

Posting updates stock balance and creates stock ledger entries for the accepted quantity only.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Post to inventory confirmation modal.  
File: `goods-receipt-post-inventory.png`
</div>

## View And Print Goods Receipt

Use the view action to open the goods receipt details. The details panel shows header details, line quantities, receiving documents, inventory posting preview and status history.

Use **Print GRN** to print or save the goods receipt document.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Goods receipt detail view with lines, documents, posting preview and status history.  
File: `goods-receipt-detail.png`
</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Goods receipt print preview.  
File: `goods-receipt-print-preview.png`
</div>

## Status Guide

<div class="manual-card-grid manual-card-grid--five" markdown>

<div class="manual-card" markdown>
### :material-package-check: Received
The goods receipt has been recorded against the purchase order.
</div>

<div class="manual-card" markdown>
### :material-package-variant-plus: Posted
Accepted quantity has been posted to inventory.
</div>

<div class="manual-card" markdown>
### :material-clock-outline: Not Posted
The receipt is recorded, but inventory has not yet been updated.
</div>

<div class="manual-card" markdown>
### :material-truck-delivery-outline: Partially Received PO
The related purchase order still has pending quantity.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: Fully Received PO
All purchase order lines have been fully received.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Goods receipt status history panel.  
File: `goods-receipt-status-history.png`
</div>

## What Happens After Posting

After posting to inventory, the accepted quantity becomes available in stock balances. The posted GRN lines can also be used later for supplier invoice matching.

## Common Issues

| Situation | What To Check |
|---|---|
| **New GRN** is not visible | Your user may not have access to create goods receipts. |
| Purchase order is not listed | The PO must be issued or partially received, current and active. |
| No receivable lines are shown | The selected PO may already be fully received. |
| Quantity is not accepted | Received quantity must be greater than zero and cannot exceed pending quantity. |
| Rejected quantity has an error | Accepted plus rejected must equal received quantity, and rejected lines should have a reason. |
| Post to inventory is disabled | Resolve posting preview warnings or confirm the GRN has accepted quantity. |
| Missing default receipt location | Configure one default receipt location for the item and business unit. |
| Attachments cannot be changed | Attachments cannot be changed after inventory posting. |
