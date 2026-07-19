# Stock Requests

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory request workflow</p>
    <h2>Request consumable inventory from stores</h2>
    <p>Use Stock Requests when a department needs consumable inventory items from stores. A request can be saved, submitted for approval, corrected after pushback and tracked until the store issues the requested stock.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Draft Request</strong>
    <span>Approved as</span>
    <strong>Ready For Issue</strong>
    <span>Next step</span>
    <strong>Fulfillment</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-file-document-plus-outline: Create
Create a request for consumable inventory items.
</div>

<div class="manual-card" markdown>
### :material-package-variant-closed: Add Items
Select inventory items and enter requested quantities.
</div>

<div class="manual-card" markdown>
### :material-send-check-outline: Submit
Send the request for approval when details are complete.
</div>

<div class="manual-card" markdown>
### :material-truck-delivery-outline: Track Issue
Track approved requests until stores issue the stock.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[New Request] --> Header[Business Unit And Department]
    Header --> Items[Add Items]
    Items --> Draft[Save Draft]
    Draft --> Submit[Submit]
    Submit --> Approval[Approval]
    Approval --> Approved[Approved]
    Approval --> Pushback[Pushed Back]
    Pushback --> Correct[Correct Request]
    Correct --> Submit
    Approved --> Fulfill[Store Fulfillment]
    Fulfill --> Partial[Partially Issued]
    Fulfill --> Issued[Issued]
```

!!! tip "Best practice"
    Enter a clear purpose and realistic required date. This helps approvers and store teams understand urgency and issue the correct material.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Transactions**.
3. Select **Stock Requests**.
4. Use status cards, filters and search to find requests.

The page shows request number, request date, requesting department, room, requester, required date, line count, status and available actions.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Request list with status cards, filters, table and view action.  
File: `stock-request-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Status Cards
Filter drafts, pushed back, submitted and approved requests quickly.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Filter by business unit, status or search text.
</div>

<div class="manual-card" markdown>
### :material-calendar-clock: Required Date Cue
See whether a request is due soon or overdue.
</div>

<div class="manual-card" markdown>
### :material-eye-outline: View Action
Open the request detail, approval trail, status history and available edit/submit actions.
</div>

</div>

## Create A Stock Request

Click **New Request** to open the request drawer.

<div class="manual-step-list" markdown>

1. Select the **Business Unit**.
2. Select the **Department** requesting the material.
3. Select the **Room** if applicable.
4. Select the **Required Date**.
5. Enter the **Purpose** of the request.
6. Add one or more request lines.
7. Save the request.

</div>

Business unit and department choices depend on your assigned access. If you are assigned to one department, the page may preselect it for you.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Create Stock Request drawer with business unit, department, room, required date and purpose.  
File: `stock-request-create.png`
</div>

## Add Request Lines

Use **Add Item** to open the item finder. Only consumable inventory items are shown for selection.

<div class="manual-step-list" markdown>

1. Click **Add Item**.
2. Search for the required item.
3. Select the item.
4. Enter the requested quantity.
5. Add line remarks if needed.
6. Remove incorrect lines before saving.

</div>

<div class="manual-two-column" markdown>

<div markdown>
### :material-magnify: Item Finder
Search and select active consumable inventory items for the selected business unit.
</div>

<div class="manual-note" markdown>
### :material-alert-circle-outline: Quantity Check
Enter a quantity greater than zero. Use remarks when the item request needs explanation.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Item finder and request line quantity entry.  
File: `stock-request-item-search.png`
</div>

## Save And Submit

A saved request remains editable while it is in draft status. Submit it when the department, purpose, required date and item quantities are complete.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Draft
Use draft while item details, quantity or purpose still need review.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit
Submit when the request is ready for approval.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-calendar-alert: Date Rule
The required date cannot be in the past.
</div>

</div>

## View Request Details

Open a request to review the full details. The drawer shows header information, approval trail, request lines and status history.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Request detail drawer with approval trail, request lines and status history.  
File: `stock-request-detail.png`
</div>

## Approval Trail

After submission, the approval trail shows who needs to act and what has already happened.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-check-circle-outline: Approved
A level has approved the request.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-send-check-outline: Submitted
The request is currently routed for approval.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-timer-sand: Pending
A later level is waiting for earlier approval to finish.
</div>

</div>

Approvers act from **My Approvals**. Once final approval is complete, the request becomes available for store fulfillment.

## Correct A Pushed Back Request

If an approver pushes the request back, the request returns with correction remarks.

<div class="manual-step-list" markdown>

1. Open the pushed back request.
2. Read the correction remarks.
3. Click **Edit**.
4. Correct department, room, required date, purpose or line quantities as required.
5. Save the changes.
6. Enter resubmission remarks.
7. Click **Resubmit**.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Pushed back Stock Request with correction message and resubmission remarks.  
File: `stock-request-pushback-edit.png`
</div>

## Fulfillment Handoff

An approved stock request is not the final issue of material. Store users complete the issue from the **Stock Request Fulfillment** page.

```mermaid
flowchart LR
    Approved[Approved Request] --> Store[Store Review]
    Store --> Issue[Issue Quantity]
    Issue --> Partial[Partially Issued]
    Issue --> Full[Issued]
```

The request line shows requested, approved and issued quantities. If stores issue only part of the approved quantity, the request remains partially issued until the remaining quantity is issued or the process is otherwise closed.

## Status Guide

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: Draft
The request is saved but not submitted.
</div>

<div class="manual-card" markdown>
### :material-send-clock-outline: Submitted
The request has been submitted and is waiting for approval.
</div>

<div class="manual-card" markdown>
### :material-keyboard-return: Pushed Back
An approver returned the request for correction.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Approved
The request is approved and ready for store fulfillment.
</div>

<div class="manual-card" markdown>
### :material-truck-fast-outline: Partially Issued
Stores have issued some, but not all, approved quantity.
</div>

<div class="manual-card" markdown>
### :material-package-check: Issued
Stores have issued the request quantity.
</div>

<div class="manual-card" markdown>
### :material-cancel: Cancelled
The request is no longer active for issue.
</div>

</div>

## Status History

Status history shows each movement of the request, including submission, pushback, correction, approval and issue-related changes.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock Request status history with action remarks.  
File: `stock-request-status-history.png`
</div>

## Common Issues

| Issue | What To Check |
|---|---|
| New Request button is not visible | Confirm you have access to create stock requests. |
| Business unit or department is missing | Confirm your business unit and department access is configured. |
| Item does not appear in item finder | Confirm the item is active and is a consumable inventory item for the selected business unit. |
| Required date is rejected | Select today or a future date. |
| Submit button is not visible | Confirm the request is your own draft or pushed back request. |
| Request is approved but not issued | Store users must complete issue from Stock Request Fulfillment. |
| Request is partially issued | Some approved quantity is still pending issue by stores. |
