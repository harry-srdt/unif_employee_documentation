# Asset Management APIs

Asset Management is a separate SCM business domain, not a subsection of Inventory. It covers asset-stock registration, individual asset records, requests and fulfilment, custody, acknowledgement, maintenance, AMC coverage, lifecycle reporting, return, and retirement.

## Implementation Scope

| Component | Base Path | Routes | Responsibility |
|---|---|---:|---|
| `AssetManagementController` | `/api/scm/assets` | 32 | Asset stock, registration, core assets, custody, acknowledgements, maintenance, attachments, AMC, and lifecycle |
| `AssetRequestController` | `/api/scm/assets/requests` | 11 | Request capture, submit, direct approval, fulfilment, available assets, detail, lifecycle, and history |

The pushed frontend uses `src/api/scm/assets.ts`, `src/types/asset.ts`, and seven Asset Management pages.

!!! info "Coverage status"
    This hub establishes verified domain, controller, route-group, screen, and permission coverage against the pushed baselines. Detailed endpoint contracts will be split into focused pages for Asset Register and Custody, Asset Requests, Maintenance, and AMC Contracts.

## Active Screens And Permissions

| Active Screen | UI Route | Active Menu Permissions |
|---|---|---|
| Asset Register | `/assets/register` | `ASSET_REGISTER`, `ASSET_VIEW` |
| Asset Requests | `/assets/requests` | `ASSET_REQUEST_CREATE`, `ASSET_REQUEST_VIEW` |
| Asset Request Fulfilment | `/assets/request-fulfillment` | `ASSET_REQUEST_FULFILL` |
| Asset Custody | `/assets/assignments` | `ASSET_ASSIGN`, `ASSET_VIEW` |
| Asset Maintenance | `/assets/maintenance` | `ASSET_MAINTENANCE_MANAGE`, `ASSET_MAINTENANCE_VIEW` |
| AMC Contracts | `/assets/amc-contracts` | `AMC_CONTRACT_MANAGE`, `AMC_CONTRACT_VIEW` |
| Asset Acknowledgements | `/assets/acknowledgements` | `ASSET_ACCEPT` |

## API Family Directory

<div class="api-directory-summary">
<span><strong>43</strong> routes</span>
<span><strong>2</strong> controllers</span>
<span><strong>7</strong> active screens</span>
</div>

<div class="api-domain-grid" markdown>

<div class="api-domain-card" markdown>

### :material-barcode-scan: Stock And Registration

**3 routes** for asset-eligible stock, paged stock, and individual-asset registration.

Primary prefix: `/api/scm/assets/stock` and `/api/scm/assets/register`

</div>

<div class="api-domain-card" markdown>

### :material-account-arrow-right: Register, Custody And Lifecycle

**9 routes** for asset list/page/detail, lifecycle, assignment, return, retirement, assignment history, and status history.

Primary prefix: `/api/scm/assets`

</div>

<div class="api-domain-card" markdown>

### :material-file-document-edit-outline: Asset Requests

**11 routes** for create, update, submit, direct approval, page, fulfilment page, available-asset selection, fulfilment, detail, lifecycle, and history.

Primary prefix: `/api/scm/assets/requests`

</div>

<div class="api-domain-card" markdown>

### :material-check-circle-outline: Acknowledgements

**3 routes** for the signed-in custodian's pending assignments, acceptance, and rejection.

Primary prefixes: `/api/scm/assets/my-acknowledgements` and `/api/scm/assets/assignments`

</div>

<div class="api-domain-card" markdown>

### :material-tools: Maintenance

**11 routes** for ticket creation/list/detail, send/return/close/unrepairable actions, and attachment list/upload/download/delete.

Primary prefix: `/api/scm/assets/maintenance-tickets`

</div>

<div class="api-domain-card" markdown>

### :material-file-certificate-outline: AMC Contracts

**6 routes** for contract list/detail/create/update and covered-asset add/remove.

Primary prefix: `/api/scm/assets/amc-contracts`

</div>

</div>

## Permission Model

| Capability | Backend Permission |
|---|---|
| Read asset stock and individual assets | `ASSET_VIEW` |
| Register assets from eligible stock | `ASSET_REGISTER` |
| Assign, return, or retire assets | `ASSET_ASSIGN` |
| View or manage maintenance | `ASSET_MAINTENANCE_VIEW`, `ASSET_MAINTENANCE_MANAGE` |
| View or manage AMC contracts | `AMC_CONTRACT_VIEW`, `AMC_CONTRACT_MANAGE` |
| Act on own pending custody acknowledgement | `ASSET_ACCEPT` plus ownership check |
| Create/update/submit or view asset requests | `ASSET_REQUEST_CREATE`, `ASSET_REQUEST_VIEW` |
| Direct approve, fulfil, or select available assets | `ASSET_REQUEST_FULFILL` |

Most service methods also enforce business-unit access. List/page methods commonly filter inaccessible BUs after database retrieval when no explicit BU is supplied; this behavior must be reviewed endpoint by endpoint during detailed documentation.

## Domain Relationships

```mermaid
flowchart LR
  GRN[Posted GRN Asset Stock] --> REG[Asset Registration]
  REG --> ASSET[Individual Asset]
  REQ[Asset Request] --> FULFIL[Request Fulfilment]
  ASSET --> FULFIL
  FULFIL --> ASSIGN[Custody Assignment]
  ASSIGN --> ACK[Custodian Acknowledgement]
  ASSET --> MAINT[Maintenance Ticket]
  AMC[AMC Contract] --> MAINT
  ASSET --> LIFE[Asset Lifecycle]
  REQ --> LIFE
  ASSIGN --> LIFE
  MAINT --> LIFE
```

## Key Behavioral Boundaries

!!! warning "Registration is not a stock receipt"
    Asset Register consumes registration capacity derived from eligible asset stock. Goods receipt and inventory posting happen through GRN; registration creates individually tracked asset records.

!!! warning "Fulfilment assigns specific assets"
    Asset Request fulfilment selects registered available asset IDs, creates custody assignments, and can initiate custodian acceptance. It is different from consumable Stock Request fulfilment, which decreases stock and writes an `ISSUE` ledger movement.

!!! warning "Acknowledgement is ownership-bound"
    Accept and reject require `ASSET_ACCEPT`, and the service additionally verifies that the current user is the assignment's custodian. Rejection remarks are mandatory.

!!! warning "Maintenance can retire an asset"
    Marking a maintenance ticket unrepairable retires the asset with reason `DAMAGED`. Closing a successful ticket restores the asset status captured before maintenance.

## Planned Detailed Pages

| Page | Endpoint Scope |
|---|---|
| Asset Register and Custody APIs | Stock, registration, asset detail/list, assignment, return, retirement, lifecycle, and history |
| Asset Request APIs | Request lifecycle, approval relationship, available assets, fulfilment, and request lifecycle |
| Asset Maintenance APIs | Ticket workflow, repair states, attachments, status restoration, and unrepairable retirement |
| AMC Contract APIs | Contract CRUD, coverage dates, vendor relationship, and covered assets |

## Evidence And Baseline

| Evidence | Source |
|---|---|
| 32 core/custody/maintenance/AMC routes | `AssetManagementController.java` |
| 11 request and fulfilment routes | `AssetRequestController.java` |
| Permissions, lifecycle, and validation | `AssetManagementServiceImpl.java`, `AssetRequestServiceImpl.java` |
| Database reads and writes | `AssetManagementMapper.java`, `AssetRequestMapper.java` |
| Frontend calls and contracts | `src/api/scm/assets.ts`, `src/types/asset.ts` |
| Active screens | Seven pushed Asset Management page components |
| Active menus and permissions | Internal SCM active menu and role evidence |

Backend statements were verified against pushed `origin/main` commit `e4cd160`; frontend scope was verified against pushed `origin/main` commit `1576ed6`.

