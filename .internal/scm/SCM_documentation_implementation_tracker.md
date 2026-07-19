# SCM Documentation Implementation Tracker

This tracker is the working control document for documenting the Supply Chain Management (SCM) application. Follow it strictly before writing or changing SCM documentation pages.

## Scope

| Area | Value |
|---|---|
| Application | Supply Chain Management (SCM) |
| Backend service | `Java/UNIF_SCM_Service` |
| Frontend app | `React/z7_unif_scm_ui` |
| Documentation root | `docs/applications/scm/` |
| Primary concern | Role and permission documentation, API contracts, database impact and user workflows |

## Ground Rules

1. Do not document SCM behavior from assumption. Verify it from backend code, frontend code, configuration or database structure.
2. Do not expose real credentials or secrets in documentation. Use placeholders if configuration examples are required.
3. Every API must identify method, path, controller method, request body, response body, frontend usage, role/permission expectation and database impact.
4. Every role/permission statement must identify its evidence source: UI route/menu check, backend security check, database configuration table or code constant.
5. Every user workflow must map to frontend screen/page, API calls and backend service behavior.
6. Update this tracker whenever a documentation task is started, completed, blocked or deferred.
7. Role, permission and menu documentation must include only active/effective mappings. Retired roles, inactive permissions and deactivated menu bindings may be mentioned only in migration/history notes, not in active configuration tables.

## Documentation Deliverables

| Deliverable | Target File | Status | Notes |
|---|---|---|---|
| SCM overview | `docs/applications/scm/overview.md` | Completed | Replaced placeholder with code-backed business scope, functional areas, role families, workflows, security, navigation, architecture, integrations, scope boundaries and documentation map |
| SCM user manual overview | `docs/applications/scm/user-manual/index.md` | In progress | End-user landing page enhanced with role-based start points and key workflow entry |
| SCM getting started | `docs/applications/scm/user-manual/getting-started.md` | Completed | Expanded with verified workspace navigation, both menu layouts, list/pagination controls, drawers and modals, governed lookups, draft recovery, lifecycle actions, approvals, errors and access troubleshooting |
| SCM key workflows | `docs/applications/scm/user-manual/key-workflows.md` | Completed | Expanded into a cross-module hub with role handoffs, entry conditions, decisions, results and verification for procurement, stock demand, inventory control, assets and approvals |
| SCM developer guide | `docs/applications/scm/developer/index.md` | In progress | Task-oriented landing page and domain-based API Reference navigation implemented; remaining API pages are being migrated to the new endpoint layout |
| SCM architecture | `docs/applications/scm/developer/architecture.md` | Completed | Runtime components, request/security flow, frontend/backend/database boundaries and platform integrations documented |
| SCM frontend guide | `docs/applications/scm/developer/frontend.md` | Completed | Routes, pages, API clients, security context, protected routes, dynamic menu and role-based UI behavior documented |
| UNIF SCM Service guide | `docs/applications/scm/developer/services/unif-scm-service.md` | Completed | Backend stack, package structure, controller catalog, service layer, mapper layer, response/error conventions, security and storage documented |
| SCM API catalog | `docs/applications/scm/developer/transaction-apis.md` | In progress | API Reference grouped by Security, Foundation, Master Data, Purchasing, Receiving, Inventory, Asset Management, Payables and Approvals; Purchase Order, Purchase Requisition, Goods Receipt Note and Supplier Invoice use the endpoint-reference standard; the Inventory slice is verified; Asset Management is catalogued at controller/route-family level with detailed endpoint pages pending |
| SCM database guide | `docs/applications/scm/developer/database.md` | Not started | Tables, relationships and endpoint DB impact |
| SCM roles and permissions | `docs/applications/scm/developer/roles-and-permissions.md` | Completed | Reconciled through manual SQL `058`; documents layered security, current intended role families, asset duty separation, menu-route permissions, data scope and deployed-database verification |
| SCM configuration | `docs/applications/scm/developer/configuration.md` | Completed | Sanitized backend, gateway, discovery, security, database, storage and frontend configuration documented |
| SCM documentation change audit | `SCM_documentation_change_audit.md` | Completed | Internal audit file created to track GitHub-backed code changes and documentation impact |

## Phase 1: Source Inventory

| Task | Status | Evidence / Output |
|---|---|---|
| Locate backend service directory `Java/UNIF_SCM_Service` | Completed | `/home/jai/unif/unif_employee/Java/UNIF_SCM_Service` |
| Locate frontend app directory `React/z7_unif_scm_ui` | Completed | `/home/jai/unif/unif_employee/React/z7_unif_scm_ui` |
| Read backend `pom.xml` / build config | Completed | Spring Boot 3.5.10, Java 21, Spring Cloud 2025.0.0, MyBatis 3.0.5, resource-server security, Eureka client |
| Read backend `application.yml` / profile config without exposing secrets | Completed | Port 8097, active `dev`, datasource schema `unif_scm_pre`, JWT issuer/JWKS, Eureka, local file storage, secrets redacted |
| Identify Spring application name and port | Completed | `spring.application.name=unif-scm-service`, `server.port=8097` |
| Identify gateway route for SCM | Completed | API Gateway route `id: unif-scm-service`, `uri: lb://unif-scm-service`, `Path=/api/scm/**`, `TokenRelay` |
| Identify discovery registration behavior | Completed | Eureka client defaultZone configured; `prefer-ip-address: true` |
| Identify frontend package/build config | Completed | Vite, React 18, TypeScript, React Router 7, TanStack Query, Axios, React Hook Form, Zod, Tailwind |
| Identify frontend environment/config files | Completed | `.env`, `vite.config.*`, `tsconfig*.json`; gateway/API base URLs and `VITE_SCM_MENU_LAYOUT=TOP_RIBBON` |

## Phase 2: Backend Deep Dive

| Task | Status | Evidence / Output |
|---|---|---|
| Inventory all controller classes | Completed | `SCM_api_inventory_draft.md`: 30 controllers, 287 endpoints extracted |
| Inventory endpoint paths and HTTP methods | In progress | Draft inventory generated in `SCM_api_inventory_draft.md`; endpoint contracts still need verification |
| Map controller methods to request DTOs | In progress | Security DTOs extracted in `SCM_security_dto_inventory_draft.md`; remaining domains pending |
| Map controller methods to response DTOs | In progress | Security response DTOs extracted; remaining domains pending |
| Inventory service classes and business responsibilities | Not started |  |
| Inventory repository classes | Not started |  |
| Inventory entity classes and table mappings | Not started |  |
| Identify validation rules | Not started |  |
| Identify exception/error response behavior | Not started |  |
| Identify audit fields and created/updated user behavior | Not started |  |

## Phase 3: Frontend Deep Dive

| Task | Status | Evidence / Output |
|---|---|---|
| Inventory frontend routes | In progress | `src/routes/routes.tsx` identified; detailed route map pending |
| Inventory SCM pages/screens | In progress | `src/pages/**` inventory collected; page-to-route mapping pending |
| Inventory API client modules | In progress | `src/api/scm/**` modules identified; endpoint mapping pending |
| Map each frontend API call to backend endpoint | In progress | Security API client mapped in `SCM_security_api_contract_draft.md`; remaining modules pending |
| Identify forms and request payload shapes from UI | In progress | `SecurityAdminPage.tsx` zod schemas and forms reviewed for security API payloads |
| Identify response usage in tables, details pages and dropdowns | Not started |  |
| Identify route guards and role-based rendering | Completed | `ProtectedRoute`, `ScmSecurityContext` helpers and page-level permission checks verified |
| Identify menu/navigation permission behavior | Completed | Dynamic menu and `EXACT`/`PREFIX`/`PATTERN` route access verified against current routes and SQL `054`, `055`, `058` |

## Phase 4: Role and Permission Deep Dive

| Task | Status | Evidence / Output |
|---|---|---|
| Inventory role constants or permission constants in frontend | Completed | `ScmSecurityContext`, `ProtectedRoute` and permission-controlled page actions reviewed |
| Inventory role constants or permission checks in backend | Completed | `SecurityConfig`, authorization services, controllers, mapper and service-level permission enforcement reviewed |
| Identify permission configuration data model | In progress | Tables observed in mapper: `scm_user_security_status`, `scm_role`, `scm_permission`, `scm_role_permission`, `scm_user_role`, access tables |
| Map roles to menus/pages | Completed | Pre-migration active export reconciled with current frontend routes and manual SQL changes through `058`; deployment verification remains mandatory |
| Map roles/permissions to API access expectations | In progress | Backend service methods call `requirePermission(...)`; full method-to-permission matrix pending |
| Identify functional configuration screens for roles/permissions | In progress | Frontend `SecurityAdminPage`, `MenuAdministrationPage`; backend `/api/scm/security/**`, `/api/scm/navigation/admin/**` |
| Document role-permission matrix | Completed | Developer reference updated for intended post-`058` role, permission, menu and action model; includes live-state verification queries |
| Document evidence source for each permission statement | In progress | Evidence captured in `SCM_security_api_contract_draft.md`, `SCM_permission_check_inventory_draft.md`, SQL seed files |

## Phase 5: Database and DB Impact

| Task | Status | Evidence / Output |
|---|---|---|
| Identify SCM database/schema from config | Completed | Schema `unif_scm_pre`; credentials redacted and must not be documented |
| Connect/read schema metadata if needed and approved | Not started |  |
| Inventory tables used by SCM entities | Not started |  |
| Identify relationship/key tables | In progress | Security relation tables identified: `scm_user_role`, `scm_role_permission`, `scm_menu_permission`, BU/warehouse/department access tables |
| Identify reference/configuration tables | In progress | `scm_reference_type`, `scm_reference_value`, `scm_permission`, `scm_menu_item`, `scm_module_transaction` |
| Map each API to read tables | In progress | Security API database impact summarized in `SCM_security_api_contract_draft.md`; exact mapper-level table map pending |
| Map each API to write/update/delete tables | In progress | Security API database impact summarized in `SCM_security_api_contract_draft.md`; exact mapper-level table map pending |
| Identify status lifecycle columns | Not started |  |
| Identify role/permission tables | Completed | Active DB exports confirm security/menu tables; see `SCM_active_security_matrix_summary.md` |

## Phase 6: API Contract Documentation

For every API, complete this checklist.

| Required Field | Status Rule |
|---|---|
| API name/business purpose | Must be documented |
| HTTP method and gateway path | Must be documented |
| Backend controller and method | Must be documented |
| Request headers/auth expectation | Must be documented where visible |
| Path/query parameters | Must be documented |
| Request body | Must include JSON example or DTO field table |
| Response body | Must include JSON example or DTO field table |
| Role/permission expectation | Must link to role-permission evidence |
| Frontend screen/API client usage | Must be documented if used by UI |
| Database impact | Must list read/write tables |
| Validation and errors | Must be documented from code where available |

## Phase 7: Documentation Build-Out

| Task | Status | Evidence / Output |
|---|---|---|
| Update SCM nav entries in `mkdocs.yml` | Completed | SCM Developer Guide APIs grouped visibly by business domain under API Reference |
| Write SCM overview | Completed | `docs/applications/scm/overview.md` |
| Write SCM architecture page | Completed | `docs/applications/scm/developer/architecture.md` |
| Write SCM frontend page | Completed | `docs/applications/scm/developer/frontend.md` |
| Write UNIF SCM Service page | Completed | `docs/applications/scm/developer/services/unif-scm-service.md` |
| Write SCM roles and permissions page | Completed | `docs/applications/scm/developer/roles-and-permissions.md` |
| Write SCM API catalog | In progress | Security APIs, Foundation APIs, Master Data APIs, Purchase Requisition Transaction APIs, Purchase Order Transaction APIs, Goods Receipt Note Transaction APIs, Supplier Invoice Transaction APIs, Stock Request Transaction APIs, Stock Transfer Transaction APIs, Stock Adjustment Transaction APIs, Physical Count Transaction APIs, Stock On Hand APIs and Issue History APIs documented; remaining transaction/domain APIs pending |
| Write SCM database page | Not started |  |
| Write SCM configuration page | Completed | `docs/applications/scm/developer/configuration.md` |
| Write SCM user manual pages | In progress | Starter pages and existing purchasing/inventory/payables/approval workflows completed; Asset Management hub now covers all seven active menus, with detailed screen pages and screenshots pending |
| Run `mkdocs build --strict` | Completed | Passed using `.venv/bin/mkdocs build --strict`; existing INFO messages remain for legacy unnaved module pages and absolute source links |

## Discovery Notes

Use this area for short findings while exploring SCM. Move stable findings into documentation pages after verification.

| Date | Finding | Evidence |
|---|---|---|
| 2026-07-08 | SCM backend/frontend/gateway directories located. | `find /home/jai/unif/unif_employee -maxdepth 3` |
| 2026-07-08 | SCM backend runtime identified: `unif-scm-service`, port `8097`, gateway `/api/scm/**`, Eureka client, OAuth2 resource server. | `pom.xml`, sanitized `application.yml`, API Gateway `application.yml` |
| 2026-07-08 | SCM frontend runtime identified: Vite React TypeScript app with gateway/API base URLs and top ribbon layout flag. | `package.json`, sanitized `.env` |
| 2026-07-08 | SCM security has two layers: platform JWT authority `ROLE_SCM_USER` for `/api/scm/**`, then SCM-internal active user/role/permission/access checks. | `SecurityConfig`, `ScmAuthorizationServiceImpl`, `ScmSecurityMapper`, `ScmSecurityContext`, `ProtectedRoute` |
| 2026-07-08 | SCM menu visibility is database-driven through `scm_menu_item` and `scm_menu_permission`; frontend route guard checks `/api/scm/navigation/route-access`. | `031_scm_navigation_menu_manual.sql`, `037_scm_navigation_route_match_manual.sql`, `ProtectedRoute.tsx` |
| 2026-07-08 | Core security tables store SCM app access by authenticated `user_name`; SCM does not store passwords/user profiles. | `003_scm_security_manual.sql` |
| 2026-07-08 | Role separation scripts retire broad legacy roles such as `SCM_STORE_USER` and `SCM_PURCHASING_USER`; functional configuration must prefer newer narrow roles. | `039_scm_inventory_role_separation_manual.sql`, `040_scm_purchasing_role_separation_manual.sql` |
| 2026-07-08 | Corrected API inventory generated: 30 controllers and 287 endpoints. | `SCM_api_inventory_draft.md` |
| 2026-07-08 | Backend permission-check inventory generated: 299 permission checks across 26 service implementations. | `SCM_permission_check_inventory_draft.md` |
| 2026-07-08 | Corrected menu-permission matrix generated: 47 menu items and 81 direct permission links from base navigation seed. | `SCM_menu_permission_matrix_draft.md` |
| 2026-07-08 | First security API contract draft created with endpoint list, request/response bodies, permissions and DB impact summary. | `SCM_security_api_contract_draft.md` |
| 2026-07-08 | Documentation scope clarified: active/effective roles, permissions and menu mappings only. Inactive/retired mappings should be excluded from active configuration tables. | User instruction; tracker ground rule updated |
| 2026-07-08 | Live active SCM security state exported from `unif_scm_pre`: 25 active roles, 271 active role-permission links, 48 active menu items, 82 active menu-permission links. | `SCM_active_security_matrix_summary.md` |
| 2026-07-08 | Active-only role and menu matrices generated from live DB; these supersede seed-derived matrices for final documentation. | `SCM_active_role_permission_matrix.md`, `SCM_active_menu_permission_matrix.md` |
| 2026-07-08 | First real SCM developer page created for active roles, permissions, menu access and functional configuration. | `docs/applications/scm/developer/roles-and-permissions.md` |
| 2026-07-08 | Documentation build verified after adding SCM roles and permissions page. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | SCM Security APIs promoted from discovery draft into portal documentation with endpoint contracts, request/response DTOs, frontend usage and DB impact. | `docs/applications/scm/developer/security-apis.md` |
| 2026-07-08 | Documentation build verified after adding SCM Security APIs page. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | SCM Security APIs page refactored to endpoint-centric structure so each endpoint keeps permission, frontend usage, request, response and DB impact together. | `docs/applications/scm/developer/security-apis.md` |
| 2026-07-08 | SCM architecture page created from verified backend config, gateway route, frontend route/config files and active security discovery. | `docs/applications/scm/developer/architecture.md` |
| 2026-07-08 | Documentation build verified after adding SCM architecture page. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | SCM architecture request flow refactored to use a sequence diagram while retaining a component relationship flowchart. | `docs/applications/scm/developer/architecture.md` |
| 2026-07-08 | Mermaid renderer added locally for MkDocs so architecture flowcharts and sequence diagrams render visually instead of as code blocks. | `docs/assets/javascripts/mermaid.min.js`, `docs/assets/javascripts/mermaid-init.js`, `mkdocs.yml` |
| 2026-07-08 | Authentication and authorization Mermaid diagram syntax simplified for Mermaid 11 rendering compatibility. | `docs/applications/scm/developer/architecture.md` |
| 2026-07-08 | SCM configuration page created with sanitized backend, gateway, discovery, security, database, storage and frontend environment guidance. | `docs/applications/scm/developer/configuration.md` |
| 2026-07-08 | Documentation build verified after adding SCM configuration page. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | SCM frontend guide created from verified React route map, layout, security context, protected route, navigation API and Axios client sources. | `docs/applications/scm/developer/frontend.md` |
| 2026-07-08 | Documentation build verified after adding SCM frontend guide. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | UNIF SCM Service backend guide created from verified Maven, package, controller, service, mapper, security, error and storage sources. | `docs/applications/scm/developer/services/unif-scm-service.md` |
| 2026-07-08 | Documentation build verified after adding UNIF SCM Service backend guide. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | First SCM Foundation APIs page created for Reference Data, Business Unit, Document Numbering and Module Transaction metadata endpoints. | `docs/applications/scm/developer/foundation-apis.md` |
| 2026-07-08 | Documentation build verified after adding first SCM Foundation APIs page. | `.venv/bin/mkdocs build --strict` |
| 2026-07-08 | Second SCM Foundation API slice documented for Calendar, UOM, Item Category, Item Code Rule and Employee Directory endpoints with permissions, frontend usage and DB impact. | `docs/applications/scm/developer/foundation-apis.md` |
| 2026-07-08 | SCM Master Data APIs page created and Item Master endpoints documented with permissions, request/response bodies, frontend usage, validation behavior and DB impact. | `docs/applications/scm/developer/master-data-apis.md` |
| 2026-07-08 | Supplier Master APIs documented with nested address/contact/bank payloads, permissions, frontend workflow, validation behavior and DB impact. | `docs/applications/scm/developer/master-data-apis.md` |
| 2026-07-08 | SCM developer navigation reorganized so API documentation is grouped under Security, Foundation, Master Data, Transaction and Approval API categories. | `mkdocs.yml`, `docs/applications/scm/developer/index.md`, `transaction-apis.md`, `approval-apis.md` |
| 2026-07-08 | Supplier Item Mapping APIs documented with permissions, bulk UI behavior, request/response bodies, validation rules and DB impact. | `docs/applications/scm/developer/master-data-apis.md` |
| 2026-07-08 | Purchase Requisition Transaction APIs documented with create/update/submit/list/due-soon/attachment/status-history endpoints, permissions, approval integration and DB impact. | `docs/applications/scm/developer/transaction-apis.md` |
| 2026-07-08 | Purchase Order Transaction APIs documented with direct create, create-from-PR, update, amendment, submit, issue, list/page, issued trend, attachment, issue-history and status-history endpoints, active permissions, approval integration and DB impact. | `docs/applications/scm/developer/transaction-apis.md` |
| 2026-07-08 | Goods Receipt Note Transaction APIs documented with create, post-to-inventory, list/page, summary, receivable PO lines, inventory posting preview, attachments and status-history endpoints, active permissions, PO receipt status impact and stock ledger/balance DB impact. | `docs/applications/scm/developer/transaction-apis.md` |
| 2026-07-08 | SCM Transaction APIs refactored into separate child pages for Purchase Requisition, Purchase Order and Goods Receipt Note, with `transaction-apis.md` retained as the transaction API index. | `docs/applications/scm/developer/transaction-apis.md`, `purchase-requisition-apis.md`, `purchase-order-apis.md`, `goods-receipt-note-apis.md`, `mkdocs.yml` |
| 2026-07-08 | Supplier Invoice Transaction APIs documented with create/update/submit/cancel/mark-paid, list/page, summary, invoiceable/editable lines, payments, attachments and status-history endpoints, active permissions, approval integration, payment lifecycle and PO invoice status impact. | `docs/applications/scm/developer/supplier-invoice-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-08 | Stock Request Transaction APIs documented with create/update/submit/approve/fulfill, list/page, fulfillment page and status-history endpoints, active permissions, department visibility, approval integration and stock ledger/balance impact. | `docs/applications/scm/developer/stock-request-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-08 | Stock Transfer Transaction APIs documented with create/submit/get/list/page/status-history endpoints, active permissions, approval posting, source/destination stock balance updates and transfer ledger impact. | `docs/applications/scm/developer/stock-transfer-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-08 | Stock Adjustment Transaction APIs documented with create/submit/get/list/page/status-history endpoints, active permissions, approval posting, increase/decrease valuation rules and adjustment ledger impact. | `docs/applications/scm/developer/stock-adjustment-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-09 | Physical Count Transaction APIs documented with create snapshot, enter counts, create variance adjustment drafts, list/page/detail/status-history endpoints, active permissions, count lifecycle and adjustment handoff behavior. | `docs/applications/scm/developer/physical-count-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-09 | Stock On Hand APIs documented with stock balance list/page endpoints, active permissions, BU access filtering, positive-stock filtering, moving-average balance fields and selected-balance ledger drawer behavior. | `docs/applications/scm/developer/stock-on-hand-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-09 | Issue History APIs documented with stock ledger endpoint usage, active `INVENTORY_ISSUE_VIEW` menu permission, issue-only filtering, BU access filtering, row limit, stock request fulfillment source and issue slip frontend behavior. | `docs/applications/scm/developer/issue-history-apis.md`, `transaction-apis.md`, `mkdocs.yml` |
| 2026-07-09 | SCM Transaction APIs landing page polished into a reader-oriented workflow map with functional grouping, audience guidance, cross-workflow links and inventory slice completion summary. | `docs/applications/scm/developer/transaction-apis.md` |
| 2026-07-09 | SCM User Manual foundation created with screenshot-ready pages for getting started, role-based access, navigation, purchasing, receiving/inventory, payables, approvals and troubleshooting. | `docs/applications/scm/user-manual/**`, `mkdocs.yml` |
| 2026-07-09 | SCM User Manual visible pages cleaned for end-user language; author-facing screenshot checklists moved to internal screenshot tracker. | `docs/applications/scm/user-manual/**`, `SCM_user_manual_screenshot_tracker.md` |
| 2026-07-09 | SCM User Manual starter pages expanded for end users: Getting Started, Role-Based Access and Navigation Guide. | `docs/applications/scm/user-manual/getting-started.md`, `role-based-access.md`, `navigation-guide.md` |
| 2026-07-09 | SCM User Manual quality pass started: landing page enhanced with role-based entry cards and Key Workflows page added to navigation. | `docs/applications/scm/user-manual/index.md`, `docs/applications/scm/user-manual/key-workflows.md`, `mkdocs.yml` |

| 2026-07-09 | SCM Purchase Requisitions user manual page expanded into a full end-user workflow covering list usage, creation, line items, draft/submission, pushback correction, attachments, approval trail, statuses and common issues. | `docs/applications/scm/user-manual/purchasing/purchase-requisitions.md` |

| 2026-07-09 | SCM Purchase Requisitions user manual page restyled with reusable manual components: hero summary, quick action cards, workflow strip, callouts, two-column guidance and status tiles. | `docs/applications/scm/user-manual/purchasing/purchase-requisitions.md`, `docs/assets/stylesheets/extra.css` |

| 2026-07-09 | Material icon shortcode support enabled and relevant Material icons added to SCM Purchase Requisitions manual cards, workflow chips and status tiles. | `mkdocs.yml`, `docs/applications/scm/user-manual/purchasing/purchase-requisitions.md`, `docs/assets/stylesheets/extra.css` |

| 2026-07-09 | SCM Purchase Orders user manual page expanded with hero, quick cards, Mermaid workflow, direct/from-PR creation, line/tax/adjustment review, approval, attachments, print, issue, amendment, statuses, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/purchasing/purchase-orders.md` |

| 2026-07-09 | SCM Goods Receipts user manual page expanded with hero, quick cards, Mermaid workflow, PO receiving, accepted/rejected quantities, attachments, inventory posting preview, post confirmation, print/detail guidance, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/goods-receipts.md` |
| 2026-07-09 | SCM documentation change audit created with GitHub SSH baselines for backend/frontend repositories, ignore rules, repeatable audit commands, impact matrix and per-change checklist. | `SCM_documentation_change_audit.md` |

| 2026-07-10 | SCM Developer Guide redesigned with task-oriented landing cards, domain-based API navigation, a complete API Reference landing page and a non-tabular endpoint layout for Purchase Order APIs. | `docs/applications/scm/developer/index.md`, `transaction-apis.md`, `purchase-order-apis.md`, `mkdocs.yml`, `docs/assets/stylesheets/extra.css` |

| 2026-07-10 | Purchase Order API reference enhanced with Material lifecycle tabs, Mermaid state diagram, visible access/request/response callouts, expandable implementation and DB-impact details, expandable JSON and response/evidence references, and tabbed functional behavior. | `docs/applications/scm/developer/purchase-order-apis.md` |

| 2026-07-10 | Added DTO-verified example requests for every Purchase Order POST endpoint, including direct creation, from-PR creation, amendment, submit, issue and multipart attachment upload; added a mandatory POST-example documentation rule. | `docs/applications/scm/developer/purchase-order-apis.md` |

| 2026-07-10 | Purchase Order Endpoint Directory enhanced into a complete five-group visual index with all 16 endpoints, method counts, colored HTTP badges, exact routes, Material icons, responsive layout and verified anchor links. | `docs/applications/scm/developer/purchase-order-apis.md`, `docs/assets/stylesheets/extra.css` |

| 2026-07-10 | Restored missing SCM API component stylesheet after rendered route banners exposed that the earlier append had not persisted; endpoint badges, API cards and Endpoint Directory styling now exist in both source and built CSS. | `docs/assets/stylesheets/extra.css` |

| 2026-07-10 | Added implementation-verified service processing logic and rejection conditions to all 16 Purchase Order endpoints, based on `PurchaseOrderServiceImpl`, mapper SQL and backend baseline `e4cd160`; added a mandatory service-logic documentation rule. | `docs/applications/scm/developer/purchase-order-apis.md` |

| 2026-07-10 | Purchase Requisition APIs migrated to the approved API-reference standard with 12-endpoint directory, lifecycle tabs and Mermaid state diagram, exact examples for all request-bearing methods, response-view permission nuance, 12 implementation-verified service panels, rejection conditions, response model, behavior tabs and backend baseline `e4cd160`. | `docs/applications/scm/developer/purchase-requisition-apis.md` |

| 2026-07-10 | Goods Receipt Note APIs migrated to the approved API-reference standard with 13-endpoint directory, lifecycle tabs and request sequence, exact examples for all POST methods, 13 implementation-verified service panels, weighted-average inventory posting logic, PO receipt progress, rejection conditions, visible no-BU pagination warning, response model, behavior tabs and backend baseline `e4cd160`. | `docs/applications/scm/developer/goods-receipt-note-apis.md` |
| 2026-07-10 | Supplier Invoice APIs migrated to the approved API-reference standard with all 22 active routes, six domain groups, lifecycle sequence, exact examples for seven request-bearing operations, 22 implementation-verified service panels, command-response permission nuance, supplier balances and statement reporting, payment-proof lifecycle, pagination warning, response models and pushed backend/frontend baselines. | `docs/applications/scm/developer/supplier-invoice-apis.md` |
| 2026-07-10 | Stock On Hand APIs migrated to the approved API-reference standard with all four `InventoryStockController` GET routes, current-stock and movement-reporting groups, request examples, four implementation-verified service panels, exact response fields, active menu distinction, movement-sensitive permissions, BU/warehouse scope boundary, paging and 500-row limit warnings, summary calculations, and pushed backend/frontend baselines. | `docs/applications/scm/developer/stock-on-hand-apis.md` |
| 2026-07-10 | Stock Request APIs migrated to the approved API-reference standard with all ten routes, five lifecycle groups, exact examples for all POST/PUT commands, ten implementation-verified service panels, requester and department visibility, command-response access, direct versus task-driven approval, fulfillment stock/ledger mutations, duplicate-line and warehouse-scope warnings, no-BU paging behavior, response models, and pushed backend/frontend baselines. | `docs/applications/scm/developer/stock-request-apis.md` |
| 2026-07-10 | Stock Transfer APIs migrated to the approved API-reference standard with all six public routes, grouped directory, exact examples for both POST commands, six implementation-verified service panels, approval-triggered atomic posting, paired transfer ledger behavior, moving-average destination costing, command-response and warehouse-scope rules, no-BU paging warning, and explicit create-message, posted-audit and line-valuation persistence discrepancies. | `docs/applications/scm/developer/stock-transfer-apis.md` |
| 2026-07-10 | Stock Adjustment APIs migrated to the approved API-reference standard with all six public routes, exact increase/decrease and submit examples, six implementation-verified service panels, signed adjustment-ledger semantics, approval-triggered atomic posting, increase/decrease valuation, physical-count permission/integration chain, command-response and location-scope rules, no-BU paging and frontend-status warnings, and explicit create-message, posted-audit and line-valuation persistence discrepancies. | `docs/applications/scm/developer/stock-adjustment-apis.md` |
| 2026-07-10 | Physical Stock Count APIs migrated to the approved API-reference standard with all seven public routes, grouped endpoint directory, lifecycle sequence, exact examples for all request-bearing commands, seven implementation-verified service panels, snapshot and variance semantics, nested adjustment permission chain, partial-count and blank-as-zero warnings, adjustment-draft handoff, location-scope and no-BU paging boundaries, response models, and pushed backend/frontend baselines. | `docs/applications/scm/developer/physical-count-apis.md` |
| 2026-07-10 | Issue History APIs migrated to the approved API-reference standard around the shared stock-ledger route, with an issue-specific directory and data-flow sequence, movement-sensitive permission branch, complete filter and response contracts, implementation-verified service logic, signed Stock Request fulfillment provenance, 500-row and post-limit BU filtering warnings, frontend metrics/detail/print behavior, transaction-number grouping boundary, and pushed backend/frontend baselines. | `docs/applications/scm/developer/issue-history-apis.md` |
| 2026-07-10 | Completed the Inventory API consistency audit across Stock On Hand, Stock Request, Stock Transfer, Stock Adjustment, Physical Stock Count and Issue History: verified 34 documented sections against 33 unique pushed backend routes, corrected assigned-approver visibility wording, documented broad UI versus narrow backend command-permission mismatches, validated 13 JSON examples, confirmed directory/service-panel parity and rendered anchors/icons, and marked all six workflows verified in the API catalog. | `docs/applications/scm/developer/transaction-apis.md`, `stock-request-apis.md`, `stock-transfer-apis.md`, `stock-adjustment-apis.md` |
| 2026-07-10 | Added Asset Management as a first-class SCM documentation domain: created an end-user hub for all seven active menus, added asset request/custody and lifecycle workflow maps, created a developer hub cataloguing 43 pushed routes across two controllers, documented active permissions and key domain boundaries, and added User Manual, Developer Guide and API Reference navigation. | `docs/applications/scm/user-manual/asset-management/index.md`, `docs/applications/scm/developer/asset-management-apis.md`, `mkdocs.yml` |

| 2026-07-17 | SCM roles, permissions and navigation documentation reconciled with frontend routes, backend guards and manual SQL changes through `058`; user role-access and navigation guides updated for asset duty separation and current menu placement. | `docs/applications/scm/developer/roles-and-permissions.md`, `docs/applications/scm/user-manual/role-based-access.md`, `docs/applications/scm/user-manual/navigation-guide.md` |

| 2026-07-17 | SCM Getting Started enhanced into a first-session and daily-use guide based on the current application shell and shared UI behavior. | `docs/applications/scm/user-manual/getting-started.md` |

| 2026-07-17 | Fixed Getting Started status-card icon rendering by enabling Markdown processing within the manual status grid. | `docs/applications/scm/user-manual/getting-started.md` |

| 2026-07-17 | SCM Key Workflows expanded with complete role handoffs, decision points, inventory-control paths, stock-to-asset registration, custody, approval exceptions and audit verification guidance. | `docs/applications/scm/user-manual/key-workflows.md` |

| 2026-07-17 | Reoriented all Key Workflows Mermaid diagrams from left-to-right to top-to-bottom for readable desktop and mobile presentation. | `docs/applications/scm/user-manual/key-workflows.md` |

| 2026-07-17 | SCM Role-Based Access enhanced with responsibility entry points, vertical access evaluation, role-to-action boundaries, segregation-of-duties review, scope diagnostics and a practical access-request pattern. | `docs/applications/scm/user-manual/role-based-access.md` |

| 2026-07-17 | SCM Navigation Guide enhanced with sidebar/ribbon behavior, header and breadcrumb controls, permission-driven visibility, complete post-`058` hierarchy, task finder and missing-menu diagnosis. | `docs/applications/scm/user-manual/navigation-guide.md` |

| 2026-07-17 | SCM Troubleshooting and FAQs expanded from six answers into guided diagnosis for access, validation, filters, workflows, purchasing, inventory, assets, payables, browser behavior, error responses and support escalation. | `docs/applications/scm/user-manual/troubleshooting-faqs.md` |

| 2026-07-17 | SCM Developer Guide Overview expanded into a source-verified onboarding hub covering project boundaries, runtime flow, technology baseline, source organization, domain references, engineering rules, security checkpoints, change workflow, verification and documentation responsibilities. | `docs/applications/scm/developer/index.md` |

| 2026-07-18 | SCM Architecture expanded and source-reconciled with deployment topology, trust boundaries, browser bootstrap, gateway session and JWT relay, layered authorization, frontend and backend processing, transaction and approval runtime, persistence, file storage, functional dependencies, failure diagnostics and operational constraints. | `docs/applications/scm/developer/architecture.md` |

| 2026-07-18 | SCM Roles, Permissions and Navigation expanded from a reference matrix into an implementation and diagnostic guide covering effective grant-chain calculation, additive role semantics, Asset Register access tracing, menu and route derivation, frontend cache invalidation, approval-task enforcement, safe permission extension, migration discipline, anti-patterns, role testing and access diagnostics. | `docs/applications/scm/developer/roles-and-permissions.md` |
| 2026-07-18 | Fixed Mermaid 11.15 route-label parsing in Effective Access Calculation and the Asset Registration access trace by quoting slash-prefixed node labels. | `docs/applications/scm/developer/roles-and-permissions.md` |

| 2026-07-18 | SCM Security APIs saturated into an implementation-grounded reference covering the layered security boundary, all controller endpoints, effective-profile calculation, replacement and soft-deactivation semantics, employee onboarding consistency, approval authority, impact analysis, audit events, related navigation/preferences, cache refresh, error envelopes, safe-change procedure and verification matrix. | `docs/applications/scm/developer/security-apis.md` |

| 2026-07-18 | SCM Foundation APIs saturated into an implementation-grounded reference covering 79 endpoints, dependency/setup order, all foundation and Inventory Setup domains, exact permission boundaries, lifecycle invariants, numbering/calendar/UOM/category/item-code constraints, Map-contract risks, safe configuration procedure and verification matrix. | `docs/applications/scm/developer/foundation-apis.md` |

| 2026-07-18 | SCM Master Data APIs saturated into an implementation-grounded reference covering all 21 endpoints, dependency/setup sequence, activation eligibility, item-code allocation, image storage consistency, supplier code sequencing and child replacement, supplier-bank permission mismatch, supplier-item preferred/bulk semantics, errors, safe-change procedure and verification matrix. | `docs/applications/scm/developer/master-data-apis.md` |

| 2026-07-18 | SCM Purchase Requisition APIs saturated into an implementation-grounded reference covering all 12 endpoints, runtime boundaries, caller sequence, status ownership, shared approval routing, exact authorization scope, validation and calculation nuances, numbering, transaction and attachment consistency, history limitations, retry guidance and integration verification. | `docs/applications/scm/developer/purchase-requisition-apis.md` |

| 2026-07-19 | SCM Purchase Order APIs saturated into an implementation-grounded reference covering all 16 endpoints, runtime boundaries, caller sequence, HTTP and permission nuances, status ownership, approval routing, amendment version chains, PR conversion, pricing and tax formulas, manual issue semantics, GRN handoff, transaction consistency, concurrency risks, retry guidance and integration verification. | `docs/applications/scm/developer/purchase-order-apis.md` |

| 2026-07-19 | SCM Goods Receipt Note APIs saturated into an implementation-grounded reference covering all 13 endpoints, runtime boundaries, HTTP nuance, quantity consumption, rejected-unit PO effects, duplicate and concurrent receipt risks, posting readiness, default-location resolution, weighted-average valuation, derived fields, cross-BU paging limitation, summary semantics, attachment consistency, errors and integration verification. | `docs/applications/scm/developer/goods-receipt-note-apis.md` |

| 2026-07-19 | SCM Role-Based Access expanded with the exact Security-page procedure for assigning business-unit scope to a user, permission prerequisites, access-type guidance, replacement semantics, related scope actions, verification and troubleshooting; Navigation Guide now distinguishes Business Units master maintenance from user assignment. | `docs/applications/scm/user-manual/role-based-access.md`, `docs/applications/scm/user-manual/navigation-guide.md` |

## Open Questions

| Question | Status | Resolution |
|---|---|---|
| Which roles are configured by functional admins versus hard-coded by the application? | Open |  |
| Are all backend APIs used by the current SCM UI? | Open |  |
| Are there legacy SCM endpoints that should be marked deprecated/configured-only? | Open |  |
| Which database tables are configuration/master data versus transactional SCM data? | Open |  |

| 2026-07-09 | SCM Supplier Invoices user manual page expanded with hero, quick cards, Mermaid workflow, invoiceable GRN line matching, adjustments, approval, attachments, document chain, print, payment, proof, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/payables/supplier-invoices.md` |
| 2026-07-09 | SCM My Approvals user manual page expanded with hero, quick cards, Mermaid workflow, task list, document review, approval chain, remarks, approve/pushback/reject guidance, supported document types and common issues. | `docs/applications/scm/user-manual/approvals/my-approvals.md` |
| 2026-07-09 | SCM My Approvals user manual page elaborated with approval responsibility guidance, document-wise review checklist, action selection rules, after-action effects, expanded remarks and common issue handling. | `docs/applications/scm/user-manual/approvals/my-approvals.md` |
| 2026-07-09 | SCM Stock Requests user manual page expanded with hero, quick cards, Mermaid workflow, list filters, scoped department selection, item finder, draft/submit, pushback correction, approval trail, fulfillment handoff, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/stock-requests.md` |
| 2026-07-09 | SCM Stock Request Fulfillment user manual page expanded with hero, quick cards, Mermaid workflow, fulfillment list, availability, stock source selection, issue quantity, confirmation, stock balance impact, issue slip, issue history, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/stock-request-fulfillment.md` |
| 2026-07-09 | SCM Stock On Hand user manual page expanded with hero, quick cards, Mermaid workflow, filter guidance, balance-row explanation, ledger drill-down, movement type summary, workflow relationships, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/stock-on-hand.md` |
| 2026-07-09 | SCM Issue History user manual page expanded with hero, quick cards, Mermaid workflow, metrics, filters, issue list explanation, detail drawer, print slip, related screen mapping, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/issue-history.md` |
| 2026-07-09 | SCM Stock Transfers user manual page expanded with hero, quick cards, Mermaid workflow, list filters, source stock selection, destination location, draft/submit flow, posted stock movements, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/stock-transfers.md` |
| 2026-07-09 | SCM Stock Adjustments user manual page expanded with hero, quick cards, Mermaid workflow, list filters, adjustment type/reason guidance, stock balance selection, draft/submit flow, posted stock impact, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/stock-adjustments.md` |
| 2026-07-09 | SCM Physical Stock Count user manual page expanded with hero, quick cards, Mermaid workflow, count tabs, count-plan creation, count entry, variance review, adjustment draft creation, status guide, screenshot placeholders and common issues. | `docs/applications/scm/user-manual/receiving-inventory/physical-stock-count.md` |
| 2026-07-09 | SCM Physical Stock Count user manual page elaborated with usage scenarios, preparation checklist, tab behavior, snapshot rules, count entry examples, variance review checklist, adjustment draft handoff, end-to-end sequence, good practices and anti-patterns. | `docs/applications/scm/user-manual/receiving-inventory/physical-stock-count.md` |
