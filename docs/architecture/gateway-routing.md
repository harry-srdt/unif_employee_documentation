# Gateway Routing

## Purpose

The API Gateway is the single backend entry point for active React applications. It routes requests by path, uses Eureka load-balanced service names and applies token relay for protected downstream calls.

## Routing Model

```mermaid
flowchart LR
    UI[React Applications] --> GW[API Gateway :8080]
    GW --> AUTH[Authorization Server :9000]
    GW --> EUREKA[Discovery Server :8761]
    GW --> HRMS[HRMS Services]
    GW --> SCM[SCM Service]
    GW --> DMS[DMS Services]
    GW --> MGA[MGA / Examination Services]
```

## Active Route Matrix

| Route ID | Gateway Path | Target URI | Domain | Token Relay |
|---|---|---|---|---|
| `academic-structure` | `/academicStructure/**` | `lb://MGA-AcademicStructure` | Examination | Yes |
| `admin-grievance` | `/adminGrievance/**` | `lb://MGA-AdminGrievance` | Examination | Yes |
| `batch-processing` | `/batch/**` | `lb://MGA-BatchAndBulkDataProcessing` | Examination | Yes |
| `planned-assessment` | `/plannedAssessmentV1/**` | `lb://MGA-PlannedAssessmentV1` | Examination | Yes |
| `assessment-admin` | `/assessmentAdmin/**` | `lb://MGA-AssessmentAdmin` | Examination | Yes |
| `subject-offering` | `/subjectOfferingManagement/**` | `lb://MGA-SubjectOfferingManagement` | Examination | Yes |
| `authorization-server-password` | `/api/password/**` | `${app.auth-server-url}` | Platform/Auth | Yes |
| `dms-service-v1` | `/dms-service/**` | `lb://dms-service-v1` | DMS | Yes |
| `dms-approval-service` | `/dms/approval/**` | `lb://dms-approval-service` | DMS | Yes |
| `dms-hcm-integrator` | `/dms/hcm-integrator/**` | `lb://dms-hcm-integrator` | DMS | Yes |
| `unif-scm-service` | `/api/scm/**` | `lb://unif-scm-service` | SCM | Yes |
| `unif-hrms-core` | `/api/hrms/core/**` | `lb://unif-hrms-core` | HRMS | Yes |
| `unif-hrms-security` | `/api/hrms/**` | `lb://unif-hrms-security` | HRMS | Yes |

## Configured But Excluded From Active Architecture

| Route ID | Gateway Path | Target URI | Reason |
|---|---|---|---|
| `core-hr` | `/coreHR/**` | `lb://unif-hcm-core-hr` | Obsolete service scheduled for removal |
| `tenant-access-management` | `/tenant/**` | `lb://tenant-access-management` | Obsolete service scheduled for removal |
| `unif-hcm-navbar` | `/navbar/**` | `lb://unif-hcm-navbar` | Obsolete service scheduled for removal |
| `mga-user-management` | `/userManagement/**` | `lb://MGA-UserManagement` | Configured route, but no matching service directory was found during documentation review |
| `unif-documentaion-service` | `/documentation-service/**` | `lb://unif-documentaion-service` | Configured route, not included in active employee-facing scope until confirmed |

## Default Filters

| Filter | Purpose |
|---|---|
| `TokenRelay` | Route-level filter that forwards the OAuth2 access token to downstream services |
| `DedupeResponseHeader=Access-Control-Allow-Credentials Access-Control-Allow-Origin RETAIN_FIRST` | Removes duplicate CORS response headers when backend services also emit CORS headers |

## Route Change Checklist

1. Add or update the route in `Java/api-gateway/src/main/resources/application.yml`.
2. Confirm the target service registers in Eureka using the same `spring.application.name` as the `lb://` URI.
3. Confirm the frontend uses the gateway path, not the direct service port.
4. Confirm the downstream service validates the same authorization server issuer/JWK configuration.
5. Update this page and the affected service/frontend documentation.
6. Add a runbook note if the route introduces a new operational failure mode.
