# Troubleshooting And FAQs

Most SCM issues come from one of six causes: access, organisational scope, filters, validation, document state or a service/browser problem. Start with the quick diagnosis below before repeating an action or requesting broader access.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Diagnose Before You Retry</p>
    <h2>Identify whether the problem belongs to your input, the workflow, access configuration or technical support</h2>
    <p>Capture the page, record number, action, time and exact message. A precise report protects data and helps the right owner resolve the issue quickly.</p>
  </div>
  <div class="manual-hero-panel">
    <span>First Response</span>
    <strong>Check → Verify → Retry Once</strong>
    <span>Do not repeat uncertain posting actions</span>
  </div>
</div>

## Quick Diagnosis

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-shield-check-outline: [Access](#access-and-navigation)
SCM, a menu, page, action or business scope is missing.
</div>

<div class="manual-card" markdown>
### :material-alert-circle-outline: [Validation](#forms-lookups-and-validation)
A required or invalid field prevents saving or submission.
</div>

<div class="manual-card" markdown>
### :material-source-branch: [Workflow](#document-status-and-approvals)
The record is in the wrong state or waiting for another responsibility.
</div>

<div class="manual-card" markdown>
### :material-filter-variant: [Filters And Data](#lists-search-and-missing-records)
The page opens, but a record, lookup option or recent result is missing.
</div>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: [Browser And UI](#browser-drawers-printing-and-session-behavior)
A drawer, scroll, print window, focus or cached session behaves unexpectedly.
</div>

<div class="manual-card" markdown>
### :material-timeline-clock-outline: [Service Problem](#understanding-error-responses)
The same operation repeatedly returns a server or network error.
</div>

</div>

## Safe Troubleshooting Sequence

```mermaid
flowchart TB
  START[Problem Occurs] --> CAPTURE[Capture Page / Record / Action / Message / Time]
  CAPTURE --> INPUT{Highlighted Field Or Clear Validation?}
  INPUT -->|Yes| FIX[Correct Input And Retry]
  INPUT -->|No| FILTER{Could Filters Or Scope Hide It?}
  FILTER -->|Yes| CLEAR[Clear Search / Verify BU / Warehouse / Department]
  FILTER -->|No| STATE{Is Status Valid For The Action?}
  STATE -->|No| OWNER[Identify Current Workflow Owner Or Next Stage]
  STATE -->|Yes| ACCESS{Menu Or Permission Message?}
  ACCESS -->|Yes| ADMIN[Ask Functional Admin To Verify Role / Permission / Scope]
  ACCESS -->|No| RETRY[Refresh And Retry Once]
  RETRY --> SUCCESS{Succeeded?}
  SUCCESS -->|Yes| VERIFY[Verify Status / History / Balance]
  SUCCESS -->|No| SUPPORT[Send Evidence To Technical Support]
```

!!! warning "Do not blindly repeat a transaction"
    After an uncertain response from Create, Submit, Approve, Fulfil, Post, Assign or Mark Paid, search for the record and check Status History before trying again. The first request may have succeeded even if the confirmation was not displayed.

## Before You Start Troubleshooting

Capture these details while the issue is visible:

| Detail | Example |
|---|---|
| User | Employee number or user name shown in the header. |
| Environment | Development, test, preproduction or production. |
| Page | Purchase Orders, Stock Request Fulfilment or Asset Custody. |
| Record | PR/PO/GRN/request/invoice/asset number. |
| Action | Create, Save Draft, Submit, Approve, Post, Print or View. |
| Time | Local date and time including timezone if known. |
| Message | Exact toast, field validation or error text. |
| Filters/scope | Business unit, department, warehouse, status and search text. |
| Evidence | Screenshot that excludes passwords, tokens and unrelated personal data. |

## Access And Navigation

### SCM Does Not Open Or Returns To Sign-In

1. Confirm that your UNIF session is still active.
2. Open SCM again from the UNIF Employee application menu.
3. If it repeatedly redirects, sign out fully and sign in again.
4. Ask the access administrator to verify platform SCM access and an active SCM profile.

A role inside SCM cannot compensate for missing platform application access.

### A Menu Is Missing

Check in this order:

1. confirm the current menu location in the [Navigation Guide](navigation-guide.md);
2. verify that your role matches the responsibility;
3. sign out/in if access changed during the current session;
4. ask the administrator to verify active role, permission, menu and route mappings; and
5. confirm that the menu is expected for your job rather than requesting broad access.

Inventory Dashboard belongs under Dashboard, Inventory Setup under Foundation and Supplier Summary under Dashboard.

### The Page Opens But A Button Is Missing

This usually means one of two things:

| Cause | Example |
|---|---|
| View without action permission | Supplier Invoice page opens, but Create or Mark Paid is absent. |
| Action invalid for current status | Edit was available in Draft but disappears after submission. |

Read [Role-Based Access](role-based-access.md#viewing-versus-acting) and check the record status.

### “Missing SCM Permission: …” Or `403 Forbidden`

The backend rejected the operation because the current user lacks the named permission, active profile or required data scope.

- Record the exact permission code shown in the message.
- Record the page and action that triggered it.
- Do not ask for System Admin simply to suppress the error.
- Ask the functional administrator to verify the smallest role/permission required.
- If the error occurs while loading a supporting lookup on a page you are authorised to use, report both the page and missing lookup permission so the access design can be reviewed.

### A Business Unit, Department Or Warehouse Is Missing

The role may be correct while organisational scope is incomplete.

| Missing Selection | Ask The Administrator To Check |
|---|---|
| Business unit | Active business-unit access for your user. |
| Department | Department access and department/requester responsibility. |
| Warehouse | Warehouse access for the selected business unit. |
| Sub-inventory/locator | Active inventory setup and authorised parent warehouse. |
| Approval task context | Approval authority for the transaction, business unit and criteria. |

## Forms, Lookups And Validation

### “Please Fix The Highlighted Fields”

Scroll to the first field with a red message and correct it. Also review fields in collapsed sections or lower in the drawer.

Common checks:

- required code/name/reference;
- valid date sequence;
- positive quantity or amount;
- selected business unit and governed lookup value;
- status reason where changing to a non-active state; and
- at least one valid transaction line.

### A Lookup Shows No Results

1. clear the lookup search with its **X** icon;
2. remove category/type filters where present;
3. verify the selected business unit, supplier or warehouse context;
4. confirm that the master record is active;
5. page through results rather than assuming only the first page was searched; and
6. ask the relevant master-data administrator to verify the record.

Do not type an item, supplier, employee or stock balance into a remarks field as a substitute for a governed lookup selection.

### An Item Cannot Be Selected

The item may be inactive, outside the current lookup filters, missing required setup or not eligible for the selected process.

Examples:

- inventory work needs an inventory-enabled item and valid stock/location context;
- supplier-item work needs the selected supplier context;
- asset registration needs asset-enabled eligible received stock; and
- invoice matching needs eligible PO/GRN receipt lines.

### Dates Are Rejected

Review the sequence and calendar context.

| Example | Rule To Check |
|---|---|
| Effective dates | End date cannot be before start date. |
| Asset assignment/transfer | Action date cannot precede acquisition/current assignment as applicable. |
| Return | Return date cannot precede current assignment. |
| Dashboard/report range | From date cannot be after To date. |
| Transaction posting | Date may need an open/unlocked business calendar period. |

### Unsaved Form Changes Reappear

Some modernized forms cache unsaved changes for the current browser session. Use **Discard Draft** to remove recovery data or **Save Draft** to persist a server record.

Session recovery is not proof that a transaction was created. Search the list for a document number to confirm persistence.

## Lists, Search And Missing Records

### A List Is Empty

Check:

1. business unit and status filters;
2. date range;
3. warehouse/department filter;
4. search text;
5. current page number; and
6. whether your scope includes the record.

Clear the search with **X** and return to the first page before reporting missing data.

### A Recent Action Is Not Reflected

- Refresh the list once.
- Search by document number.
- Check Status History.
- Verify whether the action created a draft or completed the operational effect.
- Check the downstream page that owns the result, such as Stock On Hand after posting.

### Pagination Shows Fewer Rows Than Expected

Filters and data scope are applied in addition to page size. Confirm the **x–y of total** value and move through pages with Previous/Next. Increasing rows per page does not broaden access.

### Stock On Hand Does Not Show Zero Quantity Rows

Stock On Hand commonly starts with a positive-stock filter. Change the stock filter to show all balances when you need zero-quantity rows.

### Item Ledger Does Not Show A Movement

Confirm the item, business unit, warehouse/location, movement type and date range. Then verify that the source transaction was actually posted rather than saved, submitted or approved without posting.

### Issue History Does Not Show A Recent Issue

Issue History reads posted issue-ledger rows. Confirm that the Stock Request was fulfilled, not merely approved, and verify the business unit/date filters.

## Document Status And Approvals

### I Cannot Submit A Document

Check that:

- the document is editable, normally Draft or an allowed corrected Pushback state;
- required header and line data are complete;
- the Submit action is available to your role;
- a valid approval workflow exists where required; and
- the document has not already been submitted.

### A Submitted Document Appears Stuck

1. open Status History and the approval trail;
2. identify the current pending stage and assigned user;
3. check My Approvals for the assigned approver;
4. confirm the approver has authority for the business unit/amount/context; and
5. ask the workflow administrator if no valid assignment exists.

### The Approval Task Is Not In My Pending List

Possible reasons:

- it is assigned to another user;
- it is outside your approval authority;
- another approver already acted;
- the source document is no longer pending;
- your approver role or scope is inactive; or
- the workflow could not resolve an approver.

Opening the source document does not transfer the task to you.

### Pushback Or Reject Requires Remarks

Enter specific, actionable remarks. “Incorrect” is not enough. State the field, line or evidence that must be corrected, or the business reason the request must stop.

### I Approved A Transaction But The Result Is Not Visible

Some approvals trigger a later stage or operational posting. Check:

- whether another approval stage remains;
- source document Status History;
- whether posting completed;
- the downstream page, such as Stock On Hand or Asset Custody; and
- any error message returned during the approval action.

## Purchasing And Receiving

### An Approved PR Is Not Available For PO Creation

Check the PR status, business unit, remaining eligible demand and whether its lines were already used by another PO. Clear source filters and search by PR number.

### A PO Cannot Be Issued

The PO normally must be approved, complete and within the user's issue authority. Verify approval status, supplier/commercial details and whether it has already been issued.

### An Issued PO Is Missing From Goods Receipts

Confirm:

- the PO is issued;
- receivable quantity remains;
- business-unit/supplier filters match;
- the line is not fully received or otherwise ineligible; and
- your receiving scope includes the relevant context.

### Goods Receipt Did Not Update Stock

Creating a GRN records receipt details. Confirm that accepted quantity was posted to inventory and that the posting preview used the intended warehouse/location. Rejected quantity does not become usable stock.

### Printing PO Or GRN Says “Popup Blocked”

Allow popups for the SCM site, then use Print again. Confirm the browser opens the correct record before printing.

## Stock Requests And Inventory

### I Cannot Fulfil A Stock Request

Check that:

- the request is approved;
- remaining approved quantity exists;
- the source stock balance is available and within your warehouse scope;
- issue quantity is greater than zero and does not exceed remaining/available quantity; and
- your role includes Stock Request Fulfilment.

### A Transfer Cannot Be Submitted Or Posted

Verify source/destination are valid and different, at least one line exists, quantity is positive and source stock is sufficient. Approval may still be required before paired stock movements are posted.

### A Stock Adjustment Is Rejected

Common reasons include:

- no stock balance selected;
- no adjustment reason;
- quantity is zero/negative;
- a decrease exceeds on-hand stock;
- unit cost is negative; or
- approval/posting has not completed.

### Physical Count Created Adjustments But Stock Did Not Change

This is expected. Physical Count creates Stock Adjustment drafts for variances. Submit and complete approval/posting of those adjustments before stock changes.

### Count Variance Looks Wrong

Confirm that the count plan snapshot is the intended business unit/warehouse/location, counted quantities were entered against the correct lines and blank values were not mistaken for confirmed zero counts.

## Asset Management

### Pending Asset Stock Is Not Visible

The tab requires asset-registration permission. Asset-view permission alone shows registered assets. Ask the administrator to verify the Asset Registrar responsibility only when registration is part of your job.

### Eligible Stock Is Missing From Pending Asset Stock

Check that:

- the item is asset-enabled;
- accepted receipt quantity was posted;
- the business unit/source filters match;
- unregistered quantity remains; and
- the source PO/GRN/stock context is valid.

### An Asset Is Not Available For Request Fulfilment Or Assignment

The asset may already be assigned, retired, under an incompatible lifecycle status, associated with another context or not match the requested item. Review Asset Register and current custody history.

### An Acknowledgement Is Missing

Confirm that the current user is the intended custodian, an assignment was created and acknowledgement is still pending. Asset-view or requester access for another user does not expose your personal acknowledgement task.

### Asset Assignment, Transfer Or Return Date Is Rejected

Check acquisition date and current assignment dates. Assignment cannot precede acquisition, transfer cannot precede the current assignment and return cannot precede the active assignment.

### Asset Maintenance Cannot Be Created Or Progressed

Confirm an asset is selected, issue date and description are complete and any required assessment/reason is entered for the chosen status action. Also verify maintenance-manage permission.

### Supplier Lookup Fails In Maintenance Or AMC

Maintenance and AMC managers need supplier-view context for vendor selection. Record the missing permission message and ask the administrator to verify the intended lookup access without granting supplier-maintenance authority.

## Supplier Invoices And Payables

### A GRN/PO Line Is Not Available For Invoicing

Check supplier, PO, accepted/posted GRN quantity, previously invoiced quantity and business-unit filters. Only eligible remaining receipt lines should be selectable.

### Invoice Total Does Not Match The Supplier Document

Review line quantity, unit price, tax, charges, discounts and other adjustments. Do not force the total through remarks; correct the matching inputs or document an authorised adjustment.

### Payment Cannot Be Recorded

The invoice must be approved and have a pending balance. Payment amount must be greater than zero and cannot exceed the remaining balance. Verify payment date, reference and proof before saving.

### Payables By Supplier Or Supplier Statement Is Empty

Check supplier, business unit, status/date filters and invoice-view access. An empty report may be valid when no matching payable/payment activity exists.

### A Payables Report Returns `500 Internal Server Error`

Retry once after checking filters. If it repeats, do not change security roles as a workaround. Capture the report, supplier/business unit, date range, time and error, then send it to technical support for backend/database investigation.

## Browser, Drawers, Printing And Session Behavior

### Typing Loses Focus After Every Character

Refresh the page and confirm that the latest UI deployment is loaded. If it continues:

1. record the exact page, drawer and field;
2. try a supported browser/private window once to exclude stale cached assets;
3. capture browser version and a short screen recording; and
4. report it as a UI defect rather than repeatedly clicking through entry.

### Parent Page Will Not Scroll After Closing A Drawer Or Modal

Refresh the page to restore the layout. If it recurs, record which drawer/modal was opened, how it was closed and whether another dialog was nested. Report it as a UI scroll-lock defect.

### Drawer Or Modal Will Not Close

Try its **X**, Cancel or `Esc`. Do not navigate away during an uncertain save/post operation. If controls do not respond, capture the state before refreshing.

### Print Window Does Not Open

Allow popups for the SCM site and retry. Browser popup blockers commonly prevent PO, GRN or issue-slip print windows.

### Menu Layout Change Fails

Continue using the current layout and retry once. If the message persists, report the user preference error; changing layout is optional and does not alter permission access.

### The Session Returns To Sign-In

Your authentication may have expired. Sign in again, reopen SCM and search for any record you were creating before repeating the action. Unsaved browser-session recovery may be available on selected forms but is not guaranteed.

## Attachments

### Upload Fails

Check the message for required file, unsupported type, size or record-state restrictions. Confirm that the parent document has been saved when attachments require an existing record.

### Preview Does Not Open

Try downloading/opening the file through the provided action. If all users fail on the same attachment, record the document number and attachment name for support. Do not upload repeated duplicates without confirming whether the first upload succeeded.

### Payment Proof Or Business Evidence Is Missing

Verify the correct document and attachment section. Some evidence belongs to the source transaction, while payment proof belongs to payment activity. Access may be read-only depending on role.

## Understanding Error Responses

| Response | Meaning For The User | First Action |
|---|---|---|
| Validation message / `400` | Input, date, quantity, filter or business rule is invalid. | Correct the stated value or condition. |
| `401 Unauthorized` | Authentication is missing or expired. | Sign in again. |
| `403 Forbidden` | Permission, active profile or data scope rejected the action. | Capture the action/message and ask the functional access administrator. |
| `404 Not Found` | Route or requested record does not exist in the current context. | Verify URL/record number and filters; do not recreate immediately. |
| `409 Conflict` | The record conflicts with existing data or current state. | Refresh, check duplicates/status and follow the message. |
| `500 Internal Server Error` | The service failed while processing a valid request or report. | Retry once, then send full evidence to technical support. |
| Network/timeout | The browser could not complete communication. | Check connectivity, wait briefly and retry once. |

The toast normally displays the backend message where available. Capture the exact wording; “it failed” is not enough for diagnosis.

## Who Should Resolve It?

| Owner | Typical Issues |
|---|---|
| Current user | Filters, required fields, invalid quantity/date, wrong document or popup permission. |
| Process owner/approver | Pending task, pushback correction, business decision or next workflow stage. |
| SCM functional administrator | Roles, permissions, menu mapping, data scope, reference/setup and workflow assignment. |
| Master-data administrator | Missing/inactive item, supplier, UOM, category or mapping. |
| Technical support | Repeated `500`, network failure, UI focus/scroll defect, broken attachment/print behavior or inconsistent persisted data. |

## Support Request Template

Use a report like this:

```text
Environment: Preproduction
User: E1234 / user.name
Page: Inventory > Stock Request Fulfilment
Record: SR-2026-00125
Action: Fulfil line 2 from WH-02 / MAIN / A-01
Date and time: 2026-07-17 14:25 IST
Business unit / department / warehouse: North / IT / WH-02
Expected: Issue quantity 3 and create issue slip
Actual: 500 Internal Server Error after confirmation
Exact message: [paste message]
Retry: Retried once after confirming the request remained APPROVED; same result
Evidence: Screenshot and Status History attached; no token/password included
```

!!! important "Protect credentials"
    Never include passwords, access tokens, cookies, session identifiers or full Authorization headers in screenshots, emails or support tickets.

## Frequently Asked Questions

### Why Can Another User See More Menus Than I Can?

Menus are permission-driven. The other user may have a different role or responsibility. Compare required work rather than trying to duplicate their entire access.

### Why Can I View A Page But Not Create Or Submit?

View, Create, Update and Submit are separate permissions. Document status may also remove an action after submission.

### Why Do I See Fewer Records Than A Colleague?

Business-unit, warehouse, department and approval scope can differ even when roles are the same. Filters may also differ.

### Can I Use A Direct URL To Open A Missing Menu?

No. Protected routes and backend services still require the active permission and scope. Ask for the correct functional access.

### Why Did Save Draft Not Start Approval?

Save Draft persists editable work. Submit starts approval or the next controlled processing stage.

### Why Did Approval Not Immediately Update Stock?

The workflow may have another stage, or approval may hand off to posting. Check Status History and the relevant inventory transaction result.

### Why Does Physical Count Create Stock Adjustments?

Physical Count identifies variance. Stock Adjustment provides the controlled approval and posting mechanism that changes stock.

### Why Is Pending Asset Stock Restricted?

Asset registration is separated from custody and store operations. Only Asset Registrars should convert eligible stock into individual asset records.

### Why Can Finance View Assets?

Finance may receive read-only asset visibility for traceability. That does not grant registration, assignment, maintenance or AMC authority.

### Why Must I Sign In Again After An Access Change?

The current session and cached navigation may still reflect previous access. A new sign-in reloads the effective user context.

## Related Guides

| Need | Guide |
|---|---|
| Learn shared controls before diagnosing | [Getting Started](getting-started.md) |
| Understand roles, permissions and scope | [Role-Based Access](role-based-access.md) |
| Find the correct menu | [Navigation Guide](navigation-guide.md) |
| Identify the next workflow owner | [Key Workflows](key-workflows.md) |
| Resolve purchasing questions | [Purchase Requisitions](purchasing/purchase-requisitions.md) and [Purchase Orders](purchasing/purchase-orders.md) |
| Resolve inventory questions | [Goods Receipts](receiving-inventory/goods-receipts.md), [Stock Requests](receiving-inventory/stock-requests.md) and [Stock On Hand](receiving-inventory/stock-on-hand.md) |
| Resolve asset questions | [Asset Management](asset-management/index.md) |
| Resolve invoice questions | [Supplier Invoices](payables/supplier-invoices.md) |
| Resolve approval questions | [My Approvals](approvals/my-approvals.md) |
