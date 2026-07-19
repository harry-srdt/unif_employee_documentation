# DMS Service V1

## Status

Active service for the current DMS React UI and current DMS approval workflow.

## Runtime Summary

| Property | Value |
|---|---|
| Service Directory | `Java/DMS_Service_V1` |
| Spring Application Name | `dms-service-v1` |
| Port | `2224` |
| Gateway Path | `/dms-service/**` |
| Current UI Usage | Yes |

## Current UI-Backed Responsibilities

| Area | API Pattern |
|---|---|
| Approver worklist | `dms-service/approver/documents` |
| Approver action | `dms-service/approver/documents/{approvalId}/action` |
| Department admin documents | `dms-service/dept-admin/documents` |
| Submit for approval | `dms-service/dept-admin/documents/{documentId}/submit` |
| Approval history | `dms-service/dept-admin/documents/{documentId}/approval-history` |
| Approval chain | `dms-service/dept-admin/documents/{documentId}/approval-chain` |

## Documentation Notes

This should be the first DMS backend service documented in depth because the current DMS UI approval flow depends on it.
