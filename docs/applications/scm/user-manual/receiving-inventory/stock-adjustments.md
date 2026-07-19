# Stock Adjustments

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory correction workflow</p>
    <h2>Correct stock quantity with controlled increase or decrease entries</h2>
    <p>Use Stock Adjustments when an authorized correction is required for system stock. Adjustments can increase or decrease stock, require a reason, and move through draft and approval before posting to inventory.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Types</span>
    <strong>Increase / Decrease</strong>
    <span>Requires</span>
    <strong>Reason</strong>
    <span>Final status</span>
    <strong>Posted</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-plus-circle-outline: Increase
Add stock quantity when approved correction requires an increase.
</div>

<div class="manual-card" markdown>
### :material-minus-circle-outline: Decrease
Reduce stock quantity when approved correction requires a decrease.
</div>

<div class="manual-card" markdown>
### :material-clipboard-text-outline: Reason
Select a clear adjustment reason before saving.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: Approval
Submit draft adjustment for approval and posting.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[New Adjustment] --> Type[Select Type]
    Type --> Reason[Select Reason]
    Reason --> Stock[Select Stock Balance]
    Stock --> Quantity[Enter Quantity]
    Quantity --> Draft[Save Draft]
    Draft --> Submit[Submit For Approval]
    Submit --> Approval[Approval]
    Approval --> Posted[Posted]
    Posted --> Balance[Stock Balance Updated]
```

!!! warning "Use adjustments carefully"
    Stock adjustments directly change inventory quantity and value after approval. Use them only for authorized corrections, not for normal issue, transfer or receipt activity.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Transactions**.
3. Select **Stock Adjustments**.
4. Use filters to find existing adjustments.

The page shows adjustment number, date, business unit, type, reason, quantity, value, status and view action.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Adjustments list with business unit, status, type, reason and search filters.  
File: `stock-adjustment-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Filter adjustments by business unit, status, type, reason or search text.
</div>

<div class="manual-card" markdown>
### :material-format-list-numbered: Quantity
Shows total adjustment quantity across lines.
</div>

<div class="manual-card" markdown>
### :material-cash: Value
Shows adjustment value for the selected stock correction.
</div>

<div class="manual-card" markdown>
### :material-eye-outline: View
Open adjustment details and status history.
</div>

</div>

## Create A Stock Adjustment

Click **New Adjustment** to open the adjustment drawer.

<div class="manual-step-list" markdown>

1. Select **Business Unit**.
2. Confirm **Adjustment Date**.
3. Select adjustment **Type**.
4. Select adjustment **Reason**.
5. Select the **Stock Balance** to correct.
6. Enter adjustment **Quantity**.
7. Enter **Unit Cost** for increase adjustments if required.
8. Enter header or line remarks.
9. Click **Save Draft**.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Create Stock Adjustment drawer with type, reason, stock balance, quantity and unit cost.  
File: `stock-adjustment-create.png`
</div>

## Adjustment Types

<div class="manual-two-column" markdown>

<div markdown>
### :material-plus-circle-outline: Increase
Use increase when physical or authorized stock should be added to the system balance. Increase adjustments may require a unit cost for valuation.
</div>

<div class="manual-note" markdown>
### :material-minus-circle-outline: Decrease
Use decrease when system stock should be reduced. Decrease quantity cannot be greater than the selected stock balance quantity on hand.
</div>

</div>

| Type | Stock Effect | Key Check |
|---|---|---|
| Increase | Adds quantity to the selected item/location. | Confirm reason and unit cost. |
| Decrease | Reduces quantity from the selected item/location. | Quantity cannot exceed on-hand stock. |

## Select Stock Balance

The stock balance selector shows item, warehouse, sub-inventory, locator and quantity on hand.

For decrease adjustments, only positive stock balances are shown. For increase adjustments, stock balances for the selected business unit can be selected so the correction is tied to an item/location.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-package-check: On Hand
Review current quantity before entering an adjustment.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-circle-outline: Decrease Limit
Decrease quantity cannot be more than quantity on hand.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-cash-sync: Average Cost
Decrease uses the current average cost. Increase can use the entered unit cost.
</div>

</div>

## Save Draft And Submit

Saving creates a draft adjustment. Submit the draft when the reason, quantity, cost and remarks are complete.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Draft
Use draft while correction details still need review.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit For Approval
Submit when the adjustment is ready for approval and posting.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-comment-alert-outline: Remarks
Use remarks to explain why the correction is required.
</div>

</div>

## View Adjustment Details

Open an adjustment to review header details, line details and status history.

The detail view shows:

- adjustment number
- business unit
- adjustment date
- type and reason
- status
- posted by and posted date when available
- item and location
- adjustment quantity
- unit cost and value
- remarks
- status history

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Adjustment detail view with line details and status history.  
File: `stock-adjustment-detail.png`
</div>

## Posted Stock Impact

After approval and posting, the adjustment updates stock balance and inventory history.

```mermaid
flowchart LR
    Adjustment[Approved Adjustment] --> Type{Type}
    Type --> Increase[Increase Stock]
    Type --> Decrease[Decrease Stock]
    Increase --> Balance[Stock Balance Updated]
    Decrease --> Balance
    Balance --> Ledger[Stock Movement Recorded]
```

| Result | Meaning |
|---|---|
| Increase posted | Quantity and stock value increase. |
| Decrease posted | Quantity and stock value decrease. |
| Ledger updated | The adjustment becomes visible in stock movement history. |
| Status becomes posted | The adjustment is no longer a draft correction. |

## Adjustment Compared With Other Movements

| Movement | Use When | Stock Effect |
|---|---|---|
| Stock Adjustment | Correcting stock quantity or value. | Increases or decreases selected balance. |
| Stock Transfer | Moving stock between locations. | Decreases source and increases destination. |
| Stock Issue | Issuing stock to a department/requester. | Decreases stock and records issue history. |
| Physical Count | Counting actual stock and identifying variance. | May lead to adjustment creation. |

## Status Guide

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: Draft
The adjustment is saved but not submitted.
</div>

<div class="manual-card" markdown>
### :material-send-clock-outline: Pending Approval
The adjustment has been submitted and is waiting for approval.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Posted
The adjustment is approved and stock has been updated.
</div>

<div class="manual-card" markdown>
### :material-close-circle-outline: Rejected
The adjustment was rejected during approval.
</div>

</div>

## Status History

Status history shows draft creation, submission, approval/posting and rejection movement with user and time details.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Adjustment status history.  
File: `stock-adjustment-status-history.png`
</div>

## Common Issues

| Issue | What To Check |
|---|---|
| New Adjustment button is not visible | Confirm you have access to create inventory adjustments. |
| Reason list is empty | Confirm adjustment reasons are configured and active. |
| Stock balance list is empty | Select a business unit with stock balances. For decrease, positive stock is required. |
| Decrease quantity is rejected | Confirm quantity is greater than zero and not more than on-hand stock. |
| Increase unit cost is rejected | Unit cost cannot be negative. |
| Submit button is not visible | Confirm the adjustment is still in draft status. |
| Posted stock is not visible | Check Stock On Hand and stock ledger after approval/posting. |
