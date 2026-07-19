# SCM Configuration

This page documents the configuration points that make the Supply Chain Management (SCM) frontend and backend run inside the UNIF Employee stack.

The values below are based on the current SCM codebase and are intentionally sanitized. Real database passwords, shared secrets and environment-specific private values must not be stored in documentation.

## Configuration Summary

| Area | Current Verified Value |
|---|---|
| Backend service | `UNIF_SCM_Service` |
| Spring application name | `unif-scm-service` |
| Backend port | `8097` |
| Frontend application | `z7_unif_scm_ui` |
| Gateway route | `/api/scm/**` |
| Gateway target | `lb://unif-scm-service` |
| Gateway filter | `TokenRelay` |
| SCM API prefix in frontend | `/api/scm` |
| Database schema | `unif_scm_pre` |
| Discovery | Eureka client with `prefer-ip-address: true` |
| Security | OAuth2 resource server with Authorization Server issuer/JWKS |

## Backend Service Configuration

The SCM backend is a Spring Boot service configured as `unif-scm-service`.

| Property | Purpose | Documentation Value |
|---|---|---|
| `server.port` | Local service port | `8097` |
| `spring.application.name` | Eureka and gateway service identity | `unif-scm-service` |
| `spring.profiles.active` | Active Spring profile | Environment-specific |
| `spring.datasource.url` | MySQL connection URL | Use a placeholder; current schema is `unif_scm_pre` |
| `spring.datasource.username` | Database user | Secret/environment value |
| `spring.datasource.password` | Database password | Secret/environment value |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | JWT issuer | Authorization Server URL for the environment |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | JWT verification keys | Authorization Server JWKS endpoint |
| `eureka.client.service-url.defaultZone` | Eureka server URL | Discovery Server URL for the environment |
| `eureka.instance.prefer-ip-address` | Eureka registration behavior | `true` |

Use this sanitized shape when documenting or preparing environment-specific config:

```yaml
server:
  port: 8097

spring:
  application:
    name: unif-scm-service
  profiles:
    active: <profile-name>
  datasource:
    url: jdbc:mysql://<db-host>:<db-port>/unif_scm_pre
    username: <scm-db-user>
    password: <scm-db-password>
    driver-class-name: com.mysql.cj.jdbc.Driver
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: <authorization-server-base-url>
          jwk-set-uri: <authorization-server-base-url>/oauth2/jwks

eureka:
  client:
    service-url:
      defaultZone: <discovery-server-url>/eureka/
  instance:
    prefer-ip-address: true
```

!!! warning "Do not document real credentials"
    Do not paste real values for `spring.datasource.password`, shared secrets, temporary passwords or any Authorization Server admin secret into the documentation portal, tickets, screenshots or API examples.

## Gateway Configuration

The API Gateway exposes SCM APIs through the common `/api/scm/**` route and resolves the backend through Eureka.

| Gateway Property | Value |
|---|---|
| Route ID | `unif-scm-service` |
| URI | `lb://unif-scm-service` |
| Predicate | `Path=/api/scm/**` |
| Filter | `TokenRelay` |

Expected route shape:

```yaml
- id: unif-scm-service
  uri: lb://unif-scm-service
  predicates:
    - Path=/api/scm/**
  filters:
    - TokenRelay=
```

Operational checks:

| Check | Expected Result |
|---|---|
| Gateway route exists | `/api/scm/**` is mapped to `lb://unif-scm-service` |
| Token relay enabled | Backend receives the authenticated JWT |
| Eureka has SCM instance | Gateway can resolve `unif-scm-service` |
| Health endpoint reachable | `/api/scm/health/**` responds without SCM role checks |

## Discovery Configuration

SCM registers with Eureka as `unif-scm-service`.

| Property | Expected Value |
|---|---|
| Application name | `unif-scm-service` |
| Eureka default zone | Environment-specific Discovery Server URL |
| Prefer IP address | `true` |

If gateway calls fail even though the SCM service is running, first confirm that the Eureka dashboard shows a healthy `UNIF-SCM-SERVICE` instance and that the instance address is reachable from the gateway host.

## Security Configuration

SCM is an OAuth2 resource server. The backend validates JWTs issued by the Authorization Server.

| Security Layer | Configuration / Rule |
|---|---|
| JWT issuer | `spring.security.oauth2.resourceserver.jwt.issuer-uri` |
| JWKS endpoint | `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` |
| Platform authority | `/api/scm/**` requires `ROLE_SCM_USER` |
| Public backend paths | `/actuator/**`, `/api/scm/health/**` |
| SCM application access | Active user status, roles, permissions and access scopes in SCM tables |

Troubleshooting checks:

| Symptom | Check |
|---|---|
| Gateway returns unauthorized/forbidden | Confirm user has a valid platform session and JWT |
| Backend rejects `/api/scm/**` | Confirm JWT contains `ROLE_SCM_USER` |
| User enters app but menu is empty | Confirm active SCM user, role assignments and menu-permission mappings |
| Route opens menu but API fails | Confirm backend service method permission and data-scope requirements |

## Database Configuration

SCM uses MySQL with Spring JDBC and MyBatis. The current verified schema name is `unif_scm_pre`.

| Configuration | Purpose |
|---|---|
| Datasource URL | Connects SCM service to the MySQL schema |
| Hikari pool settings | Controls connection pool size and timeout |
| MyBatis camel-case mapping | Maps underscore column names to Java camel-case fields |
| Type aliases package | Maps MyBatis aliases to SCM model package |

Sanitized datasource example:

```yaml
spring:
  datasource:
    url: jdbc:mysql://<db-host>:<db-port>/unif_scm_pre
    username: <scm-db-user>
    password: <scm-db-password>
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000

mybatis:
  configuration:
    map-underscore-to-camel-case: true
  type-aliases-package: in.co.srdt.unif.scm.model
```

Database validation checks:

| Check | Expected Result |
|---|---|
| Schema exists | `unif_scm_pre` is present in MySQL |
| Security tables exist | `scm_user_security_status`, `scm_role`, `scm_permission`, `scm_user_role`, `scm_role_permission` are present |
| Active roles configured | Active roles exist for functional access |
| Menu mappings configured | Active `scm_menu_item` and `scm_menu_permission` rows exist |
| Application can connect | SCM service starts without datasource or pool errors |

## File Storage Configuration

SCM supports file storage for attachments and uploaded SCM files.

| Property | Purpose | Notes |
|---|---|---|
| `scm.storage.provider` | Storage backend | Current value is local storage |
| `scm.storage.local-root-path` | Filesystem root for uploaded files | Environment-specific path |
| `scm.storage.max-file-size-bytes` | Upload size limit | Current verified value is `5242880` bytes, approximately 5 MB |

Sanitized example:

```yaml
scm:
  storage:
    provider: local
    local-root-path: <scm-upload-root>
    max-file-size-bytes: 5242880
```

Operational checks:

| Check | Expected Result |
|---|---|
| Directory exists | Upload root path exists on the backend host |
| Backend can write | Service OS user has write permission |
| Backend can read | Attachment download APIs can read stored object keys |
| Cleanup behavior understood | Deleted/deactivated attachments should match service behavior before manual cleanup |

## Authorization Server Integration

SCM uses the Authorization Server for JWT validation and, in SCM security onboarding flows, optional login-user enablement.

| Property | Purpose |
|---|---|
| `scm.identity.authorization-server-base-url` | Base URL used by SCM identity integration |
| `scm.identity.auth-admin-shared-secret` | Shared secret for admin integration; must be kept outside docs |

Sanitized example:

```yaml
scm:
  identity:
    authorization-server-base-url: ${AUTHORIZATION_SERVER_BASE_URL:<authorization-server-base-url>}
    auth-admin-shared-secret: ${AUTH_ADMIN_SHARED_SECRET:<secret-value>}
```

## Frontend Configuration

The SCM frontend reads environment variables through Vite and builds `appConfig` from `src/config/appConfig.ts`.

| Variable / Config | Purpose | Default / Current Behavior |
|---|---|---|
| `VITE_GATEWAY_BASE` | Gateway base URL | Used as primary backend gateway URL |
| `VITE_API_BASE` | API base URL | Defaults to `VITE_GATEWAY_BASE` |
| `VITE_HOME_URL` | Browser/client base URL | Defaults to `window.location.origin` |
| `VITE_OAUTH2_REGISTRATION_ID` | OAuth client registration ID | Defaults to `mga-react` |
| `oauthRedirectPath` | OAuth callback path | `/login/oauth2/code/<registration-id>` |
| `scmApiPrefix` | SCM API prefix | `/api/scm` |
| `authUserDetailsPath` | Auth user details path | `/authorization-server/getUserDetails` |
| `VITE_SCM_MENU_LAYOUT` | SCM menu layout option | Current discovered value: `TOP_RIBBON` |

Frontend request flow:

```ts
const gatewayBaseUrl = import.meta.env.VITE_GATEWAY_BASE;
const apiBaseUrl = import.meta.env.VITE_API_BASE || gatewayBaseUrl;
const scmApiPrefix = "/api/scm";
```

Frontend validation checks:

| Check | Expected Result |
|---|---|
| Gateway base URL points to API Gateway | SCM API calls go through the gateway, not directly to the backend service |
| OAuth redirect URL is registered | Authorization Server accepts `/login/oauth2/code/<registration-id>` |
| SCM API prefix is `/api/scm` | Frontend API client paths match gateway route |
| Menu layout variable is intentional | UI layout matches the configured SCM navigation mode |

## Startup Checklist

Use this checklist when validating SCM in a new environment.

| Step | Validation |
|---|---|
| 1 | Authorization Server is running and JWKS endpoint is reachable from SCM backend |
| 2 | Discovery Server is running and reachable from API Gateway and SCM backend |
| 3 | SCM backend starts on port `8097` without datasource, JWT or Eureka errors |
| 4 | Eureka shows `unif-scm-service` as registered and healthy |
| 5 | API Gateway route `/api/scm/**` resolves to SCM backend |
| 6 | Frontend points to the correct gateway base URL |
| 7 | User JWT contains `ROLE_SCM_USER` |
| 8 | SCM user is active in `scm_user_security_status` |
| 9 | User has active SCM role and permission assignments |
| 10 | Active menu and route-access mappings exist for the assigned permissions |

## Common Configuration Problems

| Problem | Likely Cause | First Check |
|---|---|---|
| `/api/scm/**` returns 404 | Gateway route missing or wrong path | API Gateway route configuration |
| Gateway cannot reach SCM | Eureka registration missing/unhealthy | Discovery dashboard and SCM service logs |
| Backend returns 401/403 | Missing/invalid JWT or missing `ROLE_SCM_USER` | Token claims and resource-server logs |
| SCM UI loads but menu is empty | No active SCM user/role/menu access | `/api/scm/security/me` response and role-permission matrix |
| APIs fail after menu access | Backend permission or data-scope check fails | Service permission requirement and BU/warehouse/department access |
| Upload/download fails | Local storage path missing or not writable | `scm.storage.local-root-path` permissions |
| Service fails at startup | Datasource, JWKS or Eureka configuration issue | Startup logs around datasource/security/discovery |

## Evidence Sources

| Evidence | Source |
|---|---|
| Backend service identity, port, datasource schema, JWT, Eureka, storage and identity settings | `Java/UNIF_SCM_Service/src/main/resources/application.yml` |
| Gateway route and `TokenRelay` | `Java/api-gateway/src/main/resources/application.yml` |
| Frontend runtime config | `React/z7_unif_scm_ui/src/config/appConfig.ts` |
| Frontend environment discovery | `React/z7_unif_scm_ui/.env` |
| Security behavior | `UNIF_SCM_Service/src/main/java/in/co/srdt/unif/scm/config/SecurityConfig.java` |

## Related Pages

- [SCM Architecture](architecture.md)
- [SCM Roles and Permissions](roles-and-permissions.md)
- [SCM Security APIs](security-apis.md)
