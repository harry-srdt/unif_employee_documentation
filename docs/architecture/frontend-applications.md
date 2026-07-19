# Frontend Applications

## Overview

The UNIF Employee Facing frontend is a multi-application React estate rather than a single UI. Each application is deployed independently and connects to backend services through the API Gateway.

```mermaid
flowchart LR
    LANDING[Landing Page UI] --> GW[API Gateway]
    HCM[HCM Self Service UI] --> GW
    HRMS[HRMS UI] --> GW
    SCM[SCM UI] --> GW
    DMS[DMS UI] --> GW
    MGA[MGA Admin UIs] --> GW

    GW --> AUTH[Authorization Server]
    GW --> SERVICES[Backend Services]
```

## Active Applications

| Area | Applications |
|---|---|
| Entry/Login | UNIF Landing Page UI |
| Employee Self Service | HCM Self Service UI |
| HRMS | HRMS UI |
| SCM | SCM UI |
| DMS | DMS Application UI |
| Examination / MGA | Admin Grievance, SRM Experience Admin, My Assessment Admin |

## Excluded Applications

Documentation UI applications are not part of the active employee-facing documentation scope because they are obsolete and scheduled for removal.
