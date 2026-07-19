# Stock On Hand

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Inventory report</p>
    <h2>Check current stock quantity, value and movement history</h2>
    <p>Use Stock On Hand to review current inventory balances by item and location. The page helps users confirm available quantity, moving average cost, stock value and recent movement before issuing, transferring, adjusting or counting stock.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Shows</span>
    <strong>Current Balance</strong>
    <span>Valuation</span>
    <strong>Moving Average</strong>
    <span>Drill-down</span>
    <strong>Stock Ledger</strong>
  </div>
</div>

<div class="manual-card-grid manual-card-grid--four" markdown>

<div class="manual-card" markdown>
### :material-package-variant-closed: Balance
Review quantity on hand for each item and location.
</div>

<div class="manual-card" markdown>
### :material-warehouse: Location
Filter by warehouse, sub-inventory and locator.
</div>

<div class="manual-card" markdown>
### :material-cash-multiple: Value
Review average cost and current stock value.
</div>

<div class="manual-card" markdown>
### :material-history: Ledger
Open movement history for any stock balance row.
</div>

</div>

## Workflow At A Glance

```mermaid
flowchart LR
    Open[Open Stock On Hand] --> Filter[Apply Filters]
    Filter --> Balance[Review Balance Rows]
    Balance --> Value[Check Quantity And Value]
    Balance --> Ledger[Open Ledger]
    Ledger --> Movements[Review In And Out Movements]
    Movements --> Action[Plan Issue Transfer Adjustment Or Count]
```

!!! tip "Best practice"
    Use Stock On Hand before issuing or transferring material. Check both total availability and exact location before committing any stock movement.

## Opening The Screen

1. Open **Inventory** from the SCM menu.
2. Open **Reports**.
3. Select **Stock On Hand**.
4. Use filters to narrow the stock balance list.

The page shows current quantity, moving average cost, stock value and last movement for each item-location balance.

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock On Hand list with metrics, filters, stock balance table and ledger action.  
File: `stock-on-hand-list.png`
</div>

## Page Areas

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-counter: Rows
Shows how many balance rows are currently displayed on the page.
</div>

<div class="manual-card" markdown>
### :material-scale: Quantity
Shows total quantity from the currently displayed rows.
</div>

<div class="manual-card" markdown>
### :material-cash: Stock Value
Shows total stock value from the currently displayed rows.
</div>

<div class="manual-card" markdown>
### :material-chart-line: Valuation
Indicates that stock value is based on moving average valuation.
</div>

</div>

## Filter Stock Balances

Use filters to find the exact stock location or item group you need.

<div class="manual-step-list" markdown>

1. Select **Business Unit**.
2. Select **Warehouse** if you want stock from a specific store.
3. Select **Sub-Inventory** to narrow within the warehouse.
4. Select **Locator** if the stock is tracked to a specific bin or location.
5. Select **Item Type** if required.
6. Choose **Positive** stock or **All** stock.
7. Use search to find item or location text.

</div>

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock On Hand filter panel with business unit, warehouse, sub-inventory, locator, item type and stock filter.  
File: `stock-on-hand-filters.png`
</div>

## Filter Meaning

| Filter | Use It To |
|---|---|
| Business Unit | View balances for a specific operating unit. |
| Warehouse | View stock in one store or warehouse. |
| Sub-Inventory | Narrow stock inside a warehouse area. |
| Locator | View stock at a specific bin, room or locator. |
| Item Type | Separate consumable, fixed asset or service-type item records where available. |
| Stock | Choose positive stock only or all stock balances. |
| Search | Find stock by item or location text. |

## Read A Stock Balance Row

Each row represents current balance for one item at one stock location.

| Column | Meaning |
|---|---|
| Item | Item code and item name. |
| Type | Item type, such as consumable or fixed asset. |
| Location | Warehouse, sub-inventory and locator. |
| Qty On Hand | Current quantity available at that location. |
| Avg Cost | Current moving average unit cost. |
| Stock Value | Quantity on hand multiplied by average cost. |
| Last Movement | Last recorded inventory movement date/time. |

<div class="manual-two-column" markdown>

<div markdown>
### :material-package-check: Quantity On Hand
This is the current quantity available at the shown location. For issue or transfer decisions, always use the location-specific quantity.
</div>

<div class="manual-note" markdown>
### :material-cash-sync: Moving Average Value
Average cost and stock value change as receipts, issues, adjustments and transfers are posted.
</div>

</div>

## Open Stock Ledger

Use the view action on a stock balance row to open movement history for that item and location.

The ledger drawer shows:

- current balance summary
- item and location
- quantity on hand
- stock value
- movement date
- movement type
- source document
- quantity change
- before and after quantities
- average cost after movement
- value after movement
- remarks

<div class="manual-screenshot-placeholder" markdown>
:material-image-plus-outline: **Screenshot pending:** Stock ledger drawer for a selected Stock On Hand row.  
File: `stock-on-hand-ledger.png`
</div>

## Understand Movement Types

Stock ledger rows explain why the balance changed.

<div class="manual-card-grid" markdown>

<div class="manual-card manual-card--success" markdown>
### :material-package-down: Receipt
Goods receipt posting increases stock quantity.
</div>

<div class="manual-card manual-card--warning" markdown>
### :material-package-up: Issue
Stock request fulfillment decreases stock quantity.
</div>

<div class="manual-card manual-card--accent" markdown>
### :material-swap-horizontal: Transfer
Stock transfer moves quantity from one location to another.
</div>

<div class="manual-card" markdown>
### :material-tune-variant: Adjustment
Stock adjustment increases or decreases quantity based on approved correction.
</div>

</div>

## How Stock On Hand Supports Workflows

| Workflow | How Stock On Hand Helps |
|---|---|
| Goods Receipts | Confirms received material was posted into stock. |
| Stock Request Fulfillment | Confirms quantity is available before issue. |
| Stock Transfers | Helps choose source location with available stock. |
| Stock Adjustments | Helps identify balance that needs correction. |
| Physical Stock Count | Helps compare system stock before counting. |
| Issue History | Provides movement context for issued stock. |

## Positive Stock And All Stock

<div class="manual-two-column" markdown>

<div markdown>
### :material-filter-check-outline: Positive Stock
Use this default view when you only need locations with available quantity.
</div>

<div class="manual-note" markdown>
### :material-filter-outline: All Stock
Use all stock when you need to investigate zero or inactive-looking balance positions that still have movement history.
</div>

</div>

## Common Issues

| Issue | What To Check |
|---|---|
| No stock rows are visible | Clear filters or switch Stock from Positive to All. |
| Warehouse list is empty | Select a business unit with active warehouses. |
| Sub-inventory list is empty | Select a warehouse with active sub-inventories. |
| Locator list is empty | The selected sub-inventory may not have locators configured. |
| Quantity seems incorrect | Open the ledger and review latest receipts, issues, transfers and adjustments. |
| Stock is available but issue fails elsewhere | Confirm the issue is selecting the same warehouse, sub-inventory and locator shown in Stock On Hand. |
| Value seems unexpected | Review recent receipts and adjustments because moving average cost changes with inventory transactions. |
