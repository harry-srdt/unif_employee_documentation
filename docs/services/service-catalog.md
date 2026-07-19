# Service Catalog

## Purpose

This catalog is the source of truth for backend services included in the UNIF Employee Facing documentation scope.

Services marked as obsolete or scheduled for removal are intentionally excluded from the active catalog.

## Platform Services

| Service Directory | Spring Application Name | Port | Role |
|---|---:|---:|---|
| `authorization-server` | `oauth2-authz-server` | `9000` | OAuth2 authorization server and JWT issuer |
| `api-gateway` | `api-gateway` | `8080` | Single backend entry point for React applications |
| `discovery-server` | `discovery-server` | `8761` | Eureka service registry |

## Active Business Services

| Domain | Service Directory | Spring Application Name | Port | Gateway Path |
|---|---|---:|---:|---|
| SCM | `UNIF_SCM_Service` | `unif-scm-service` | `8097` | `/api/scm/**` |
| HRMS | `UNIF_HRMS_Core` | `unif-hrms-core` | `8099` | `/api/hrms/core/**` |
| HRMS | `UNIF_HRMS_Security` | `unif-hrms-security` | `8098` | `/api/hrms/**` |
| DMS | `DMS_Service_V1` | `dms-service-v1` | `2224` | `/dms-service/**` |
| DMS | `DMS-Approval-Service` | `dms-approval-service` | `2222` | `/dms/approval/**` |
| DMS | `DMS_HCM_Integrator` | `dms-hcm-integrator` | `2223` | `/dms/hcm-integrator/**` |
| Examination | `MGA_AcademicStructure` | `MGA-AcademicStructure` | `6001` | `/academicStructure/**` |
| Examination | `MGA_SubjectOfferingManagement` | `MGA-SubjectOfferingManagement` | `6005` | `/subjectOfferingManagement/**` |
| Examination | `MGA_BatchAndBulkDataProcessing` | `MGA-BatchAndBulkDataProcessing` | `6009` | `/batch/**` |
| Examination | `MGA_PlannedAssessmentV1` | `MGA-PlannedAssessmentV1` | `6012` | `/plannedAssessmentV1/**` |
| Examination | `MGA_AdminGrievance` | `MGA-AdminGrievance` | `6015` | `/adminGrievance/**` |
| Examination | `MGA_AssessmentAdmin` | `MGA-AssessmentAdmin` | `6017` | `/assessmentAdmin/**` |

## DMS Approval Service Usage Note

`DMS-Approval-Service` is still configured in the API Gateway and is referenced by the older `DMS-Service` backend. The current DMS React UI approval screens use `DMS_Service_V1` through `/dms-service/**` endpoints, not `/dms/approval/**`. Treat `DMS-Approval-Service` as configured/legacy until a current runtime dependency is confirmed.

## Shared Libraries

| Library Directory | Purpose |
|---|---|
| `DMS-Commons` | Shared DMS code and common contracts |
| `UNIF-HCM-Commons` | Shared HCM/employee domain utilities retained for compatibility during transition |
| `MGA_Commons_V1` | Shared MGA service code and reusable model/contracts |

## Intentionally Excluded

| Component | Reason |
|---|---|
| `UNIF_HCM_COREHR` | Obsolete; scheduled for removal |
| `UNIF_HCM_TenantAccessManagement` | Obsolete; scheduled for removal |
| `UNIF_HCM_Navbar` | Obsolete; scheduled for removal |
| Documentation React applications | Obsolete; scheduled for removal |

## Documentation Rule

Every active backend service listed here should eventually have its own service page with runtime details, API ownership, database ownership, dependencies, deployment commands and common operational issues.
