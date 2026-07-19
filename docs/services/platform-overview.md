# Platform Services Overview

Platform services are shared architectural services used by the entire UNIF Employee application stack. They are not owned by a single business application such as DMS, HRMS or SCM.

## Platform Service Boundary

| Service | Purpose | Used By |
|---|---|---|
| Authorization Server | Central OAuth2/OIDC login, token issuance, MFA and user identity claims | All React applications and backend services that validate identity |
| API Gateway | Single backend entry point, route forwarding, OAuth2 BFF behavior, session handling and token relay | All React applications and backend APIs exposed through gateway routes |
| Discovery Server | Eureka registry for backend service registration and discovery | Java backend services and routing/runtime infrastructure |

## What Belongs Here

Platform Services should document only stack-wide infrastructure services:

1. Authentication and authorization platform behavior.
2. Gateway routing and cross-cutting request behavior.
3. Service discovery and registry behavior.
4. Shared runtime dependencies used by the whole stack.

## What Does Not Belong Here

Business backend services should be documented under their owning application, for example:

| Business Area | Documentation Location |
|---|---|
| DMS services | Applications > Document Management System (DMS) > Developer Guide > Backend Services |
| HRMS services | Applications > Human Resource Management System (HRMS) > Developer Guide |
| SCM services | Applications > Supply Chain Management (SCM) > Developer Guide |
| Assessment services | Applications > Assessment Admin > Developer Guide |
| Grievance services | Applications > Grievance Redressal System > Developer Guide |

The complete backend service inventory remains under Backend Engineering > Service Catalog.
