# Key Workflows

SCM work usually crosses several pages and responsibilities. This guide shows where a process starts, who normally performs each stage, what moves the record forward and where to verify the result.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Cross-Module Process Guide</p>
    <h2>Follow the document, the responsibility and the next controlled action</h2>
    <p>A completed action in one work area often creates the starting point for another user. Use these maps to understand the handoff instead of expecting one person or one page to complete the entire process.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Workflow Rule</span>
    <strong>Create → Review → Act → Verify</strong>
    <span>Status and history provide the evidence</span>
  </div>
</div>

## Choose A Workflow

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-cart-arrow-right: [Procurement To Payment](#procurement-to-payment)
Purchase demand moves through ordering, receipt, invoice approval and payment recording.
</div>

<div class="manual-card" markdown>
### :material-package-variant: [Stock Request To Issue](#stock-request-to-issue)
Department demand moves through approval, store fulfilment and issue verification.
</div>

<div class="manual-card" markdown>
### :material-swap-horizontal: [Inventory Movement And Control](#inventory-movement-and-control)
Transfers, adjustments and physical counts maintain controlled stock accuracy.
</div>

<div class="manual-card" markdown>
### :material-barcode-scan: [Stock To Registered Asset](#stock-to-registered-asset)
Eligible received stock becomes individually controlled asset records.
</div>

<div class="manual-card" markdown>
### :material-account-switch-outline: [Asset Request To Custody](#asset-request-to-custody)
Approved demand is fulfilled with a specific asset and acknowledged by its custodian.
</div>

<div class="manual-card" markdown>
### :material-check-decagram-outline: [Approval Decisions](#approval-decisions)
Assigned approvers review evidence and approve, push back or reject.
</div>

</div>

## How To Read The Maps

| Element | Meaning |
|---|---|
| Stage | The business step currently being performed. |
| Primary role | The responsibility that normally owns the step; actual access depends on assigned permissions. |
| Screen | The SCM page used for the action or verification. |
| Entry condition | What must already exist or be true before the step can start. |
| Result | The record, status or operational effect handed to the next stage. |

!!! important "A page opening does not grant every action"
    View, create, submit, approve, issue, post, assign and payment-update permissions are separate. Data scope and document status are checked in addition to the user's role.

## Procurement To Payment

This is the main purchasing chain from internal demand to recorded supplier payment.

```mermaid
flowchart TB
  NEED[Business Need] --> PR[Purchase Requisition]
  PR --> PRA{PR Approval}
  PRA -->|Approved| PO[Purchase Order]
  PRA -->|Push Back| PR
  PO --> POA{PO Approval}
  POA -->|Approved| ISSUE[Issue PO]
  POA -->|Push Back| PO
  ISSUE --> GRN[Goods Receipt]
  GRN --> POST[Post Accepted Stock]
  POST --> INV[Supplier Invoice]
  INV --> INVA{Invoice Approval}
  INVA -->|Approved| PAY[Payment Update]
  INVA -->|Push Back| INV
```

### Stage Handoffs

| Stage | Primary Role | Screen | Entry Condition | Result / Next Handoff |
|---|---|---|---|---|
| Record demand | Requester or Purchasing Buyer | [Purchase Requisitions](purchasing/purchase-requisitions.md) | A valid business need, business unit, required date and item lines. | Draft PR ready to review and submit. |
| Submit PR | PR creator with submit access | Purchase Requisitions | Required header/line details are complete. | Approval task is created according to workflow. |
| Decide PR | Assigned PR Approver | [My Approvals](approvals/my-approvals.md) | A pending task is assigned within authority. | Approved PR can be sourced; pushback returns it for correction. |
| Prepare PO | Purchasing Buyer or Manager | [Purchase Orders](purchasing/purchase-orders.md) | Approved demand or an authorised direct-order need; valid supplier and commercial terms. | Draft PO ready for approval. |
| Decide PO | Assigned PO Approver | My Approvals | Submitted PO task and supporting commercial details. | Approved PO becomes eligible for issue. |
| Issue PO | Purchasing Manager or authorised buyer | Purchase Orders | PO is approved and complete. | Supplier-facing order is issued and available for receiving. |
| Record receipt | Store Operator or Manager | [Goods Receipts](receiving-inventory/goods-receipts.md) | Issued PO has receivable quantity and physical material has arrived. | GRN records received, accepted and rejected quantities. |
| Post inventory | Authorised receiving user | Goods Receipts | GRN accepted quantity and posting preview are correct. | Stock balance and ledger are updated for accepted inventory. |
| Record invoice | Invoice User | [Supplier Invoices](payables/supplier-invoices.md) | Supplier invoice and eligible PO/GRN receipt lines are available. | Draft invoice captures matching, adjustments and attachments. |
| Submit invoice | Invoice User | Supplier Invoices | Invoice number, dates, lines, totals and evidence are complete. | Invoice approval task is created where configured. |
| Decide invoice | Assigned Invoice Approver | My Approvals | Invoice task, document chain and attachments are available. | Approved invoice is ready for finance payment processing. |
| Record payment | Finance User | Supplier Invoices | Payment has occurred outside SCM and approved invoice is available. | Payment status, reference, date and proof are recorded. |

### Important Decision Points

<div class="manual-two-column" markdown>

<div class="manual-note manual-card--accent" markdown>
### :material-source-branch: Direct PO Or From PR?
Use an approved PR when the order fulfils recorded internal demand. Use direct PO creation only when policy and your permission allow a purchase without a preceding PR.
</div>

<div class="manual-note manual-card--warning" markdown>
### :material-truck-check-outline: Received Is Not Always Accepted
GRN received quantity records physical arrival. Only accepted quantity should be posted into usable stock; rejected quantity remains part of receipt evidence.
</div>

</div>

<div class="manual-two-column" markdown>

<div class="manual-note manual-card--success" markdown>
### :material-file-document-check-outline: Match Before Invoice Submission
Review supplier, PO, GRN, item, quantity, price, tax and adjustments. The document chain should support the amount being submitted.
</div>

<div class="manual-note" markdown>
### :material-cash-check: Payment Is A Separate Responsibility
Invoice creation/submission and payment-status update are separated duties. Invoice view alone does not grant either action.
</div>

</div>

### Verify The Chain

| What To Confirm | Where To Check |
|---|---|
| PR decision and remarks | PR detail and Status History; My Approvals History for the approver. |
| PO approval, issue and amendments | PO detail, approval trail, issue history and Status History. |
| Accepted and posted receipt | GRN detail, posting preview/result and Stock On Hand. |
| Invoice matching and approval | Supplier Invoice document chain, attachments and Status History. |
| Outstanding amount by supplier | **Payables → Payables by Supplier**. |
| Invoice/payment activity for a period | **Payables → Supplier Payment Statement**. |

## Stock Request To Issue

This workflow serves internal demand from available inventory rather than purchasing new material.

```mermaid
flowchart TB
  DEPT[Department Need] --> REQ[Stock Request]
  REQ --> APR{Approval}
  APR -->|Push Back| REQ
  APR -->|Reject| STOP[Stops]
  APR -->|Approve| FULFIL[Store Fulfilment]
  FULFIL --> LEDGER[Issue Ledger]
  LEDGER --> HIST[Issue History]
  LEDGER --> BAL[Updated Stock On Hand]
```

| Stage | Primary Role | Screen | Entry Condition | Result / Next Handoff |
|---|---|---|---|---|
| Create request | Department User or authorised requester | [Stock Requests](receiving-inventory/stock-requests.md) | Valid department, required date, item and requested quantity. | Draft request. |
| Submit request | Request creator | Stock Requests | Lines and justification are complete. | Pending approval task. |
| Decide request | Assigned Approver | [My Approvals](approvals/my-approvals.md) | Pending task within authority. | Approved request becomes available to stores. |
| Select source stock | Store Operator or Manager | [Stock Request Fulfilment](receiving-inventory/stock-request-fulfillment.md) | Approved unfulfilled quantity and available authorised stock. | Item/location allocation ready for issue. |
| Fulfil | Store Operator or Manager | Stock Request Fulfilment | Source, available quantity and issue quantity are confirmed. | Stock balance reduces and issue ledger entries are created. |
| Verify issue | Requester, store or reviewer | [Issue History](receiving-inventory/issue-history.md) | Fulfilment completed. | Issue detail and printable issue slip are available. |
| Verify balance | Store or inventory reviewer | [Stock On Hand](receiving-inventory/stock-on-hand.md) | Issue posting completed. | Latest available stock is visible. |

!!! warning "Requested quantity is not available quantity"
    Stores must issue from an authorised stock balance and cannot treat request approval as proof that sufficient stock exists. Confirm source location and current availability at fulfilment time.

### Fulfilment Checks

- Confirm the request number, department and intended recipient.
- Match each issued item to the approved request line.
- Do not exceed the remaining approved quantity.
- Confirm the source warehouse, sub-inventory and locator.
- Review the resulting issue slip and stock balance.

## Inventory Movement And Control

Inventory accuracy is maintained through three different workflows. Choose the one that matches the business event.

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-swap-horizontal: Transfer
Use when valid stock physically moves from one authorised location to another. Total enterprise quantity does not change.
</div>

<div class="manual-card" markdown>
### :material-tune-variant: Adjustment
Use for an approved known correction that increases or decreases system stock.
</div>

<div class="manual-card" markdown>
### :material-clipboard-check-outline: Physical Count
Use to compare a captured system snapshot with actual counted quantity and prepare variance corrections.
</div>

</div>

### Stock Transfer

```mermaid
flowchart TB
  SOURCE[Available Source Stock] --> DRAFT[Create Transfer]
  DRAFT --> SUBMIT[Submit]
  SUBMIT --> APR{Approval}
  APR -->|Push Back| DRAFT
  APR -->|Approve| POST[Post Transfer]
  POST --> OUT[Source Decrease]
  POST --> IN[Destination Increase]
  OUT --> VERIFY[Verify Ledger And Balances]
  IN --> VERIFY
```

| Step | Primary Role | What To Confirm |
|---|---|---|
| Create | Store Operator or Manager | Source stock, destination, item, quantity and transfer reason. |
| Submit | Transfer creator | Destination differs from source and quantity remains available. |
| Approve | Assigned Approver | Physical purpose, source authority and destination are valid. |
| Post | Workflow/system processing | Paired source-out and destination-in effects complete together. |
| Verify | Store or Inventory Auditor | Both locations and movement history reflect the same transfer. |

Use [Stock Transfers](receiving-inventory/stock-transfers.md) for detailed instructions.

### Stock Adjustment

```mermaid
flowchart TB
  DIFFERENCE[Known Approved Difference] --> DRAFT[Create Adjustment]
  DRAFT --> TYPE{Increase Or Decrease}
  TYPE --> SUBMIT[Submit]
  SUBMIT --> APR{Approval}
  APR -->|Push Back| DRAFT
  APR -->|Approve| POST[Post Adjustment]
  POST --> BAL[Updated Balance And Ledger]
```

| Step | Primary Role | What To Confirm |
|---|---|---|
| Identify difference | Store Manager or authorised inventory user | The correction is known, evidenced and uses an approved reason. |
| Create | Authorised adjustment user | Correct stock balance, increase/decrease direction, quantity, value context and remarks. |
| Approve | Assigned Approver | Evidence supports the adjustment and segregation of duties is preserved. |
| Post | Workflow/system processing | Adjustment ledger and balance update complete. |
| Verify | Store Manager or Inventory Auditor | Stock On Hand and Item Ledger show the approved correction. |

Use [Stock Adjustments](receiving-inventory/stock-adjustments.md) for detailed instructions.

### Physical Stock Count To Variance Correction

```mermaid
flowchart TB
  PLAN[Create Count Plan] --> SNAPSHOT[Capture System Snapshot]
  SNAPSHOT --> ENTER[Enter Physical Counts]
  ENTER --> COUNTED[Counted]
  COUNTED --> REVIEW[Review Variance]
  REVIEW --> DRAFTS[Create Adjustment Drafts]
  DRAFTS --> SUBMIT[Submit Adjustments]
  SUBMIT --> APR{Approval}
  APR -->|Approve| POST[Post Variance Corrections]
  POST --> VERIFY[Verify Stock On Hand]
```

| Stage | Primary Role | Result |
|---|---|---|
| Create count plan | Store Manager or authorised count user | System quantities are captured as the comparison snapshot. |
| Enter count | Count team/user | Actual quantities are recorded against the snapshot lines. |
| Review variance | Store Manager | Positive and negative differences are identified. |
| Create adjustment drafts | Authorised physical-count user | Variances are handed to Stock Adjustments; stock has not changed yet. |
| Submit and approve adjustments | Adjustment creator and assigned approver | Approved corrections become eligible for posting. |
| Verify | Store Manager or Inventory Auditor | Corrected balance and ledger are visible. |

!!! important "Count completion does not itself change stock"
    Physical Count identifies variance and creates adjustment drafts. Stock changes only after the resulting Stock Adjustments complete their required approval and posting process.

Use [Physical Stock Count](receiving-inventory/physical-stock-count.md) for count entry and variance guidance.

## Stock To Registered Asset

Eligible asset-enabled stock is converted into individually identifiable asset records before custody can be assigned.

```mermaid
flowchart TB
  PO[Issued PO] --> GRN[Posted Goods Receipt]
  GRN --> STOCK[Eligible Asset Stock]
  STOCK --> PENDING[Pending Asset Stock]
  PENDING --> REGISTER[Register Individual Assets]
  REGISTER --> AVAILABLE[Available Asset Register]
  AVAILABLE --> REQUEST[Request Fulfilment Or Direct Assignment]
```

| Stage | Primary Role | Screen | Result |
|---|---|---|---|
| Procure | Purchasing roles | Purchase Orders | Issued order identifies the asset-enabled item. |
| Receive and post | Store Operator or Manager | Goods Receipts | Accepted quantity becomes stock with PO/GRN traceability. |
| Review pending stock | Asset Registrar | **Asset Register → Pending Asset Stock** | Eligible unregistered quantity is available for registration. |
| Register assets | Asset Registrar | Asset Register | Individual asset codes/records are created from eligible stock. |
| Assign or fulfil | Asset Controller | Asset Custody or Asset Request Fulfilment | A specific registered available asset enters custody workflow. |

!!! note "Permission boundary"
    The Pending Asset Stock tab and registration action require asset-registration permission. Stock visibility or asset-view permission alone does not grant registration authority.

Asset registration preserves source traceability. It does not include depreciation or valuation processing in the current SCM scope.

## Asset Request To Custody

```mermaid
flowchart TB
  REQ[Asset Request] --> APR{Approval}
  APR -->|Push Back| REQ
  APR -->|Reject| STOP[Stops]
  APR -->|Approve| FULFIL[Select Registered Asset]
  FULFIL --> ASSIGN[Create Custody Assignment]
  ASSIGN --> ACK{Custodian Acknowledgement}
  ACK -->|Accept| ACTIVE[Active Custody]
  ACK -->|Reject| REVIEW[Controller Review]
```

| Stage | Primary Role | Screen | Result / Next Handoff |
|---|---|---|---|
| Request | Asset Requester or Department User | **Asset Requests** | Draft request identifies item need and intended custodian. |
| Submit and decide | Requester and assigned Approver | Asset Requests and My Approvals | Approved demand becomes available for fulfilment. |
| Fulfil | Asset Controller | **Asset Request Fulfilment** | A specific available registered asset is selected. |
| Assign | Asset Controller | **Asset Custody** | Custody assignment is created for the intended user/location. |
| Acknowledge | Custodian/requester | **Asset Acknowledgements** | Acceptance confirms handover; rejection returns the case for review. |
| Monitor | Asset Controller or Auditor | Asset Custody / Asset Register | Current custody and movement history remain traceable. |

### Asset Custody And Care

```mermaid
flowchart TB
  AVAILABLE[Available Asset] --> ASSIGN[Assign]
  ASSIGN --> ACTIVE[Active Custody]
  ACTIVE --> TRANSFER[Transfer Custody]
  ACTIVE --> MAINT[Maintenance]
  MAINT --> ACTIVE
  ACTIVE --> RETURN[Return]
  RETURN --> AVAILABLE
  RETURN --> RETIRE[Retire]
  AMC[AMC Contract] --> MAINT
```

| Event | Primary Role | Work Area | Key Check |
|---|---|---|---|
| Transfer | Asset Controller | Asset Custody | New custodian/location and physical handover are correct. |
| Maintenance | Asset Maintenance Manager | Asset Maintenance | Asset, issue, supplier, dates, status and attachments are recorded. |
| AMC coverage | AMC Manager | AMC Contracts | Contract validity and covered asset association are current. |
| Return | Asset Controller | Asset Custody | Physical return and condition are confirmed. |
| Retirement | Asset Controller | Asset Custody | Retirement is authorised and custody is no longer active. |
| Audit | Asset Auditor | Asset pages | Register, request, custody, maintenance and AMC evidence agree. |

Use the [Asset Management guide](asset-management/index.md) for page-by-page instructions.

## Approval Decisions

Approvals are assignment-driven. Having document-view access does not make a task available, and having approval permission does not allow a user to approve every document.

```mermaid
flowchart TB
  SUBMITTED[Submitted Document] --> TASK[Assigned Pending Task]
  TASK --> REVIEW[Review Source And Evidence]
  REVIEW --> DECIDE{Decision}
  DECIDE -->|Approve| NEXT[Next Stage Or Final Approval]
  DECIDE -->|Push Back| CORRECT[Creator Corrects]
  CORRECT --> RESUBMIT[Resubmit]
  RESUBMIT --> TASK
  DECIDE -->|Reject| STOP[Workflow Stops]
```

### Before Deciding

1. Open the task from [My Approvals](approvals/my-approvals.md).
2. Confirm transaction type, document number, business unit and creator.
3. Review header, lines, totals, dates, attachments and linked documents.
4. Check the approval trail for prior remarks and decisions.
5. Confirm that the request is within your assigned authority.
6. Choose the decision that matches the evidence.

| Decision | Use When | Required Outcome |
|---|---|---|
| Approve | The document is correct and may continue. | It moves to the next approver, next business stage or final approved state. |
| Push Back | Specific correctable information is missing or wrong. | Clear remarks tell the creator exactly what to change before resubmission. |
| Reject | The document should not proceed through the normal workflow. | Clear remarks record the business reason for stopping it. |

After acting, confirm the task leaves **Pending** and appears in **History**. Verify the source document status when the decision triggers an operational result such as transfer or adjustment posting.

## Workflow Exceptions

| Situation | What To Check First | Next Action |
|---|---|---|
| Submitted document has no visible task | Assignment, authority, current task owner and whether another approver already acted. | Ask the workflow administrator or current task owner. |
| Approved PR does not appear for PO creation | Remaining eligible demand, business unit, status and previous PO usage. | Review PR and PO filters and source eligibility. |
| Issued PO is unavailable for GRN | Remaining receivable quantity, PO status and business-unit scope. | Review PO receipt progress and receiving filters. |
| GRN line is unavailable for invoicing | Accepted/posted quantity, prior invoicing and supplier/PO match. | Review the GRN and invoiceable line lookup. |
| Approved stock request cannot be fulfilled | Remaining approved quantity and current stock availability. | Use an authorised source balance or replenish stock. |
| Count variance did not change stock | Adjustment drafts have not completed approval/posting. | Continue in Stock Adjustments. |
| Registered asset is unavailable for fulfilment | Asset status, current custody and item match. | Review Asset Register and custody state. |
| Action succeeded but list looks unchanged | Cached filters/page or data has not refreshed. | Refresh the list and search by document number. |

## Verification And Audit Trail

Every cross-module workflow should end with verification.

| Evidence | Use It For |
|---|---|
| Status badge | Current lifecycle position. |
| Status History | Who changed status, when and with what remarks. |
| Approval trail | Current and previous approval stages. |
| My Approvals History | Decisions previously handled by the current approver. |
| Attachments | Supporting business evidence. |
| Document chain | PR, PO, GRN and invoice traceability. |
| Stock On Hand | Current quantity after a posted inventory event. |
| Item Ledger | Chronological movement and running stock effect for an item/location. |
| Issue History | Department issue details and issue slips. |
| Asset custody/history | Current custodian and lifecycle movement evidence. |
| Supplier reports | Outstanding balance and period payment activity. |

## Quick Screen Finder

| Need | Open |
|---|---|
| Understand your access before starting | [Role-Based Access](role-based-access.md) |
| Find a menu location | [Navigation Guide](navigation-guide.md) |
| Raise purchase demand | [Purchase Requisitions](purchasing/purchase-requisitions.md) |
| Create or issue a supplier order | [Purchase Orders](purchasing/purchase-orders.md) |
| Receive material against a PO | [Goods Receipts](receiving-inventory/goods-receipts.md) |
| Create or track a supplier bill | [Supplier Invoices](payables/supplier-invoices.md) |
| Review supplier outstanding amount | **Payables → Payables by Supplier** |
| Review a supplier payment period | **Payables → Supplier Payment Statement** |
| Ask stores for material | [Stock Requests](receiving-inventory/stock-requests.md) |
| Issue approved requested material | [Stock Request Fulfilment](receiving-inventory/stock-request-fulfillment.md) |
| Check available stock | [Stock On Hand](receiving-inventory/stock-on-hand.md) |
| Trace item movement | **Inventory → Item Ledger** |
| Review issued material | [Issue History](receiving-inventory/issue-history.md) |
| Move stock between locations | [Stock Transfers](receiving-inventory/stock-transfers.md) |
| Correct stock for a known reason | [Stock Adjustments](receiving-inventory/stock-adjustments.md) |
| Perform physical verification | [Physical Stock Count](receiving-inventory/physical-stock-count.md) |
| Register eligible asset stock | **Asset Management → Asset Register → Pending Asset Stock** |
| Request or fulfil an asset | **Asset Requests** or **Asset Request Fulfilment** |
| Assign, transfer, return or retire an asset | **Asset Custody** |
| Record asset repair activity | **Asset Maintenance** |
| Maintain AMC coverage | **AMC Contracts** |
| Accept an assigned asset | **Asset Acknowledgements** |
| Act on pending approvals | [My Approvals](approvals/my-approvals.md) |
