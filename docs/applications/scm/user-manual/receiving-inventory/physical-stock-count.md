# Physical Stock Count

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory control workflow</p>
    <h2>Count physical stock, review variance and create adjustment drafts</h2>
    <p>Use Physical Stock Count to compare actual counted quantity with system quantity for a selected stock location. The count records variance and can create stock adjustment drafts for correction.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Starts as</span>
    <strong>Count Plan</strong>
    <span>Review</span>
    <strong>Variance</strong>
    <span>Creates</span>
    <strong>Adjustment Drafts</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-clipboard-list-outline: Plan
Create a snapshot for a business unit and stock location.
</div>

<div class="manual-card" markdown>
### :material-pencil-outline: Count
Enter physical counted quantities for each item line.
</div>

<div class="manual-card" markdown>
### :material-scale-balance: Variance
Compare counted quantity with system quantity.
</div>

<div class="manual-card" markdown>
### :material-tune-variant: Adjust
Create stock adjustment drafts for variance correction.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[Create Count Plan] --> Snapshot[System Stock Snapshot]
    Snapshot --> Entry[Enter Counted Qty]
    Entry --> Variance[Review Variance]
    Variance --> Drafts[Create Adjustment Drafts]
    Drafts --> Adjustments[Stock Adjustments]
    Adjustments --> Approval[Approval]
    Approval --> Posted[Posted To Stock]
```

!!! warning "Important"
    Physical Count does not directly update stock. It creates Stock Adjustment drafts. Inventory changes happen only after those adjustments are approved and posted.

## When To Use Physical Count

Physical Stock Count is used when stores need a controlled comparison between system stock and actual stock available at a physical location.

| Situation | Use Physical Count? | Reason |
|---|---|---|
| Periodic stock verification | Yes | Captures system quantity and records actual counted quantity. |
| Surprise store audit | Yes | Creates an auditable count record for a selected location. |
| Suspicion of mismatch | Yes | Helps identify variance before correction. |
| Normal stock issue to department | No | Use Stock Request Fulfillment. |
| Moving stock between locations | No | Use Stock Transfers. |
| Direct authorized correction without count exercise | Usually no | Use Stock Adjustments if a count plan is not required. |

## Before You Start

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-map-marker-check-outline: Confirm Location
Decide the exact warehouse, sub-inventory and locator to be counted.
</div>

<div class="manual-card" markdown>
### :material-pause-circle-outline: Control Movement
Avoid issuing, transferring or receiving stock at the same location while counting is in progress.
</div>

<div class="manual-card" markdown>
### :material-account-group-outline: Assign Counters
Ensure the physical counting team knows which shelves, bins or rooms are included.
</div>

<div class="manual-card" markdown>
### :material-note-text-outline: Prepare Notes
Keep count sheets or remarks ready for damaged, missing or extra stock observations.
</div>

</div>

!!! tip "Counting discipline"
    Create the count plan close to the actual counting time. The plan captures system quantity at creation time, so later stock movements can make the count harder to reconcile.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Transactions**.
3. Select **Physical Stock Count**.
4. Use the tabs and filters to manage count plans and variance review.

The page shows count number, count date, business unit, location, line count, variance value, status and view action.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Physical Stock Count page with workflow tabs, filters and count list.  
File: `physical-count-list.png`
</div>

## Page Tabs

The screen is organized by the physical count lifecycle. Each tab narrows the list by status so users can focus on the current stage of work.

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-clipboard-list-outline: Count Plans
Create and view count plans that capture the stock snapshot.
</div>

<div class="manual-card" markdown>
### :material-pencil-outline: Count Entry
Enter actual counted quantity for draft count plans.
</div>

<div class="manual-card" markdown>
### :material-scale-balance: Variance Review
Review counted records where variance exists or count entry is complete.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: Posted Counts
View counts where adjustment drafts have already been created.
</div>

</div>

| Tab | Typical User Action | Status Usually Shown |
|---|---|---|
| Count Plans | Create or open count plans. | All or planned counts. |
| Count Entry | Enter actual counted quantities. | Draft counts. |
| Variance Review | Review differences and create adjustment drafts. | Counted counts. |
| Posted Counts | Review counts where adjustment drafts were already created. | Adjustment Created counts. |

## Create A Count Plan

Click **New Count** to create a physical count plan.

<div class="manual-step-list" markdown>

1. Select **Business Unit**.
2. Select **Count Date**.
3. Select **Warehouse**.
4. Select **Sub-Inventory**.
5. Select **Locator** if the count is for a specific locator.
6. Enter remarks if required.
7. Click **Create Plan**.

</div>

The count plan captures the current system stock for the selected location. Those system quantities become the comparison base for physical count entry.

### What The Count Plan Captures

| Captured Detail | Why It Matters |
|---|---|
| Business Unit | Defines the operating unit for the count. |
| Warehouse | Defines the store or stock area being counted. |
| Sub-Inventory | Narrows the count inside the warehouse. |
| Locator | Narrows the count to a bin, shelf or exact location when used. |
| System Quantity | Becomes the baseline for variance. |
| Average Unit Cost | Used to calculate variance value. |

!!! note "Snapshot behavior"
    The system quantity in the count line is the quantity captured for the count plan. If stock moves after plan creation, the physical count team should verify whether the movement happened before or after the count activity.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Create Physical Count plan drawer with business unit, warehouse, sub-inventory and locator.  
File: `physical-count-create.png`
</div>

## Enter Physical Count

Open a draft count from **Count Entry** and enter counted quantity for each line.

<div class="manual-step-list" markdown>

1. Open the draft count.
2. Review item and stock location.
3. Enter **Counted Quantity** for each item.
4. Enter line remarks where needed.
5. Click **Save Count**.

</div>

Counted quantity cannot be negative. If an item is physically not found, enter zero.

### Count Entry Rules

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-numeric-0-box-outline: Zero Is Valid
Enter zero when system stock exists but no physical stock is found.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-minus-circle-outline: Negative Not Allowed
Do not enter negative counted quantity. Variance is calculated automatically.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-comment-text-outline: Use Remarks
Add remarks for damaged stock, missing stock, extra stock or recount notes.
</div>

</div>

### Example Count Entries

| System Qty | Physical Counted Qty | Variance | Meaning |
|---:|---:|---:|---|
| 10 | 10 | 0 | No difference. |
| 10 | 8 | -2 | Two units are short. |
| 10 | 12 | +2 | Two extra units were found. |
| 10 | 0 | -10 | No physical stock found for this system balance. |

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Count entry grid with system quantity, counted quantity and remarks.  
File: `physical-count-entry.png`
</div>

## Review Variance

After count entry is saved, the page calculates variance. This is the control point where stores should verify whether the difference is real before creating adjustment drafts.

| Field | Meaning |
|---|---|
| System Qty | Quantity recorded in the system snapshot. |
| Counted Qty | Quantity physically counted by the user. |
| Variance Qty | Counted quantity minus system quantity. |
| Variance Value | Value impact of the variance. |

<div class="manual-two-column" markdown>

<div markdown>
### :material-arrow-up-bold-circle-outline: Positive Variance
Counted quantity is greater than system quantity. This usually needs an increase adjustment.
</div>

<div class="manual-note" markdown>
### :material-arrow-down-bold-circle-outline: Negative Variance
Counted quantity is less than system quantity. This usually needs a decrease adjustment.
</div>

</div>

### Variance Review Checklist

<div class="manual-step-list" markdown>

1. Confirm the counted quantity was entered against the correct item.
2. Confirm the warehouse, sub-inventory and locator are correct.
3. Recheck high-value or high-variance lines physically.
4. Review remarks entered by the counting team.
5. Confirm whether any stock movement happened during counting.
6. Create adjustment drafts only after the variance is accepted.

</div>

### Variance Value

Variance value helps prioritize review. A small quantity variance can still be important if the item has high value.

| Variance Type | Typical Result |
|---|---|
| Positive quantity variance | Increase adjustment draft may be created. |
| Negative quantity variance | Decrease adjustment draft may be created. |
| Zero variance | No adjustment is normally required. |

## Create Adjustment Drafts

From **Variance Review**, use **Create Adjustment** when the variance is verified and ready for correction.

```mermaid
flowchart LR
    Variance[Variance Review] --> Create[Create Adjustment]
    Create --> Increase[Increase Adjustment Draft]
    Create --> Decrease[Decrease Adjustment Draft]
    Increase --> Submit[Submit Adjustment]
    Decrease --> Submit
    Submit --> Approval[Approval]
    Approval --> Posted[Stock Updated]
```

Physical Count may create separate increase and decrease adjustment drafts depending on the variance lines.

### What Happens After Clicking Create Adjustment

| Variance Line | Draft Created |
|---|---|
| Counted quantity greater than system quantity | Increase stock adjustment draft. |
| Counted quantity less than system quantity | Decrease stock adjustment draft. |
| Counted quantity equal to system quantity | No adjustment line needed. |

The generated adjustment drafts must still be reviewed, submitted and approved in **Stock Adjustments**. Physical Count only prepares the correction; it does not complete the correction.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Variance review with Create Adjustment action.  
File: `physical-count-create-adjustment.png`
</div>

## Adjustment Drafts

After adjustment drafts are created, the count shows adjustment references where available. These references help users trace the correction from the count record to the adjustment approval process.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-plus-circle-outline: Increase Draft
Created for positive variance lines.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-minus-circle-outline: Decrease Draft
Created for negative variance lines.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-send-check-outline: Separate Approval
Generated adjustment drafts must be submitted and approved from Stock Adjustments.
</div>

</div>

## End-To-End Example

```mermaid
sequenceDiagram
    participant Store as Store User
    participant Count as Physical Count
    participant Adj as Stock Adjustment
    participant Appr as Approver
    participant Stock as Stock On Hand

    Store->>Count: Create count plan for Warehouse A / Main Store
    Count-->>Store: Snapshot lines with system quantities
    Store->>Count: Enter counted quantities
    Count-->>Store: Show variance
    Store->>Count: Create adjustment drafts
    Count->>Adj: Create increase/decrease drafts
    Store->>Adj: Submit adjustment drafts
    Appr->>Adj: Approve adjustment
    Adj->>Stock: Update stock balance
```

This example shows why users may need to move from Physical Count to Stock Adjustments before stock balance changes are visible in Stock On Hand.

## Status Guide

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: Draft
The count plan exists and counted quantities can be entered.
</div>

<div class="manual-card" markdown>
### :material-clipboard-check-outline: Counted
Counted quantities are saved and variance can be reviewed.
</div>

<div class="manual-card" markdown>
### :material-tune-variant: Adjustment Created
Stock adjustment drafts have been created for count variance.
</div>

</div>

## Status History

Status history shows count creation, count entry and adjustment draft creation with user and time details.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Physical Count status history.  
File: `physical-count-status-history.png`
</div>

## Physical Count Compared With Stock Adjustment

| Activity | Use When | Stock Impact |
|---|---|---|
| Physical Count | You need to count actual stock and identify variance. | No direct stock impact. |
| Stock Adjustment | You need to correct approved stock variance or other authorized correction. | Updates stock after approval/posting. |
| Stock On Hand | You need to view current system stock. | No stock impact. |

## Good Practices

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-check-all: Count Carefully
Count one defined location at a time and avoid mixing items from nearby bins.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-outline: Recheck Variance
Recount large or unexpected variance before creating adjustment drafts.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-file-sign: Keep Evidence
Use remarks to capture count observations and correction reasons.
</div>

</div>

## What Not To Do

| Avoid | Why |
|---|---|
| Creating count plans long before actual counting | System stock may change before physical count happens. |
| Using Physical Count for normal issue | Stock issue should be done through Stock Request Fulfillment. |
| Creating adjustment drafts without variance review | Incorrect adjustments can distort stock balances. |
| Expecting stock to change immediately after count entry | Stock changes only after generated adjustments are posted. |

## Common Issues

| Issue | What To Check |
|---|---|
| New Count button is not visible | Confirm you have access to create physical counts. |
| Warehouse list is empty | Select a business unit with active warehouses. |
| Sub-inventory list is empty | Select a warehouse with active sub-inventories. |
| Count line is missing | Confirm stock exists in the selected location when the plan was created. |
| Counted quantity is rejected | Counted quantity cannot be negative. |
| Create Adjustment button is not visible | Confirm count status is Counted and you have access to create adjustment drafts. |
| Stock did not change after physical count | Submit and approve the generated Stock Adjustment drafts. Physical Count alone does not update stock. |
| Variance seems wrong | Confirm counted quantity was entered for the correct item/location and check whether stock moved after plan creation. |
| Adjustment draft was created but not posted | Open Stock Adjustments, submit the draft and complete approval. |
| Count should be repeated | Create a fresh count plan so system quantities are captured again. |
