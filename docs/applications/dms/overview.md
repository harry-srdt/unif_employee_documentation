# Document Management System (DMS)

## Purpose

The DMS module covers document management workflows, document approval, document publishing and integration with employee/HCM-related processes.

## Current UI-Backed Components

| Component | Purpose | Current Evidence |
|---|---|---|
| `DMS_Service_V1` | Main DMS backend APIs, including current document approval workflow | Current DMS UI calls `/dms-service/**` endpoints |
| `DMS_HCM_Integrator` | Integration layer between DMS and employee/HCM data | Gateway route is configured |
| `z6_dms_application_ui` | DMS frontend application | Active React application |

## Configured / Legacy Component

| Component | Status | Evidence |
|---|---|---|
| `DMS-Approval-Service` | Configured in gateway, but not used by current DMS UI approval screens | Current DMS UI calls `dms-service/approver/**` and `dms-service/dept-admin/**`; older `DMS-Service` backend calls `/dms/approval/**` |

## Gateway Paths

| Path | Target Service | Current Status |
|---|---|---|
| `/dms-service/**` | `dms-service-v1` | Active UI-backed route |
| `/dms/approval/**` | `dms-approval-service` | Configured; legacy/backend usage found, current UI usage not found |
| `/dms/hcm-integrator/**` | `dms-hcm-integrator` | Configured integration route |

## Current DMS Approval Flow Evidence

The current DMS React app uses `DMS_Service_V1` for approval worklists, approval actions, approval history and department-admin submit/resubmit flows.

```ts
// React/z6_dms_application_ui/src/api/dmsApproverApi.ts
userApi.get("dms-service/approver/documents");
userApi.post(`dms-service/approver/documents/${approvalId}/action`, { action, comment });
```

```ts
// React/z6_dms_application_ui/src/api/dmsDeptAdminApi.ts
userApi.post(`dms-service/dept-admin/documents/${documentId}/submit`, {
  approverPersonNumbers,
  approvalMode,
  messageText,
});
```

## Legacy DMS Approval Service Evidence

The older `DMS-Service` backend contains calls to the `/dms/approval/**` gateway route, including:

| Legacy Call | Purpose |
|---|---|
| `/dms/approval/saveApprovalListForApprovals` | Create approval list |
| `/dms/approval/getWorkListDmsNotificationsByApprover/...` | Fetch approver notifications |
| `/dms/approval/submittedAbsenceAprovalDetails` | Submit approval action/details |

## Documentation Decision

When documenting the current DMS vertical, prioritize `DMS_Service_V1` and the DMS React UI. Document `DMS-Approval-Service` separately as configured/legacy unless the team confirms it is still used in current production workflows.
