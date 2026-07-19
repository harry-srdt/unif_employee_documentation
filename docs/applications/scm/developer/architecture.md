# SCM Architecture

Supply Chain Management (SCM) is a business module within the UNIF Employee platform. Its current runtime consists of one React frontend and one Spring Boot backend service, supported by the platform API Gateway, Authorization Server, Eureka discovery and a MySQL database.

This page describes the verified runtime architecture, trust boundaries, request processing, security decisions, persistence model, transaction boundaries and operational failure points. It is intended to help developers understand the effect of a change across the complete SCM stack.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">SCM Runtime Architecture</p>
    <h2>A permission-aware transactional application behind the UNIF platform gateway</h2>
    <p>The browser works through a gateway-managed authenticated session. The gateway relays a JWT to SCM, and the backend combines platform authority, SCM permissions, data scope and transaction state before reading or changing business data.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Gateway route</span>
    <strong>/api/scm/**</strong>
    <span>Service identity</span>
    <strong>unif-scm-service</strong>
    <span>Persistence</span>
    <strong>MySQL + MyBatis</strong>
  </div>
</div>

## Architecture Summary

<div class="api-domain-grid" markdown>

<div class="api-domain-card" markdown>

### :material-react: Browser Application

React renders protected routes, dynamic navigation, role-sensitive controls and server state. It calls the platform gateway rather than locating SCM directly.

[Frontend Guide](frontend.md)

</div>

<div class="api-domain-card api-domain-card--accent" markdown>

### :material-shield-key-outline: Layered Security

Gateway authentication and `ROLE_SCM_USER` establish platform access. SCM permissions, scope, ownership, approval authority and state decide business access.

[Roles And Permissions](roles-and-permissions.md)

</div>

<div class="api-domain-card" markdown>

### :material-language-java: Transaction Service

The Spring Boot service owns business validation, workflow transitions, approval integration, stock posting, asset custody and supplier-invoice processing.

[Backend Service](services/unif-scm-service.md)

</div>

<div class="api-domain-card" markdown>

### :material-database-outline: SCM System Of Record

MySQL stores security assignments, navigation, configuration, master data, transactions, histories and inventory ledgers through MyBatis mappers.

[API Reference](transaction-apis.md)

</div>

</div>

## Architectural Scope

The current SCM architecture includes:

- browser UI and client-side state;
- gateway-managed OAuth2 login and token relay;
- JWT resource-server validation;
- SCM user, role, permission and scope evaluation;
- synchronous REST APIs;
- service-layer transactions;
- MyBatis persistence in the SCM schema;
- configurable local attachment storage; and
- platform discovery and health monitoring.

The current implementation does **not** split purchasing, inventory, assets or payables into separate microservices. They are functional modules inside `UNIF_SCM_Service` and share one SCM database transaction boundary.

!!! info "Current integration style"
    The verified SCM request path is synchronous HTTP plus database transactions. No SCM event broker or distributed transaction coordinator is present in the current implementation.

## Architecture Principles

| Principle | Application In SCM |
|---|---|
| Dedicated module boundary | SCM business code remains in `React/z7_unif_scm_ui` and `Java/UNIF_SCM_Service` |
| Gateway-first access | Browser API calls use the common gateway and `/api/scm/**` route |
| Backend authority | UI visibility improves usability; backend services make the final business-access decision |
| Configurable business codes | Statuses, types, reasons and actions use reference/configuration data rather than database ENUMs |
| Service-owned transactions | Multi-record lifecycle, posting and assignment changes are coordinated by service methods |
| Auditable persistence | Master and transaction data retain audit columns; controlled lifecycles retain history where required |
| Explicit scope | Business unit, warehouse, department, ownership and approval authority narrow broad permissions |
| Evidence-led changes | Runtime code, SQL, configuration and verified behavior must agree with the documentation |

## Runtime Component Catalog

| Component | Runtime Identity | Responsibility | Primary Evidence |
|---|---|---|---|
| SCM frontend | `React/z7_unif_scm_ui` | Routes, pages, forms, lookups, navigation, permission-aware controls and API consumption | `src/**` |
| API Gateway | Platform gateway | OAuth2 client/session boundary, route matching and token relay | `Java/api-gateway` |
| Discovery Server | Eureka | Registers and resolves the SCM backend instance | Eureka configuration/runtime |
| SCM backend | `unif-scm-service` | APIs, authorization, business rules, workflow, transactions and persistence | `Java/UNIF_SCM_Service` |
| Authorization Server | Platform identity service | User authentication, authorization code flow, JWT issue and JWKS publication | `Java/authorization-server` |
| SCM database | Environment-specific MySQL schema | Security, navigation, foundation, masters, transactions, history and ledgers | SCM SQL and mapper queries |
| File storage | Configured provider, currently local filesystem | Stores uploaded item images and transaction attachments | `storage/**` and `scm.storage.*` |

## Deployment Topology

```mermaid
flowchart TB
  subgraph Browser[User Device]
    USER[SCM User]
    UI[React SPA: z7_unif_scm_ui]
    USER --> UI
  end

  subgraph Platform[UNIF Platform Services]
    GW[API Gateway and OAuth2 Client]
    AUTH[Authorization Server]
    EUREKA[Eureka Discovery]
  end

  subgraph SCMRuntime[SCM Runtime]
    SERVICE[UNIF_SCM_Service]
    SECURITY[SCM Authorization Services]
    MAPPERS[MyBatis Mappers]
    STORAGE[Configured File Storage]
    SERVICE --> SECURITY
    SECURITY --> MAPPERS
    SERVICE --> STORAGE
  end

  subgraph Data[SCM Data Tier]
    DB[(MySQL SCM Schema)]
  end

  UI -->|Browser session and /api/scm/**| GW
  GW -->|OAuth2 login| AUTH
  GW -->|TokenRelay JWT| SERVICE
  GW -. resolve lb://unif-scm-service .-> EUREKA
  EUREKA -. registered instance .-> SERVICE
  SERVICE -. issuer and JWKS configuration .-> AUTH
  MAPPERS --> DB
```

### Trust Boundaries

| Boundary | What Crosses It | Control |
|---|---|---|
| Browser to gateway | Session cookie, UI requests and OAuth2 redirects | Gateway OAuth2 client/session security and CORS policy |
| Gateway to SCM | Relayed bearer JWT and `/api/scm/**` request | Route predicate, `TokenRelay` and resource-server validation |
| SCM security to business logic | Authenticated principal and effective SCM access | Active-user, permission and data-scope checks |
| Service to database | Parameterised mapper reads and writes | MyBatis, datasource credentials and Spring transactions |
| Service to file storage | Validated object key and file stream | Size/type checks, sanitised names and root-path containment |

!!! warning "Do not bypass the gateway in browser configuration"
    The frontend should use the environment's gateway base URL. Pointing browser clients directly to port `8097` bypasses the gateway session and token-relay design and creates different CORS and authentication behavior.

## Runtime Identity And Configuration

| Property | Current Contract |
|---|---|
| Spring application name | `unif-scm-service` |
| Backend default port | `8097` |
| Gateway route ID | `unif-scm-service` |
| Gateway predicate | `Path=/api/scm/**` |
| Gateway target | `lb://unif-scm-service` |
| Gateway filter | `TokenRelay` |
| Frontend SCM API prefix | `/api/scm` |
| Discovery behavior | Eureka client with `prefer-ip-address: true` |
| Persistence | Spring JDBC and MyBatis |
| Health exposure | Spring Boot Actuator `health` and `info` |

Environment hostnames, database schema names, credentials, issuer URLs and storage paths vary by deployment. The architecture depends on their relationship, not on one machine's literal values.

!!! danger "Never publish environment secrets"
    Configuration files may contain database credentials or shared secrets. Architecture documentation, screenshots, tickets and examples must use placeholders and must never reproduce secret values.

## Browser Bootstrap

The React application initializes common infrastructure before protected pages render.

```mermaid
flowchart TB
  LOAD[Browser Loads React SPA]
  QUERY[Create TanStack Query Client]
  SECURITY[Mount ScmSecurityProvider]
  PROFILE[GET /api/scm/security/me]
  ROUTES[GET /api/scm/navigation/route-access]
  MENU[GET /api/scm/navigation/menu]
  PREF[GET /api/scm/user-preferences]
  GUARD[ProtectedRoute Evaluates Current Path]
  PAGE[Render Authorised Page]
  DENY[Render Access Denied]

  LOAD --> QUERY
  QUERY --> SECURITY
  SECURITY --> PROFILE
  PROFILE --> ROUTES
  PROFILE --> MENU
  PROFILE --> PREF
  ROUTES --> GUARD
  GUARD -->|Allowed| PAGE
  GUARD -->|Not allowed or profile unavailable| DENY
```

### Shared Frontend Runtime Behavior

| Concern | Current Behavior |
|---|---|
| API base | `appConfig.apiBaseUrl`, normally the API Gateway |
| Credentials | Axios uses `withCredentials: true` |
| Request timeout | Shared Axios client uses 50 seconds |
| Unauthenticated response | `401` redirects the browser to the gateway OAuth2 authorization endpoint |
| Other API error | Shared response interceptor displays a toast and rejects the request |
| Query retry | Queries retry once by default |
| Mutation retry | Mutations do not retry automatically |
| Window focus | Queries do not refetch merely because the window regains focus |
| Security profile cache | Current SCM profile is treated as fresh for five minutes |
| Route-access cache | Effective route access is treated as fresh for five minutes |
| Dynamic menu cache | Navigation menu is treated as fresh for five minutes |

Security or menu administration changes should invalidate the relevant frontend query or require a deliberate refresh/refetch so the user does not continue with stale effective access.

## Authentication And Token Flow

The browser-facing gateway and the SCM resource server have different security responsibilities.

```mermaid
sequenceDiagram
  actor User
  participant UI as SCM React SPA
  participant GW as API Gateway
  participant AS as Authorization Server
  participant SCM as SCM Resource Server
  participant DB as SCM Database

  User->>UI: Open protected SCM route
  UI->>GW: GET /api/scm/security/me with session cookie
  alt Gateway session missing or expired
    GW-->>UI: 401 Unauthorized
    UI->>GW: Redirect to /oauth2/authorization/{registrationId}
    GW->>AS: OAuth2 authorization-code flow
    AS-->>GW: Authenticated user and tokens
  end
  GW->>SCM: Relay bearer JWT with API request
  SCM->>SCM: Validate signature, issuer and claims
  SCM->>DB: Resolve active SCM profile and effective access
  DB-->>SCM: User, roles, permissions and scopes
  SCM-->>GW: ApiResponse
  GW-->>UI: API response
```

The backend uses Authorization Server issuer and JWKS settings to validate JWTs. Signature validation occurs in the Spring Security resource-server layer; it is not a business-service call to the Authorization Server on every API operation.

### JWT Interpretation

`SecurityConfig` builds authorities from the following claims:

- `authorities`;
- `roles`;
- `scope`; and
- `scp`.

An authority beginning with `SCM_` is prefixed with `ROLE_` when needed. The authenticated principal name is resolved in this order:

1. `preferred_username`;
2. `username`; and
3. JWT subject.

The principal name then links the platform identity to the active SCM user record.

## Layered Authorization

SCM authorization is a chain, not a single role check.

```mermaid
flowchart TB
  REQUEST[Request Reaches SCM]
  JWT[Valid JWT]
  PLATFORM[Has ROLE_SCM_USER]
  USER[Active SCM User Record]
  PERMISSION[Required SCM Permission]
  SCOPE[BU, Warehouse Or Department Scope]
  CONTEXT[Ownership, Assignment Or Custody]
  STATE[Valid Transaction State]
  APPROVAL[Approval Assignment And Authority If Required]
  EXECUTE[Execute Business Operation]

  REQUEST --> JWT
  JWT --> PLATFORM
  PLATFORM --> USER
  USER --> PERMISSION
  PERMISSION --> SCOPE
  SCOPE --> CONTEXT
  CONTEXT --> STATE
  STATE --> APPROVAL
  APPROVAL --> EXECUTE
```

| Layer | Main Enforcement Point | Typical Failure |
|---|---|---|
| Authentication | Gateway and backend JWT resource server | `401 Unauthorized` |
| Platform authority | Backend `SecurityConfig` | `403 Forbidden` / insufficient authority |
| Active SCM profile | `ScmAuthorizationServiceImpl` | SCM user not active or configured |
| Functional permission | Service `requirePermission(...)` | `Missing SCM permission: ...` |
| Data scope | BU, warehouse and department checks | Missing scope access |
| Context | Domain service and mapper filters | Record hidden or operation rejected |
| Transaction state | Domain service | Invalid lifecycle action |
| Approval authority | Approval runtime/task services | User not assigned or outside authority |

### Menu And Route Access Are Presentation Controls

The frontend loads two related but distinct structures:

- `/api/scm/navigation/menu` supplies the dynamic navigation tree;
- `/api/scm/navigation/route-access` supplies allowed path patterns for `ProtectedRoute`.

These prevent confusing or inappropriate navigation, but they do not authorise API commands. Every sensitive backend operation must still check its permission and applicable scope.

## Frontend Architecture

```mermaid
flowchart TB
  ROUTER[React Router Route]
  GUARD[ProtectedRoute]
  PAGE[Route-Level Page]
  DOMAIN[Domain Components And Drawers]
  FORM[React Hook Form And Zod]
  QUERY[TanStack Query Or Mutation]
  CLIENT[Typed SCM API Client]
  AXIOS[Shared Axios Client]
  GATEWAY[API Gateway]

  ROUTER --> GUARD
  GUARD --> PAGE
  PAGE --> DOMAIN
  DOMAIN --> FORM
  DOMAIN --> QUERY
  FORM --> QUERY
  QUERY --> CLIENT
  CLIENT --> AXIOS
  AXIOS --> GATEWAY
```

| Layer | Responsibility |
|---|---|
| `src/routes` | Maps browser paths to pages and applies `ProtectedRoute` |
| `src/pages` | Coordinates page state, queries, filters, drawers and domain workflows |
| Domain page folders | Keep large pages maintainable through focused controls, tables, drawers and models |
| `src/components` | Shared application and domain UI |
| `src/components/ui` | Reusable controls such as lookups, inputs, pagination and feedback states |
| `src/api/scm` | SCM endpoint clients and response unwrapping |
| `src/security` | Current SCM profile, permission helpers and route checks |
| TanStack Query | Server-state loading, caching, invalidation and mutation orchestration |
| React Hook Form/Zod | Form state and client-side validation |

Client-side validation should give immediate feedback, but DTO validation and backend business rules remain authoritative.

## Backend Request Architecture

```mermaid
flowchart TB
  HTTP[HTTP Request]
  FILTER[Spring Security Filter Chain]
  CONTROLLER[REST Controller]
  DTO[Validated Request DTO]
  SERVICE[Domain Service Implementation]
  AUTHZ[ScmAuthorizationService]
  WORKFLOW[Business And Workflow Rules]
  MAPPER[MyBatis Mapper]
  DATABASE[(SCM Database)]
  RESPONSE[ApiResponse]
  ERROR[GlobalExceptionHandler]

  HTTP --> FILTER
  FILTER --> CONTROLLER
  CONTROLLER --> DTO
  DTO --> SERVICE
  SERVICE --> AUTHZ
  AUTHZ --> WORKFLOW
  WORKFLOW --> MAPPER
  MAPPER --> DATABASE
  DATABASE --> RESPONSE
  DTO -. validation failure .-> ERROR
  AUTHZ -. access failure .-> ERROR
  WORKFLOW -. business failure .-> ERROR
  ERROR --> RESPONSE
```

### Backend Layer Responsibilities

| Layer | Responsibility | Should Not Own |
|---|---|---|
| Controller | Route, HTTP input, DTO binding and response wrapping | Core business decisions |
| DTO | Stable request/response contract and structural validation | Database queries |
| Service interface | Domain operation contract | HTTP behavior |
| Service implementation | Permission, scope, state, calculations, orchestration and transaction boundary | UI presentation |
| Mapper | Focused SQL reads and writes | Workflow decisions |
| Model | Internal domain/persistence representation | Browser-specific formatting |
| Exception handler | Consistent error response mapping | Silent recovery from failed business actions |

The backend exposes one service boundary for all SCM modules. Internal service and mapper separation keeps functional ownership clear without introducing network calls between purchasing, receiving, inventory, assets, payables and approvals.

## Read And Command Patterns

### Read Path

1. Resolve the authenticated SCM user.
2. Verify the view permission.
3. apply business-unit, warehouse, department, ownership or task filters;
4. execute mapper query;
5. map the result to a response DTO, list or page; and
6. wrap it in `ApiResponse<T>`.

Read permission does not imply global visibility. A list may be filtered by effective scope even when the page itself is visible.

### Command Path

1. Bind and validate the request DTO.
2. verify the command permission;
3. verify data scope and record context;
4. lock or reload the current transaction state where required;
5. apply business validation and calculations;
6. write header, lines, history, approval or ledger records inside a transaction;
7. return the resulting command or view response; and
8. invalidate affected frontend queries after success.

Commands must not rely on a preceding UI read remaining current. The backend should revalidate the record and state at execution time.

## Transaction Boundaries

Spring `@Transactional` methods coordinate business actions that affect multiple SCM rows.

```mermaid
flowchart TB
  COMMAND[Validated Command]
  CHECK[Permission, Scope And State Checks]
  TX[Begin Database Transaction]
  HEADER[Update Document Or Master]
  LINES[Write Lines Or Child Data]
  HISTORY[Write Status Or Action History]
  EFFECT[Apply Stock, Custody Or Payment Effect]
  APPROVAL[Create Or Update Approval Runtime Data]
  COMMIT[Commit All Changes]
  ROLLBACK[Rollback On Failure]

  COMMAND --> CHECK
  CHECK --> TX
  TX --> HEADER
  HEADER --> LINES
  LINES --> HISTORY
  HISTORY --> EFFECT
  EFFECT --> APPROVAL
  APPROVAL -->|Success| COMMIT
  HEADER -. failure .-> ROLLBACK
  LINES -. failure .-> ROLLBACK
  HISTORY -. failure .-> ROLLBACK
  EFFECT -. failure .-> ROLLBACK
  APPROVAL -. failure .-> ROLLBACK
```

Typical atomic operations include:

- creating a document header and lines;
- submitting a transaction and creating approval runtime records;
- approving and applying the resulting stock movement;
- posting a goods receipt to stock balances and ledger;
- fulfilling a stock request and recording issue history;
- assigning or transferring an asset and recording custody history;
- updating invoice payment details and proof metadata; and
- changing security assignments and their audit state.

The Spring transaction covers database work in the SCM datasource. It does not create a distributed transaction with the gateway, Authorization Server or filesystem.

## Approval Architecture

Approval is a shared runtime capability inside the SCM backend.

```mermaid
flowchart TB
  DOC[Supported SCM Document]
  SUBMIT[Domain Service Submit]
  REGISTRY[Approval Transaction Registry]
  RULES[Active Approval Rules And Criteria]
  TASKS[Approval Runtime Tasks]
  APPROVER[My Approvals]
  ACTION[Approve, Pushback Or Reject]
  CALLBACK[Domain-Specific State Or Posting Effect]
  HISTORY[Approval And Status History]

  DOC --> SUBMIT
  SUBMIT --> REGISTRY
  REGISTRY --> RULES
  RULES --> TASKS
  TASKS --> APPROVER
  APPROVER --> ACTION
  ACTION --> CALLBACK
  CALLBACK --> HISTORY
```

The approval registry and rules determine how supported transactions enter approval. Approval tasks retain assignment and action history; domain services still own the final document-specific effect. For example, an approved stock transfer or adjustment can post inventory, while an approved purchase document advances its own purchasing lifecycle.

## Persistence Architecture

MyBatis mapper interfaces under `in.co.srdt.unif.scm.mapper` access the SCM schema. `MyBatisConfig` scans the mapper package, and underscore-to-camel-case mapping is enabled in application configuration.

### Data Groups

| Group | Representative Tables Or Concepts | Responsibility |
|---|---|---|
| SCM security | User status, roles, permissions, user-role and role-permission assignments | Effective application access |
| Data scope | User business-unit, warehouse and department access | Record visibility and command boundaries |
| Navigation | Menu items and menu-permission mappings | Dynamic menu and route-access derivation |
| Approval setup | Transaction registry, rules, criteria and authority | Approval configuration |
| Approval runtime | Tasks, actions and transaction approval state | Pending and historical approvals |
| Foundation | Reference data, business units, numbering, calendars, UOM and inventory structures | Configurable transaction prerequisites |
| Master data | Items, categories, suppliers and supplier-item mappings | Reusable business entities |
| Purchasing | Requisition and order headers, lines, attachments and histories | Demand and supplier commitment |
| Receiving/inventory | GRNs, stock balances, ledger, requests, transfers, adjustments and physical counts | Quantity and valuation movement |
| Assets | Register, requests, assignments, custody, maintenance, AMC and acknowledgements | Individually controlled fixed assets |
| Payables | Supplier invoices, adjustments, payments, attachments and histories | Operational payable tracking |

### Data Ownership Rules

- The database is the system of record for document state and business effects.
- Stable codes drive backend logic; display values are presentation data.
- Master and transaction tables include standard audit fields.
- Soft-active behavior uses `active_flag` where the domain requires retained history.
- Stock effects are represented in balances and ledger/history, not inferred only from document status.
- Attachment metadata belongs to the transaction database even when file bytes use external/local storage.

## File Storage Architecture

The `FileStorageService` abstraction separates domain services from the physical storage implementation. The current implementation is `LocalFileStorageService`.

| Control | Current Behavior |
|---|---|
| Storage root | Configured through `scm.storage.local-root-path` |
| Size limit | Configured through `scm.storage.max-file-size-bytes` |
| Image operation | `store(...)` accepts image MIME types only |
| General attachment operation | `storeAny(...)` accepts other file types within the size limit |
| File name | Original name is sanitised and prefixed with a UUID |
| Path safety | Normalised target must remain below the configured root |
| Download | Stored object is returned as a Spring `Resource` with file name and MIME type |

!!! warning "Local storage affects horizontal scaling"
    Files written to an instance-local path are not automatically available to another SCM instance. Before running multiple backend instances, use a shared mounted path or implement another `FileStorageService` provider, and plan backup/restore for both file bytes and their database metadata.

Database rollback cannot automatically undo a file already written to the filesystem. Attachment operations should therefore validate early and handle compensating deletion where a later database step fails.

## Functional Dependencies

```mermaid
flowchart TB
  FOUNDATION[Foundation And Reference Data]
  MASTER[Items, Suppliers And Mappings]
  PR[Purchase Requisition]
  PO[Purchase Order]
  GRN[Goods Receipt]
  STOCK[Stock Balance And Ledger]
  INVENTORY[Requests, Transfers, Adjustments And Counts]
  ASSET[Asset Register And Custody]
  INVOICE[Supplier Invoice And Payment Tracking]
  APPROVAL[Shared Approval Runtime]

  FOUNDATION --> MASTER
  MASTER --> PR
  PR --> PO
  PO --> GRN
  GRN --> STOCK
  STOCK --> INVENTORY
  STOCK --> ASSET
  PO --> INVOICE
  GRN --> INVOICE
  PR -. submit .-> APPROVAL
  PO -. submit .-> APPROVAL
  INVENTORY -. controlled actions .-> APPROVAL
  ASSET -. requests .-> APPROVAL
  INVOICE -. submit .-> APPROVAL
```

The diagram shows data and workflow dependencies, not separate services. A change to item identity, business-unit scope, approval registry or stock posting can affect several downstream modules inside the same backend.

## API Response And Error Architecture

Controllers return the common `ApiResponse<T>` shape:

```json
{
  "statusCode": 200,
  "status": "SUCCESS",
  "message": "Operation completed",
  "data": {}
}
```

`GlobalExceptionHandler` maps known failures consistently.

| Failure | Typical HTTP Result | Architecture Layer |
|---|---|---|
| Invalid/missing authenticated session | `401` | Gateway or resource-server authentication |
| Missing platform/SCM authority | `403` | Security filter or SCM authorization service |
| DTO/constraint validation | `400` with field details | Controller binding and validation |
| Business rule or state conflict | Status carried by `BusinessException` | Domain service |
| Missing file | `404` | Storage service |
| Unhandled failure | `500` with generic public message | Global exception handler |

The UI interceptor redirects on `401` and displays API failures as toasts. Pages should still render local loading, empty and error states where a toast alone does not provide enough recovery context.

## Failure Domains And First Diagnostics

| Symptom | Likely Boundary | First Evidence |
|---|---|---|
| SPA loads but every API redirects to login | Browser/gateway session | Gateway OAuth2 session and callback configuration |
| Gateway returns route/service error | Gateway/discovery | SCM route, Eureka registration and instance health |
| Backend rejects token | JWT resource server | Issuer, JWKS reachability, signature and token claims |
| UI says security profile unavailable | SCM user bootstrap | `/api/scm/security/me` response and active user mapping |
| Menu is missing | Navigation derivation | Active menu-permission mappings and effective permissions |
| Route opens but operation is forbidden | Backend authorization | Exact service permission and data-scope check |
| Validation toast appears | DTO or service validation | API response field errors and request payload |
| Posting fails without partial stock effect | Transaction rollback | Service logs and database state within the transaction |
| Upload fails | Storage boundary | File size/type, configured root and filesystem permissions |
| Download metadata exists but file is missing | Database/storage consistency | Attachment row and object-key path |
| Supplier balance or dashboard API returns `500` | Service/mapper/data contract | Backend stack trace, mapper SQL and source data |

Do not repeatedly submit a failed posting command until its transaction result is known. Verify document state, history, balances and ledger before retrying.

## Operational Characteristics

| Concern | Current Characteristic | Engineering Implication |
|---|---|---|
| Service discovery | Eureka registration | Gateway routing depends on healthy registration and reachable advertised address |
| API style | Synchronous REST | Browser waits for command completion; long operations need explicit timeout/loading behavior |
| Database pool | HikariCP | Pool size and database capacity affect concurrent request handling |
| Transactions | Single SCM datasource | Strong local atomicity; no distributed commit with filesystem/platform services |
| Attachments | Local provider by default | Shared storage is needed for multi-instance deployment |
| Frontend state | TanStack Query cache | Mutations must invalidate all affected query keys |
| Navigation/access cache | Five-minute frontend stale window | Administrative access changes may not appear instantly without invalidation/refetch |
| Health | Actuator health/info | Use health checks together with Eureka and gateway checks |

## Architectural Boundaries And Non-Goals

- SCM does not use frontend permission checks as its final security control.
- SCM does not place business status labels directly in Java or React when reference data should supply them.
- SCM does not use database ENUMs for configurable business codes.
- SCM does not currently provide a distributed transaction across platform services or file storage.
- SCM does not currently separate each functional area into its own deployable service.
- SCM asset scope does not include depreciation calculation, accounting valuation, revaluation, impairment or general-ledger posting.
- SCM payables provides operational invoice/payment tracking; it is not a complete treasury or general-ledger system.

## Architecture Change Checklist

Use this checklist when a change crosses more than one layer.

| Question | Evidence To Produce |
|---|---|
| Is a new route required? | React route and active menu/route-access mapping |
| Is a new API required? | Controller, DTO, service, mapper and endpoint documentation |
| Which permission protects it? | Backend check, role assignment and menu mapping |
| Which scope applies? | BU, warehouse, department, ownership or approval filtering |
| Is the action transactional? | `@Transactional` boundary and rollback verification |
| Does it change stock or custody? | Balance, ledger/history and duplicate-protection verification |
| Does it add a file? | Storage validation, metadata, deletion and recovery behavior |
| Does it change schema/configuration? | Ordered SQL, repeatability expectation and verification queries |
| Does it change a shared contract? | Impact review across dependent pages and services |
| Is cache invalidation required? | Affected TanStack Query keys and security/navigation refresh |
| Is documentation affected? | User guide, API reference, roles/configuration and tracker updates |

## Evidence Sources

| Architecture Concern | Source Evidence |
|---|---|
| Backend identity, datasource, JWT, Eureka, management and storage | `Java/UNIF_SCM_Service/src/main/resources/application.yml` |
| Backend dependencies and versions | `Java/UNIF_SCM_Service/pom.xml` |
| Gateway SCM route and token relay | `Java/api-gateway/src/main/resources/application.yml` |
| Resource-server rules and JWT claim conversion | `Java/UNIF_SCM_Service/src/main/java/in/co/srdt/unif/scm/config/SecurityConfig.java` |
| Current principal resolution | `security/CurrentUserProvider.java` |
| SCM permission and scope checks | `service/impl/ScmAuthorizationServiceImpl.java` |
| API response and error mapping | `common/ApiResponse.java`, `exception/GlobalExceptionHandler.java` |
| Mapper scanning | `config/MyBatisConfig.java` |
| Transaction boundaries | `service/impl/**` |
| File storage behavior | `storage/FileStorageService.java`, `storage/LocalFileStorageService.java` |
| Frontend bootstrap and query defaults | `React/z7_unif_scm_ui/src/main.tsx` |
| Frontend routes | `src/routes/routes.tsx` |
| API base and OAuth callback | `src/config/appConfig.ts`, `src/auth/OAuth2RedirectHandler.tsx` |
| Shared HTTP behavior | `src/api/apiClient.ts` |
| Current SCM profile and route protection | `src/security/ScmSecurityContext.tsx`, `src/security/ProtectedRoute.tsx` |
| Dynamic navigation | `src/api/scm/navigation.ts`, `src/components/layout/**` |
| Database evolution | `Java/UNIF_SCM_Service/src/main/resources/sql/**` |

## Related Pages

- [Developer Guide Overview](index.md)
- [SCM Roles And Permissions](roles-and-permissions.md)
- [SCM API Reference](transaction-apis.md)
- [SCM Frontend Guide](frontend.md)
- [UNIF SCM Service](services/unif-scm-service.md)
- [SCM Configuration](configuration.md)
- [Troubleshooting And FAQs](../user-manual/troubleshooting-faqs.md)
