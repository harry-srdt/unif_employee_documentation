# Supply Chain Management Developer Guide

The SCM Developer Guide explains how the Supply Chain Management application is structured, secured, configured, extended and verified. It is intended for engineers working on the React frontend, Java backend, MySQL persistence, platform integration or technical documentation.

Use this guide together with the source code. The current implementation is the primary evidence for runtime behavior; functional design, migration scripts and published documentation provide the surrounding business and deployment context.

<div class="manual-hero">
  <div>
    <p class="manual-kicker">SCM Engineering</p>
    <h2>Follow a change from browser interaction to permission check, transaction and audit evidence</h2>
    <p>The developer guide connects the React UI, API Gateway, OAuth2 security, Spring Boot service, MyBatis persistence and SCM database so that changes remain consistent across every layer.</p>
  </div>
  <div class="manual-hero-panel">
    <span>Frontend</span>
    <strong>React + TypeScript</strong>
    <span>Backend</span>
    <strong>Java 21 + Spring Boot</strong>
    <span>Persistence</span>
    <strong>MyBatis + MySQL 8</strong>
  </div>
</div>

## Guide Purpose

This guide should help a developer answer five questions before changing SCM:

1. **Where does the behavior belong?**
2. **Which permission and data scope protect it?**
3. **Which API, service, mapper and tables participate?**
4. **Which frontend route, page and client consume it?**
5. **How will the change be verified and documented?**

It does not replace the [SCM User Manual](../user-manual/index.md). The user manual explains how authorised users complete business work; the developer guide explains how that behavior is implemented and controlled.

## Choose Your Path

<div class="api-domain-grid" markdown>

<div class="api-domain-card" markdown>

### :material-sitemap-outline: Understand The System

Review runtime components, request flow, service boundaries, database groups and platform integrations.

[Architecture](architecture.md)

</div>

<div class="api-domain-card api-domain-card--accent" markdown>

### :material-api: Find An Endpoint

Browse APIs by Security, Foundation, Master Data, Purchasing, Receiving, Inventory, Asset Management, Payables and Approvals.

[Open API Reference](transaction-apis.md)

</div>

<div class="api-domain-card" markdown>

### :material-shield-key-outline: Configure Access

Understand active roles, permissions, menus, routes, approval authority and data scope.

[Roles And Permissions](roles-and-permissions.md)

</div>

<div class="api-domain-card" markdown>

### :material-react: Work On The Frontend

Review React routes, protected navigation, API clients, server state, forms and security context.

[Frontend Development](frontend.md)

</div>

<div class="api-domain-card" markdown>

### :material-language-java: Work On The Backend

Review controllers, DTOs, services, authorization, transactions, mappers, storage and errors.

[UNIF SCM Service](services/unif-scm-service.md)

</div>

<div class="api-domain-card" markdown>

### :material-tune-variant: Configure An Environment

Review gateway, discovery, JWT, datasource, file storage and frontend runtime settings.

[Configuration](configuration.md)

</div>

</div>

## First-Time Developer Path

Read the guide in this sequence when joining SCM development:

```mermaid
flowchart TB
  START[Read Developer Guide Overview]
  ARCH[Understand Runtime Architecture]
  ACCESS[Learn Roles, Permissions And Scope]
  AREA[Choose A Functional Domain]
  API[Review Its API Contract]
  CODE[Trace Frontend And Backend Implementation]
  CONFIG[Confirm Environment Configuration]
  VERIFY[Build, Test And Verify Access Boundaries]
  DOC[Update Documentation And Evidence]

  START --> ARCH
  ARCH --> ACCESS
  ACCESS --> AREA
  AREA --> API
  API --> CODE
  CODE --> CONFIG
  CONFIG --> VERIFY
  VERIFY --> DOC
```

!!! tip "Start with one vertical slice"
    For a first change, select one page and one API operation. Trace its route, permission, frontend client, controller, DTO, service, mapper and database impact before editing. This gives a more accurate understanding than reading packages independently.

## Verified Project Map

SCM is implemented in dedicated frontend and backend projects within the UNIF Employee workspace.

| Concern | Source Location | Primary Responsibility |
|---|---|---|
| SCM frontend | `React/z7_unif_scm_ui` | Browser UI, routing, page behavior, client-side validation and API consumption |
| SCM backend | `Java/UNIF_SCM_Service` | REST APIs, business rules, authorization, transactions and persistence |
| API Gateway | `Java/api-gateway` | `/api/scm/**` routing and token relay |
| Authorization Server | `Java/authorization-server` | Authentication, token issuance and platform authorities |
| SCM SQL | `Java/UNIF_SCM_Service/src/main/resources/sql` | Ordered schema, reference, permission and navigation changes |
| SCM documentation | `unif_employee_documentation/docs/applications/scm` | User and developer guidance |
| SCM functional design | `docs/scm/fdd` | Functional design and intended business behavior |

!!! warning "Keep SCM within its project boundary"
    Do not place SCM business code in HCM, MGA or DMS services. Platform projects should only be changed when the requirement genuinely affects shared authentication, gateway routing or another explicit integration contract.

## Runtime At A Glance

```mermaid
flowchart TB
  USER[Authenticated SCM User]
  UI[React: z7_unif_scm_ui]
  GW[API Gateway]
  DISCOVERY[Eureka Discovery]
  SERVICE[Spring Boot: unif-scm-service]
  AUTHZ[SCM Permission And Scope Checks]
  MAPPER[MyBatis Mappers]
  DB[(MySQL: SCM Schema)]
  AUTH[Authorization Server]
  FILES[Configured File Storage]

  USER --> UI
  UI -->|/api/scm/**| GW
  GW -->|TokenRelay| SERVICE
  GW -. service lookup .-> DISCOVERY
  DISCOVERY -. instance .-> SERVICE
  SERVICE <-->|JWT issuer and JWKS| AUTH
  SERVICE --> AUTHZ
  AUTHZ --> MAPPER
  MAPPER --> DB
  SERVICE --> FILES
```

The gateway route and SCM service identity are coupled:

| Property | Verified Value |
|---|---|
| Backend application name | `unif-scm-service` |
| Backend default port | `8097` |
| Gateway route | `/api/scm/**` |
| Gateway target | `lb://unif-scm-service` |
| Frontend API prefix | `/api/scm` |
| Discovery | Eureka |

See [SCM Architecture](architecture.md) for the complete request and security sequence.

## Technology Baseline

### Backend

| Area | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.x |
| Cloud integration | Spring Cloud and Eureka client |
| API layer | Spring Web |
| Validation | Jakarta Bean Validation / Spring Validation |
| Security | Spring Security OAuth2 Resource Server |
| Persistence | Spring JDBC and MyBatis |
| Database | MySQL 8 |
| Build | Maven |
| Caching | Spring Cache with Caffeine |

### Frontend

| Area | Technology |
|---|---|
| UI runtime | React 18 and TypeScript |
| Build | Vite |
| Routing | React Router |
| Server state | TanStack Query |
| HTTP client | Axios |
| Forms | React Hook Form |
| Validation | Zod |
| Styling | Tailwind CSS and shared SCM component styling |
| Icons | Lucide React |
| Charts | Recharts |

Versions evolve. Confirm exact versions in `pom.xml` and `package.json` before making dependency-sensitive changes.

## Source Organization

### Backend Packages

| Package | Use |
|---|---|
| `controller` | HTTP routes and response wrapping |
| `dto` | Validated requests and stable response contracts |
| `service` | Service interfaces |
| `service.impl` | Business rules, authorization, transactions and orchestration |
| `mapper` | MyBatis database operations |
| `model` | Internal domain and persistence models |
| `security` | Authenticated SCM user resolution |
| `config` | Security, MyBatis and application configuration |
| `exception` | Business and validation error handling |
| `integration` | Calls to platform or external services |
| `storage` | Attachment and file-storage abstraction |
| `common` | Shared API and paging wrappers |

### Frontend Directories

| Directory | Use |
|---|---|
| `src/pages` | Route-level pages and domain component folders |
| `src/components` | Shared application and domain components |
| `src/components/ui` | Reusable UI controls and patterns |
| `src/api/scm` | Typed SCM API clients |
| `src/security` | SCM user context, permission helpers and route protection |
| `src/routes` | Application route definitions |
| `src/navigation` | Dynamic navigation behavior |
| `src/hooks` | Shared hooks |
| `src/types` | Shared TypeScript contracts |
| `src/config` | Runtime application configuration |
| `src/utils` | Cross-cutting frontend utilities |

## Functional Domain Directory

| Domain | Typical Frontend Areas | Developer Reference |
|---|---|---|
| Security and access | Security, employee access, menu administration | [Security APIs](security-apis.md) |
| Foundation and setup | Reference data, business units, calendars, numbering, UOM and inventory setup | [Foundation APIs](foundation-apis.md) |
| Master data | Items, suppliers and supplier-item mapping | [Master Data APIs](master-data-apis.md) |
| Purchasing | Purchase requisitions and purchase orders | [PR APIs](purchase-requisition-apis.md), [PO APIs](purchase-order-apis.md) |
| Receiving | Goods receipts and posting | [Goods Receipt APIs](goods-receipt-note-apis.md) |
| Inventory | Requests, fulfillment, transfers, adjustments, physical counts, balances and ledger | [Inventory API directory](transaction-apis.md#inventory) |
| Asset Management | Registration, requests, custody, acknowledgements, maintenance and AMC | [Asset Management APIs](asset-management-apis.md) |
| Payables | Supplier invoices, balances, payment updates and statements | [Supplier Invoice APIs](supplier-invoice-apis.md) |
| Approvals | Workflow setup, registry and approval tasks | [Approval APIs](approval-apis.md) |

## Engineering Boundaries

### Business Logic

Keep business decisions in backend services. Controllers should translate HTTP input into DTOs and return the service result. Frontend checks improve usability but do not replace backend authorization or validation.

### Configurable Values

Statuses, types, reasons, modes and actions should use SCM reference/configuration data. Backend logic should use stable codes such as `reference_code`; the UI should show configured display values.

Do not introduce database `ENUM` columns for configurable business values.

### Auditability

Every transactional and master table must retain:

- `created_by`
- `created_at`
- `updated_by`
- `updated_at`
- `active_flag`

Status transitions, approvals, postings, custody changes and other controlled actions may also require dedicated history records.

### Transaction Integrity

Use transactional service boundaries where one business action changes multiple records. Examples include:

- document status and status history;
- header and line persistence;
- inventory balance and stock ledger posting;
- approval task and transaction state;
- asset assignment and custody history; and
- security assignment and impact updates.

## Security Is Part Of Every Change

SCM access is not decided by route visibility alone.

```mermaid
flowchart TB
  TOKEN[JWT Contains ROLE_SCM_USER]
  ACTIVE[Active SCM User]
  PERMISSION[Required SCM Permission]
  SCOPE[Required Data Scope]
  STATE[Valid Transaction State]
  AUTHORITY[Approval Authority When Applicable]
  ALLOW[Allow Operation]

  TOKEN --> ACTIVE
  ACTIVE --> PERMISSION
  PERMISSION --> SCOPE
  SCOPE --> STATE
  STATE --> AUTHORITY
  AUTHORITY --> ALLOW
```

For every new or changed operation, verify:

| Check | Engineering Question |
|---|---|
| Platform authority | Does the request require `ROLE_SCM_USER`? |
| SCM permission | Which exact permission protects view and command behavior? |
| Menu access | Which permission makes the navigation entry visible? |
| Route access | Can the protected frontend route be opened? |
| Data scope | Is the user restricted by business unit, warehouse or department? |
| Record ownership | Is visibility limited to creator, requester, assignee or custodian? |
| Approval authority | Is the user assigned and within the configured amount/scope? |
| State | Is the action valid for the current document status? |

Read [Roles And Permissions](roles-and-permissions.md) before adding a role, permission, menu entry or route guard.

## Standard Change Journey

```mermaid
flowchart TB
  REQUIREMENT[Confirm Functional Requirement]
  EVIDENCE[Inspect Existing UI, API, Service And SQL]
  CONTRACT[Define Permission, Scope And API Contract]
  BACKEND[Implement DTO, Service, Mapper And Transaction]
  FRONTEND[Implement Client, Query, Page And Controls]
  MIGRATION[Add Ordered SQL When Data Structure Or Access Changes]
  TEST[Run Focused Builds And Tests]
  ACCESS[Verify Positive And Negative Role Scenarios]
  DOCS[Update User And Developer Documentation]

  REQUIREMENT --> EVIDENCE
  EVIDENCE --> CONTRACT
  CONTRACT --> BACKEND
  BACKEND --> FRONTEND
  FRONTEND --> MIGRATION
  MIGRATION --> TEST
  TEST --> ACCESS
  ACCESS --> DOCS
```

The exact implementation order may vary, but permission, scope, transaction behavior and evidence must remain aligned across layers.

## API Documentation Standard

Each endpoint reference should keep these concerns together:

- purpose and business context;
- HTTP method and exact route;
- controller and service mapping;
- required permission and data scope;
- path, query, request body or multipart input;
- successful response contract and example;
- validation and business rejection conditions;
- transaction and database impact;
- frontend client and page usage;
- paging, filtering and limits;
- implementation evidence and baseline; and
- an exact request example for every request-bearing operation.

Do not infer an API contract only from a UI call. Verify controller signatures, DTO validation, service logic, mapper behavior and current frontend usage.

## Verification Expectations

Use verification proportional to the change.

| Change Type | Minimum Verification |
|---|---|
| Documentation only | Strict MkDocs build and rendered-page inspection |
| Frontend styling/component | TypeScript build, lint where applicable, focused interaction check and responsive inspection |
| Frontend API behavior | Build, request/response check, loading/error/empty states and permission scenario |
| Backend API | Compile/tests, validation cases, permission denial, scope denial and successful operation |
| Transaction/posting | Atomicity, duplicate protection, balance/ledger effects, history and rollback behavior |
| Security/navigation | Allowed role, denied role, menu visibility, route access and backend enforcement |
| SQL migration | Ordered execution, repeatability/idempotency where intended, verification queries and affected-role review |
| Cross-layer feature | Backend, frontend, database, security and documentation checks together |

!!! warning "A visible button is not authorization evidence"
    A hidden or disabled frontend control is a usability measure. The backend service must still reject callers who lack permission, scope, ownership or valid transaction state.

## Evidence And Precedence

When sources disagree, investigate rather than silently choosing the most convenient description.

| Evidence | Use |
|---|---|
| Current controller, DTO, service and mapper code | Active backend behavior |
| Current frontend routes, clients and page components | Active UI behavior |
| Ordered SQL scripts and current database verification | Schema, reference data, permission and menu state |
| Functional design documents | Intended business scope and terminology |
| Existing user/developer documentation | Published understanding that must be reconciled |
| Runtime request, logs and database evidence | Environment-specific behavior |

Record assumptions in `docs/scm/development-backlog/assumptions.md` when the requirement or evidence remains ambiguous.

## Documentation Responsibilities

A change is not complete when users, support teams or future developers cannot understand it.

Update:

- the relevant user-manual page when visible behavior changes;
- the relevant API reference when the request, response, permission or processing changes;
- architecture or configuration when runtime integration changes;
- roles and permissions when access behavior changes;
- SQL execution guidance when a migration is introduced; and
- the SCM documentation implementation tracker when documentation work is completed.

Never place real passwords, client secrets, private tokens or production credentials in Markdown, examples, screenshots or support templates.

## Related Pages

- [SCM Architecture](architecture.md)
- [SCM Roles And Permissions](roles-and-permissions.md)
- [SCM API Reference](transaction-apis.md)
- [SCM Frontend Guide](frontend.md)
- [UNIF SCM Service](services/unif-scm-service.md)
- [SCM Configuration](configuration.md)
- [SCM Overview](../overview.md)
- [SCM User Manual](../user-manual/index.md)
