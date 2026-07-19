# Architecture Overview

## Purpose

UNIF Employee Facing applications follow a distributed architecture with multiple React frontends, a Spring Cloud Gateway entry point, centralized OAuth2 authentication, Eureka service discovery and Java/Spring Boot business services.

This documentation focuses on the active employee-facing stack. Components that are obsolete and scheduled for removal are intentionally not presented as part of the target architecture.

## High-Level Components

| Component | Purpose |
|---|---|
| React Applications | Employee-facing user interfaces for landing, HRMS, SCM, DMS, HCM self-service and MGA administration |
| API Gateway | Single backend entry point, OAuth2 client integration, token relay and route dispatch |
| Authorization Server | OAuth2 authorization server and JWT issuer |
| Discovery Server | Eureka registry for service registration and gateway load-balanced routing |
| Business Services | HRMS, SCM, DMS and Examination/MGA backend services |
| MySQL | Primary relational database for services |
| Redis | Gateway session storage and cache support where required |
| RabbitMQ | Asynchronous messaging where required by service workflows |

## Target Architecture

```mermaid
flowchart LR
    USER[User] --> UI[React Applications]
    UI --> GW[API Gateway]

    GW --> AUTH[Authorization Server]
    GW --> EUREKA[Discovery Server]

    GW --> HRMS[HRMS Services]
    GW --> SCM[SCM Service]
    GW --> DMS[DMS Services]
    GW --> MGA[MGA / Examination Services]

    AUTH --> DB[(MySQL)]
    HRMS --> DB
    SCM --> DB
    DMS --> DB
    MGA --> DB

    GW --> REDIS[(Redis)]
    DMS --> MQ[(RabbitMQ)]
```

## Request Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as React App
    participant GW as API Gateway
    participant AUTH as Authorization Server
    participant SVC as Backend Service
    participant DB as MySQL

    User ->> UI: Open application
    UI ->> GW: Start OAuth2 login or call protected API
    GW ->> AUTH: OAuth2 authorization/token exchange
    AUTH -->> GW: Token response
    GW -->> UI: Authenticated session / redirect
    UI ->> GW: API request
    GW ->> SVC: TokenRelay and route by path
    SVC ->> SVC: Validate JWT issuer/JWK
    SVC ->> DB: Read/write data
    DB -->> SVC: Result
    SVC -->> GW: API response
    GW -->> UI: API response
```

## Documentation Scope

Active services and frontends are listed in the service and frontend catalogs. Obsolete HCM backend services and documentation UI applications are excluded from the target architecture documentation.
