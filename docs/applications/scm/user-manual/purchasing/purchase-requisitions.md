# Purchase Requisitions

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Purchasing workflow</p>
    <h2>Raise, track and correct internal purchase demand</h2>
    <p>Use Purchase Requisitions to request items or services before a purchase order is created. A requisition records what is needed, when it is needed, why it is needed and the estimated value.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Draft</strong>
    <span>Moves through</span>
    <strong>Approval</strong>
    <span>Ends as</span>
    <strong>Ready for PO</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-plus-circle-outline: Create
Raise a new requirement for purchasable items.
</div>

<div class="manual-card" markdown>
### :material-content-save-outline: Save Draft
Keep the request editable while details are still being prepared.
</div>

<div class="manual-card" markdown>
### :material-send-check-outline: Submit
Send the completed request to the approval process.
</div>

<div class="manual-card" markdown>
### :material-file-edit-outline: Correct
Update and resubmit a request that was pushed back.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    NewPR[New PR] --> AddLines[Add Lines]
    AddLines --> Draft[Save Draft]
    Draft --> Submit[Submit]
    Submit --> Approval[Approval]
    Approval --> Approved[Ready For PO]
    Approval --> Pushback[Pushed Back]
    Pushback --> Correct[Correct Details]
    Correct --> Submit
```

!!! tip "Best practice"
    Add a clear justification and supporting documents before submitting. It helps approvers understand the business need without sending the request back for clarification.

## Opening The Screen

1. Open **Purchasing** from the SCM menu.
2. Select **Purchase Requisitions**.
3. Use the cards and filters at the top of the page to narrow the list.

The page shows purchase requisitions by number, business unit, requester, required date, number of lines, amount and status.

<figure class="manual-screenshot" markdown>
![Purchase Requisitions list screen](../../../../assets/images/scm/user-manual/purchase-requisition-list.png)
<figcaption>Purchase Requisitions list with status cards, due soon summary, filters and requisition actions.</figcaption>
</figure>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Status Cards
Quickly filter **Draft**, **Pending Approval**, **Pushed Back** and **Approved** requisitions.
</div>

<div class="manual-card" markdown>
### :material-clock-alert-outline: Due Soon
See requisitions required within the next few days.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: Filters
Narrow the list by business unit, status or search text.
</div>

<div class="manual-card" markdown>
### :material-gesture-tap-button: Actions
View, edit, submit or resubmit depending on the requisition status and your access.
</div>

</div>

## Create A Purchase Requisition

<div class="manual-step-list" markdown>

1. Click **New PR**.
2. Select the **Business Unit**.
3. Select the **Required Date**.
4. Confirm or enter the **Currency**.
5. Enter a clear **Justification** so approvers understand the business need.
6. Add one or more line items.
7. Save the requisition as draft, or submit it for approval if it is complete.

</div>

A requisition number is assigned when the requisition is saved.

<figure class="manual-screenshot" markdown>
![Create Purchase Requisition drawer](../../../../assets/images/scm/user-manual/purchase-requisition-create.png)
<figcaption>Create Purchase Requisition drawer with business unit, required date, currency, justification and line entry.</figcaption>
</figure>

## Add Line Items

Each requisition must have at least one line item.

<div class="manual-two-column" markdown>

<div markdown>
### :material-format-list-checks: Line Details

1. Search and select the item.
2. Confirm the unit of measure.
3. Enter the quantity required.
4. Enter the estimated unit price if available.
5. Review the line amount and total amount.
6. Add more lines if multiple items are required.
</div>

<div class="manual-note" markdown>
### :material-package-variant-closed-check: Item Availability
Only active purchasable items for the selected business unit are available for selection.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Purchase Requisition item search modal](../../../../assets/images/scm/user-manual/purchase-requisition-item-search.png)
<figcaption>Item search modal showing active purchasable items available for the selected business unit.</figcaption>
</figure>

## Draft And Submission

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--accent" markdown>
### :material-content-save-outline: Save Draft
Use **Save Draft** when the requisition is not ready for approval yet. Draft requisitions can still be edited by the requester.
</div>

<div class="manual-card manual-card--success" markdown>
### :material-send-check-outline: Submit For Approval
Use **Submit for Approval** when the requisition is ready for review. If an approval path is configured, the status becomes **Pending Approval**.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-check-decagram-outline: Auto Approval
If no approval is required for the selected business unit and request details, the requisition may become **Approved** immediately.
</div>

</div>

## Edit Or Resubmit

A requisition can be edited when it is in **Draft** or **Pushed Back** status.

<div class="manual-step-list" markdown>

1. Open the requisition from the list.
2. Review the approver remarks and status history.
3. Correct the required date, justification or line details as needed.
4. Save the correction.
5. Resubmit the requisition.

</div>

!!! warning "Editing limit"
    Once a requisition is pending approval or approved, the requester cannot edit its contents from this screen.

<figure class="manual-screenshot" markdown>
![Pushed back Purchase Requisition correction screen](../../../../assets/images/scm/user-manual/purchase-requisition-pushback-edit.png)
<figcaption>Pushed back requisition opened for correction before resubmission.</figcaption>
</figure>

## Attach Supporting Documents

<div class="manual-two-column" markdown>

<div markdown>
Attachments can be added while the requisition is editable.

1. Open the requisition for editing.
2. Go to the **Attachments** section.
3. Enter a short description if helpful.
4. Upload the supporting file.
</div>

<div class="manual-note" markdown>
### :material-file-eye-outline: Preview And Download
Uploaded files can be previewed or downloaded from the requisition details. Attachments can be removed only while the requisition is still editable.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Purchase Requisition attachment panel](../../../../assets/images/scm/user-manual/purchase-requisition-attachments.png)
<figcaption>Attachment panel with upload, preview, download and remove actions.</figcaption>
</figure>

## View Requisition Details

Use the view action to open the requisition details.

<div class="manual-card-grid manual-card-grid--five" markdown>

<div class="manual-card" markdown>
### :material-card-account-details-outline: Header
Business unit, requester, required date, currency and justification.
</div>

<div class="manual-card" markdown>
### :material-format-list-numbered: Lines
Requested items, quantities, unit of measure and estimated value.
</div>

<div class="manual-card" markdown>
### :material-paperclip: Attachments
Supporting files added by the requester.
</div>

<div class="manual-card" markdown>
### :material-account-arrow-right-outline: Approval Trail
Current routing position and approver actions.
</div>

<div class="manual-card" markdown>
### :material-history: Status History
Complete movement of the requisition from creation onward.
</div>

</div>

<figure class="manual-screenshot" markdown>
![Purchase Requisition detail view](../../../../assets/images/scm/user-manual/purchase-requisition-detail.png)
<figcaption>Requisition detail view with header, line details, attachments, approval trail and status history.</figcaption>
</figure>

<figure class="manual-screenshot" markdown>
![Purchase Requisition status history panel](../../../../assets/images/scm/user-manual/purchase-requisition-status-history.png)
<figcaption>Status history panel showing status movement, action remarks and user details.</figcaption>
</figure>

## Status Guide

<div class="manual-status-grid" markdown>

<div markdown>
**:material-file-document-edit-outline: Draft**

The requisition is saved but not submitted.
</div>

<div markdown>
**:material-timer-sand: Pending Approval**

The requisition is waiting for approval.
</div>

<div markdown>
**:material-keyboard-return: Pushed Back**

An approver returned the requisition for correction.
</div>

<div markdown>
**:material-check-circle-outline: Approved**

The requisition is approved and can be used for purchase order creation.
</div>

<div markdown>
**:material-close-circle-outline: Rejected**

The requisition was rejected during approval.
</div>

</div>

## What Happens After Approval

After approval, the requisition becomes available for purchase order creation. Purchasing users can create a purchase order from approved requisition lines.

## Common Issues

| Situation | What To Check |
|---|---|
| **New PR** is not visible | Your user may not have access to create purchase requisitions. |
| Business unit is missing | Confirm that your SCM access includes the required business unit. |
| Item is not available in search | The item may not be active, may not be enabled for purchasing, or may belong to another business unit. |
| Required date is not accepted | The required date cannot be earlier than the requisition date. |
| Submit action is not visible | The requisition may already be submitted, approved or not editable by you. |
| Attachments cannot be changed | Attachments can be changed only while the requisition is draft or pushed back. |
| Requisition is not visible | You may only see requisitions that you requested, approved or are allowed to manage for your business unit. |
