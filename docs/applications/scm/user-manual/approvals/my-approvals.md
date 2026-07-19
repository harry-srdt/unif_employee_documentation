# My Approvals

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Approval workspace</p>
    <h2>Review submitted documents and record approval decisions</h2>
    <p>Use My Approvals to act on SCM documents routed to you. The page brings pending tasks, document details, approval chain, attachments and remarks together so you can approve, push back or reject with confidence.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Shows</span>
    <strong>Pending Tasks</strong>
    <span>Decision actions</span>
    <strong>Approve / Pushback / Reject</strong>
    <span>Remarks</span>
    <strong>Required For Pushback Or Reject</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-clipboard-check-outline: Review
Open the submitted document and check its business details.
</div>

<div class="manual-card" markdown>
### :material-timeline-check-outline: Trace
Review prior approval levels and routing status.
</div>

<div class="manual-card" markdown>
### :material-comment-text-outline: Remark
Enter clear remarks, especially when returning or rejecting work.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: Decide
Approve, push back or reject from the action drawer.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Start[Open My Approvals] --> Search[Find Task]
    Search --> Open[Open Action Drawer]
    Open --> Review[Review Document]
    Review --> Chain[Check Approval Chain]
    Chain --> Decision{Decision}
    Decision --> Approve[Approve]
    Decision --> Pushback[Push Back]
    Decision --> Reject[Reject]
    Pushback --> Remarks[Enter Remarks]
    Reject --> Remarks
    Remarks --> Submit[Confirm Action]
    Approve --> Submit
```

!!! tip "Best practice"
    Before acting, check the document amount, business unit, line details, attachments and approval trail. Use remarks that explain the decision clearly for the next user.

## Opening The Screen

1. Open **My Approvals** from the SCM menu.
2. Review the list of documents submitted to you.
3. Use search to find a document by number, business unit, transaction type or requester.
4. Click the action button to open the approval drawer.

The list shows document number, transaction type, business unit, submitter, submitted date, approval level, required approval mode and current task status.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** My Approvals list with search, pending task table and action button.  
File: `my-approvals-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-magnify: Search
Find a task by document number, business unit, transaction type or requester.
</div>

<div class="manual-card" markdown>
### :material-file-document-outline: Document Column
Shows the transaction number and document type.
</div>

<div class="manual-card" markdown>
### :material-office-building-outline: Business Unit
Shows where the approval belongs.
</div>

<div class="manual-card" markdown>
### :material-account-arrow-up-outline: Submitted By
Shows who submitted the document and when it was submitted.
</div>

<div class="manual-card" markdown>
### :material-layers-triple-outline: Level
Shows the approval level currently routed to you.
</div>

<div class="manual-card" markdown>
### :material-account-check-outline: Required
Shows whether approval requires any one approver or all approvers at that level.
</div>

</div>

## Supported Approval Documents

My Approvals can show different SCM documents depending on your role and routed tasks. Each document type needs a slightly different review approach.

| Document Type | What To Review | Common Decision Point |
|---|---|---|
| Purchase Requisition | Requested items, quantity, required date, justification and attachments. | Is the requirement valid and clearly justified? |
| Purchase Order | Supplier, source, lines, taxes, charges, discounts, amount and attachments. | Is the supplier order correct and ready to be issued later? |
| Supplier Invoice | Purchase order, received lines, invoice amount, attachments and payable status. | Does the invoice match the received goods and supporting document? |
| Stock Request | Requesting department, items, quantity and business justification. | Is the requested material reasonable for the department need? |
| Stock Transfer | Source and destination stock movement details. | Is stock being moved from and to the correct place? |
| Stock Adjustment | Adjustment reason, item quantity and value impact. | Is the stock correction properly justified? |

## Approval Responsibility

Approving a document means you have reviewed the submitted details and agree that the document can move forward. The approval list is not only a notification list; it is a work queue for decisions assigned to you.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-shield-check-outline: Confirm
Check that the document makes business sense for the selected business unit, department or store.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-alert-circle-outline: Challenge
Use pushback when details are missing, unclear or need correction before the document proceeds.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-close-octagon-outline: Stop
Use reject when the request itself should not continue.
</div>

</div>

## Open A Task

Click the action button on a pending row. The approval drawer opens with two main areas:

<div class="manual-two-column" markdown>

<div markdown>
### :material-timeline-clock-outline: Approval Chain
Shows approval levels, approvers, current routing status, prior actions and remarks.
</div>

<div class="manual-note" markdown>
### :material-file-search-outline: Document Review
Shows the submitted document details. The content changes based on whether the task is for PR, PO, invoice or inventory transaction.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Approval action drawer with approval chain and document detail view.  
File: `my-approvals-detail.png`
</div>

## Review Before Decision

<div class="manual-step-list" markdown>

1. Confirm the **Document Number** and **Transaction Type**.
2. Confirm the **Business Unit**.
3. Check who submitted the document and when.
4. Review line details, amount, tax and supporting documents where available.
5. Review previous approval levels and remarks.
6. Enter remarks if your decision needs explanation.

</div>

For purchase orders, also check supplier details, item cost, tax amount, charges, discounts and total amount. For supplier invoices, check the purchase order, invoice lines and attachments. For inventory approvals, check item movement, quantity and reason.

## Document-Wise Review Checklist

Use this checklist when the approval drawer is open.

| Document | Must Check | Push Back If |
|---|---|---|
| Purchase Requisition | Item, quantity, required date, justification and attachment. | Requirement is unclear, quantity looks wrong or support is missing. |
| Purchase Order | Supplier, source document, line price, tax, charges, discount and total. | Supplier, rate, tax or attachment needs correction. |
| Supplier Invoice | Invoice number, invoice date, PO/receipt reference, invoice amount and proof. | Invoice does not match received goods or supporting document is missing. |
| Stock Request | Department, item, requested quantity and purpose. | Quantity or purpose needs clarification. |
| Stock Transfer | Source store, destination store, item and transfer quantity. | Source or destination is incorrect, or quantity needs review. |
| Stock Adjustment | Increase/decrease type, reason, quantity and value impact. | Reason is weak or the correction needs supporting explanation. |
| Physical Count Variance | Counted quantity, system quantity and variance. | Count entry or variance needs rechecking before correction. |

!!! tip "A useful approval habit"
    Read the document from top to bottom once, then read only the amount, quantity, attachment and remarks again before choosing the action. Most approval mistakes happen in those areas.

## Approval Chain

The approval chain shows how the document is moving through approval levels. It also helps you understand whether you are the first reviewer, a later reviewer or the final reviewer before the document moves to the next stage.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-check-circle-outline: Approved Level
A previous approver has already approved that level.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-send-check-outline: Current Level
The task is routed for action at the current level.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-timer-sand: Waiting Level
A later approval level is waiting for earlier levels to finish.
</div>

</div>

Approval mode also matters:

| Mode | Meaning | What You Should Expect |
|---|---|---|
| Any one approver | One approver at the level can complete the level. | The task may disappear after another approver at the same level acts. |
| All approvers | Every approver at the level must act before the document moves forward. | The document may remain at the same level until all required approvers complete their action. |

## Choosing The Correct Action

| Situation | Recommended Action | Reason |
|---|---|---|
| Document is complete and correct | Approve | The document can move forward. |
| A field, quantity, attachment or tax detail needs correction | Pushback | The creator can correct and resubmit. |
| The document is valid but you want to record a note | Approve with remarks | The document moves forward and your note remains visible. |
| The business requirement itself is not acceptable | Reject | The document should not proceed. |
| You are unsure after review | Pushback with a question | The creator can clarify before approval. |
| The wrong business unit, department, supplier or item is selected | Pushback | The document owner must correct the source details. |

## Enter Remarks

Remarks are optional for approval but important when clarification is useful. Remarks are required when using **Pushback** or **Reject**.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-thumb-up-outline: Approval Remarks
Use remarks to record confirmation, condition or useful context.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-keyboard-return: Pushback Remarks
Explain what needs to be corrected before resubmission.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-close-circle-outline: Rejection Remarks
Explain why the document should not proceed.
</div>

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Approval remarks and Approve, Pushback, Reject action buttons.  
File: `my-approvals-action.png`
</div>

## What Happens After Your Action

| Action | What Happens Next | What The Submitter Sees |
|---|---|---|
| Approve | The document moves to the next approval level or final approved status. | The approval trail shows your approval and remarks, if entered. |
| Pushback | The document returns for correction. | The submitter sees your remarks and can correct the document. |
| Reject | The document stops in the approval process. | The submitter sees the rejection status and rejection remarks. |

In some workflows, final approval enables the next operational step. For example, an approved purchase requisition can be used for purchase order creation, and an approved stock request can be fulfilled by stores.

## Decision Meaning

<div class="manual-status-grid" markdown>

<div class="manual-card" markdown>
### :material-check-circle-outline: Approve
Allows the document to move to the next approval level or final approved status.
</div>

<div class="manual-card" markdown>
### :material-keyboard-return: Pushback
Returns the document to the submitter or owner for correction and resubmission.
</div>

<div class="manual-card" markdown>
### :material-close-circle-outline: Reject
Stops the document from proceeding in the approval process.
</div>

</div>

## Approve A Task

<div class="manual-step-list" markdown>

1. Open the task.
2. Review document details and supporting documents.
3. Check the approval chain.
4. Enter remarks if needed.
5. Click **Approve**.
6. Confirm the task disappears from your pending approval list.

</div>

If this is the final required approval, the document moves to its approved or next operational status. For some inventory flows, final approval may also trigger the next stock movement step.

## Push Back A Task

Use pushback when the document is mostly valid but requires correction.

<div class="manual-step-list" markdown>

1. Open the task.
2. Identify what needs correction.
3. Enter clear remarks describing the required change.
4. Click **Pushback**.
5. The document returns for correction and can be resubmitted later.

</div>

Examples of useful pushback remarks:

| Situation | Helpful Remark |
|---|---|
| Missing attachment | "Please attach supplier quotation before resubmitting." |
| Quantity issue | "Line 2 quantity appears higher than requirement; please verify." |
| Tax issue | "Please review GST rate before resubmission." |
| Wrong business unit | "Business unit appears incorrect for this request; please correct and resubmit." |
| Missing reason | "Please add a clear reason for the adjustment before resubmitting." |
| Invoice mismatch | "Invoice amount does not match the received lines; please verify." |

## Reject A Task

Use reject when the document should not continue. Rejection is stronger than pushback because it stops the approval path for that document.

<div class="manual-step-list" markdown>

1. Open the task.
2. Confirm rejection is the correct decision.
3. Enter a clear rejection reason.
4. Click **Reject**.
5. The document is stopped from moving further in approval.

</div>

!!! warning "Use rejection carefully"
    Reject should be used when the document should not proceed. If the submitter only needs to correct information, use Pushback instead.

## Attachments And Supporting Details

Where available, the drawer shows attachments and supporting transaction information. Use preview or download actions to verify supporting documents before approval.

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-paperclip: Attachments
Review uploaded supporting documents before action.
</div>

<div class="manual-card" markdown>
### :material-history: Status History
Check previous movement and remarks for the document.
</div>

<div class="manual-card" markdown>
### :material-source-branch: Linked Documents
Supplier invoice approvals may show linked PR, PO and GRN details.
</div>

</div>

## Common Issues

| Issue | What To Check |
|---|---|
| No tasks are visible | Confirm documents are actually routed to you and still pending at your approval level. |
| A known document is missing | It may be waiting at an earlier approval level or already acted upon by another approver. |
| Task disappeared before action | Another approver at the same level may have completed the action, or the document may no longer be pending. |
| Pushback or Reject does not proceed | Enter remarks before using Pushback or Reject. |
| Document details look incomplete | Refresh the page and reopen the task. If still incomplete, ask the submitter to verify the source document. |
| Approval action is disabled | Wait for the current action to finish or check whether the task is still pending. |
| Attachment does not open | Download the attachment and open it locally, or ask the submitter to upload the file again. |
| Wrong approver received task | Ask the functional administrator to check the approval setup for that transaction and business unit. |
| Same document appears again | The document may have been corrected and resubmitted after pushback. Review the latest remarks before acting. |

## Good Approval Practice

1. Do not approve only from the list row; open and review the document.
2. Use pushback for correctable issues.
3. Use reject only when the document should not proceed.
4. Keep remarks short, clear and action-oriented.
5. Check attachments for supplier, price, receipt or payment evidence where relevant.
6. Read previous approver remarks before adding your decision.
7. If the document amount or quantity is unusually high, review the justification again.
8. If you are the final approver, be extra careful because your approval may unlock the next business step.

## Quick Reference

| Need | Do This |
|---|---|
| Document is correct | Approve. |
| Creator must fix something | Pushback with specific remarks. |
| Document should stop | Reject with clear reason. |
| You need supporting proof | Check attachments before deciding. |
| You need to understand prior action | Review the approval chain and status history. |
| You are not sure why the task came to you | Check approval level and required approval mode. |
