# Stock Transfers

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory movement workflow</p>
    <h2>Move stock between warehouses, sub-inventories and locators</h2>
    <p>Use Stock Transfers when material needs to move from one stock location to another without being consumed by a department. A transfer starts from available stock, is saved as draft, submitted for approval and then posted as stock movement.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Draft Transfer</strong>
    <span>Moves</span>
    <strong>Location To Location</strong>
    <span>Final status</span>
    <strong>Posted</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-package-variant-closed: Source
Select available stock from the source location.
</div>

<div class="manual-card" markdown>
### :material-warehouse: Destination
Choose destination warehouse, sub-inventory and locator.
</div>

<div class="manual-card" markdown>
### :material-swap-horizontal: Transfer
Enter transfer quantity within available stock.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: Approve
Submit draft transfer for approval and posting.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[New Transfer] --> Source[Select Source Stock]
    Source --> Destination[Select Destination]
    Destination --> Quantity[Enter Quantity]
    Quantity --> Draft[Save Draft]
    Draft --> Submit[Submit For Approval]
    Submit --> Approval[Approval]
    Approval --> Posted[Posted]
    Posted --> Out[Transfer Out]
    Posted --> In[Transfer In]
```

!!! tip "Best practice"
    Confirm the source location, destination location and quantity before saving. A stock transfer changes location balances but does not represent department consumption.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Transactions**.
3. Select **Stock Transfers**.
4. Use business unit, status and search filters to find transfers.

The page shows transfer number, transfer date, business unit, line count, quantity, value, status and view action.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Transfers list with business unit/status filters and transfer rows.  
File: `stock-transfer-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Filter transfers by business unit, status or search text.
</div>

<div class="manual-card" markdown>
### :material-format-list-numbered: Lines
Shows how many item lines are included in the transfer.
</div>

<div class="manual-card" markdown>
### :material-scale-balance: Quantity And Value
Shows total transfer quantity and value.
</div>

<div class="manual-card" markdown>
### :material-eye-outline: View
Open transfer details, posted movements and status history.
</div>

</div>

## Create A Stock Transfer

Click **New Transfer** to open the transfer drawer.

<div class="manual-step-list" markdown>

1. Select the **Business Unit**.
2. Confirm the **Transfer Date**.
3. Select **Available Stock** from the source location.
4. Enter **Transfer Qty**.
5. Select destination **Warehouse**.
6. Select destination **Sub-Inventory**.
7. Select destination **Locator** if applicable.
8. Enter header or line remarks if needed.
9. Click **Save Draft**.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Create Stock Transfer drawer with source stock, quantity and destination location.  
File: `stock-transfer-create.png`
</div>

## Source Stock

The source stock selector shows available positive stock balances. Each option includes item, item name, warehouse, sub-inventory, locator and available quantity.

<div class="manual-two-column" markdown>

<div markdown>
### :material-package-check: Available Quantity
Transfer quantity cannot exceed quantity on hand at the selected source location.
</div>

<div class="manual-note" markdown>
### :material-cash-sync: Average Cost
The selected source balance provides the item cost used for transfer valuation.
</div>

</div>

## Destination Location

The destination defines where the stock will be moved.

| Destination Field | Meaning |
|---|---|
| Warehouse | Target warehouse or store. |
| Sub-Inventory | Target internal stock area. |
| Locator | Optional target bin/location if configured. |

Destination options depend on the selected business unit and warehouse.

## Save Draft And Submit

After saving, the transfer opens in view mode as a draft. A draft transfer can be submitted for approval.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Draft
Use draft while source, destination, quantity or remarks still need review.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit For Approval
Submit when the transfer is ready for approval and posting.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-circle-outline: Quantity Limit
The transfer cannot be saved if quantity is zero or greater than source stock.
</div>

</div>

## View Transfer Details

Open a transfer to review header, line details, movement summary, posted ledger rows and status history.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Transfer detail view with source/destination lines, movement summary and status history.  
File: `stock-transfer-detail.png`
</div>

## Posted Stock Movements

After approval and posting, the transfer creates stock movement rows.

```mermaid
flowchart LR
    Source[Source Location] --> Out[Transfer Out]
    Out --> Transit[Transfer Document]
    Transit --> In[Transfer In]
    In --> Destination[Destination Location]
```

The posted movement panel shows movement type, item, location, quantity change, before quantity, after quantity and transaction value.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--warning" markdown>
### :material-arrow-down-bold-box-outline: Transfer Out
Source location quantity decreases.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-arrow-up-bold-box-outline: Transfer In
Destination location quantity increases.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-history: Ledger Rows
Stock ledger records both sides of the transfer.
</div>

</div>

## Transfer Compared With Other Movements

| Movement | Use When | Stock Effect |
|---|---|---|
| Stock Transfer | Moving stock between locations. | Decreases source and increases destination. |
| Stock Issue | Giving stock to a department/requester. | Decreases stock and records issue to department. |
| Stock Adjustment | Correcting stock balance. | Increases or decreases stock based on adjustment reason. |
| Goods Receipt | Receiving supplier material. | Increases stock after receipt posting. |

## Status Guide

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: Draft
The transfer is saved but not submitted.
</div>

<div class="manual-card" markdown>
### :material-send-clock-outline: Submitted
The transfer has been submitted and is waiting for approval.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Posted
The transfer is approved and stock movement is posted.
</div>

<div class="manual-card" markdown>
### :material-close-circle-outline: Rejected
The transfer was rejected during approval.
</div>

</div>

## Status History

Status history shows draft creation, submission, approval/posting and rejection movement with user and time details.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Transfer status history and posted movement panel.  
File: `stock-transfer-status-history.png`
</div>

## Common Issues

| Issue | What To Check |
|---|---|
| New Transfer button is not visible | Confirm you have access to create inventory transfers. |
| Source stock list is empty | Confirm the selected business unit has positive stock balances. |
| Destination sub-inventory is empty | Select a destination warehouse that has active sub-inventories. |
| Locator is empty | The selected sub-inventory may not require or have locator setup. |
| Transfer quantity is rejected | Confirm quantity is greater than zero and not more than source quantity on hand. |
| Submit button is not visible | Confirm the transfer is still in draft status. |
| Posted movements are not visible | Confirm the transfer is posted and you have access to view stock ledger information. |
