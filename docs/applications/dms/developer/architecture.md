# DMS Developer Architecture

The current DMS vertical is centered on the DMS React application and `DMS_Service_V1`. Legacy/configured services are documented separately so developers can distinguish active UI-backed paths from older integration paths.

## Current Components

| Component | Layer | Status |
|---|---|---|
| `z6_dms_application_ui` | Frontend | Active |
| `DMS_Service_V1` | Backend | Active UI-backed service |
| `DMS_HCM_Integrator` | Backend integration | Configured integration route |
| `DMS-Approval-Service` | Backend | Configured/legacy; current UI usage not found |

## Primary Runtime Flow

```mermaid
flowchart LR
    UI[DMS React UI] --> GW[API Gateway]
    GW --> DMSV1[DMS_Service_V1]
    DMSV1 --> DB[(MySQL)]
    DMSV1 --> HCM[DMS_HCM_Integrator]
    GW --> AUTH[Authorization Server]
```

## Documentation Priority

Document `DMS_Service_V1` first because it owns the current approval APIs used by the React UI.
