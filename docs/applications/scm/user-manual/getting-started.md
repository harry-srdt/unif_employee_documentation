# Getting Started

SCM brings purchasing, receiving, inventory, assets, supplier invoices and approvals into one permission-controlled workspace. This guide helps a new user sign in, find the correct screen, understand the shared controls and complete work without accidentally moving a document to the wrong lifecycle stage.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Your First SCM Session</p>
    <h2>Confirm access, choose a work area and understand the document state</h2>
    <p>What you see is based on your roles and organisational scope. Start with the menu provided to you, use lookups and filters to select valid records, and review the status before choosing an action.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Remember</span>
    <strong>Role + Scope + Status</strong>
    <span>All three affect what you can do</span>
  </div>
</div>

## Quick Start

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-account-check-outline: Confirm Your Access
Check that your name is shown in the header and that the menus required for your responsibility are present.
</div>

<div class="manual-card" markdown>
### :material-view-dashboard-outline: Choose A Menu Layout
Use the header controls to switch between the sidebar and top ribbon. SCM remembers the selected layout for your user.
</div>

<div class="manual-card" markdown>
### :material-map-marker-path: Find Your Work Area
Use the menu or breadcrumb trail to open Dashboard, Foundation, Masters, Purchasing, Inventory, Assets, Payables or My Approvals.
</div>

<div class="manual-card" markdown>
### :material-file-document-check-outline: Check Before Acting
Open the record, confirm its business unit and status, then use only the action appropriate for the next business step.
</div>

</div>

## Before You Begin

Make sure the following access has been arranged.

| Requirement | Why It Matters | How To Recognise A Problem |
|---|---|---|
| Platform SCM access | Allows your signed-in account to call SCM services. | SCM does not open, or the session returns to sign-in. |
| Active SCM user | Enables your profile inside SCM. | The workspace cannot prepare your SCM profile. |
| Functional role | Supplies page and action permissions for your job. | A menu or action button is absent. |
| Business-unit access | Limits transactions and master data to authorised organisations. | A required business unit or its records are missing. |
| Warehouse/location access | Limits receiving and inventory work to authorised stores. | A warehouse, sub-inventory or stock balance is unavailable. |
| Department access | Limits department demand where applicable. | A department cannot be selected or its requests are not listed. |
| Approval assignment | Identifies tasks you may decide. | A document exists, but no approval task appears for you. |

Read [Role-Based Access](role-based-access.md) when you need to understand which responsibility should provide access.

## Opening SCM

1. Sign in to the UNIF Employee application.
2. Open **Supply Chain Management** from the application menu.
3. Confirm that the header displays **UNIF Supply Chain Management** and your signed-in name.
4. Allow the workspace to finish loading your profile and permission-based menu.
5. Open your work area from the top ribbon or sidebar.
6. Use the breadcrumb above the page to confirm where you are.

!!! tip "Access changed during your session"
    Sign out and sign in again after an administrator changes your roles or scope. This refreshes the authenticated session and reloads your effective SCM navigation.

## The SCM Workspace

| Area | What You Will Find |
|---|---|
| Application header | Signed-in identity, menu-layout controls, Home, My Approvals notification and Logout. |
| Top ribbon or sidebar | Only menu groups and pages available to your effective permissions. |
| Breadcrumb trail | The current menu path and shortcuts back to a parent work area. |
| Page header | Page title, primary create command and sometimes summary information. |
| Statistics cards | Operational totals or exceptions on transactional and dashboard pages; master pages may not use them. |
| Filter area | Business unit, status, warehouse, date and page-specific filters. |
| Search field | Text search for the identifiers and descriptions named in its placeholder. |
| Data table | Matching records, key values, status and row-level actions. |
| Pagination footer | Current record range, total rows, rows per page and Previous/Next navigation. |
| Drawer | Create, edit or detailed record view without leaving the list page. |
| Modal | Focused work such as lookup, status history, confirmation or attachment preview. |
| Toast message | Short confirmation or error feedback after loading or performing an action. |

## Navigating The Application

### Choose A Menu Layout

On supported desktop widths, the header contains two layout controls:

| Control | Behavior |
|---|---|
| Sidebar menu | Opens navigation from the side and can reduce the space used by the menu. |
| Top ribbon menu | Places the main work areas below the header and opens their child groups in panels. |

Changing the layout updates your user preference. On smaller screens, SCM adapts navigation to the available width.

### Use The Breadcrumb

The breadcrumb shows the active menu hierarchy. Use it to:

- verify that you opened the intended page;
- return to a parent page when that parent is navigable; and
- open related child entries where a breadcrumb group provides them.

### Watch My Approvals

The bell in the header links to **My Approvals**. A badge shows the number of currently loaded pending tasks when approval access is available. The list refreshes periodically, but refresh the page when you need an immediate recheck.

For the complete menu map, see the [Navigation Guide](navigation-guide.md).

## Choose The Correct Work Area

| Business Need | Start Here |
|---|---|
| Review inventory indicators | **Dashboard → Inventory Dashboard** |
| Review supplier summary | **Dashboard → Supplier Summary** |
| Raise or track department demand | **Dashboard → Department User Dashboard** or the relevant request page |
| Maintain controlled setup | **Foundation** |
| Maintain item or supplier records | **Masters** |
| Raise purchase demand | [Purchase Requisitions](purchasing/purchase-requisitions.md) |
| Prepare or issue a supplier order | [Purchase Orders](purchasing/purchase-orders.md) |
| Receive PO material | [Goods Receipts](receiving-inventory/goods-receipts.md) |
| Request material from stores | [Stock Requests](receiving-inventory/stock-requests.md) |
| Fulfill an approved stock request | [Stock Request Fulfilment](receiving-inventory/stock-request-fulfillment.md) |
| Review or control stock | **Inventory** |
| Register, request, assign or maintain assets | [Asset Management](asset-management/index.md) |
| Record and review supplier invoices | [Supplier Invoices](payables/supplier-invoices.md) |
| Decide assigned approval work | [My Approvals](approvals/my-approvals.md) |

Use [Key Workflows](key-workflows.md) when the business task crosses several pages.

## Working With List Pages

### Filter Before Searching

1. Select the correct business unit first.
2. Apply status, warehouse, department or date filters where available.
3. Enter text in Search for the identifier or description shown in the placeholder.
4. Use the **X** clear icon inside the field to remove the search text.
5. Review the total count before opening a record.

Changing a filter or page size normally returns the table to its first page so that valid results are not hidden on a later page.

### Use Pagination

The table footer shows a range such as **26–50 of 143** and the current page. You can:

- select the number of rows shown per page;
- use **Previous** and **Next** to move through results; and
- refine filters rather than paging through a large unfiltered result set.

### Understand Row Actions

Actions at the end of a row use familiar icons and tooltips. Typical actions include:

| Action | Expected Result |
|---|---|
| View | Opens a read-only detail drawer. |
| Edit | Opens editable fields when the document state and permission allow it. |
| History | Opens status history in a modal. |
| Print | Opens or generates the relevant document or slip. |
| Submit or process action | Starts the named lifecycle operation, often after confirmation. |

An icon may be absent when the action does not apply to your permission or the current status.

## Using Drawers And Modals

Drawers keep the list page behind the current record. They normally contain a header, scrollable body and fixed action footer.

| Interaction | Guidance |
|---|---|
| Close | Use the header **X**, Cancel, the shaded backdrop where supported, or `Esc`. |
| Scroll | Scroll inside the drawer or modal while it is open. The parent page remains fixed. |
| Keyboard navigation | Use `Tab` and `Shift+Tab` to move through controls inside the open dialog. |
| View mode | Review header facts, line details, attachments and approval information without editing. |
| Edit/Create mode | Complete required fields and use the footer action to save or submit. |
| Confirmation modal | Read the operation and document reference before confirming an irreversible step. |

After closing, focus returns to the page control that opened the drawer or modal.

## Selecting Records In Forms

SCM uses different controls for different kinds of values.

| Control | Use It For |
|---|---|
| Dropdown | A short, controlled option set such as business unit, status, type or UOM. |
| Lookup | A searchable business record such as item, employee, supplier or stock balance. |
| Date field | Required, expected, invoice, receipt or transaction dates. |
| Text field/area | References, justification, remarks and descriptions. |
| Attachment control | Supporting files, proofs or transaction evidence. |

### Item Lookups

When selecting an item:

1. open **Find** or the search icon;
2. search by item code, name, category, type or description;
3. page through the lookup results if needed;
4. select the intended item and verify its code and UOM; and
5. use the clear icon if you need to replace the selection.

Do not type an approximate item name into a remarks field as a substitute for selecting the governed item record.

## Creating A Transaction Safely

<div class="manual-flow" markdown>

<span>:material-domain: Select context</span>
<span>:material-file-edit-outline: Enter details</span>
<span>:material-format-list-bulleted: Add lines</span>
<span>:material-paperclip: Add evidence</span>
<span>:material-content-save-outline: Save draft</span>
<span>:material-send-check-outline: Submit</span>

</div>

1. Select the correct business unit, department, supplier or warehouse context.
2. Complete required header fields and business justification.
3. Add lines through the provided lookup and verify quantity, UOM, price or location.
4. Add supporting attachments where the process requires evidence.
5. Review totals, dates, line count and referenced documents.
6. Save as Draft when you need to continue later.
7. Submit only when the document is complete and ready for workflow or processing.

!!! warning "Save Draft and Submit are different"
    **Save Draft** keeps the document editable and does not request approval. **Submit** changes its lifecycle state and may prevent further editing until it is pushed back or otherwise reopened by the process.

### Unsaved Draft Recovery

Some modernized forms, including Purchase Requisition, cache unsaved form changes for the current browser session and may offer to restore them when reopened. This is recovery assistance, not a server-side saved transaction.

- Use **Save Draft** to create a persistent server record.
- Use **Discard Draft** when you intentionally want to remove cached unsaved changes.
- Closing the browser session can remove session-only recovery data.
- Do not rely on recovery for completed work or required attachments.

## Common Commands

| Command | Meaning | Check Before Using It |
|---|---|---|
| Create or New | Starts a new record. | Correct business context and permission. |
| Save Draft | Persists work without sending it forward. | Required draft fields and entered lines. |
| Update | Saves allowed changes to an existing record. | Current status still permits editing. |
| Submit for Approval | Sends a document into its configured approval process. | Details, totals, attachments and approver context are complete. |
| Approve | Accepts an assigned task. | Evidence and business rules have been reviewed. |
| Push Back | Returns the document for correction. | Remarks clearly explain what must change. |
| Reject | Stops the document from proceeding. | Rejection is intended, with a clear reason. |
| Fulfill | Issues or assigns approved demand. | Correct item/asset, source location and quantity. |
| Post | Applies inventory or accounting-related operational effect. | Preview and source document are correct. |
| Assign or Accept | Changes asset custody responsibility. | Physical handover and custodian are correct. |
| Mark Paid | Records payment progress. | Payment reference, date, amount and proof are correct. |
| Print | Produces the page-specific document or slip. | The displayed record is the intended one. |
| Cancel | Closes or abandons the current operation. | Unsaved changes may be lost unless recovery is available. |

Buttons include an icon and text to make the command easier to identify. Table-row actions may use icon-only controls with hover tooltips.

## Understanding Status

Status tells you where a record is in its lifecycle. Exact labels vary by transaction and are configured by SCM reference data.

<div class="manual-status-grid" markdown>

<div markdown>
**:material-file-edit-outline: Draft**

Saved but not yet sent forward; editing is usually allowed.
</div>

<div markdown>
**:material-send-outline: Submitted**

Sent to approval or the next controlled processing step.
</div>

<div markdown>
**:material-clock-check-outline: Pending**

Waiting for a user, approver or operational action.
</div>

<div markdown>
**:material-check-decagram-outline: Approved**

Authorised to continue to the next business stage.
</div>

<div markdown>
**:material-keyboard-return: Pushback**

Returned to the creator for correction and resubmission.
</div>

<div markdown>
**:material-close-octagon-outline: Rejected**

Stopped and not expected to continue through the normal flow.
</div>

<div markdown>
**:material-database-check-outline: Posted**

The controlled operational effect, such as stock movement, has been applied.
</div>

<div markdown>
**:material-check-all: Completed**

The transaction has reached its final operational outcome.
</div>

</div>

Always use the status displayed on the page and Status History rather than assuming a document has progressed because an email or verbal approval was received.

## Approval Basics

When you submit a document, SCM may create approval tasks according to the configured workflow.

```mermaid
flowchart LR
  DRAFT[Draft] --> SUBMIT[Submit]
  SUBMIT --> REVIEW[Assigned Review]
  REVIEW -->|Approve| NEXT[Next Stage]
  REVIEW -->|Push Back| CORRECT[Creator Corrects]
  CORRECT --> SUBMIT
  REVIEW -->|Reject| STOP[Stops]
```

For approvers:

1. open **My Approvals** rather than acting from a reporting page;
2. review the source document, lines, totals, attachments and approval trail;
3. enter meaningful remarks for pushback or rejection; and
4. confirm that the task disappears from Pending and appears in History after action.

## Messages And Errors

| Message Type | What It Usually Means | Recommended Response |
|---|---|---|
| Success toast | The requested operation completed. | Verify the new status or refreshed row. |
| Validation message | Required or invalid input prevented the request. | Correct the highlighted field and try again. |
| `403 Forbidden` or missing permission | Your permission, active profile or data scope does not allow the operation. | Record the page, action and document, then contact the functional administrator. |
| No records found | No result matches the current filters and scope. | Clear search, broaden filters or verify organisational access. |
| Loading or server error | The request could not complete. | Retry once; if repeated, capture the time, page and error details for support. |
| Session returned to sign-in | Authentication expired or is no longer valid. | Sign in again and reopen the page. |

Avoid repeating a create, post, fulfill or payment action after an uncertain response until you verify whether the first request succeeded.

## If Something Is Missing

Use this order when a page, record or command is unavailable:

1. clear Search and review all active filters;
2. verify the selected business unit, warehouse or department;
3. check the document status and whether the action is valid at that stage;
4. confirm that the expected role and organisational scope are assigned;
5. sign out and sign in again if access was recently changed; and
6. provide support with your user name, page, action, record number, time and visible error.

| Situation | Likely Cause |
|---|---|
| Entire menu is missing | No matching active menu permission. |
| Page URL is denied | Your role does not provide route access. |
| Page opens but Create is missing | View permission exists, but create permission does not. |
| Record is absent | Filters or organisational data scope exclude it. |
| Button is disabled or absent | Permission or lifecycle status does not permit the action. |
| Approval task is absent | It is not assigned to you, is outside your authority or is no longer pending. |

## Good Working Habits

- Confirm business unit and record number before editing or processing.
- Search for existing records before creating a duplicate master or transaction.
- Use governed lookups for items, employees, suppliers and stock balances.
- Save drafts during longer transaction entry.
- Add remarks that explain the business reason, especially for exceptions and decisions.
- Review lines, totals, dates and attachments before submission.
- Use Status History for lifecycle evidence and My Approvals History for decision evidence.
- Refresh the list after an action and verify the resulting status.
- Log out when using a shared workstation.

## Continue Learning

| Need | Guide |
|---|---|
| Understand complete SCM processes | [Key Workflows](key-workflows.md) |
| Understand roles and restrictions | [Role-Based Access](role-based-access.md) |
| Find a page in the menu | [Navigation Guide](navigation-guide.md) |
| Learn purchasing | [Purchase Requisitions](purchasing/purchase-requisitions.md) and [Purchase Orders](purchasing/purchase-orders.md) |
| Learn receiving and stock work | [Goods Receipts](receiving-inventory/goods-receipts.md) and [Stock Requests](receiving-inventory/stock-requests.md) |
| Learn asset work | [Asset Management](asset-management/index.md) |
| Learn payables | [Supplier Invoices](payables/supplier-invoices.md) |
| Learn approval decisions | [My Approvals](approvals/my-approvals.md) |
