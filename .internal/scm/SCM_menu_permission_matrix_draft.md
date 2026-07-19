# SCM Menu Permission Matrix Draft

Generated from the `scm_menu_permission` insert block in `031_scm_navigation_menu_manual.sql`. Later role-separation scripts may deactivate or add mappings, so this must be reconciled before final documentation.

| Menu Code | Label | Type | Route | Parent | Permissions |
|---|---|---|---|---|---|
| `DASHBOARD` | Dashboard | `GROUP` | `` | `` |  |
| `DASHBOARD_DEPARTMENT_USER` | Department User Dashboard | `PAGE` | `/dashboard/department` | `DASHBOARD` | `STOCK_REQUEST_CREATE`, `ASSET_REQUEST_CREATE` |
| `MY_APPROVALS` | My Approvals | `PAGE` | `/approvals/my-tasks` | `` | `WORKFLOW_APPROVE` |
| `FOUNDATION` | Foundation | `GROUP` | `` | `` |  |
| `REFERENCE_DATA` | Reference Data | `PAGE` | `/reference-data` | `FOUNDATION` | `REFERENCE_VALUE_MANAGE` |
| `BUSINESS_UNITS` | Business Units | `PAGE` | `/business-units` | `FOUNDATION` | `BUSINESS_UNIT_MANAGE` |
| `DOCUMENT_NUMBERING` | Document Numbering | `PAGE` | `/document-numbering-rules` | `FOUNDATION` | `BUSINESS_UNIT_MANAGE` |
| `MANAGE_CALENDAR` | Manage Calendar | `PAGE` | `/manage-calendar` | `FOUNDATION` | `CALENDAR_VIEW`, `CALENDAR_MANAGE` |
| `UOM` | UOM | `PAGE` | `/uoms` | `FOUNDATION` | `UOM_VIEW`, `UOM_MANAGE` |
| `ITEM_CATEGORIES` | Item Categories | `PAGE` | `/item-categories` | `FOUNDATION` | `ITEM_CATEGORY_VIEW`, `ITEM_CATEGORY_MANAGE` |
| `ITEM_CODE_RULES` | Item Code Rules | `PAGE` | `/item-code-rules` | `FOUNDATION` | `ITEM_CODE_RULE_VIEW`, `ITEM_CODE_RULE_MANAGE` |
| `SECURITY` | Security | `PAGE` | `/security` | `FOUNDATION` | `SECURITY_USER_READ`, `SECURITY_ROLE_READ`, `SECURITY_PERMISSION_READ`, `SECURITY_ACCESS_MANAGE` |
| `EMPLOYEE_DIRECTORY` | Employee Directory | `PAGE` | `/employee-directory` | `FOUNDATION` | `SECURITY_USER_READ`, `SECURITY_ACCESS_MANAGE` |
| `APPROVAL_WORKFLOW` | Approval Workflow | `PAGE` | `/approval-workflow` | `FOUNDATION` | `APPROVAL_RULE_VIEW`, `APPROVAL_RULE_MANAGE` |
| `APPROVAL_REGISTRY` | Approval Registry | `PAGE` | `/approval-registry` | `FOUNDATION` | `APPROVAL_REGISTRY_VIEW`, `APPROVAL_REGISTRY_MANAGE` |
| `MASTERS` | Masters | `GROUP` | `` | `` |  |
| `ITEM_MASTER` | Items | `PAGE` | `/item-master` | `MASTERS` | `ITEM_VIEW`, `ITEM_CREATE`, `ITEM_UPDATE` |
| `SUPPLIER_SUMMARY` | Supplier Summary | `PAGE` | `/supplier-summary` | `MASTERS` | `SUPPLIER_VIEW` |
| `SUPPLIER_MASTER` | Suppliers | `PAGE` | `/supplier-master` | `MASTERS` | `SUPPLIER_VIEW`, `SUPPLIER_CREATE`, `SUPPLIER_UPDATE` |
| `SUPPLIER_ITEMS` | Supplier Items | `PAGE` | `/supplier-items` | `MASTERS` | `SUPPLIER_ITEM_VIEW`, `SUPPLIER_ITEM_MANAGE` |
| `PURCHASING` | Purchasing | `GROUP` | `` | `` |  |
| `PURCHASE_REQUISITIONS` | Purchase Requisitions | `PAGE` | `/purchasing/requisitions` | `PURCHASING` | `PR_VIEW`, `PR_CREATE`, `PR_UPDATE`, `PR_SUBMIT` |
| `PURCHASE_ORDERS` | Purchase Orders | `PAGE` | `/purchasing/orders` | `PURCHASING` | `PO_VIEW`, `PO_CREATE`, `PO_UPDATE`, `PO_SUBMIT`, `PO_AMEND`, `PO_ISSUE` |
| `INVENTORY` | Inventory | `GROUP` | `` | `` |  |
| `INVENTORY_SETUP_GROUP` | Setup | `GROUP` | `` | `INVENTORY` |  |
| `INVENTORY_SETUP` | Inventory Setup | `PAGE` | `/inventory/setup` | `INVENTORY_SETUP_GROUP` | `INVENTORY_SETUP_VIEW`, `INVENTORY_SETUP_MANAGE` |
| `INVENTORY_TRANSACTIONS_GROUP` | Transactions | `GROUP` | `` | `INVENTORY` |  |
| `GOODS_RECEIPTS` | Goods Receipts | `PAGE` | `/inventory/goods-receipts` | `INVENTORY_TRANSACTIONS_GROUP` | `GRN_VIEW`, `GRN_CREATE`, `GOODS_RECEIPT_CREATE` |
| `STOCK_REQUESTS` | Stock Requests | `PAGE` | `/inventory/stock-requests` | `INVENTORY_TRANSACTIONS_GROUP` | `STOCK_REQUEST_VIEW`, `STOCK_REQUEST_CREATE`, `STOCK_REQUEST_APPROVE` |
| `STOCK_REQUEST_FULFILMENT` | Stock Request Fulfilment | `PAGE` | `/inventory/stock-request-fulfillment` | `INVENTORY_TRANSACTIONS_GROUP` | `STOCK_REQUEST_FULFILL` |
| `TRANSFERS` | Transfers | `PAGE` | `/inventory/transfers` | `INVENTORY_TRANSACTIONS_GROUP` | `INVENTORY_TRANSFER_VIEW`, `INVENTORY_TRANSFER_CREATE`, `INVENTORY_TRANSFER` |
| `STOCK_ADJUSTMENTS` | Stock Adjustments | `PAGE` | `/inventory/stock-adjustments` | `INVENTORY_TRANSACTIONS_GROUP` | `INVENTORY_ADJUSTMENT_VIEW`, `INVENTORY_ADJUSTMENT_CREATE`, `INVENTORY_ADJUSTMENT` |
| `PHYSICAL_STOCK_COUNT` | Physical Stock Count | `PAGE` | `/inventory/physical-counts` | `INVENTORY_TRANSACTIONS_GROUP` | `PHYSICAL_COUNT_VIEW`, `PHYSICAL_COUNT_CREATE`, `PHYSICAL_COUNT_ADJUST` |
| `INVENTORY_REPORTS_GROUP` | Reports | `GROUP` | `` | `INVENTORY` |  |
| `STOCK_ON_HAND` | Stock On Hand | `PAGE` | `/inventory/stock-on-hand` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_STOCK_VIEW` |
| `ISSUE_HISTORY` | Issue History | `PAGE` | `/inventory/issue-history` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_ISSUE_VIEW` |
| `INVENTORY_DASHBOARD` | Inventory Dashboard | `PAGE` | `/inventory` | `INVENTORY_REPORTS_GROUP` | `INVENTORY_STOCK_VIEW`, `REPORT_VIEW` |
| `ASSET_MANAGEMENT` | Asset Management | `GROUP` | `` | `` |  |
| `ASSET_REGISTER` | Asset Register | `PAGE` | `/assets/register` | `ASSET_MANAGEMENT` | `ASSET_VIEW`, `ASSET_REGISTER` |
| `ASSET_REQUESTS` | Asset Requests | `PAGE` | `/assets/requests` | `ASSET_MANAGEMENT` | `ASSET_REQUEST_VIEW`, `ASSET_REQUEST_CREATE` |
| `ASSET_REQUEST_FULFILMENT` | Asset Request Fulfilment | `PAGE` | `/assets/request-fulfillment` | `ASSET_MANAGEMENT` | `ASSET_REQUEST_FULFILL` |
| `ASSET_CUSTODY` | Asset Custody | `PAGE` | `/assets/assignments` | `ASSET_MANAGEMENT` | `ASSET_VIEW`, `ASSET_ASSIGN` |
| `ASSET_MAINTENANCE` | Asset Maintenance | `PAGE` | `/assets/maintenance` | `ASSET_MANAGEMENT` | `ASSET_MAINTENANCE_VIEW`, `ASSET_MAINTENANCE_MANAGE` |
| `AMC_CONTRACTS` | AMC Contracts | `PAGE` | `/assets/amc-contracts` | `ASSET_MANAGEMENT` | `AMC_CONTRACT_VIEW`, `AMC_CONTRACT_MANAGE` |
| `ASSET_ACKNOWLEDGEMENTS` | Asset Acknowledgements | `PAGE` | `/assets/acknowledgements` | `ASSET_MANAGEMENT` | `ASSET_ACCEPT` |
| `PAYABLES` | Payables | `GROUP` | `` | `` |  |
| `SUPPLIER_INVOICES` | Supplier Invoices | `PAGE` | `/payables/invoices` | `PAYABLES` | `INVOICE_VIEW`, `INVOICE_CREATE`, `INVOICE_SUBMIT`, `PAYMENT_UPDATE` |
