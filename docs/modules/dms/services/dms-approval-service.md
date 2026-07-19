# DMS Approval Service

## Status

Configured in API Gateway, but current DMS UI usage was not found.

Treat this service as configured/legacy until a current runtime dependency is confirmed.

## Runtime Summary

| Property | Value |
|---|---|
| Service Directory | `Java/DMS-Approval-Service` |
| Spring Application Name | `dms-approval-service` |
| Port | `2222` |
| Gateway Path | `/dms/approval/**` |
| Current UI Usage | Not found |
| Legacy Backend Usage | Found in older `DMS-Service` |

## Exposed Endpoint Patterns

| Endpoint | Purpose |
|---|---|
| `/dms/approval/saveApprovalListForApprovals` | Create approval list |
| `/dms/approval/getWorkListDmsNotificationsByApprover/...` | Fetch approver notifications |
| `/dms/approval/submittedAbsenceAprovalDetails` | Submit approval action/details |
| `/dms/approval/sendEmail` | Send approval email |

## Current Finding

The current DMS React UI calls `DMS_Service_V1` through `/dms-service/**` for approval worklists, approval actions and department-admin approval submission. It does not appear to call `/dms/approval/**` directly.

## Documentation Notes

Do not document this service as the current DMS approval workflow owner unless the team confirms production usage outside the current UI path.
