# Stock Request Fulfillment

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory issue workflow</p>
    <h2>Issue approved department stock requests from available stock</h2>
    <p>Use Stock Request Fulfillment to issue material against approved department requests. Store users select the stock source, enter issue quantities, confirm the issue and print an issue slip when needed.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts from</span>
    <strong>Approved Request</strong>
    <span>Updates</span>
    <strong>Stock Balance</strong>
    <span>Creates</span>
    <strong>Issue History</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-clipboard-check-outline: Review
Open approved or partially issued requests ready for store action.
</div>

<div class="manual-card" markdown>
### :material-warehouse: Source
Select warehouse, sub-inventory and locator stock source.
</div>

<div class="manual-card" markdown>
### :material-package-up: Issue
Enter issue quantity and confirm stock issue.
</div>

<div class="manual-card" markdown>
### :material-printer-outline: Print
Print the issue slip after stock is issued.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Approved[Approved Request] --> Review[Review Lines]
    Review --> Stock[Check Availability]
    Stock --> Source[Select Stock Source]
    Source --> Qty[Enter Issue Quantity]
    Qty --> Confirm[Confirm Issue]
    Confirm --> Balance[Stock Balance Updated]
    Balance --> History[Issue History Created]
    History --> Slip[Print Issue Slip]
    Confirm --> Partial[Partially Issued]
    Confirm --> Full[Issued]
```

!!! tip "Best practice"
    Verify stock source and available quantity before confirming. Once issued, the stock balance is reduced and the issue becomes part of inventory history.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Transactions**.
3. Select **Stock Request Fulfillment**.
4. Use status cards, business unit filter and search to find requests.

The page shows request number, department, requester, required date, open quantity, availability, status and action button.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Request Fulfillment list with ready, partially issued and fulfilled status cards.  
File: `stock-request-fulfillment-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-clock-outline: Ready To Issue
Approved requests that still have open quantity.
</div>

<div class="manual-card" markdown>
### :material-package-variant: Partially Issued
Requests where some quantity was already issued and some remains open.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Fulfilled
Requests where issue activity is complete.
</div>

<div class="manual-card" markdown>
### :material-alert-outline: Availability
Shows whether enough stock is currently available for open request lines.
</div>

</div>

## Find A Request To Issue

Use the filters to narrow the list.

<div class="manual-step-list" markdown>

1. Select the **Business Unit** if needed.
2. Select status **Approved**, **Partially Issued** or **Fulfilled**.
3. Search by request number, purpose or department.
4. Open the request using the view/action button.

</div>

Availability indicators help identify whether requested items can be issued from current stock. A shortage indicator means one or more open lines do not have enough available stock.

## Review Fulfillment Details

The fulfillment drawer shows request information, issue lines and issue history.

<div class="manual-two-column" markdown>

<div markdown>
### :material-file-document-outline: Request Summary
Review request number, department, room, requester, required date, business unit and open lines.
</div>

<div class="manual-note" markdown>
### :material-history: Issue History
If you have access, review prior issue transactions for the request before issuing more stock.
</div>

</div>

## Select Stock Source

For each open line, select the stock source from available stock balances.

The source usually includes:

| Source Level | Meaning |
|---|---|
| Warehouse | The store or warehouse from where material will be issued. |
| Sub-inventory | The internal stock area within the warehouse. |
| Locator | The bin, shelf, room or exact stock location, where applicable. |

If there is only one available stock source for an item, the page may preselect it automatically.

## Enter Issue Quantity

<div class="manual-step-list" markdown>

1. Review **Approved**, **Issued** and **Open** quantities.
2. Select a stock source for each item line you want to issue.
3. Enter the **Issue Qty**.
4. Use **Full** to fill the maximum issue quantity allowed by open quantity and available stock.
5. Enter line remarks if needed.
6. Enter overall issue remarks if useful.
7. Click **Issue Stock**.

</div>

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-check-circle-outline: Full Issue
Issue the full open quantity when stock is available.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-progress-clock: Partial Issue
Issue less than the open quantity when stock is limited or only partial issue is required.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-alert-circle-outline: Quantity Limit
Issue quantity cannot be greater than open quantity or available stock.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Fulfillment drawer with stock source, available quantity and issue quantity entry.  
File: `stock-request-fulfillment-issue.png`
</div>

## Confirm Stock Issue

After clicking **Issue Stock**, a confirmation dialog summarizes the issue before posting.

Review:

1. Request number and department.
2. Item lines being issued.
3. Open quantity and issue quantity.
4. Selected stock source.
5. Line remarks and issue remarks.

Click **Confirm Issue** only after verifying all issue details.

!!! warning "Inventory impact"
    Confirming issue reduces stock quantity at the selected stock source and records issue transactions in inventory history.

## Result Of Fulfillment

Fulfillment updates the request and inventory records.

| Result | Meaning |
|---|---|
| Stock balance decreases | Issued quantity is deducted from selected warehouse/sub-inventory/locator. |
| Issue history is created | The issue appears in issue history and stock ledger views. |
| Request status changes | Request becomes partially issued or issued depending on remaining open quantity. |
| Issue slip is available | The issued lines can be printed for handover/signature evidence. |

## Print Issue Slip

After successful issue, use **Print Issue Slip** to print or save the issue document.

The issue slip includes request details, department, requester, issued items, stock source, issue quantity, remarks and signature areas.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock request issue slip print preview.  
File: `stock-request-issue-slip.png`
</div>

## Issue History

Issue history shows posted issue transactions for the selected stock request.

It includes:

- issue transaction number
- item and UOM
- stock source
- issued-to department and room
- issued quantity
- transaction value
- remarks
- user and transaction date

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Issue history table for a fulfilled stock request.  
File: `stock-request-fulfillment-history.png`
</div>

## Partial And Full Fulfillment

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-clock-outline: Approved
The request is approved and waiting for issue.
</div>

<div class="manual-card" markdown>
### :material-package-variant: Partially Issued
Some approved quantity has been issued, but open quantity remains.
</div>

<div class="manual-card" markdown>
### :material-package-check: Issued
The request has been fully issued.
</div>

</div>

A partially issued request can be reopened later from the fulfillment list to issue the remaining open quantity.

## Common Issues

| Issue | What To Check |
|---|---|
| Request is not visible | Confirm the stock request is approved or partially issued. Draft/submitted requests are not ready for fulfillment. |
| Availability shows shortage | Check stock on hand for the item and selected business unit. |
| Stock source list is empty | Confirm the item has positive stock balance in an accessible warehouse/sub-inventory/locator. |
| Issue quantity is rejected | Confirm issue quantity is greater than zero and not more than open quantity or available stock. |
| Issue Stock button is not visible | Confirm you have access to fulfill stock requests and the request is not already fully issued. |
| Issue history is not visible | Confirm you have access to view issue or stock history. |
| Print issue slip does not open | Allow browser popups and try the print action again. |
