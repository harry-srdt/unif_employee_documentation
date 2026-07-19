# DMS APIs

This page will become the API index for the DMS application. Service-specific API details should live under each backend service page, while this page maps frontend workflows to backend endpoints.

## Current API Groups

| Workflow | Endpoint Pattern | Owning Service |
|---|---|---|
| Approver worklist | `/dms-service/approver/documents` | DMS Service V1 |
| Approval action | `/dms-service/approver/documents/{approvalId}/action` | DMS Service V1 |
| Department admin documents | `/dms-service/dept-admin/documents` | DMS Service V1 |
| Submit for approval | `/dms-service/dept-admin/documents/{documentId}/submit` | DMS Service V1 |
| Approval history | `/dms-service/dept-admin/documents/{documentId}/approval-history` | DMS Service V1 |
| Legacy approval route | `/dms/approval/**` | DMS Approval Service |
