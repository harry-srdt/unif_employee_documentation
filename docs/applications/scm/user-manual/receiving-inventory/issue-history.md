# Issue History

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory report</p>
    <h2>Review issued stock movements and print issue slips</h2>
    <p>Use Issue History to review inventory issued from stores. The page shows issue documents, item lines, source location, issued-to department, quantity, value and printable issue details.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Shows</span>
    <strong>Issue Movements</strong>
    <span>Source</span>
    <strong>Stock Request Fulfillment</strong>
    <span>Output</span>
    <strong>Issue Slip</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-file-document-outline: Documents
Review issue document numbers and source documents.
</div>

<div class="manual-card" markdown>
### :material-package-up: Quantity
Check issued quantity by item and unit of measure.
</div>

<div class="manual-card" markdown>
### :material-warehouse: Location
See the warehouse, sub-inventory and locator used for issue.
</div>

<div class="manual-card" markdown>
### :material-printer-outline: Print
Open issue details and print the issue slip.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Fulfillment[Stock Request Fulfillment] --> Issue[Issue Posted]
    Issue --> History[Issue History]
    History --> Filter[Filter/Search]
    Filter --> Detail[Open Issue Detail]
    Detail --> Slip[Print Issue Slip]
    Detail --> Stock[Verify Stock Movement]
```

!!! tip "Best practice"
    Use Issue History when you need proof of material issue, issued quantity, stock source, issued-to department or transaction value.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Reports**.
3. Select **Issue History**.
4. Use filters to find the issue records you need.

The page shows issue date, issue document, item, source location, issued-to department, quantity issued, issue value, issued by and view action.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Issue History list with metrics, filters and issue movement rows.  
File: `issue-history-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-file-document-multiple-outline: Issue Documents
Shows the number of unique issue documents in the current result.
</div>

<div class="manual-card" markdown>
### :material-format-list-bulleted: Issue Rows
Shows how many issue movement rows are listed.
</div>

<div class="manual-card" markdown>
### :material-package-up: Quantity Issued
Shows total issued quantity from the current result.
</div>

<div class="manual-card" markdown>
### :material-cash: Issue Value
Shows total value of issued stock in the current result.
</div>

</div>

## Filter Issue History

Use filters to narrow issue movements.

<div class="manual-step-list" markdown>

1. Select **Business Unit**.
2. Select **Warehouse** if you want issues from a specific store.
3. Select **Department** if you want material issued to a specific department.
4. Enter **From** and **To** dates if you need a date range.
5. Use search to find a document, item or department.

</div>

| Filter | Use It To |
|---|---|
| Business Unit | View issue movements for one business unit. |
| Warehouse | View issues from one warehouse. |
| Department | View issues sent to one department. |
| From / To | View issues within a date range. |
| Search | Find by document, item or department text. |

## Read The Issue List

Each row represents an issued stock movement.

| Column | Meaning |
|---|---|
| Issue Date | Date and time when the issue transaction was posted. |
| Issue Document | Issue transaction number and source document type. |
| Item | Item code and item name issued. |
| From Location | Warehouse, sub-inventory and locator from where stock was issued. |
| Issued To | Department and room that received the material. |
| Qty Issued | Quantity issued for the item. |
| Issue Value | Value of the issued quantity. |
| Issued By | User who posted the issue. |

<div class="manual-two-column" markdown>

<div markdown>
### :material-arrow-down-bold-box-outline: Quantity Change
Issue movements reduce stock at the selected stock source. The page displays issued quantity as a positive value for readability.
</div>

<div class="manual-note" markdown>
### :material-cash-sync: Issue Value
Issue value is based on the stock cost at the time of issue.
</div>

</div>

## Open Issue Details

Click the view action to open the issue detail drawer. The drawer groups all rows belonging to the selected issue document.

The detail drawer shows:

- issue document number
- issue date
- source document
- issued by
- total lines
- total quantity
- total issue value
- source stock location
- issued-to department and room
- line-wise quantity, unit cost and value
- before and after quantities

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Issue detail drawer with issue summary, source, issued-to details and line valuation.  
File: `issue-history-detail.png`
</div>

## Print Issue Slip

Use **Print Slip** from the issue detail drawer to print or save the issue slip.

The issue slip includes:

1. issue document number
2. issue date
3. issued by
4. issued-to department and room
5. source document reference
6. item lines
7. location
8. issued quantity
9. unit cost and value
10. signature areas

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Printable Issue History slip.  
File: `issue-history-print-slip.png`
</div>

## Relation With Other Screens

```mermaid
flowchart LR
    Request[Stock Request] --> Approval[Approval]
    Approval --> Fulfillment[Stock Request Fulfillment]
    Fulfillment --> IssueHistory[Issue History]
    Fulfillment --> StockOnHand[Stock On Hand]
    IssueHistory --> Slip[Issue Slip]
```

| Screen | Relation |
|---|---|
| Stock Requests | The original department request that required material. |
| My Approvals | The request approval that made stock issue possible. |
| Stock Request Fulfillment | The screen where stock issue is posted. |
| Stock On Hand | Shows the reduced stock balance after issue. |
| Issue History | Shows the posted issue record and printable proof. |

## When To Use Issue History

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-checkbook: Handover Proof
Use the issue slip as evidence that material was issued to a department.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-magnify: Issue Investigation
Use issue rows to investigate who issued stock, from where and to whom.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-chart-line: Stock Reconciliation
Use issue history with Stock On Hand and ledger details during reconciliation.
</div>

</div>

## Common Issues

| Issue | What To Check |
|---|---|
| No issue rows are visible | Clear filters or widen the date range. |
| Warehouse filter is empty | Select a business unit with active warehouses. |
| Department filter is empty | Select a business unit with active departments. |
| Expected issue is missing | Confirm Stock Request Fulfillment was completed successfully. |
| Issue value seems unexpected | Review stock cost and stock ledger movement at the time of issue. |
| Print slip does not open | Allow browser popups and try **Print Slip** again. |
| Same issue document appears on multiple rows | One issue document can contain multiple issued item/location lines. |
