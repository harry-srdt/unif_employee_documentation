# SCM Active Menu Permission Matrix

Generated from the live `unif_scm_pre` database using only active menu items, active permissions and active menu-permission links.

| Menu Code | Label | Type | Route | Match | Parent | Active Permissions |
|---|---|---|---|---|---|---|
| `DASHBOARD` | Dashboard | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `DASHBOARD_DEPARTMENT_USER` | Department User Dashboard | `PAGE` | `/dashboard/department` | `EXACT` | `DASHBOARD` | `ASSET_REQUEST_CREATE`, `STOCK_REQUEST_CREATE` |
| `MY_APPROVALS` | My Approvals | `PAGE` | `/approvals/my-tasks` | `EXACT` | `NULL` | `WORKFLOW_APPROVE` |
| `FOUNDATION` | Foundation | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `REFERENCE_DATA` | Reference Data | `PAGE` | `/reference-data` | `EXACT` | `FOUNDATION` | `REFERENCE_VALUE_MANAGE` |
| `BUSINESS_UNITS` | Business Units | `PAGE` | `/business-units` | `EXACT` | `FOUNDATION` | `BUSINESS_UNIT_MANAGE` |
| `DOCUMENT_NUMBERING` | Document Numbering | `PAGE` | `/document-numbering-rules` | `EXACT` | `FOUNDATION` | `BUSINESS_UNIT_MANAGE` |
| `MANAGE_CALENDAR` | Manage Calendar | `PAGE` | `/manage-calendar` | `EXACT` | `FOUNDATION` | `CALENDAR_MANAGE`, `CALENDAR_VIEW` |
| `UOM` | UOM | `PAGE` | `/uoms` | `EXACT` | `FOUNDATION` | `UOM_MANAGE`, `UOM_VIEW` |
| `ITEM_CATEGORIES` | Item Categories | `PAGE` | `/item-categories` | `EXACT` | `FOUNDATION` | `ITEM_CATEGORY_MANAGE`, `ITEM_CATEGORY_VIEW` |
| `ITEM_CODE_RULES` | Item Code Rules | `PAGE` | `/item-code-rules` | `EXACT` | `FOUNDATION` | `ITEM_CODE_RULE_MANAGE`, `ITEM_CODE_RULE_VIEW` |
| `SECURITY` | Security | `PAGE` | `/security` | `EXACT` | `FOUNDATION` | `SECURITY_ACCESS_MANAGE`, `SECURITY_PERMISSION_READ`, `SECURITY_ROLE_READ`, `SECURITY_USER_READ` |
| `EMPLOYEE_DIRECTORY` | Employee Directory | `PAGE` | `/employee-directory` | `EXACT` | `FOUNDATION` | `SECURITY_ACCESS_MANAGE`, `SECURITY_USER_READ` |
| `APPROVAL_WORKFLOW` | Approval Workflow | `PAGE` | `/approval-workflow` | `EXACT` | `FOUNDATION` | `APPROVAL_RULE_MANAGE`, `APPROVAL_RULE_VIEW` |
| `APPROVAL_REGISTRY` | Approval Registry | `PAGE` | `/approval-registry` | `EXACT` | `FOUNDATION` | `APPROVAL_REGISTRY_MANAGE`, `APPROVAL_REGISTRY_VIEW` |
| `MENU_ADMINISTRATION` | Menu Administration | `PAGE` | `/menu-administration` | `EXACT` | `FOUNDATION` | `SCM_MENU_MANAGE`, `SCM_MENU_VIEW` |
| `MASTERS` | Masters | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `ITEM_MASTER` | Items | `PAGE` | `/item-master` | `EXACT` | `MASTERS` | `ITEM_CREATE`, `ITEM_UPDATE`, `ITEM_VIEW` |
| `SUPPLIER_SUMMARY` | Supplier Summary | `PAGE` | `/supplier-summary` | `EXACT` | `MASTERS` | `SUPPLIER_VIEW` |
| `SUPPLIER_MASTER` | Suppliers | `PAGE` | `/supplier-master` | `EXACT` | `MASTERS` | `SUPPLIER_CREATE`, `SUPPLIER_UPDATE`, `SUPPLIER_VIEW` |
| `SUPPLIER_ITEMS` | Supplier Items | `PAGE` | `/supplier-items` | `EXACT` | `MASTERS` | `SUPPLIER_ITEM_MANAGE`, `SUPPLIER_ITEM_VIEW` |
| `PURCHASING` | Purchasing | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `PURCHASE_REQUISITIONS` | Purchase Requisitions | `PAGE` | `/purchasing/requisitions` | `EXACT` | `PURCHASING` | `PR_CREATE`, `PR_SUBMIT`, `PR_UPDATE`, `PR_VIEW` |
| `PURCHASE_ORDERS` | Purchase Orders | `PAGE` | `/purchasing/orders` | `EXACT` | `PURCHASING` | `PO_AMEND`, `PO_CREATE`, `PO_ISSUE`, `PO_SUBMIT`, `PO_UPDATE`, `PO_VIEW` |
| `INVENTORY` | Inventory | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `INVENTORY_SETUP_GROUP` | Setup | `GROUP` | `NULL` | `EXACT` | `INVENTORY` |  |
| `INVENTORY_TRANSACTIONS_GROUP` | Transactions | `GROUP` | `NULL` | `EXACT` | `INVENTORY` |  |
| `INVENTORY_REPORTS_GROUP` | Reports | `GROUP` | `NULL` | `EXACT` | `INVENTORY` |  |
| `INVENTORY_SETUP` | Inventory Setup | `PAGE` | `/inventory/setup` | `EXACT` | `INVENTORY_SETUP_GROUP` | `INVENTORY_SETUP_MANAGE`, `INVENTORY_SETUP_VIEW` |
| `GOODS_RECEIPTS` | Goods Receipts | `PAGE` | `/inventory/goods-receipts` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `GRN_CREATE`, `GRN_VIEW` |
| `STOCK_REQUESTS` | Stock Requests | `PAGE` | `/inventory/stock-requests` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `STOCK_REQUEST_APPROVE`, `STOCK_REQUEST_CREATE`, `STOCK_REQUEST_VIEW` |
| `STOCK_REQUEST_FULFILMENT` | Stock Request Fulfilment | `PAGE` | `/inventory/stock-request-fulfillment` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `STOCK_REQUEST_FULFILL` |
| `TRANSFERS` | Transfers | `PAGE` | `/inventory/transfers` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `INVENTORY_TRANSFER`, `INVENTORY_TRANSFER_CREATE`, `INVENTORY_TRANSFER_VIEW` |
| `STOCK_ADJUSTMENTS` | Stock Adjustments | `PAGE` | `/inventory/stock-adjustments` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `INVENTORY_ADJUSTMENT`, `INVENTORY_ADJUSTMENT_CREATE`, `INVENTORY_ADJUSTMENT_VIEW` |
| `PHYSICAL_STOCK_COUNT` | Physical Stock Count | `PAGE` | `/inventory/physical-counts` | `EXACT` | `INVENTORY_TRANSACTIONS_GROUP` | `PHYSICAL_COUNT_ADJUST`, `PHYSICAL_COUNT_CREATE`, `PHYSICAL_COUNT_VIEW` |
| `STOCK_ON_HAND` | Stock On Hand | `PAGE` | `/inventory/stock-on-hand` | `EXACT` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_STOCK_VIEW` |
| `ISSUE_HISTORY` | Issue History | `PAGE` | `/inventory/issue-history` | `EXACT` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_ISSUE_VIEW` |
| `INVENTORY_DASHBOARD` | Inventory Dashboard | `PAGE` | `/inventory` | `EXACT` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_STOCK_VIEW`, `REPORT_VIEW` |
| `ASSET_MANAGEMENT` | Asset Management | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `ASSET_REGISTER` | Asset Register | `PAGE` | `/assets/register` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_REGISTER`, `ASSET_VIEW` |
| `ASSET_REQUESTS` | Asset Requests | `PAGE` | `/assets/requests` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_REQUEST_CREATE`, `ASSET_REQUEST_VIEW` |
| `ASSET_REQUEST_FULFILMENT` | Asset Request Fulfilment | `PAGE` | `/assets/request-fulfillment` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_REQUEST_FULFILL` |
| `ASSET_CUSTODY` | Asset Custody | `PAGE` | `/assets/assignments` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_ASSIGN`, `ASSET_VIEW` |
| `ASSET_MAINTENANCE` | Asset Maintenance | `PAGE` | `/assets/maintenance` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_MAINTENANCE_MANAGE`, `ASSET_MAINTENANCE_VIEW` |
| `AMC_CONTRACTS` | AMC Contracts | `PAGE` | `/assets/amc-contracts` | `EXACT` | `ASSET_MANAGEMENT` | `AMC_CONTRACT_MANAGE`, `AMC_CONTRACT_VIEW` |
| `ASSET_ACKNOWLEDGEMENTS` | Asset Acknowledgements | `PAGE` | `/assets/acknowledgements` | `EXACT` | `ASSET_MANAGEMENT` | `ASSET_ACCEPT` |
| `PAYABLES` | Payables | `GROUP` | `NULL` | `EXACT` | `NULL` |  |
| `SUPPLIER_INVOICES` | Supplier Invoices | `PAGE` | `/payables/invoices` | `EXACT` | `PAYABLES` | `INVOICE_CREATE`, `INVOICE_SUBMIT`, `INVOICE_VIEW`, `PAYMENT_UPDATE` |
