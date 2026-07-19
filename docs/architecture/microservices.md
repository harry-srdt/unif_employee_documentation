# Microservices Architecture

## Overview

The backend stack uses Spring Boot services registered in Eureka and accessed through Spring Cloud Gateway. The gateway routes requests by path and relays OAuth2 tokens to protected services.

## Service Groups

| Group | Services |
|---|---|
| Platform | Authorization Server, API Gateway, Discovery Server |
| HRMS | `UNIF_HRMS_Core`, `UNIF_HRMS_Security` |
| SCM | `UNIF_SCM_Service` |
| DMS | `DMS_Service_V1`, `DMS-Approval-Service`, `DMS_HCM_Integrator` |
| Examination / MGA | Academic Structure, Admin Grievance, Batch and Bulk Processing, Planned Assessment, Assessment Admin, Subject Offering Management |
| Shared Libraries | DMS Commons, UNIF HCM Commons, MGA Commons |

## Runtime Pattern

```mermaid
flowchart TD
    DISCOVERY[Discovery Server] --> GW[API Gateway]
    DISCOVERY --> SERVICES[Business Services]
    UI[React Apps] --> GW
    GW --> SERVICES
    SERVICES --> DB[(MySQL)]
    GW --> REDIS[(Redis Session Store)]
```

## Service Documentation Rule

Each active service should have a dedicated page that captures:

1. Runtime name, port and health URL.
2. Gateway path and Eureka registration name.
3. API ownership and major controllers.
4. Database schema/tables owned by the service.
5. Security model and required roles/scopes.
6. Deployment command and operational checks.
7. Common failure modes and runbook links.
