# SCM Master Data APIs

Master Data APIs maintain durable operational identities used by purchasing, receiving, inventory, assets and payables. This catalogue covers all 21 endpoints for Item Master, Supplier Master and Supplier-Item Mapping.

Each endpoint keeps its request, response, permission expectation, frontend usage and database impact together. The lifecycle sections explain activation readiness, cross-master dependencies, replacement semantics and safe rollout.

!!! warning "Master data changes outlive one transaction"
    Items and suppliers are referenced by historical and open documents. Status changes should stop inappropriate future use without rewriting history. Before blocking or materially reclassifying a master, inspect open requisitions, purchase orders, receipts, invoices, stock balances and supplier-item mappings.

## Master Data Dependency Model

```mermaid
flowchart TB
  REF[Reference Data] --> ITEM[Item Master]
  REF --> SUPPLIER[Supplier Master]
  BU[Active Business Unit] --> ITEM
  BU --> SUPPLIER
  CATEGORY[Active Item Category] --> ITEM
  UOM[Active UOM] --> ITEM
  CODE_RULE[Active Item Code Rule] --> ITEM
  INV_SETUP[Receivable Inventory Location] --> ITEM
  ITEM --> MAP[Supplier-Item Mapping]
  SUPPLIER --> MAP
  UOM --> MAP
  MAP --> PURCHASING[Purchasing And Payables]
  ITEM --> INVENTORY[Inventory And Assets]
  SUPPLIER --> PURCHASING
```

Recommended setup sequence:

1. configure reference values, business units, UOMs, item categories and item-code rules;
2. configure inventory locations if default receipt locations are needed;
3. create and validate items;
4. create suppliers in draft, complete address/bank data and activate them;
5. create effective supplier-item mappings; and
6. verify purchasing lookups and one representative transaction.

## Endpoint Catalogue

| Domain | Base Path | Endpoints | Primary Read | Primary Write |
|---|---|---:|---|---|
| Item Master | `/api/scm/items` | 9 | `ITEM_VIEW` or approved consuming permission for lists | `ITEM_CREATE`, `ITEM_UPDATE`, `ITEM_ACTIVATE`, `ITEM_BLOCK` |
| Supplier Master | `/api/scm/suppliers` | 6 | `SUPPLIER_VIEW` | `SUPPLIER_CREATE`, `SUPPLIER_UPDATE`, `SUPPLIER_STATUS_MANAGE` |
| Supplier-Item Mapping | `/api/scm/supplier-items` | 6 | `SUPPLIER_ITEM_VIEW` | `SUPPLIER_ITEM_MANAGE` |

### Endpoint Summary

| Domain | Operations |
|---|---|
| Items | Create, update, status, get, list, paged list, upload image, read image, delete image |
| Suppliers | Create, update, status, get, list, paged list |
| Supplier items | Create, update, status, get, list, paged list |

Item image download is the one endpoint returning a binary `Resource` instead of `ApiResponse<T>`.

## Common Rules

| Area | Detail |
|---|---|
| Gateway prefix | `/api/scm` |
| Response wrapper | `ApiResponse<T>` with `statusCode`, `status`, `message`, `data` |
| Platform authority | `/api/scm/**` requires `ROLE_SCM_USER` |
| Frontend clients | `src/api/scm/items.ts`, `src/api/scm/suppliers.ts`, `src/api/scm/supplierItems.ts` |
| Primary pages | `ItemMasterPage` at `/item-master`, `SupplierMasterPage` at `/supplier-master`, `SupplierItemMappingPage` at `/supplier-items` |
| Active menu permissions | Item: `ITEM_CREATE`, `ITEM_UPDATE`, `ITEM_VIEW`; Supplier: `SUPPLIER_CREATE`, `SUPPLIER_UPDATE`, `SUPPLIER_VIEW`; Supplier Item: `SUPPLIER_ITEM_MANAGE`, `SUPPLIER_ITEM_VIEW` |

```json
{
  "statusCode": 200,
  "status": "SUCCESS",
  "message": "Operation message",
  "data": {}
}
```

| Convention | Behavior |
|---|---|
| Authentication | Bearer JWT must satisfy `ROLE_SCM_USER` before domain permission checks |
| Create status | Creates return HTTP `201`; updates, reads and status changes return `200` |
| Codes | Business and reference codes are normalized and validated as uppercase values |
| Paging | `page` defaults/minimum to `0`; `size` defaults to `25` and is capped at `100` |
| Active model | Status and `activeFlag` control future eligibility; records are not physically deleted |
| Audit columns | Writes stamp authenticated actor and timestamps |
| Reference usage | Backend logic uses stable reference codes; UI uses display values |
| Scope | Item and supplier BU consistency is enforced when creating mappings |

## Item Master Permission Notes

| Operation | Backend Permission | UI Behavior |
|---|---|---|
| Create item | `ITEM_CREATE` | New Item button is visible only when `hasPermission("ITEM_CREATE")` is true |
| Update item | `ITEM_UPDATE` | Edit action is visible only when `hasPermission("ITEM_UPDATE")` is true |
| Upload/delete image | `ITEM_UPDATE` | Image actions are part of the create/edit drawer |
| Get item by ID | `ITEM_VIEW` | Backend-protected read endpoint |
| List items | `ITEM_VIEW` or related transactional permissions | Item list page uses `getItemsPage(...)`; backend also allows selected inventory, GRN, stock request, transfer, adjustment, physical count and asset permissions to list items for downstream workflows |
| Activate item | `ITEM_ACTIVATE` | Status action is visible when user has `ITEM_ACTIVATE` or `ITEM_BLOCK` |
| Block/non-active status | `ITEM_BLOCK` | Backend requires a `reason` when status is not `ACTIVE` |

Active roles with Item Master permissions include `SCM_ITEM_ADMIN`, `SCM_SYSTEM_ADMIN`, `SCM_AUDITOR`, `SCM_DEPARTMENT_USER` and purchasing roles with `ITEM_VIEW`. Use [SCM Roles and Permissions](roles-and-permissions.md) for the active role matrix.

## Item Master APIs

Item Master APIs use `ItemMasterController` with base path `/api/scm/items`.

### Create Item

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/items` |
| Controller method | `create` |
| Service method | `ItemMasterServiceImpl.create` |
| Required permission | `ITEM_CREATE` |
| Frontend usage | `createItem(payload)`; followed by `uploadItemImage(itemId, file)` when a file is selected |
| DB impact | Reads business unit, reference values, item category, UOM and matching item code rule; inserts `scm_item_master`; may increment `scm_item_code_rule.current_sequence`; may insert/update `scm_item_location` for default receipt location |

Request body: `CreateItemRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `itemCode` | `String` | Optional, max 100, uppercase code pattern `[A-Z0-9_-]*`; required when auto generation is off |
| `autoGenerateCodeFlag` | `String` | `Y` or `N`; defaults according to whether manual item code was supplied |
| `itemName` | `String` | Required, max 200 |
| `itemDescription` | `String` | Optional, max 1000 |
| `businessUnitId` | `Long` | Required; must be active |
| `itemTypeCode` | `String` | Required, max 100, uppercase snake-case; must exist in active `ITEM_TYPE` reference values |
| `itemCategoryId` | `Long` | Required; category must be active and match `itemTypeCode` |
| `primaryUomId` | `Long` | Required; UOM must be active |
| `inventoryItemFlag` | `String` | `Y` or `N`; defaults to `Y` |
| `purchasingEnabledFlag` | `String` | `Y` or `N`; defaults to `Y` |
| `serviceItemFlag` | `String` | `Y` or `N`; defaults to `N` |
| `assetItemFlag` | `String` | `Y` or `N`; defaults to `N` |
| `minStockQty` | `BigDecimal` | Optional, minimum 0 |
| `maxStockQty` | `BigDecimal` | Optional, minimum 0; cannot be less than `minStockQty` |
| `reorderLevelQty` | `BigDecimal` | Optional, minimum 0 |
| `hsnSacCode` | `String` | Optional, max 50 |
| `taxCategoryCode` | `String` | Optional, max 100, normalized to uppercase when provided |
| `image` | `ItemImageRequest` | Optional metadata object; normal UI uploads the binary file separately after create |
| `defaultReceiptLocation` | `DefaultReceiptLocationRequest` | Optional; allowed only for inventory items and must point to an active receivable location in the item business unit |
| `statusCode` | `String` | Required, max 100, uppercase snake-case; must exist in active `ITEM_STATUS` reference values |

Example request:

```json
{
  "itemCode": null,
  "autoGenerateCodeFlag": "Y",
  "itemName": "A4 Copier Paper",
  "itemDescription": "Standard office paper pack",
  "businessUnitId": 10,
  "itemTypeCode": "CONSUMABLE",
  "itemCategoryId": 25,
  "primaryUomId": 3,
  "inventoryItemFlag": "Y",
  "purchasingEnabledFlag": "Y",
  "serviceItemFlag": "N",
  "assetItemFlag": "N",
  "minStockQty": 10,
  "maxStockQty": 100,
  "reorderLevelQty": 25,
  "hsnSacCode": "4802",
  "taxCategoryCode": "GST_18",
  "defaultReceiptLocation": {
    "warehouseId": 4,
    "subInventoryId": 12,
    "locatorId": null
  },
  "statusCode": "ACTIVE"
}
```

Response data: `ItemResponse`.

### Update Item

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/items/{itemId}` |
| Controller method | `update` |
| Service method | `ItemMasterServiceImpl.update` |
| Required permission | `ITEM_UPDATE` |
| Frontend usage | `updateItem(itemId, payload)`; followed by `uploadItemImage(itemId, file)` when a file is selected |
| DB impact | Reads `scm_item_master`, category and UOM; updates `scm_item_master`; clears and inserts/updates default `scm_item_location` when supplied |

Path parameters:

| Name | Type |
|---|---|
| `itemId` | `Long` |

Request body: `UpdateItemRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `itemName` | `String` | Required, max 200 |
| `itemDescription` | `String` | Optional, max 1000 |
| `itemCategoryId` | `Long` | Required; category must be active and match existing item type |
| `primaryUomId` | `Long` | Required; UOM must be active |
| `inventoryItemFlag` | `String` | `Y` or `N` |
| `purchasingEnabledFlag` | `String` | `Y` or `N` |
| `serviceItemFlag` | `String` | `Y` or `N` |
| `assetItemFlag` | `String` | `Y` or `N` |
| `minStockQty` | `BigDecimal` | Optional, minimum 0 |
| `maxStockQty` | `BigDecimal` | Optional, minimum 0; cannot be less than `minStockQty` |
| `reorderLevelQty` | `BigDecimal` | Optional, minimum 0 |
| `hsnSacCode` | `String` | Optional, max 50 |
| `taxCategoryCode` | `String` | Optional, max 100 |
| `image` | `ItemImageRequest` | Optional metadata object |
| `defaultReceiptLocation` | `DefaultReceiptLocationRequest` | Optional; same validation as create |

Response data: `ItemResponse`.

### Update Item Status

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/items/{itemId}/status` |
| Controller method | `updateStatus` |
| Service method | `ItemMasterServiceImpl.updateStatus` |
| Required permission | `ITEM_ACTIVATE` when `statusCode=ACTIVE`; otherwise `ITEM_BLOCK` |
| Frontend usage | `updateItemStatus(itemId, payload)` |
| DB impact | Reads `scm_item_master`; validates `ITEM_STATUS`; updates `scm_item_master.status_code` |

Request body: `UpdateItemStatusRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `statusCode` | `String` | Required, max 100, uppercase snake-case; must be active `ITEM_STATUS` reference value |
| `reason` | `String` | Optional, max 1000; required by service when status is not `ACTIVE` |

Response data: `ItemResponse`.

### Get Item By ID

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/items/{itemId}` |
| Controller method | `get` |
| Service method | `ItemMasterServiceImpl.get` |
| Required permission | `ITEM_VIEW` |
| Frontend usage | Not directly used by current `items.ts` client |
| DB impact | Reads `scm_item_master` joined to business unit, category, UOM and default receipt location tables |

Request body: none.

Response data: `ItemResponse`.

### List Items

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/items` |
| Controller method | `getAll` |
| Service method | `ItemMasterServiceImpl.getAll` |
| Required permission | `ITEM_VIEW` or one of the downstream workflow permissions accepted by `requireItemListAccess()` |
| Frontend usage | `getItems(params?)`; current Item Master page uses the paged endpoint instead |
| DB impact | Reads active `scm_item_master` joined to `scm_business_unit`, `scm_item_category`, `scm_uom`, `scm_item_location`, `scm_warehouse`, `scm_sub_inventory`, `scm_locator` |

Query parameters:

| Name | Type | Required | Notes |
|---|---|---|---|
| `businessUnitId` | `Long` | No | Filters by item business unit |
| `itemTypeCode` | `String` | No | Validated against active `ITEM_TYPE` reference values |
| `itemCategoryId` | `Long` | No | Filters by category |
| `statusCode` | `String` | No | Validated against active `ITEM_STATUS` reference values |
| `searchText` | `String` | No | Matches item code or item name |

Response data: `List<ItemResponse>`.

### List Items Page

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/items/page` |
| Controller method | `getPage` |
| Service method | `ItemMasterServiceImpl.getPage` |
| Required permission | Same as List Items |
| Frontend usage | `getItemsPage(params?)` in `ItemMasterPage` |
| DB impact | Counts and reads active `scm_item_master` with the same joins as List Items |

Additional query parameters: `page`, `size`. The service normalizes invalid page values to `0`, defaults size to `25`, and caps size at `100`.

Response data: `PagedResponse<ItemResponse>`.

### Upload Item Image

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/items/{itemId}/image` |
| Controller method | `uploadImage` |
| Service method | `ItemMasterServiceImpl.uploadImage` |
| Required permission | `ITEM_UPDATE` |
| Frontend usage | `uploadItemImage(itemId, file)` |
| DB impact | Reads `scm_item_master`; deletes existing stored file if present; writes new file through `FileStorageService`; updates image metadata columns in `scm_item_master` |

Request body: `multipart/form-data` with part `file`.

Response data: `ItemResponse`.

### Get Item Image

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/items/{itemId}/image` |
| Controller method | `getImage` |
| Service method | `ItemMasterServiceImpl.getImage` |
| Required permission | `ITEM_VIEW` |
| Frontend usage | `getItemImageUrl(itemId)` for table thumbnails and image preview |
| DB impact | Reads `scm_item_master`; loads binary resource from configured file storage |

Response body: binary `Resource` with inline `Content-Disposition` and stored MIME type.

### Delete Item Image

| Field | Value |
|---|---|
| Method | `DELETE` |
| Path | `/api/scm/items/{itemId}/image` |
| Controller method | `deleteImage` |
| Service method | `ItemMasterServiceImpl.deleteImage` |
| Required permission | `ITEM_UPDATE` |
| Frontend usage | `deleteItemImage(itemId)` |
| DB impact | Reads `scm_item_master`; deletes stored file; clears image metadata columns in `scm_item_master` |

Request body: none.

Response data: `ItemResponse`.

## ItemResponse Fields

| Field | Type | Notes |
|---|---|---|
| `itemId` | `Long` | Primary item ID |
| `itemCode` | `String` | Manual or generated item code |
| `itemName` | `String` | Display name |
| `itemDescription` | `String` | Optional long description |
| `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Owning business unit |
| `itemTypeCode` | `String` | Active `ITEM_TYPE` reference code |
| `itemCategoryId`, `categoryCode`, `categoryName` | `Long`, `String`, `String` | Item category |
| `primaryUomId`, `primaryUomCode`, `primaryUomName` | `Long`, `String`, `String` | Primary UOM |
| `inventoryItemFlag`, `purchasingEnabledFlag`, `serviceItemFlag`, `assetItemFlag` | `String` | `Y` / `N` control flags |
| `minStockQty`, `maxStockQty`, `reorderLevelQty` | `BigDecimal` | Stock planning values |
| `hsnSacCode`, `taxCategoryCode` | `String` | Tax classification fields |
| `imageFileName`, `imageObjectKey`, `imageMimeType`, `imageFileSize` | `String`, `String`, `String`, `Long` | Stored item image metadata |
| `defaultReceiptItemLocationId` | `Long` | Active default receipt location row, when configured |
| `defaultReceiptWarehouseId`, `defaultReceiptWarehouseCode`, `defaultReceiptWarehouseName` | `Long`, `String`, `String` | Default receipt warehouse |
| `defaultReceiptSubInventoryId`, `defaultReceiptSubInventoryCode`, `defaultReceiptSubInventoryName` | `Long`, `String`, `String` | Default receipt sub-inventory |
| `defaultReceiptLocatorId`, `defaultReceiptLocatorCode`, `defaultReceiptLocatorName` | `Long`, `String`, `String` | Optional default receipt locator |
| `statusCode` | `String` | Active item status reference code |
| `activeFlag` | `String` | Logical active flag |

## Item Master Functional Behavior

| Area | Behavior |
|---|---|
| Code generation | Create uses the best matching active `scm_item_code_rule` for business unit, item type, category and current date. Specific BU/category rules win over global rules. |
| Manual item code | Allowed only when the matching rule has `manualCodeAllowedFlag=Y`. |
| Auto item code | Allowed only when the matching rule has `autoGenerateFlag=Y`; sequence is incremented before the generated code is returned. |
| Default receipt location | Allowed only for inventory items. Warehouse and sub-inventory are required; locator is optional. Location must be active, receivable and under the item business unit. |
| List access | Item lists are intentionally reusable by downstream modules, so backend permits several workflow permissions in addition to direct `ITEM_VIEW`. |
| Image storage | Image binary is stored outside the table through `FileStorageService`; database stores only file metadata and object key. |

## Supplier Master APIs

Supplier Master APIs use `SupplierController` with base path `/api/scm/suppliers`. The current UI page is `SupplierMasterPage` at `/supplier-master`; the summary page `/supplier-summary` also uses supplier view permission.

### Supplier Permission Notes

| Operation | Backend Permission | UI Behavior |
|---|---|---|
| Create supplier | `SUPPLIER_CREATE` | New Supplier button is visible only when `hasPermission("SUPPLIER_CREATE")` is true |
| Update supplier profile and child records | `SUPPLIER_UPDATE` | Edit action is visible when user has `SUPPLIER_UPDATE` or `SUPPLIER_UPDATE_BANK` |
| Update supplier bank details | `SUPPLIER_UPDATE_BANK` | UI allows edit with this permission, but backend `update` currently requires `SUPPLIER_UPDATE` for the full payload |
| Update supplier status | `SUPPLIER_STATUS_MANAGE` | Status action is visible only when this permission is present |
| Get/list suppliers | `SUPPLIER_VIEW` | Supplier list, supplier summary and downstream procurement/invoice lookups depend on this permission |

Active menu mappings: `SUPPLIER_MASTER` requires `SUPPLIER_CREATE`, `SUPPLIER_UPDATE` or `SUPPLIER_VIEW`; `SUPPLIER_SUMMARY` requires `SUPPLIER_VIEW`.

### Create Supplier

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/suppliers` |
| Controller method | `create` |
| Service method | `SupplierServiceImpl.create` |
| Required permission | `SUPPLIER_CREATE` |
| Frontend usage | `createSupplier(payload)` from `SupplierMasterPage` |
| DB impact | Reads active business unit and reference values; locks and increments `scm_supplier_code_sequence`; inserts `scm_supplier`, `scm_supplier_address`, `scm_supplier_contact`, `scm_supplier_bank_account` |

Request body: `CreateSupplierRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `supplierName` | `String` | Required, max 200 |
| `tradeName` | `String` | Optional, max 200 |
| `organizationEmail` | `String` | Optional email, max 150 |
| `businessUnitId` | `Long` | Required; must be active |
| `supplierTypeCode` | `String` | Required, max 100, uppercase snake-case; active `SUPPLIER_TYPE` |
| `supplierCategoryCode` | `String` | Required, max 100, uppercase snake-case; active `SUPPLIER_CATEGORY` |
| `panNumber` | `String` | Optional, max 20; if present must match Indian PAN format |
| `gstRegisteredFlag` | `String` | `Y` or `N`; defaults to `N` in service |
| `gstin` | `String` | Optional unless GST registered; must match GSTIN format and PAN segment must match `panNumber` when PAN is provided |
| `procurementEligibleFlag` | `String` | `Y` or `N`; defaults to `Y` in service |
| `statusCode` | `String` | Required; active `SUPPLIER_STATUS` |
| `addresses` | `List<SupplierAddressRequest>` | Optional list; active supplier requires one primary address |
| `contacts` | `List<SupplierContactRequest>` | Optional list |
| `bankAccounts` | `List<SupplierBankAccountRequest>` | Optional list; active procurement-eligible supplier requires one primary active bank account |

Example request:

```json
{
  "supplierName": "ABC Office Supplies Pvt Ltd",
  "tradeName": "ABC Supplies",
  "organizationEmail": "accounts@example.com",
  "businessUnitId": 10,
  "supplierTypeCode": "LOCAL",
  "supplierCategoryCode": "MATERIAL",
  "panNumber": "ABCDE1234F",
  "gstRegisteredFlag": "Y",
  "gstin": "09ABCDE1234F1Z5",
  "procurementEligibleFlag": "Y",
  "statusCode": "DRAFT",
  "addresses": [
    {
      "addressTypeCode": "REGISTERED",
      "addressLine1": "Plot 10, Industrial Area",
      "city": "Lucknow",
      "stateCode": "UP",
      "countryCode": "IN",
      "postalCode": "226001",
      "primaryFlag": "Y"
    }
  ],
  "contacts": [
    {
      "contactTypeCode": "GENERAL",
      "contactName": "Accounts Desk",
      "email": "accounts@example.com",
      "mobile": "9999999999",
      "primaryFlag": "Y"
    }
  ],
  "bankAccounts": [
    {
      "bankName": "State Bank",
      "bankAccountNumber": "1234567890",
      "ifscCode": "SBIN0000001",
      "accountHolderName": "ABC Office Supplies Pvt Ltd",
      "statusCode": "ACTIVE",
      "primaryFlag": "Y"
    }
  ]
}
```

Response data: `SupplierResponse`.

### Update Supplier

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/suppliers/{supplierId}` |
| Controller method | `update` |
| Service method | `SupplierServiceImpl.update` |
| Required permission | `SUPPLIER_UPDATE` |
| Frontend usage | `updateSupplier(supplierId, payload)` |
| DB impact | Reads `scm_supplier`; updates profile columns; deactivates current active address/contact/bank rows; inserts submitted address/contact/bank rows |

Path parameters: `supplierId`.

Request body: `UpdateSupplierRequest`. Same profile and child list fields as create, except `businessUnitId` and `statusCode` are not accepted by the update DTO. Status changes must use the status endpoint.

Important implementation note: update is replacement-style for child records. Existing active rows in `scm_supplier_address`, `scm_supplier_contact` and `scm_supplier_bank_account` are marked inactive, then the submitted child records are inserted as new active rows.

Response data: `SupplierResponse`.

### Update Supplier Status

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/suppliers/{supplierId}/status` |
| Controller method | `updateStatus` |
| Service method | `SupplierServiceImpl.updateStatus` |
| Required permission | `SUPPLIER_STATUS_MANAGE` |
| Frontend usage | `updateSupplierStatus(supplierId, payload)` |
| DB impact | Reads `scm_supplier`, active addresses and active bank accounts; validates `SUPPLIER_STATUS`; updates `scm_supplier.status_code` |

Request body: `UpdateSupplierStatusRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `statusCode` | `String` | Required, max 100, uppercase snake-case; active `SUPPLIER_STATUS` |
| `reason` | `String` | Optional, max 1000; required by service when status is not `ACTIVE` |

When changing to `ACTIVE`, the service revalidates that the supplier has a primary address. If the supplier is procurement-eligible, it also requires a primary active bank account.

Response data: `SupplierResponse`.

### Get Supplier By ID

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/suppliers/{supplierId}` |
| Controller method | `get` |
| Service method | `SupplierServiceImpl.get` |
| Required permission | `SUPPLIER_VIEW` |
| Frontend usage | Not directly used by current `suppliers.ts` client |
| DB impact | Reads `scm_supplier` joined to business unit; reads active address/contact/bank child rows |

Request body: none.

Response data: `SupplierResponse`.

### List Suppliers

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/suppliers` |
| Controller method | `getAll` |
| Service method | `SupplierServiceImpl.getAll` |
| Required permission | `SUPPLIER_VIEW` |
| Frontend usage | `getSuppliers(params?)`; downstream pages may use it for supplier dropdowns |
| DB impact | Reads active `scm_supplier` joined to `scm_business_unit`; each response maps active child rows |

Query parameters:

| Name | Type | Required | Notes |
|---|---|---|---|
| `businessUnitId` | `Long` | No | Filters by owning business unit |
| `supplierTypeCode` | `String` | No | Validated against active `SUPPLIER_TYPE` reference values |
| `statusCode` | `String` | No | Validated against active `SUPPLIER_STATUS` reference values |
| `searchText` | `String` | No | Matches supplier code, supplier name or trade name |

Response data: `List<SupplierResponse>`.

### List Suppliers Page

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/suppliers/page` |
| Controller method | `getPage` |
| Service method | `SupplierServiceImpl.getPage` |
| Required permission | `SUPPLIER_VIEW` |
| Frontend usage | `getSuppliersPage(params?)` in `SupplierMasterPage` |
| DB impact | Counts and reads active `scm_supplier` joined to `scm_business_unit`; each row response loads active address/contact/bank child rows |

Additional query parameters: `page`, `size`. The service normalizes invalid page values to `0`, defaults size to `25`, and caps size at `100`.

Response data: `PagedResponse<SupplierResponse>`.

## Supplier Child Payloads

### SupplierAddressRequest

| Field | Type | Validation / Behavior |
|---|---|---|
| `addressTypeCode` | `String` | Optional; defaults to `REGISTERED`; active `SUPPLIER_ADDRESS_TYPE` |
| `addressLine1` | `String` | Optional DTO field, but required by service when any address data is submitted |
| `addressLine2` | `String` | Optional, max 300 |
| `city` | `String` | Optional, max 100 |
| `stateCode` | `String` | Optional, max 100 |
| `countryCode` | `String` | Optional; defaults to `IN` |
| `postalCode` | `String` | Optional, max 20 |
| `gstin` | `String` | Optional, max 20 |
| `primaryFlag` | `String` | `Y` or `N`; defaults to `Y` |

### SupplierContactRequest

| Field | Type | Validation / Behavior |
|---|---|---|
| `contactTypeCode` | `String` | Optional; defaults to `GENERAL`; active `SUPPLIER_CONTACT_TYPE` |
| `contactName` | `String` | Optional DTO field, but required by service when any contact data is submitted |
| `designation` | `String` | Optional, max 150 |
| `email` | `String` | Optional email, max 150 |
| `mobile` | `String` | Optional, max 30 |
| `primaryFlag` | `String` | `Y` or `N`; defaults to `Y` |

### SupplierBankAccountRequest

| Field | Type | Validation / Behavior |
|---|---|---|
| `bankName` | `String` | Required by service when any bank data is submitted; max 150 |
| `bankBranch` | `String` | Optional, max 150 |
| `bankAccountNumber` | `String` | Required by service when bank data is submitted; max 50 |
| `ifscCode` | `String` | Required by service when bank data is submitted; max 20 |
| `accountHolderName` | `String` | Optional, max 150 |
| `statusCode` | `String` | Optional; defaults to `ACTIVE`; active `SUPPLIER_BANK_STATUS` |
| `primaryFlag` | `String` | `Y` or `N`; defaults to `Y` |

## SupplierResponse Fields

| Field | Type | Notes |
|---|---|---|
| `supplierId` | `Long` | Primary supplier ID |
| `supplierCode` | `String` | Generated as `SUP` plus 8-digit sequence |
| `supplierName`, `tradeName`, `organizationEmail` | `String` | Profile identity and contact email |
| `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Owning business unit |
| `supplierTypeCode`, `supplierCategoryCode` | `String` | Reference data classifications |
| `panNumber`, `gstRegisteredFlag`, `gstin` | `String` | Tax registration data |
| `procurementEligibleFlag` | `String` | Controls whether active supplier must have an active primary bank account |
| `statusCode`, `activeFlag` | `String` | Supplier status and logical active flag |
| `addresses` | `List<SupplierAddressResponse>` | Active child addresses ordered with primary first |
| `contacts` | `List<SupplierContactResponse>` | Active child contacts ordered with primary first |
| `bankAccounts` | `List<SupplierBankAccountResponse>` | Active child bank accounts ordered with primary first |

## Supplier Master Functional Behavior

| Area | Behavior |
|---|---|
| Supplier code generation | Create locks `scm_supplier_code_sequence` row `SUPPLIER`, increments it and emits code in `SUP00000001` style. |
| Activation readiness | `ACTIVE` suppliers require one primary address. Procurement-eligible active suppliers also require one primary active bank account. |
| PAN/GSTIN validation | PAN and GSTIN are normalized to uppercase; GSTIN is mandatory for GST-registered suppliers and must contain the same PAN segment when PAN is supplied. |
| Child row update model | Update does not patch individual child rows. It deactivates current active children and inserts the submitted child lists. |
| UI workflow | The page uses a four-step drawer: Profile, Addresses, Contacts, Banks. Separate drawers show read-only child details from table action icons. |

## Supplier Item Mapping APIs

Supplier Item Mapping APIs use `SupplierItemController` with base path `/api/scm/supplier-items`. These APIs connect active procurement-eligible suppliers to active purchasing-enabled items in the same business unit.

### Supplier Item Permission Notes

| Operation | Backend Permission | UI Behavior |
|---|---|---|
| Create mapping | `SUPPLIER_ITEM_MANAGE` | Add Item Supplier Mapping button is visible only when `hasPermission("SUPPLIER_ITEM_MANAGE")` is true |
| Update mapping | `SUPPLIER_ITEM_MANAGE` | Edit action is visible only for users with manage permission |
| Update mapping status | `SUPPLIER_ITEM_MANAGE` | Status action is visible only for users with manage permission |
| Get/list mappings | `SUPPLIER_ITEM_VIEW` | Supplier Items page and downstream purchasing/invoice lookups use supplier-item visibility |

Active menu mapping: `SUPPLIER_ITEMS` requires `SUPPLIER_ITEM_MANAGE` or `SUPPLIER_ITEM_VIEW`.

### Create Supplier Item Mapping

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/supplier-items` |
| Controller method | `create` |
| Service method | `SupplierItemServiceImpl.create` |
| Required permission | `SUPPLIER_ITEM_MANAGE` |
| Frontend usage | `createSupplierItem(payload)`; `SupplierItemMappingPage` bulk builder calls this once per selected item |
| DB impact | Reads supplier, item, UOM, reference data and business unit currency; checks duplicate mapping; inserts `scm_supplier_item`; may clear preferred flag on other active mappings for the same item |

Request body: `CreateSupplierItemRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `supplierId` | `Long` | Required; supplier must exist, be active, `ACTIVE` status and procurement eligible |
| `itemId` | `Long` | Required; item must exist, be active, `ACTIVE` status and purchasing enabled |
| `supplierItemCode` | `String` | Optional, max 100 |
| `supplierItemName` | `String` | Optional, max 200 |
| `purchaseUomId` | `Long` | Required; UOM must be active |
| `leadTimeDays` | `Integer` | Optional, minimum 0 |
| `minOrderQty` | `BigDecimal` | Optional, minimum 0 |
| `offeredUnitPrice` | `BigDecimal` | Optional, minimum 0 |
| `currencyCode` | `String` | Optional, max 10; defaults to business unit default currency, then `INR` if BU currency is blank |
| `preferredFlag` | `String` | Optional `Y` or `N`; defaults to `N`. If `Y`, other preferred mappings for the same item are cleared. |
| `statusCode` | `String` | Required, max 100, uppercase snake-case; active `SUPPLIER_ITEM_STATUS` |
| `effectiveFrom` | `LocalDate` | Required |
| `effectiveTo` | `LocalDate` | Optional; cannot be before `effectiveFrom` |

Example request:

```json
{
  "supplierId": 101,
  "itemId": 501,
  "supplierItemCode": "SUP-A4-001",
  "supplierItemName": "A4 Paper Pack",
  "purchaseUomId": 3,
  "leadTimeDays": 7,
  "minOrderQty": 10,
  "offeredUnitPrice": 275.50,
  "currencyCode": "INR",
  "preferredFlag": "Y",
  "statusCode": "ACTIVE",
  "effectiveFrom": "2026-07-08",
  "effectiveTo": null
}
```

Response data: `SupplierItemResponse`.

### Update Supplier Item Mapping

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/supplier-items/{supplierItemId}` |
| Controller method | `update` |
| Service method | `SupplierItemServiceImpl.update` |
| Required permission | `SUPPLIER_ITEM_MANAGE` |
| Frontend usage | `updateSupplierItem(supplierItemId, payload)` |
| DB impact | Reads mapping and UOM; validates status/date/duplicate; updates `scm_supplier_item`; may clear preferred flag on other active mappings for the same item |

Path parameters: `supplierItemId`.

Request body: `UpdateSupplierItemRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `supplierItemCode` | `String` | Optional, max 100 |
| `supplierItemName` | `String` | Optional, max 200 |
| `purchaseUomId` | `Long` | Required; active UOM |
| `leadTimeDays` | `Integer` | Optional, minimum 0 |
| `minOrderQty` | `BigDecimal` | Optional, minimum 0 |
| `offeredUnitPrice` | `BigDecimal` | Optional, minimum 0 |
| `currencyCode` | `String` | Optional, max 10; defaults as on create |
| `preferredFlag` | `String` | Optional `Y` or `N`; preferred active mapping clears preferred flag on other active mappings for the same item |
| `statusCode` | `String` | Required; active `SUPPLIER_ITEM_STATUS` |
| `effectiveFrom` | `LocalDate` | Required |
| `effectiveTo` | `LocalDate` | Optional; cannot be before `effectiveFrom` |
| `activeFlag` | `String` | Optional `Y` or `N`; defaults to `Y` |

Response data: `SupplierItemResponse`.

### Update Supplier Item Status

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/supplier-items/{supplierItemId}/status` |
| Controller method | `updateStatus` |
| Service method | `SupplierItemServiceImpl.updateStatus` |
| Required permission | `SUPPLIER_ITEM_MANAGE` |
| Frontend usage | `updateSupplierItemStatus(supplierItemId, payload)` |
| DB impact | Reads `scm_supplier_item`; validates `SUPPLIER_ITEM_STATUS`; updates `scm_supplier_item.status_code` |

Request body: `UpdateSupplierItemStatusRequest`

| Field | Type | Validation / Behavior |
|---|---|---|
| `statusCode` | `String` | Required, max 100, uppercase snake-case; active `SUPPLIER_ITEM_STATUS` |
| `reason` | `String` | Optional, max 1000; required by service when status is not `ACTIVE` |

Response data: `SupplierItemResponse`.

### Get Supplier Item Mapping By ID

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/supplier-items/{supplierItemId}` |
| Controller method | `get` |
| Service method | `SupplierItemServiceImpl.get` |
| Required permission | `SUPPLIER_ITEM_VIEW` |
| Frontend usage | Not directly used by current `supplierItems.ts` client |
| DB impact | Reads `scm_supplier_item` joined to supplier, item, business unit and UOM |

Request body: none.

Response data: `SupplierItemResponse`.

### List Supplier Item Mappings

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/supplier-items` |
| Controller method | `getAll` |
| Service method | `SupplierItemServiceImpl.getAll` |
| Required permission | `SUPPLIER_ITEM_VIEW` |
| Frontend usage | `getSupplierItems(params?)`; current page mainly uses the paged endpoint |
| DB impact | Reads active `scm_supplier_item` joined to supplier, item, business unit and UOM |

Query parameters:

| Name | Type | Required | Notes |
|---|---|---|---|
| `businessUnitId` | `Long` | No | Filters by item business unit |
| `supplierId` | `Long` | No | Filters by supplier |
| `itemId` | `Long` | No | Filters by item |
| `statusCode` | `String` | No | Validated against active `SUPPLIER_ITEM_STATUS` |
| `preferredFlag` | `String` | No | Must be `Y` or `N` when supplied |
| `searchText` | `String` | No | Matches supplier code/name, item code/name or supplier item code/name |

Response data: `List<SupplierItemResponse>`.

### List Supplier Item Mappings Page

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/supplier-items/page` |
| Controller method | `getPage` |
| Service method | `SupplierItemServiceImpl.getPage` |
| Required permission | `SUPPLIER_ITEM_VIEW` |
| Frontend usage | `getSupplierItemsPage(params?)` in `SupplierItemMappingPage` |
| DB impact | Counts and reads active `scm_supplier_item` using the same joins and filters as list |

Additional query parameters: `page`, `size`. The service normalizes invalid page values to `0`, defaults size to `25`, and caps size at `100`.

Response data: `PagedResponse<SupplierItemResponse>`.

## SupplierItemResponse Fields

| Field | Type | Notes |
|---|---|---|
| `supplierItemId` | `Long` | Mapping primary key |
| `supplierId`, `supplierCode`, `supplierName` | `Long`, `String`, `String` | Supplier side of the mapping |
| `itemId`, `itemCode`, `itemName` | `Long`, `String`, `String` | Item side of the mapping |
| `businessUnitId`, `businessUnitCode`, `businessUnitName` | `Long`, `String`, `String` | Derived from item business unit |
| `itemTypeCode` | `String` | Item classification |
| `supplierItemCode`, `supplierItemName` | `String` | Optional supplier catalog identifiers |
| `purchaseUomId`, `purchaseUomCode`, `purchaseUomName` | `Long`, `String`, `String` | Purchase UOM for this supplier-item combination |
| `leadTimeDays` | `Integer` | Optional supplier lead time |
| `minOrderQty` | `BigDecimal` | Optional minimum order quantity |
| `offeredUnitPrice` | `BigDecimal` | Optional offered unit price |
| `currencyCode` | `String` | Pricing currency |
| `preferredFlag` | `String` | `Y` when this is the preferred supplier mapping for the item |
| `statusCode` | `String` | Supplier item mapping status |
| `effectiveFrom`, `effectiveTo` | `LocalDate` | Validity window |
| `activeFlag` | `String` | Logical active flag |

## Supplier Item Mapping Functional Behavior

| Area | Behavior |
|---|---|
| Supplier eligibility | Supplier must be active, `ACTIVE` status and procurement eligible. |
| Item eligibility | Item must be active, `ACTIVE` status and purchasing enabled. |
| Business unit consistency | Supplier and item must belong to the same business unit. |
| Duplicate protection | The same supplier, item and purchase UOM combination cannot be duplicated. |
| Preferred supplier | When a mapping is preferred, the service clears preferred flag from other active mappings for the same item. |
| Currency default | If `currencyCode` is blank, the service uses business unit default currency; if unavailable, it uses `INR`. |
| Bulk UI behavior | The React page lets a user select one supplier and many items; it calls the single-create endpoint once per selected item. |

## Master Lifecycle And Eligibility

```mermaid
flowchart TB
  DRAFT[Draft / Incomplete Master] --> READY{Activation Requirements Met?}
  READY -->|No| REJECT[Reject Activation]
  READY -->|Yes| ACTIVE[ACTIVE]
  ACTIVE --> USE[Eligible For New Transactions]
  ACTIVE -->|Status Change With Reason| BLOCKED[Blocked / Inactive]
  BLOCKED --> HISTORY[Historical Documents Remain Readable]
  BLOCKED -->|Requirements Revalidated| ACTIVE
```

Status is a business lifecycle dimension; `activeFlag` is a logical-row dimension. Consuming services commonly require both `activeFlag=Y` and status `ACTIVE`. A row can therefore still exist and be returned to administrative views while being ineligible for new transactions.

## Item Operational Semantics

### Code Allocation

Item creation always resolves a matching active item-code rule for the current date and item scope. The rule controls whether manual and/or generated codes are allowed.

```mermaid
flowchart TB
  CREATE[Create Item] --> RULE[Lock Best Matching Active Rule]
  RULE --> MODE{Auto Generate?}
  MODE -->|Yes| ALLOW_AUTO{Rule Allows Auto?}
  ALLOW_AUTO -->|No| REJECT_AUTO[Reject]
  ALLOW_AUTO -->|Yes| SEQ[Increment Rule Sequence]
  SEQ --> BUILD[Build Prefix / Type / Category / Date / Sequence]
  MODE -->|No| ALLOW_MANUAL{Rule Allows Manual?}
  ALLOW_MANUAL -->|No| REJECT_MANUAL[Reject]
  ALLOW_MANUAL -->|Yes| VALIDATE[Validate Supplied Code]
  BUILD --> INSERT[Insert Item]
  VALIDATE --> INSERT
```

The mapper selects the matching rule for update, allowing sequence allocation to be coordinated transactionally. Clients must never derive the next sequence or retry with a guessed item code. A failed create can consume no committed sequence when the database transaction rolls back, but callers should still treat generated codes as server-owned.

### Item Eligibility Rules

| Concern | Enforcement |
|---|---|
| Business unit | Must be active |
| Item type | Must be an active `ITEM_TYPE` reference |
| Category | Must be active and match the item type |
| Primary UOM | Must be active |
| Stock quantities | Non-negative; maximum cannot be below minimum |
| Default receipt location | Inventory item only; active receivable warehouse/sub-inventory/locator hierarchy in the same BU |
| Activation/blocking | `ITEM_ACTIVATE` for `ACTIVE`; `ITEM_BLOCK` and reason for other statuses |
| Purchasing use | Requires `purchasingEnabledFlag=Y` in consuming supplier/purchasing flows |
| Asset registration | Requires appropriate item flags and downstream asset permission |

Changing item flags or category/UOM after transactions exist can affect future eligibility but does not transform historical lines. Review open documents and stock before such changes.

### Image Storage Contract

| Rule | Behavior |
|---|---|
| Upload content | `multipart/form-data` part named `file` |
| Allowed media | MIME type must start with `image/` |
| Size | Configurable; local storage default is 5,242,880 bytes (5 MiB) |
| Object path | Stored under `items/{itemId}` with sanitized original name and UUID prefix |
| Database | Stores file name, object key, MIME type and size |
| Download | Inline binary response with stored MIME type |
| Delete | Removes storage object and clears database metadata |

!!! caution "Filesystem and database are not one transaction"
    Local file operations cannot participate in the database transaction. Upload deletes an existing object before storing the replacement; a storage failure can leave database metadata pointing to a missing old object until repaired. Production storage and replacement procedures should use durable object storage or a staged-write/swap strategy.

The optional `image` metadata object in JSON create/update is not a binary upload and should not be trusted as proof that an object exists. The normal UI uses the dedicated multipart endpoint.

## Supplier Operational Semantics

### Activation Readiness

An active supplier requires one primary address. If `procurementEligibleFlag=Y`, it also requires one primary bank account whose own status is `ACTIVE`. GST-registered suppliers require a valid GSTIN; when PAN is supplied, the GSTIN PAN segment must match it.

```mermaid
flowchart TB
  SUPPLIER[Supplier Profile] --> ADDRESS{Primary Address?}
  ADDRESS -->|No| REJECT[Reject ACTIVE Status]
  ADDRESS -->|Yes| ELIGIBLE{Procurement Eligible?}
  ELIGIBLE -->|No| ACTIVE[Allow ACTIVE]
  ELIGIBLE -->|Yes| BANK{Primary ACTIVE Bank?}
  BANK -->|No| REJECT
  BANK -->|Yes| ACTIVE
```

### Supplier Code Sequence

Supplier creation locks sequence key `SUPPLIER`, requires it to be configured, increments it and emits `SUP` plus an eight-digit number. Missing sequence configuration, duplicate generated code or failed increment returns `409 Conflict`. The client cannot supply or reserve a supplier code.

### Child Replacement Model

Supplier update replaces all active addresses, contacts and bank accounts:

1. validate the complete submitted profile and child sets;
2. update supplier profile;
3. deactivate all currently active child rows;
4. insert the submitted child rows as new records; and
5. return only active children.

Omitting a child from the update payload removes it from the active set. Clients must load, edit and submit the complete intended child collections. Child primary keys are not stable across replacement and should not be cached as durable external identifiers.

!!! warning "Bank permission mismatch"
    The UI can expose supplier edit when the user has `SUPPLIER_UPDATE_BANK`, but the only backend update endpoint requires `SUPPLIER_UPDATE` for the full supplier payload. There is no bank-only controller method. Until a dedicated bank endpoint or backend permission branch is added, `SUPPLIER_UPDATE_BANK` alone can produce a visible edit action followed by `403`.

## Supplier-Item Mapping Semantics

A mapping is eligible only when supplier and item are active, the supplier is procurement eligible, the item is purchasing enabled, both belong to the same BU, the purchase UOM is active and dates are valid.

| Rule | Effect |
|---|---|
| Duplicate key | Same supplier, item and purchase UOM combination is rejected |
| Currency default | Request currency, else BU default currency, else `INR` |
| Preferred mapping | Setting `preferredFlag=Y` clears preferred on other active mappings for the item |
| Effective dates | `effectiveTo` cannot precede `effectiveFrom` |
| Non-active status | Requires a reason through status endpoint |
| Mapping update | Supplier and item identity remain fixed; commercial terms/UOM/status/dates can change |
| Bulk UI | Performs multiple single-record creates; it is not one atomic bulk API |

!!! caution "Bulk UI partial completion"
    When the UI creates mappings for several selected items, one request can fail after earlier requests succeeded. The client should report per-item outcomes and refresh the list; retry only failed items to avoid duplicate conflicts.

## Read And Lookup Behavior

| API | Read Model |
|---|---|
| Item detail/image | Requires direct `ITEM_VIEW` |
| Item list/page | Allows `ITEM_VIEW` or selected consuming permissions for operational lookup |
| Supplier detail/list/page | Requires `SUPPLIER_VIEW` |
| Supplier-item detail/list/page | Requires `SUPPLIER_ITEM_VIEW` |

Reusable item-list access is intentional for fulfillment, receiving, transfer, adjustment, count and asset workflows. It does not grant item create/update/status/image authority. Frontend item selection should use the standard lookup component and server filters rather than loading an unbounded list.

## Error And Conflict Guide

| HTTP Status | Common Master Data Cause |
|---|---|
| `400 Bad Request` | Bean validation, invalid reference code/flag, PAN/GSTIN format, date order or quantity rule |
| `401 Unauthorized` | Missing/invalid bearer token |
| `403 Forbidden` | Missing domain permission or inaccessible BU/location |
| `404 Not Found` | Item, supplier, mapping, category, UOM, rule, file or location not found |
| `409 Conflict` | Missing/duplicate sequence, duplicate code/mapping, no active code rule or failed update |
| `500 Internal Server Error` | Unhandled database/storage failure |

Binary image responses do not use the JSON wrapper. Spring Security failures may also occur before the controller and return OAuth2-style errors rather than `ApiResponse`.

## Safe Master Change Procedure

1. Load the complete current master and dependent child data.
2. Identify open transactions and cross-master mappings.
3. Verify reference, BU, category, UOM and location dependencies.
4. For supplier updates, submit complete intended child collections.
5. Apply one bounded change using the correct write permission.
6. Reload the master and paged list.
7. Verify downstream lookup eligibility.
8. Test one allowed new transaction and one prohibited case.
9. For images, verify both metadata and binary download.
10. Record/review the business reason for non-active status changes.

## Verification Matrix

| Scenario | Expected Result |
|---|---|
| Item create has no matching active code rule | `409 Conflict` |
| Manual code requested but rule disallows it | Request rejected |
| Category item type differs from item type | Request rejected |
| Default receipt location belongs to another BU or is non-receivable | Request rejected |
| Non-image or oversized item file uploaded | Request rejected |
| User has item-list consuming permission only | List succeeds; detail/update/image endpoints remain restricted |
| Active supplier lacks primary address | Activation rejected |
| Procurement-eligible active supplier lacks active primary bank | Activation rejected |
| GSTIN PAN segment differs from PAN | Request rejected |
| Supplier update omits existing contact | Contact becomes inactive after replacement |
| User has only `SUPPLIER_UPDATE_BANK` | Current full update returns `403`; known mismatch |
| Supplier and item belong to different BUs | Mapping rejected |
| Second mapping set preferred for same item | Earlier active preferred flags are cleared |
| Multi-item UI create partly fails | Earlier mappings remain; refresh and retry failures only |
| Page size exceeds 100 | Normalized to 100 |

## Evidence Sources

| Evidence | Source |
|---|---|
| Item endpoints | `ItemMasterController.java` |
| Item permissions, validations and behavior | `ItemMasterServiceImpl.java` |
| Item SQL and DB impact | `ItemMasterMapper.java` |
| Item request/response DTOs | `CreateItemRequest.java`, `UpdateItemRequest.java`, `UpdateItemStatusRequest.java`, `ItemImageRequest.java`, `DefaultReceiptLocationRequest.java`, `ItemResponse.java` |
| Item frontend API usage | `src/api/scm/items.ts` |
| Item frontend workflow and UI permissions | `src/pages/ItemMasterPage.tsx`, `src/types/itemMaster.ts` |
| Item image storage | `storage/FileStorageService.java`, `storage/LocalFileStorageService.java`, `storage/ScmStorageProperties.java` |
| Supplier endpoints | `SupplierController.java` |
| Supplier permissions, validations and behavior | `SupplierServiceImpl.java` |
| Supplier SQL and DB impact | `SupplierMapper.java` |
| Supplier request/response DTOs | `dto/supplier/*.java` |
| Supplier frontend API usage | `src/api/scm/suppliers.ts` |
| Supplier frontend workflow and UI permissions | `src/pages/SupplierMasterPage.tsx`, `src/pages/supplier-master/SupplierMasterComponents.tsx`, `src/types/supplier.ts` |
| Supplier item endpoints | `SupplierItemController.java` |
| Supplier item permissions, validations and behavior | `SupplierItemServiceImpl.java` |
| Supplier item SQL and DB impact | `SupplierItemMapper.java` |
| Supplier item request/response DTOs | `dto/supplieritem/*.java` |
| Supplier item frontend API usage | `src/api/scm/supplierItems.ts` |
| Supplier item frontend workflow and UI permissions | `src/pages/SupplierItemMappingPage.tsx`, `src/types/supplierItem.ts` |
| Active menu and role mappings | `.internal/scm/SCM_active_menu_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_matrix.md`, `.internal/scm/SCM_active_role_permission_details.md` |
| Platform and error contracts | `config/SecurityConfig.java`, `common/ApiResponse.java`, `exception/GlobalExceptionHandler.java` |

## Related Pages

- [Foundation APIs](foundation-apis.md)
- [SCM Roles, Permissions And Navigation](roles-and-permissions.md)
- [SCM Security APIs](security-apis.md)
- [SCM Configuration Reference](configuration.md)
- [Transaction API Index](transaction-apis.md)
- [SCM Frontend Guide](frontend.md)
- [UNIF SCM Service](services/unif-scm-service.md)
