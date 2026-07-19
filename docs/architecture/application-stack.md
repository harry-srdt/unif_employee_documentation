# Application Stack

UNIF Employee is a multi-module employee-facing application stack. The stack is composed of business applications, React frontends, Java/Spring Boot backend services and shared platform services.

## Active Business Applications

| Application | Abbreviation | Audience | Documentation Status |
|---|---:|---|---|
| Document Management System | DMS | End users, department admins, approvers, developers | In progress |
| Grievance Redressal System | GRS | Employees, grievance handlers, administrators, developers | Planned |
| Ramswaroop Experience Admin | RE Admin | Experience administrators, developers | Planned |
| Assessment Admin | Assessment Admin | Assessment administrators, evaluators, developers | Planned |
| Supply Chain Management | SCM | Procurement, inventory, operations, developers | Planned |
| Human Resource Management System | HRMS | HR teams, employees, managers, developers | Planned |

## Shared Platform Services

| Service | Role |
|---|---|
| Authorization Server | Central OAuth2/OIDC authentication, token issuance and user identity claims |
| API Gateway | Single entry point, routing, BFF session handling and token relay |
| Discovery Server | Eureka service registry used by backend services |

## Documentation Model

Each business application is documented in three layers:

1. User Manual: role-wise workflows and functional usage.
2. Developer Guide: frontend, backend, API, database and integration details.
3. Operations Notes: configuration, deployment dependencies and troubleshooting.
