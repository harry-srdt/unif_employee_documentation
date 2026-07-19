# DMS Frontend Developer Guide

## Source Location

`React/z6_dms_application_ui`

## Current Evidence

The current DMS frontend calls `dms-service/**` APIs for approval, department-admin and document workflow operations.

| Area | API Module / Pattern |
|---|---|
| Approver worklist | `dms-service/approver/documents` |
| Approval action | `dms-service/approver/documents/{approvalId}/action` |
| Department admin submit | `dms-service/dept-admin/documents/{documentId}/submit` |
| Approval history | `dms-service/dept-admin/documents/{documentId}/approval-history` |

## To Be Documented From Code

| Topic | Details Needed |
|---|---|
| Routing | Application routes and page ownership |
| API client | Axios/fetch setup, base URL and auth behavior |
| State handling | Local state, context, Redux or other state approach |
| Role handling | Role-driven menus and route visibility |
| Build/deploy | Environment variables and build command |
