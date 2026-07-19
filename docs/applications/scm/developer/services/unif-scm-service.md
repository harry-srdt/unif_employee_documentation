# UNIF SCM Service

`UNIF_SCM_Service` is the Java backend microservice for Supply Chain Management (SCM). It exposes `/api/scm/**` APIs, enforces platform and SCM application security, executes business workflows, and persists SCM data in MySQL through MyBatis mappers.

## Service Identity

| Area | Value |
|---|---|
| Source directory | `Java/UNIF_SCM_Service` |
| Maven artifact | `UNIF_SCM_Service` |
| Spring application name | `unif-scm-service` |
| Runtime port | `8097` |
| Gateway route | `/api/scm/**` |
| Gateway target | `lb://unif-scm-service` |
| Discovery | Eureka client |
| Database schema | `unif_scm_pre` |

## Technology Stack

| Area | Implementation |
|---|---|
| Java | 21 |
| Framework | Spring Boot 3.5.10 |
| Cloud stack | Spring Cloud 2025.0.0 |
| Web APIs | Spring Web |
| Validation | Spring Validation / Jakarta Bean Validation |
| Security | Spring Security OAuth2 Resource Server |
| Health/ops | Spring Boot Actuator |
| Persistence | Spring JDBC + MyBatis Spring Boot 3.0.5 |
| Database driver | MySQL Connector/J |
| Service discovery | Netflix Eureka Client |
| Tests | Spring Boot Test, Spring Security Test |

## Package Structure

| Package | Responsibility |
|---|---|
| `common` | Common response and paging wrappers |
| `config` | Spring Security and MyBatis configuration |
| `controller` | REST controllers under `/api/scm/**` |
| `dto` | Request and response contracts grouped by domain |
| `exception` | Business exception and global error handling |
| `integration` | Cross-service clients, currently Authorization Server user integration |
| `mapper` | MyBatis mapper interfaces and SQL annotations |
| `model` | Domain models grouped by module |
| `security` | Current authenticated user resolution |
| `service` | Service interfaces |
| `service.impl` | Business logic, permission checks and transactional operations |
| `storage` | File storage abstraction and local storage implementation |

## Backend Request Pattern

```mermaid
sequenceDiagram
  participant Controller
  participant Service
  participant Authorization as ScmAuthorizationService
  participant Mapper
  participant DB as unif_scm_pre

  Controller->>Service: Call business method with DTO/path/query data
  Service->>Authorization: requirePermission / data-scope check
  Authorization->>DB: Load active user roles, permissions and scopes
  DB-->>Authorization: Effective access
  Service->>Mapper: Read or write domain data
  Mapper->>DB: SQL operation
  DB-->>Mapper: Result
  Mapper-->>Service: Domain data
  Service-->>Controller: Response DTO/map
  Controller-->>Controller: Wrap in ApiResponse<T>
```

## Controller Catalog

The backend currently has 30 discovered controller classes and 287 discovered endpoints. Detailed endpoint-level documentation is built domain by domain; this table gives the service-level route map.

| Controller | Base Path | Functional Area |
|---|---|---|
| `HealthTestController` | `/api/scm/health` | Health and smoke checks |
| `ScmSecurityController` | `/api/scm/security` | Users, roles, permissions, access scopes and approval authority |
| `NavigationMenuController` | `/api/scm/navigation` | Dynamic menus, route access and menu administration |
| `UserPreferenceController` | `/api/scm/user-preferences` | User preferences such as menu layout |
| `ReferenceDataController` | `/api/scm/reference` | Reference types and values |
| `BusinessUnitController` | `/api/scm/business-units` | Business units, BU access and document numbering |
| `CalendarController` | `/api/scm/calendars` | Calendar, financial year, period and holiday setup |
| `UomController` | `/api/scm/uoms` | Unit of measure setup |
| `ItemCategoryController` | `/api/scm/item-categories` | Item categories |
| `ItemCodeRuleController` | `/api/scm/item-code-rules` | Item code generation rules |
| `ItemMasterController` | `/api/scm/items` | Item master |
| `SupplierController` | `/api/scm/suppliers` | Supplier master |
| `SupplierItemController` | `/api/scm/supplier-items` | Supplier-item mapping |
| `PurchaseRequisitionController` | `/api/scm/purchasing/requisitions` | Purchase requisitions |
| `PurchaseOrderController` | `/api/scm/purchasing/orders` | Purchase orders, amendments, issue and attachments |
| `GrnController` | `/api/scm/goods-receipts` | Goods receipts |
| `InventorySetupController` | `/api/scm/inventory` | Inventory setup data |
| `InventoryStockController` | `/api/scm/inventory` | Inventory stock, issue history and stock views |
| `StockRequestController` | `/api/scm/inventory/stock-requests` | Stock requests |
| `StockTransferController` | `/api/scm/inventory/stock-transfers` | Stock transfers |
| `StockAdjustmentController` | `/api/scm/inventory/stock-adjustments` | Stock adjustments |
| `PhysicalStockCountController` | `/api/scm/inventory/physical-counts` | Physical stock counts |
| `AssetManagementController` | `/api/scm/assets` | Asset register, custody, maintenance, AMC and acknowledgements |
| `AssetRequestController` | `/api/scm/assets/requests` | Asset requests and fulfillment |
| `SupplierInvoiceController` | `/api/scm/payables/invoices` | Supplier invoices, submission and payment updates |
| `ApprovalRuleController` | `/api/scm/approval-rules` | Approval workflow rules |
| `ApprovalRegistryController` | `/api/scm/approval-registry` | Approval transaction registry |
| `ApprovalTaskController` | `/api/scm/approvals` | User approval tasks |
| `ModuleTransactionController` | `/api/scm/module-transactions` | Module transaction metadata |
| `EmployeeDirectoryController` | `/api/scm/employee-directory` | Employee lookup for SCM configuration |

`SpaForwardController` is present for frontend routing support and is not part of the SCM business API catalog.

## Service Layer Responsibilities

Service implementations live in `service.impl`. They are the primary place for SCM business rules.

| Service Implementation | Responsibility |
|---|---|
| `ScmAuthorizationServiceImpl` | Current SCM user profile, permission checks and data-scope checks |
| `ScmSecurityAdminServiceImpl` | SCM user/role/permission/access administration |
| `NavigationMenuServiceImpl` | Menu visibility, route access and menu administration |
| `ReferenceDataServiceImpl` | Reference type/value maintenance |
| `BusinessUnitServiceImpl` | Business units, document numbering and BU access behavior |
| `CalendarServiceImpl` | Calendar, period, holiday and financial year setup |
| `UomServiceImpl` | UOM class, UOM and conversion setup |
| `ItemCategoryServiceImpl` | Item category lifecycle |
| `ItemCodeRuleServiceImpl` | Item code rule lifecycle |
| `ItemMasterServiceImpl` | Item master lifecycle and status behavior |
| `SupplierServiceImpl` | Supplier master lifecycle and status behavior |
| `SupplierItemServiceImpl` | Supplier-item mapping lifecycle |
| `PurchaseRequisitionServiceImpl` | PR create/update/submit/attachments/status history |
| `PurchaseOrderServiceImpl` | PO create/update/amend/submit/issue/attachments/status history |
| `GrnServiceImpl` | Goods receipt creation, inspection/posting and attachments/status history |
| `InventorySetupServiceImpl` | Department, room, warehouse, subinventory, locator and item-location setup |
| `InventoryStockServiceImpl` | Stock balances and issue history reads |
| `StockRequestServiceImpl` | Stock request create/update/submit/approve/fulfill lifecycle |
| `StockTransferServiceImpl` | Stock transfer create/submit/approve/post lifecycle |
| `StockAdjustmentServiceImpl` | Stock adjustment create/submit/approve/post lifecycle |
| `PhysicalStockCountServiceImpl` | Physical count creation, lines and adjustment posting |
| `AssetManagementServiceImpl` | Asset register, assignment, maintenance, AMC and acknowledgement behavior |
| `AssetRequestServiceImpl` | Asset request create/update/submit/approve/fulfill lifecycle |
| `SupplierInvoiceServiceImpl` | Supplier invoice create/submit/approve/payment and attachments/status history |
| `ApprovalRuleServiceImpl` | Approval rule setup |
| `ApprovalRegistryServiceImpl` | Approval transaction registry configuration |
| `ApprovalTaskServiceImpl` | Approval task actions and task detail loading |
| `ApprovalCriteriaEvaluationServiceImpl` | Approval rule criteria evaluation |
| `ModuleTransactionServiceImpl` | Module transaction metadata access |
| `EmployeeDirectoryServiceImpl` | Employee directory lookup |
| `UserPreferenceServiceImpl` | User preference read/write |

## Persistence Layer

Persistence uses MyBatis mapper interfaces in the `mapper` package. Mappers are discovered through `@MapperScan("in.co.srdt.unif.scm.mapper")` in `MyBatisConfig` and most mapper interfaces are also annotated with `@Mapper`.

| Mapper Area | Mapper Examples |
|---|---|
| Security/navigation | `ScmSecurityMapper`, `NavigationMenuMapper`, `UserPreferenceMapper` |
| Foundation | `ReferenceDataMapper`, `BusinessUnitMapper`, `CalendarMapper`, `UomMapper`, `ItemCategoryMapper`, `ItemCodeRuleMapper` |
| Masters | `ItemMasterMapper`, `SupplierMapper`, `SupplierItemMapper` |
| Purchasing | `PurchaseRequisitionMapper`, `PurchaseOrderMapper` |
| Inventory | `InventorySetupMapper`, `InventoryStockMapper`, `GrnMapper`, `StockRequestMapper`, `StockTransferMapper`, `StockAdjustmentMapper`, `PhysicalStockCountMapper` |
| Assets | `AssetManagementMapper`, `AssetRequestMapper` |
| Payables | `SupplierInvoiceMapper` |
| Workflow | `ApprovalRuleMapper`, `ApprovalRegistryMapper`, `ApprovalRuntimeMapper`, `ModuleTransactionMapper` |
| Employee lookup | `EmployeeDirectoryMapper` |

Write operations in service implementations commonly use `@Transactional` so document lifecycle changes, status history, stock postings and security assignments commit as one business operation.

## Response Wrapper

Controllers wrap successful and failed responses with `ApiResponse<T>`.

| Field | Type | Meaning |
|---|---|---|
| `statusCode` | `int` | HTTP-style status code |
| `status` | `String` | `SUCCESS` or `FAILED` |
| `message` | `String` | Human-readable operation message |
| `data` | `T` | Response payload, list, page object or `null` |

Example shape:

```json
{
  "statusCode": 200,
  "status": "SUCCESS",
  "message": "SCM roles fetched",
  "data": {}
}
```

## Error Handling

`GlobalExceptionHandler` centralizes backend error responses.

| Error Type | HTTP Behavior | Response Shape |
|---|---|---|
| `BusinessException` | Uses exception status | `ApiResponse.failure(status, message, null)` |
| `MethodArgumentNotValidException` | `400 BAD_REQUEST` | Validation error response with field errors |
| `ConstraintViolationException` | `400 BAD_REQUEST` | Validation error response with field errors |
| Unhandled `Exception` | `500 INTERNAL_SERVER_ERROR` | Generic `Unexpected error occurred` |

Validation responses include field error details from `ValidationErrorResponse`.

## Security Model

SCM backend security has two layers.

| Layer | Behavior |
|---|---|
| Resource-server layer | `SecurityConfig` permits `/actuator/**` and `/api/scm/health/**`, requires `ROLE_SCM_USER` for `/api/scm/**`, and denies all other requests |
| SCM application layer | Services call `ScmAuthorizationService` for active user, permission and data-scope checks |

JWT authorities are extracted from `authorities`, `roles`, `scope` and `scp` claims. If a claim value starts with `SCM_` but not `ROLE_`, the converter prefixes it with `ROLE_`. Principal name is resolved from `preferred_username`, then `username`, then JWT subject.

SCM service methods commonly enforce permissions with patterns such as:

```java
authorizationService.requirePermission("PO_CREATE");
authorizationService.requirePermission("INVENTORY_TRANSFER_VIEW");
authorizationService.requireBusinessUnitAccess(businessUnitId);
```

## File Storage

The `storage` package abstracts file storage through `FileStorageService`. The current implementation is `LocalFileStorageService`.

| Behavior | Detail |
|---|---|
| Storage root | `scm.storage.local-root-path` |
| Max file size | `scm.storage.max-file-size-bytes` |
| Image-only uploads | `store(...)` requires `image/*` content type |
| Any-file uploads | `storeAny(...)` accepts non-image files within size limit |
| Object key safety | Target path must remain under configured storage root |
| File names | Original names are sanitized and prefixed with a UUID |
| Download | Loads object key as Spring `Resource` with stored file name and MIME type |
| Delete | Deletes object key if present and validates storage-root boundary |

## External Integration

| Integration | Class | Purpose |
|---|---|---|
| Authorization Server user admin | `AuthorizationServerUserClient` | Used by SCM security onboarding flows to create/enable login users when requested |
| Discovery Server | Eureka client config | Registers `unif-scm-service` for gateway routing |
| API Gateway | Route config outside this service | Routes `/api/scm/**` to SCM and relays the token |
| MySQL | Datasource/MyBatis | Persists SCM configuration and transactions |

## Developer Notes

| Rule | Reason |
|---|---|
| Put business rules in services, not controllers | Keeps controllers thin and API-focused |
| Keep endpoint docs endpoint-centric | Each API should document method/path, controller, permission, request, response, frontend usage and DB impact together |
| Add backend permission checks before mapper writes | Frontend visibility is not sufficient authorization |
| Keep data-scope checks near business reads/writes | Users may have a permission but only for selected business units, warehouses or departments |
| Use `@Transactional` for lifecycle changes | Status updates, postings, lines and history should commit consistently |
| Do not expose config secrets | Database passwords and shared secrets must remain environment values |

## Evidence Sources

| Evidence | Source |
|---|---|
| Build stack and dependencies | `Java/UNIF_SCM_Service/pom.xml` |
| Package structure | `src/main/java/in/co/srdt/unif/scm/**` |
| Security rules and JWT converter | `config/SecurityConfig.java` |
| MyBatis mapper scanning | `config/MyBatisConfig.java` |
| Common response wrapper | `common/ApiResponse.java` |
| Error handling | `exception/GlobalExceptionHandler.java` |
| Controller route catalog | `controller/**` |
| Service implementation catalog | `service/impl/**` |
| Mapper catalog | `mapper/**` |
| File storage behavior | `storage/LocalFileStorageService.java` |
| Authorization Server integration | `integration/AuthorizationServerUserClient.java` |

## Related Pages

- [SCM Architecture](../architecture.md)
- [SCM Configuration](../configuration.md)
- [SCM Frontend Guide](../frontend.md)
- [SCM Roles and Permissions](../roles-and-permissions.md)
- [SCM Security APIs](../security-apis.md)
