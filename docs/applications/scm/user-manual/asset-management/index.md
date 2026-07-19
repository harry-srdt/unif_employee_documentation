# Asset Management

Asset Management covers the complete working life of individually tracked assets: registration from received stock, departmental requests, custody, acknowledgement, maintenance, annual maintenance contract (AMC) coverage, return, and retirement.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">Asset Management</p>
    <h2>Track every asset from registration to retirement</h2>
    <p>Choose the activity that matches your responsibility. Menu availability and actions depend on your assigned SCM role and permissions.</p>
  </div>
</div>

## Choose Your Task

<div class="manual-card-grid" markdown>

<div class="manual-card" markdown>
### :material-barcode-scan: [Asset Register](#asset-register)
Convert eligible received stock into individually numbered and tagged assets.
</div>

<div class="manual-card" markdown>
### :material-file-document-edit-outline: [Asset Requests](#asset-requests)
Request asset items for a department, room, and intended custodian.
</div>

<div class="manual-card" markdown>
### :material-package-variant-closed-check: [Request Fulfilment](#asset-request-fulfilment)
Select available registered assets and fulfil an approved request.
</div>

<div class="manual-card" markdown>
### :material-account-arrow-right: [Asset Custody](#asset-custody)
Review assignments, custodians, locations, returns, and asset lifecycle history.
</div>

<div class="manual-card" markdown>
### :material-tools: [Asset Maintenance](#asset-maintenance)
Record faults, repair movement, return details, costs, evidence, and closure.
</div>

<div class="manual-card" markdown>
### :material-file-certificate-outline: [AMC Contracts](#amc-contracts)
Maintain vendor contracts and connect covered assets to their coverage period.
</div>

<div class="manual-card" markdown>
### :material-check-circle-outline: [Asset Acknowledgements](#asset-acknowledgements)
Accept or reject an asset assigned to you as custodian.
</div>

</div>

## Lifecycle At A Glance

```mermaid
flowchart LR
  GRN[Received Asset Stock] --> REG[Register Individual Assets]
  REG --> IN_STOCK[In Stock]
  REQ[Approved Asset Request] --> FULFIL[Fulfil With Available Assets]
  IN_STOCK --> FULFIL
  FULFIL --> ACK[Custodian Acknowledgement]
  ACK --> ASSIGNED[Assigned]
  ASSIGNED --> MAINT[Maintenance]
  MAINT --> ASSIGNED
  ASSIGNED --> RETURN[Return]
  RETURN --> IN_STOCK
  IN_STOCK --> RETIRE[Retirement]
  ASSIGNED --> RETIRE
```

!!! info "Asset stock and individual assets are different"
    Asset stock represents received quantity that is eligible for registration. The Asset Register creates individually identifiable asset records with asset numbers and optional tag/serial details. Custody and maintenance operate on those individual records.

## Asset Register

**Screen:** Asset Management > Asset Register

Use Asset Register to:

- review eligible asset-item stock by business unit;
- compare received quantity with already registered and pending quantities;
- create one individual asset record for each physical unit;
- record tag number, serial number, acquisition cost, warranty details, and remarks;
- open an asset to review its assignment and status history.

Registration should be completed before an asset is assigned directly or used to fulfil an Asset Request.

## Asset Requests

**Screen:** Asset Management > Asset Requests

Use Asset Requests when a department needs one or more asset items. A request identifies the business unit, requesting department, optional room, intended custodian, required date, purpose, and requested asset-item quantities.

The normal progression is:

1. Create and save the request as a draft.
2. Review the department, custodian, and requested lines.
3. Submit the request for approval.
4. Track approval and status history.
5. After approval, Stores completes fulfilment with specific available assets.

## Asset Request Fulfilment

**Screen:** Asset Management > Asset Request Fulfilment

The fulfilment screen is used by authorised Stores or Asset Management users. For every open request line, select the required number of available registered assets for the same business unit and item.

Fulfilment creates custody assignments for the selected assets. Depending on the assignment settings, the assets can move to pending custodian acceptance before becoming fully assigned.

!!! warning "Select individual assets, not only quantity"
    Fulfilment requires specific registered asset IDs. Ensure tag and serial details match the physical units being handed over.

## Asset Custody

**Screen:** Asset Management > Asset Custody

Custody records show where an asset is held and who is responsible for it. Use this area to:

- search assets by number, tag, serial number, item, department, room, or custodian;
- assign an in-stock asset or transfer an assigned asset to a department and custodian;
- review current and previous assignments;
- return an asset from custody;
- review the combined lifecycle and status history;
- retire an asset when it should no longer remain active.

Use the current asset status and lifecycle details to confirm whether an assignment or transfer is appropriate. Retired assets cannot be assigned, and assignments awaiting acceptance cannot be reassigned.

## Asset Maintenance

**Screen:** Asset Management > Asset Maintenance

Maintenance tickets preserve the repair history of an individual asset. The workflow can record:

- issue date, reporter, description, and maintenance type;
- warranty or AMC coverage information;
- repair vendor, dispatch date, and expected return date;
- attachments such as quotations, service reports, and photographs;
- actual return date, repair cost, post-repair condition, and resolution notes;
- closure after successful repair, or unrepairable outcome and asset retirement.

```mermaid
flowchart LR
  OPEN[Open Ticket] --> SENT[Sent For Repair]
  OPEN --> RETURNED[Repair Return]
  OPEN --> CLOSED[Closed]
  SENT --> RETURNED
  RETURNED --> CLOSED[Closed]
  OPEN --> UNREPAIRABLE[Unrepairable]
  SENT --> UNREPAIRABLE
  RETURNED --> UNREPAIRABLE
  UNREPAIRABLE --> RETIRED[Asset Retired]
```

## AMC Contracts

**Screen:** Asset Management > AMC Contracts

Use AMC Contracts to maintain the vendor, contract number/name, business unit, start and end dates, contract value, status, coverage terms, and remarks. Individual assets can be added with their own coverage dates and removed when they are no longer covered.

Check the contract and asset coverage dates before treating a maintenance event as AMC-covered.

## Asset Acknowledgements

**Screen:** Asset Management > Asset Acknowledgements

This screen shows assignments awaiting action from the signed-in custodian.

- **Accept** confirms receipt and responsibility for the asset.
- **Reject** returns the assignment for correction; rejection remarks are required.

Before deciding, verify the asset number, tag/serial number, condition, department, room, and assignment remarks against the physical handover.

## Main Status Meanings

| Status | Meaning |
|---|---|
| `IN_STOCK` | Registered and available for assignment or request fulfilment. |
| `PENDING_ACCEPTANCE` | Assigned to a custodian but waiting for acknowledgement. |
| `ASSIGNED` | Accepted or assigned into active custody. |
| `UNDER_MAINTENANCE` | An active maintenance ticket controls the asset's temporary state. |
| `RETIRED` | Removed from active custody and availability. |

## Who Uses Each Area

| Responsibility | Typical Area |
|---|---|
| Asset registrar | Asset Register |
| Department requester | Asset Requests |
| Stores or asset administrator | Request Fulfilment and Asset Custody |
| Custodian | Asset Acknowledgements |
| Maintenance coordinator | Asset Maintenance |
| Contract administrator | AMC Contracts |
| Auditor or finance reviewer | Asset Register, custody, maintenance, AMC, and lifecycle views |
