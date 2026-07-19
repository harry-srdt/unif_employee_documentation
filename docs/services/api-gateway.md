# API Gateway

## Purpose

The API Gateway is the backend entry point for UNIF Employee Facing React applications. It centralizes OAuth2 login, Redis-backed browser sessions, CORS, path-based routing, Eureka load-balanced service lookup and token relay to downstream services.

## Runtime Details

| Property | Value |
|---|---|
| Service Directory | `Java/api-gateway` |
| Artifact | `api-gateway` |
| Spring Application Name | `api-gateway` |
| Port | `8080` |
| Java Version | `21` |
| Spring Boot Version | `3.5.10` |
| Spring Cloud Version | `2025.0.0` |
| Discovery | Eureka |
| Session Store | Redis |
| OAuth2 Client Registration | `mga-react` |
| Health URL | `/actuator/health` |

## Technology Stack

| Dependency | Purpose |
|---|---|
| Spring Cloud Gateway | Reactive API gateway and route dispatch |
| Spring Security OAuth2 Client | OAuth2 authorization-code login through the gateway |
| Spring Security OAuth2 Resource Server | JWT decoding support through authorization server JWKs |
| Eureka Client | Service discovery for `lb://` route targets |
| Spring WebFlux | Reactive gateway runtime |
| Spring Session Data Redis | Server-side browser session persistence |
| Lettuce | Redis client |
| Actuator | Health endpoint |
| Caffeine | Local cache support |

## Gateway Responsibilities

| Responsibility | Implementation |
|---|---|
| OAuth2 login | `SecurityConfig` enables OAuth2 login for registration `mga-react` |
| PKCE | Authorization request resolver applies PKCE customization |
| Session persistence | `RedisConfig` enables Redis-backed WebFlux sessions with 30 minute inactivity timeout |
| Token relay | Route-level `TokenRelay` filter forwards OAuth2 access token to downstream services |
| CORS | `SecurityConfig` registers allowed origins from `app.cors-origins` |
| Route dispatch | `application.yml` maps gateway paths to `lb://` Eureka service names or auth-server URL |
| Health checks | Actuator exposes health endpoint |
| BFF endpoints | `BFFController` exposes login, auth status and user endpoints |
| User detail proxy | `UserDetailsProxyController` proxies user details call to the authorization server |
| SSO diagnostics | `SsoDiagnosticFilter` logs session/cookie/auth details for user details proxy requests |

## Security Model

The gateway follows a Backend-for-Frontend style login pattern. Tokens are managed server-side by the gateway. The browser uses the gateway session cookie and does not need to directly handle the access token.

| Path | Access |
|---|---|
| `/bff/auth-status` | Public |
| `/bff/logout` | Public |
| `/bff/login` | Public |
| `/bff/authorize/**` | Public |
| `/bff/callback` | Public |
| `/actuator/**` | Public |
| `/api/public/**` | Public |
| `OPTIONS /**` | Public |
| All other paths | Authenticated |

## BFF Endpoints

| Method | Endpoint | Purpose | Response Behavior |
|---|---|---|---|
| GET | `/bff/login` | Starts OAuth2 login | Redirects to `/oauth2/authorization/mga-react` |
| GET | `/bff/login?redirect=<url>` | Starts OAuth2 login and stores post-login redirect | Redirects to OAuth2 authorization endpoint |
| GET | `/bff/auth-status` | Checks whether the current session is authenticated | Returns `{ authenticated: true/false }` |
| GET | `/bff/user` | Returns current authenticated user information | Returns 401 when unauthenticated |
| GET/POST | `/bff/logout` | Logs out the session | Redirects to authorization server `/logout` |
| POST | `/authorization-server/getUserDetails` | Proxies authenticated user detail request to authorization server | Returns auth-server response, 401 or 502 |

## OAuth2 Flow

```mermaid
sequenceDiagram
    participant UI as React App
    participant GW as API Gateway
    participant REDIS as Redis
    participant AUTH as Authorization Server
    participant SVC as Backend Service

    UI ->> GW: GET /bff/login?redirect=...
    GW ->> REDIS: Store optional postLoginRedirect in session
    GW -->> UI: 302 /oauth2/authorization/mga-react
    UI ->> AUTH: Browser follows authorization redirect
    AUTH -->> GW: Authorization callback with code
    GW ->> AUTH: Exchange code for tokens using PKCE
    AUTH -->> GW: Access token / ID token
    GW ->> REDIS: Save authenticated security context/session
    GW -->> UI: Redirect to requested page or client dashboard
    UI ->> GW: Call protected API with session cookie
    GW ->> SVC: Forward request with TokenRelay
```

## Configuration Summary

| Property | Current Pattern | Notes |
|---|---|---|
| `server.port` | `8080` | Gateway port |
| `app.auth-server-url` | `http://192.200.15.224:9000` | Authorization server base URL |
| `app.client-url` | `http://192.200.15.224:5173` | Default frontend redirect base |
| `app.cors-origins` | Comma-separated frontend origins | Used by `SecurityConfig` |
| `spring.data.redis.host` | `localhost` | Redis host for gateway sessions |
| `spring.data.redis.port` | `6379` | Redis port |
| `spring.session.timeout` | `30m` | Session timeout setting |
| `spring.session.redis.namespace` | `spring:session` | Redis namespace |
| `eureka.client.service-url.defaultZone` | `http://192.200.15.224:8761/eureka/` | Eureka registry URL |
| `management.endpoints.web.exposure.include` | `health` | Only health is exposed |

## Active Route Matrix

| Domain | Gateway Path | Route ID | Target |
|---|---|---|---|
| Examination | `/academicStructure/**` | `academic-structure` | `lb://MGA-AcademicStructure` |
| Examination | `/adminGrievance/**` | `admin-grievance` | `lb://MGA-AdminGrievance` |
| Examination | `/batch/**` | `batch-processing` | `lb://MGA-BatchAndBulkDataProcessing` |
| Examination | `/plannedAssessmentV1/**` | `planned-assessment` | `lb://MGA-PlannedAssessmentV1` |
| Examination | `/assessmentAdmin/**` | `assessment-admin` | `lb://MGA-AssessmentAdmin` |
| Examination | `/subjectOfferingManagement/**` | `subject-offering` | `lb://MGA-SubjectOfferingManagement` |
| Platform/Auth | `/api/password/**` | `authorization-server-password` | `${app.auth-server-url}` |
| DMS | `/dms-service/**` | `dms-service-v1` | `lb://dms-service-v1` |
| DMS | `/dms/approval/**` | `dms-approval-service` | `lb://dms-approval-service` |
| DMS | `/dms/hcm-integrator/**` | `dms-hcm-integrator` | `lb://dms-hcm-integrator` |
| SCM | `/api/scm/**` | `unif-scm-service` | `lb://unif-scm-service` |
| HRMS | `/api/hrms/core/**` | `unif-hrms-core` | `lb://unif-hrms-core` |
| HRMS | `/api/hrms/**` | `unif-hrms-security` | `lb://unif-hrms-security` |

## Configured Routes Requiring Cleanup or Confirmation

| Gateway Path | Route ID | Target | Documentation Status |
|---|---|---|---|
| `/coreHR/**` | `core-hr` | `lb://unif-hcm-core-hr` | Obsolete; scheduled for removal |
| `/tenant/**` | `tenant-access-management` | `lb://tenant-access-management` | Obsolete; scheduled for removal |
| `/navbar/**` | `unif-hcm-navbar` | `lb://unif-hcm-navbar` | Obsolete; scheduled for removal |
| `/userManagement/**` | `mga-user-management` | `lb://MGA-UserManagement` | Configured in gateway but no matching service directory found during documentation review |
| `/documentation-service/**` | `unif-documentaion-service` | `lb://unif-documentaion-service` | Configured in gateway; not included in active employee-facing service catalog until confirmed |

## CORS Origins

The gateway allows configured frontend origins through `app.cors-origins`. Current configured ports include the landing page, MGA apps, HCM self service, DMS, HRMS and SCM frontend dev ports.

| Dev Port | Application |
|---:|---|
| `5173` | Landing Page UI |
| `4004` | MGA Admin Grievance |
| `5202` | MGA SRM Experience Admin |
| `5201` | MGA My Assessment Admin |
| `3000` | HCM Self Service UI |
| `6065` | DMS Application UI |
| `6066` | HRMS UI |
| `6067` | SCM UI |

## Operational Checks

| Check | Command/URL | Expected Result |
|---|---|---|
| Gateway health | `http://<gateway-host>:8080/actuator/health` | `UP` |
| Eureka registration | Eureka dashboard | `api-gateway` appears as registered service |
| Redis connectivity | Gateway logs / Redis service status | Gateway starts and persists `spring:session` entries |
| OAuth2 login | `http://<gateway-host>:8080/bff/login` | Redirects to authorization server login flow |
| Auth status | `http://<gateway-host>:8080/bff/auth-status` | JSON with authentication status |
| Downstream route | Call documented route through gateway | Request reaches registered target service |

## Common Issues

| Symptom | Likely Cause | What To Check |
|---|---|---|
| Browser gets redirected repeatedly to login | Session cookie not being persisted, Redis issue, wrong CORS credentials setting | Redis status, session cookie, frontend origin in `app.cors-origins` |
| API call returns 401 | No authenticated gateway session or API-style request without login | `/bff/auth-status`, session cookie, gateway security logs |
| API call returns 404 from gateway | Missing/incorrect route predicate or wrong frontend API path | Gateway route matrix and frontend base path |
| API call returns 503 | Target service is not registered in Eureka | Eureka dashboard and target service `spring.application.name` |
| Downstream service returns 401 | Token relay/JWT issuer mismatch | Route `TokenRelay`, authorization server JWK endpoint and service resource-server config |
| CORS failure in browser | Frontend origin missing from `app.cors-origins` | Exact scheme/host/port of frontend app |
| `/authorization-server/getUserDetails` returns 502 | Authorization server unavailable or proxy timeout | Auth server health and gateway logs from `UserDetailsProxyController` |

## Documentation Notes

Gateway route documentation should be updated whenever `Java/api-gateway/src/main/resources/application.yml` changes. Obsolete routes should be removed from the gateway configuration once the corresponding services are retired.
