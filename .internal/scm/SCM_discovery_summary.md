# SCM Discovery Summary

This is a working discovery checkpoint for Supply Chain Management documentation. Stable findings from this file should be moved into `docs/applications/scm/**` after deeper verification.

## Source Locations

| Area | Location |
|---|---|
| Backend service | `/home/jai/unif/unif_employee/Java/UNIF_SCM_Service` |
| Frontend app | `/home/jai/unif/unif_employee/React/z7_unif_scm_ui` |
| Gateway service | `/home/jai/unif/unif_employee/Java/api-gateway` |

## Runtime Identity

| Property | Value |
|---|---|
| Spring application name | `unif-scm-service` |
| Backend port | `8097` |
| Gateway route | `/api/scm/**` |
| Gateway target | `lb://unif-scm-service` |
| Gateway filter | `TokenRelay` |
| Database schema | `unif_scm_pre` |
| Discovery | Eureka client, `prefer-ip-address: true` |
| Security | OAuth2 resource server; JWT issuer/JWKS from Authorization Server |

Secrets and real database credentials are intentionally excluded.

## Backend Stack

| Area | Finding |
|---|---|
| Java | 21 |
| Spring Boot | 3.5.10 |
| Spring Cloud | 2025.0.0 |
| Persistence | Spring JDBC + MyBatis |
| Database | MySQL |
| Security | Spring Security OAuth2 resource server |
| Runtime registration | Eureka client |

## Frontend Stack

| Area | Finding |
|---|---|
| Build tool | Vite |
| UI framework | React 18 + TypeScript |
| Routing | React Router 7 |
| Server state | TanStack Query |
| HTTP client | Axios |
| Forms/validation | React Hook Form + Zod |
| Styling | Tailwind CSS |
| SCM API prefix | `/api/scm` |
| Menu layout flag | `VITE_SCM_MENU_LAYOUT=TOP_RIBBON` |

## Initial Functional Areas

| Area | Evidence |
|---|---|
| Foundation setup | Reference data, business units, calendars, document numbering, UOM, item categories, item code rules |
| Masters | Item master, supplier master, supplier-item mapping |
| Purchasing | Purchase requisitions, purchase orders, amendments, PO issue |
| Inventory | Inventory setup, stock balances, GRN, stock requests, transfers, adjustments, physical counts |
| Asset management | Asset register, requests, fulfillment, assignment, maintenance, AMC, acknowledgements |
| Payables | Supplier invoices, adjustments, attachments, payments |
| Approval | Approval rules, tasks, transaction registry and runtime tasks |
| Security/navigation | Users, roles, permissions, access mappings, dynamic menu and route access |

## Security Findings

SCM has two security layers:

1. Platform/API layer: `/api/scm/**` requires JWT authority `ROLE_SCM_USER`; `/actuator/**` and `/api/scm/health/**` are public.
2. SCM application layer: active SCM user status, roles, permissions and data access mappings are checked inside the service.

Core security/configuration tables identified from SQL and mapper code:

| Table | Purpose |
|---|---|
| `scm_user_security_status` | Enables/disables SCM access by authenticated `user_name` |
| `scm_role` | SCM application roles |
| `scm_permission` | Permission catalog |
| `scm_role_permission` | Role-to-permission assignments |
| `scm_user_role` | User-to-role assignments |
| `scm_user_business_unit_access` | User business-unit access |
| `scm_user_warehouse_access` | User warehouse access |
| `scm_user_department_access` | User department access |
| `scm_user_approval_authority` | Approval authority boundaries |
| `scm_menu_item` | Dynamic navigation menu definition |
| `scm_menu_permission` | Permission-to-menu visibility mapping |

Important role-separation scripts found:

| Script | Meaning |
|---|---|
| `039_scm_inventory_role_separation_manual.sql` | Separates inventory setup admin, store operator, store manager and inventory auditor; retires broad `SCM_STORE_USER` |
| `040_scm_purchasing_role_separation_manual.sql` | Separates purchasing buyer, manager, PR approver, PO approver and auditor; retires broad `SCM_PURCHASING_USER` |
| `043_scm_grn_role_separation_manual.sql` | Normalizes GRN access under store operations and retires legacy `GOODS_RECEIPT_CREATE` |

## Immediate Next Discovery Tasks

1. Generate a corrected API inventory from all controllers, including compact controllers missed by the first parser.
2. Extract request/response DTO fields for the security APIs first.
3. Build the initial role-permission-menu matrix from seed SQL and backend checks.
4. Map frontend route paths to dynamic menu codes and permission checks.
5. Start database table inventory from SQL scripts and MyBatis mapper SQL.
