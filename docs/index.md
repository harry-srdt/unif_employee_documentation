# UNIF Employee Documentation

Welcome to the documentation portal for the UNIF Employee application stack.

This portal is designed for three main audiences: end users, frontend/backend developers and operations teams. It documents both the shared platform services and each business application in the stack.

## Stack Summary

UNIF Employee is a multi-module application stack made of React frontend applications, Java/Spring Boot backend services, shared authentication, API gateway routing, service discovery and MySQL-backed persistence.

```mermaid
flowchart LR
    UI[React Frontend Applications] --> GW[API Gateway]

    GW --> AUTH[Authorization Server]
    GW --> DMS[Document Management System]
    GW --> GRS[Grievance Redressal System]
    GW --> RE[Ramswaroop Experience Admin]
    GW --> ASMT[Assessment Admin]
    GW --> SCM[Supply Chain Management]
    GW --> HRMS[Human Resource Management System]

    AUTH --> DB[(MySQL)]
    DMS --> DB
    GRS --> DB
    RE --> DB
    ASMT --> DB
    SCM --> DB
    HRMS --> DB

    GW --> REDIS[(Redis)]
    GW --> EUREKA[Discovery Server]
```

## Main Sections

| Section | Audience | Purpose |
|---|---|---|
| Platform Architecture | Architects, developers, operations | Overall stack, authentication, gateway, discovery and deployment topology |
| Platform Services | Backend developers, operations | Authorization Server, API Gateway and Discovery Server details |
| Applications | End users, developers, module owners | Application-wise user manuals and developer guides |
| Frontend Engineering | Frontend developers | React app catalog, routing, API client and UI standards |
| Backend Engineering | Backend developers | Service catalog, API standards, Java standards, database and migration guidance |
| DevOps | Operations, developers | Local setup, deployment, Nginx, systemd and environment configuration |
| Runbooks | Support, operations, developers | Troubleshooting guides for recurring failures |

## Active Applications

| Application | Short Name | Documentation Entry |
|---|---:|---|
| Document Management System | DMS | [DMS Overview](applications/dms/overview.md) |
| Grievance Redressal System | GRS | [Grievance Overview](applications/grievance-redressal/overview.md) |
| Ramswaroop Experience Admin | RE Admin | [Ramswaroop Experience Admin Overview](applications/ramswaroop-experience-admin/overview.md) |
| Assessment Admin | Assessment Admin | [Assessment Admin Overview](applications/assessment-admin/overview.md) |
| Supply Chain Management | SCM | [SCM Overview](applications/scm/overview.md) |
| Human Resource Management System | HRMS | [HRMS Overview](applications/hrms/overview.md) |

## Documentation Rules

1. Every active application must have an overview, user manual and developer guide.
2. Every active backend service must be documented under its owning application or as a platform service.
3. Every active React app must be mapped to its application and documented with route/API behavior.
4. Every important API must be traceable to a user workflow and an owning backend service.
5. Every deployment or configuration change must update the DevOps section.
6. Every recurring production issue must become a runbook.

## Scope Note

The documentation focuses on active employee-facing applications. `UNIF_HCM_COREHR`, `UNIF_HCM_TenantAccessManagement`, `UNIF_HCM_Navbar` and documentation UI applications are obsolete and intentionally excluded from the target documentation structure.
