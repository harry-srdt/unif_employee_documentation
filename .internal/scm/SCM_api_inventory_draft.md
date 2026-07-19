# SCM API Inventory Draft

Generated from backend controller annotations. This is a discovery artifact; each API still needs DTO, role/permission, frontend usage and DB impact verification.

| Controller | Method | Path | Handler | Return Type | Source Line |
|---|---|---|---|---|---|
| `ApprovalRegistryController` | `GET` | `/api/scm/approval-registry/transactions` | `getTransactions` | `ApiResponse<List<ApprovalTransactionRegistryResponse>>` | `33` |
| `ApprovalRegistryController` | `GET` | `/api/scm/approval-registry/transactions/{approvalTransactionRegistryId}` | `getTransaction` | `ApiResponse<ApprovalTransactionRegistryResponse>` | `42` |
| `ApprovalRegistryController` | `POST` | `/api/scm/approval-registry/transactions` | `createTransaction` | `ApiResponse<ApprovalTransactionRegistryResponse>` | `47` |
| `ApprovalRegistryController` | `PUT` | `/api/scm/approval-registry/transactions/{approvalTransactionRegistryId}` | `updateTransaction` | `ApiResponse<ApprovalTransactionRegistryResponse>` | `53` |
| `ApprovalRegistryController` | `POST` | `/api/scm/approval-registry/transactions/{approvalTransactionRegistryId}/criteria-fields` | `createCriteriaField` | `ApiResponse<ApprovalTransactionCriteriaFieldResponse>` | `59` |
| `ApprovalRegistryController` | `PUT` | `/api/scm/approval-registry/criteria-fields/{criteriaFieldId}` | `updateCriteriaField` | `ApiResponse<ApprovalTransactionCriteriaFieldResponse>` | `66` |
| `ApprovalRegistryController` | `POST` | `/api/scm/approval-registry/transactions/{approvalTransactionRegistryId}/validate` | `validateTransaction` | `ApiResponse<ApprovalRegistryValidationResponse>` | `72` |
| `ApprovalRuleController` | `POST` | `/api/scm/approval-rules` | `create` | `ApiResponse<ApprovalRuleResponse>` | `31` |
| `ApprovalRuleController` | `PUT` | `/api/scm/approval-rules/{approvalRuleId}` | `update` | `ApiResponse<ApprovalRuleResponse>` | `37` |
| `ApprovalRuleController` | `GET` | `/api/scm/approval-rules/setup-options` | `getSetupOptions` | `ApiResponse<List<Map<String, Object>>>` | `43` |
| `ApprovalRuleController` | `GET` | `/api/scm/approval-rules/criteria-fields` | `getCriteriaFields` | `ApiResponse<List<ApprovalCriteriaFieldResponse>>` | `48` |
| `ApprovalRuleController` | `GET` | `/api/scm/approval-rules/{approvalRuleId}` | `get` | `ApiResponse<ApprovalRuleResponse>` | `54` |
| `ApprovalRuleController` | `GET` | `/api/scm/approval-rules` | `getAll` | `ApiResponse<List<ApprovalRuleResponse>>` | `59` |
| `ApprovalTaskController` | `GET` | `/api/scm/approvals/my-tasks` | `myTasks` | `ApiResponse<List<ApprovalTaskResponse>>` | `20` |
| `ApprovalTaskController` | `GET` | `/api/scm/approvals/transactions/{moduleName}/{transactionTypeCode}/{transactionId}/tasks` | `transactionTasks` | `ApiResponse<List<ApprovalTaskResponse>>` | `25` |
| `ApprovalTaskController` | `POST` | `/api/scm/approvals/tasks/{taskId}/approve` | `approve` | `ApiResponse<ApprovalTaskResponse>` | `30` |
| `ApprovalTaskController` | `POST` | `/api/scm/approvals/tasks/{taskId}/pushback` | `pushback` | `ApiResponse<ApprovalTaskResponse>` | `35` |
| `ApprovalTaskController` | `POST` | `/api/scm/approvals/tasks/{taskId}/reject` | `reject` | `ApiResponse<ApprovalTaskResponse>` | `40` |
| `AssetManagementController` | `GET` | `/api/scm/assets/stock` | `stock` | `ApiResponse<List<Map<String, Object>>>` | `23` |
| `AssetManagementController` | `GET` | `/api/scm/assets/stock/page` | `stockPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `24` |
| `AssetManagementController` | `POST` | `/api/scm/assets/register` | `register` | `ApiResponse<List<Map<String, Object>>>` | `25` |
| `AssetManagementController` | `GET` | `/api/scm/assets/my-acknowledgements` | `myAcknowledgements` | `ApiResponse<List<Map<String, Object>>>` | `26` |
| `AssetManagementController` | `GET` | `/api/scm/assets/amc-contracts` | `amcContracts` | `ApiResponse<List<Map<String, Object>>>` | `28` |
| `AssetManagementController` | `GET` | `/api/scm/assets/amc-contracts/{contractId}` | `amcContract` | `ApiResponse<Map<String, Object>>` | `29` |
| `AssetManagementController` | `POST` | `/api/scm/assets/amc-contracts` | `createAmcContract` | `ApiResponse<Map<String, Object>>` | `30` |
| `AssetManagementController` | `PUT` | `/api/scm/assets/amc-contracts/{contractId}` | `updateAmcContract` | `ApiResponse<Map<String, Object>>` | `31` |
| `AssetManagementController` | `POST` | `/api/scm/assets/amc-contracts/{contractId}/assets` | `addAmcContractAsset` | `ApiResponse<Map<String, Object>>` | `32` |
| `AssetManagementController` | `DELETE` | `/api/scm/assets/amc-contracts/assets/{contractAssetId}` | `removeAmcContractAsset` | `ApiResponse<Void>` | `33` |
| `AssetManagementController` | `GET` | `/api/scm/assets/maintenance-tickets/page` | `maintenanceTicketsPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `34` |
| `AssetManagementController` | `GET` | `/api/scm/assets/maintenance-tickets/{ticketId}` | `maintenanceTicket` | `ApiResponse<Map<String, Object>>` | `35` |
| `AssetManagementController` | `GET` | `/api/scm/assets/maintenance-tickets/{ticketId}/attachments` | `getMaintenanceAttachments` | `ApiResponse<List<Map<String, Object>>>` | `37` |
| `AssetManagementController` | `POST` | `/api/scm/assets/maintenance-tickets/{ticketId}/attachments` | `uploadMaintenanceAttachment` | `ApiResponse<Map<String, Object>>` | `38` |
| `AssetManagementController` | `GET` | `/api/scm/assets/maintenance-tickets/attachments/{attachmentId}/download` | `downloadMaintenanceAttachment` | `ResponseEntity<Resource>` | `39` |
| `AssetManagementController` | `DELETE` | `/api/scm/assets/maintenance-tickets/attachments/{attachmentId}` | `deleteMaintenanceAttachment` | `ApiResponse<Void>` | `40` |
| `AssetManagementController` | `POST` | `/api/scm/assets/maintenance-tickets/{ticketId}/send` | `sendMaintenanceTicket` | `ApiResponse<Map<String, Object>>` | `41` |
| `AssetManagementController` | `POST` | `/api/scm/assets/maintenance-tickets/{ticketId}/return` | `returnMaintenanceTicket` | `ApiResponse<Map<String, Object>>` | `42` |
| `AssetManagementController` | `POST` | `/api/scm/assets/maintenance-tickets/{ticketId}/close` | `closeMaintenanceTicket` | `ApiResponse<Map<String, Object>>` | `43` |
| `AssetManagementController` | `POST` | `/api/scm/assets/maintenance-tickets/{ticketId}/unrepairable` | `markMaintenanceUnrepairable` | `ApiResponse<Map<String, Object>>` | `44` |
| `AssetManagementController` | `POST` | `/api/scm/assets/assignments/{assignmentId}/accept` | `acceptAssignment` | `ApiResponse<Map<String, Object>>` | `45` |
| `AssetManagementController` | `POST` | `/api/scm/assets/assignments/{assignmentId}/reject` | `rejectAssignment` | `ApiResponse<Map<String, Object>>` | `46` |
| `AssetManagementController` | `GET` | `/api/scm/assets` | `getAll` | `ApiResponse<List<Map<String, Object>>>` | `47` |
| `AssetManagementController` | `GET` | `/api/scm/assets/page` | `getPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `48` |
| `AssetManagementController` | `GET` | `/api/scm/assets/{assetId}/lifecycle` | `lifecycle` | `ApiResponse<Map<String, Object>>` | `49` |
| `AssetManagementController` | `GET` | `/api/scm/assets/{assetId}` | `get` | `ApiResponse<Map<String, Object>>` | `50` |
| `AssetManagementController` | `POST` | `/api/scm/assets/{assetId}/assign` | `assign` | `ApiResponse<Map<String, Object>>` | `51` |
| `AssetManagementController` | `POST` | `/api/scm/assets/{assetId}/maintenance-tickets` | `createMaintenanceTicket` | `ApiResponse<Map<String, Object>>` | `52` |
| `AssetManagementController` | `POST` | `/api/scm/assets/{assetId}/return` | `returnAsset` | `ApiResponse<Map<String, Object>>` | `53` |
| `AssetManagementController` | `POST` | `/api/scm/assets/{assetId}/retire` | `retireAsset` | `ApiResponse<Map<String, Object>>` | `54` |
| `AssetManagementController` | `GET` | `/api/scm/assets/{assetId}/assignments` | `assignments` | `ApiResponse<List<Map<String, Object>>>` | `55` |
| `AssetManagementController` | `GET` | `/api/scm/assets/{assetId}/status-history` | `history` | `ApiResponse<List<Map<String, Object>>>` | `56` |
| `AssetRequestController` | `POST` | `/api/scm/assets/requests` | `create` | `ApiResponse<Map<String,Object>>` | `16` |
| `AssetRequestController` | `PUT` | `/api/scm/assets/requests/{assetRequestId}` | `update` | `ApiResponse<Map<String,Object>>` | `17` |
| `AssetRequestController` | `POST` | `/api/scm/assets/requests/{assetRequestId}/submit` | `submit` | `ApiResponse<Map<String,Object>>` | `18` |
| `AssetRequestController` | `POST` | `/api/scm/assets/requests/{assetRequestId}/approve` | `approve` | `ApiResponse<Map<String,Object>>` | `19` |
| `AssetRequestController` | `POST` | `/api/scm/assets/requests/{assetRequestId}/fulfill` | `fulfill` | `ApiResponse<Map<String,Object>>` | `20` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/page` | `getPage` | `ApiResponse<PagedResponse<Map<String,Object>>>` | `21` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/fulfillment/page` | `getFulfillmentPage` | `ApiResponse<PagedResponse<Map<String,Object>>>` | `22` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/available-assets` | `availableAssets` | `ApiResponse<List<Map<String,Object>>>` | `23` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/{assetRequestId}/lifecycle` | `lifecycle` | `ApiResponse<Map<String,Object>>` | `24` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/{assetRequestId}` | `get` | `ApiResponse<Map<String,Object>>` | `25` |
| `AssetRequestController` | `GET` | `/api/scm/assets/requests/{assetRequestId}/status-history` | `history` | `ApiResponse<List<Map<String,Object>>>` | `26` |
| `BusinessUnitController` | `POST` | `/api/scm/business-units` | `createBusinessUnit` | `ApiResponse<BusinessUnitResponse>` | `38` |
| `BusinessUnitController` | `PUT` | `/api/scm/business-units/{businessUnitId}` | `updateBusinessUnit` | `ApiResponse<BusinessUnitResponse>` | `44` |
| `BusinessUnitController` | `GET` | `/api/scm/business-units/{businessUnitId}` | `getBusinessUnit` | `ApiResponse<BusinessUnitResponse>` | `51` |
| `BusinessUnitController` | `GET` | `/api/scm/business-units` | `getBusinessUnits` | `ApiResponse<List<BusinessUnitResponse>>` | `56` |
| `BusinessUnitController` | `PATCH` | `/api/scm/business-units/{businessUnitId}/status` | `updateBusinessUnitStatus` | `ApiResponse<BusinessUnitResponse>` | `63` |
| `BusinessUnitController` | `POST` | `/api/scm/business-units/{businessUnitId}/user-access` | `assignUserAccess` | `ApiResponse<Void>` | `70` |
| `BusinessUnitController` | `POST` | `/api/scm/business-units/{businessUnitId}/numbering-rules` | `createNumberRule` | `ApiResponse<DocumentNumberRuleResponse>` | `78` |
| `BusinessUnitController` | `PUT` | `/api/scm/business-units/numbering-rules/{numberRuleId}` | `updateNumberRule` | `ApiResponse<DocumentNumberRuleResponse>` | `86` |
| `BusinessUnitController` | `GET` | `/api/scm/business-units/{businessUnitId}/numbering-rules` | `getNumberRules` | `ApiResponse<List<DocumentNumberRuleResponse>>` | `93` |
| `BusinessUnitController` | `GET` | `/api/scm/business-units/{businessUnitId}/audit` | `getAudit` | `ApiResponse<List<AuditLogResponse>>` | `98` |
| `CalendarController` | `POST` | `/api/scm/calendars` | `createCalendar` | `ApiResponse<CalendarResponse>` | `45` |
| `CalendarController` | `PUT` | `/api/scm/calendars/{calendarId}` | `updateCalendar` | `ApiResponse<CalendarResponse>` | `51` |
| `CalendarController` | `GET` | `/api/scm/calendars` | `getCalendars` | `ApiResponse<List<CalendarResponse>>` | `56` |
| `CalendarController` | `GET` | `/api/scm/calendars/{calendarId}` | `getCalendar` | `ApiResponse<CalendarResponse>` | `61` |
| `CalendarController` | `PATCH` | `/api/scm/calendars/{calendarId}/status` | `updateCalendarStatus` | `ApiResponse<CalendarResponse>` | `66` |
| `CalendarController` | `POST` | `/api/scm/calendars/{calendarId}/financial-years` | `createFinancialYear` | `ApiResponse<FinancialYearResponse>` | `72` |
| `CalendarController` | `PUT` | `/api/scm/calendars/financial-years/{financialYearId}` | `updateFinancialYear` | `ApiResponse<FinancialYearResponse>` | `78` |
| `CalendarController` | `GET` | `/api/scm/calendars/{calendarId}/financial-years` | `getFinancialYears` | `ApiResponse<List<FinancialYearResponse>>` | `83` |
| `CalendarController` | `PATCH` | `/api/scm/calendars/financial-years/{financialYearId}/status` | `updateFinancialYearStatus` | `ApiResponse<FinancialYearResponse>` | `88` |
| `CalendarController` | `POST` | `/api/scm/calendars/{calendarId}/periods` | `createPeriod` | `ApiResponse<CalendarPeriodResponse>` | `93` |
| `CalendarController` | `PUT` | `/api/scm/calendars/periods/{periodId}` | `updatePeriod` | `ApiResponse<CalendarPeriodResponse>` | `99` |
| `CalendarController` | `GET` | `/api/scm/calendars/{calendarId}/periods` | `getPeriods` | `ApiResponse<List<CalendarPeriodResponse>>` | `104` |
| `CalendarController` | `PATCH` | `/api/scm/calendars/periods/{periodId}/status` | `updatePeriodStatus` | `ApiResponse<CalendarPeriodResponse>` | `109` |
| `CalendarController` | `POST` | `/api/scm/calendars/{calendarId}/holidays` | `createHoliday` | `ApiResponse<CalendarHolidayResponse>` | `114` |
| `CalendarController` | `PUT` | `/api/scm/calendars/holidays/{holidayId}` | `updateHoliday` | `ApiResponse<CalendarHolidayResponse>` | `120` |
| `CalendarController` | `GET` | `/api/scm/calendars/{calendarId}/holidays` | `getHolidays` | `ApiResponse<List<CalendarHolidayResponse>>` | `125` |
| `CalendarController` | `GET` | `/api/scm/calendars/{calendarId}/business-units` | `getBusinessUnitCalendarAssignments` | `ApiResponse<List<BusinessUnitCalendarResponse>>` | `130` |
| `CalendarController` | `POST` | `/api/scm/calendars/{calendarId}/business-units` | `assignBusinessUnitCalendar` | `ApiResponse<Void>` | `135` |
| `EmployeeDirectoryController` | `GET` | `/api/scm/employee-directory` | `searchEmployees` | `ApiResponse<List<EmployeeDirectoryResponse>>` | `24` |
| `EmployeeDirectoryController` | `GET` | `/api/scm/employee-directory/page` | `searchEmployeesPage` | `ApiResponse<PagedResponse<EmployeeDirectoryResponse>>` | `33` |
| `EmployeeDirectoryController` | `GET` | `/api/scm/employee-directory/{personNumber}` | `getEmployee` | `ApiResponse<EmployeeDirectoryResponse>` | `42` |
| `GrnController` | `POST` | `/api/scm/goods-receipts` | `create` | `ApiResponse<GrnResponse>` | `38` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/{grnId}` | `get` | `ApiResponse<GrnResponse>` | `41` |
| `GrnController` | `POST` | `/api/scm/goods-receipts/{grnId}/post-inventory` | `postToInventory` | `ApiResponse<GrnResponse>` | `44` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/{grnId}/attachments` | `getAttachments` | `ApiResponse<List<GrnAttachmentResponse>>` | `47` |
| `GrnController` | `POST` | `/api/scm/goods-receipts/{grnId}/attachments` | `uploadAttachment` | `ApiResponse<GrnAttachmentResponse>` | `52` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/attachments/{attachmentId}/download` | `downloadAttachment` | `ResponseEntity<Resource>` | `57` |
| `GrnController` | `DELETE` | `/api/scm/goods-receipts/attachments/{attachmentId}` | `deleteAttachment` | `ApiResponse<Void>` | `63` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/{grnId}/inventory-posting-preview` | `getInventoryPostingPreview` | `ApiResponse<GrnInventoryPostingPreviewResponse>` | `69` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/page` | `getPage` | `ApiResponse<PagedResponse<GrnResponse>>` | `74` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/summary` | `getSummary` | `ApiResponse<GrnSummaryResponse>` | `79` |
| `GrnController` | `GET` | `/api/scm/goods-receipts` | `getAll` | `ApiResponse<List<GrnResponse>>` | `84` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/purchase-orders/{poId}/receivable-lines` | `getReceivablePoLines` | `ApiResponse<List<GrnLineResponse>>` | `89` |
| `GrnController` | `GET` | `/api/scm/goods-receipts/{grnId}/status-history` | `getStatusHistory` | `ApiResponse<List<GrnStatusHistoryResponse>>` | `92` |
| `HealthTestController` | `GET` | `/api/scm/health/test` | `test` | `ApiResponse<Map<String, Object>>` | `21` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/departments` | `departments` | `ApiResponse<List<Map<String, Object>>>` | `16` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/departments` | `createDepartment` | `ApiResponse<Map<String, Object>>` | `20` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/departments/{departmentId}` | `updateDepartment` | `ApiResponse<Map<String, Object>>` | `22` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/rooms` | `rooms` | `ApiResponse<List<Map<String, Object>>>` | `25` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/rooms` | `createRoom` | `ApiResponse<Map<String, Object>>` | `29` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/rooms/{roomId}` | `updateRoom` | `ApiResponse<Map<String, Object>>` | `31` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/warehouses` | `warehouses` | `ApiResponse<List<Map<String, Object>>>` | `34` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/warehouses` | `createWarehouse` | `ApiResponse<Map<String, Object>>` | `38` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/warehouses/{warehouseId}` | `updateWarehouse` | `ApiResponse<Map<String, Object>>` | `40` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/sub-inventories` | `subInventories` | `ApiResponse<List<Map<String, Object>>>` | `43` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/sub-inventories` | `createSubInventory` | `ApiResponse<Map<String, Object>>` | `47` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/sub-inventories/{subInventoryId}` | `updateSubInventory` | `ApiResponse<Map<String, Object>>` | `49` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/locators` | `locators` | `ApiResponse<List<Map<String, Object>>>` | `52` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/locators` | `createLocator` | `ApiResponse<Map<String, Object>>` | `56` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/locators/{locatorId}` | `updateLocator` | `ApiResponse<Map<String, Object>>` | `58` |
| `InventorySetupController` | `GET` | `/api/scm/inventory/item-locations` | `itemLocations` | `ApiResponse<List<Map<String, Object>>>` | `61` |
| `InventorySetupController` | `POST` | `/api/scm/inventory/item-locations` | `createItemLocation` | `ApiResponse<Map<String, Object>>` | `65` |
| `InventorySetupController` | `PUT` | `/api/scm/inventory/item-locations/{itemLocationId}` | `updateItemLocation` | `ApiResponse<Map<String, Object>>` | `67` |
| `InventoryStockController` | `GET` | `/api/scm/inventory/stock-balances` | `stockBalances` | `ApiResponse<List<Map<String, Object>>>` | `17` |
| `InventoryStockController` | `GET` | `/api/scm/inventory/stock-balances/page` | `stockBalancesPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `23` |
| `InventoryStockController` | `GET` | `/api/scm/inventory/stock-ledger` | `stockLedger` | `ApiResponse<List<Map<String, Object>>>` | `28` |
| `ItemCategoryController` | `POST` | `/api/scm/item-categories` | `create` | `ApiResponse<ItemCategoryResponse>` | `30` |
| `ItemCategoryController` | `PUT` | `/api/scm/item-categories/{itemCategoryId}` | `update` | `ApiResponse<ItemCategoryResponse>` | `36` |
| `ItemCategoryController` | `PATCH` | `/api/scm/item-categories/{itemCategoryId}/status` | `updateStatus` | `ApiResponse<ItemCategoryResponse>` | `41` |
| `ItemCategoryController` | `GET` | `/api/scm/item-categories/{itemCategoryId}` | `get` | `ApiResponse<ItemCategoryResponse>` | `46` |
| `ItemCategoryController` | `GET` | `/api/scm/item-categories` | `getAll` | `ApiResponse<List<ItemCategoryResponse>>` | `51` |
| `ItemCodeRuleController` | `POST` | `/api/scm/item-code-rules` | `create` | `ApiResponse<ItemCodeRuleResponse>` | `28` |
| `ItemCodeRuleController` | `PUT` | `/api/scm/item-code-rules/{itemCodeRuleId}` | `update` | `ApiResponse<ItemCodeRuleResponse>` | `34` |
| `ItemCodeRuleController` | `GET` | `/api/scm/item-code-rules/{itemCodeRuleId}` | `get` | `ApiResponse<ItemCodeRuleResponse>` | `39` |
| `ItemCodeRuleController` | `GET` | `/api/scm/item-code-rules` | `getAll` | `ApiResponse<List<ItemCodeRuleResponse>>` | `44` |
| `ItemMasterController` | `POST` | `/api/scm/items` | `create` | `ApiResponse<ItemResponse>` | `27` |
| `ItemMasterController` | `PUT` | `/api/scm/items/{itemId}` | `update` | `ApiResponse<ItemResponse>` | `28` |
| `ItemMasterController` | `PATCH` | `/api/scm/items/{itemId}/status` | `updateStatus` | `ApiResponse<ItemResponse>` | `29` |
| `ItemMasterController` | `GET` | `/api/scm/items/{itemId}` | `get` | `ApiResponse<ItemResponse>` | `30` |
| `ItemMasterController` | `GET` | `/api/scm/items` | `getAll` | `ApiResponse<List<ItemResponse>>` | `31` |
| `ItemMasterController` | `GET` | `/api/scm/items/page` | `getPage` | `ApiResponse<PagedResponse<ItemResponse>>` | `32` |
| `ItemMasterController` | `POST` | `/api/scm/items/{itemId}/image` | `uploadImage` | `ApiResponse<ItemResponse>` | `34` |
| `ItemMasterController` | `GET` | `/api/scm/items/{itemId}/image` | `getImage` | `ResponseEntity<Resource>` | `39` |
| `ItemMasterController` | `DELETE` | `/api/scm/items/{itemId}/image` | `deleteImage` | `ApiResponse<ItemResponse>` | `48` |
| `ModuleTransactionController` | `GET` | `/api/scm/module-transactions` | `getAll` | `ApiResponse<List<ModuleTransactionResponse>>` | `24` |
| `ModuleTransactionController` | `GET` | `/api/scm/module-transactions/database-views` | `getDatabaseViews` | `ApiResponse<List<DatabaseViewResponse>>` | `31` |
| `ModuleTransactionController` | `GET` | `/api/scm/module-transactions/database-views/{viewName}/columns` | `getDatabaseViewColumns` | `ApiResponse<List<DatabaseViewColumnResponse>>` | `36` |
| `NavigationMenuController` | `GET` | `/api/scm/navigation/menu` | `getMenu` | `ApiResponse<List<NavigationMenuItemResponse>>` | `31` |
| `NavigationMenuController` | `GET` | `/api/scm/navigation/route-access` | `getRouteAccess` | `ApiResponse<List<NavigationRouteAccessResponse>>` | `36` |
| `NavigationMenuController` | `GET` | `/api/scm/navigation/admin/menu-items` | `getAdminMenuTree` | `ApiResponse<List<NavigationMenuAdminResponse>>` | `41` |
| `NavigationMenuController` | `GET` | `/api/scm/navigation/admin/preview/roles/{roleId}` | `previewRoleMenu` | `ApiResponse<List<NavigationMenuItemResponse>>` | `46` |
| `NavigationMenuController` | `GET` | `/api/scm/navigation/admin/preview/users/{userName}` | `previewUserMenu` | `ApiResponse<List<NavigationMenuItemResponse>>` | `51` |
| `NavigationMenuController` | `POST` | `/api/scm/navigation/admin/menu-items` | `createMenuItem` | `ApiResponse<NavigationMenuAdminResponse>` | `56` |
| `NavigationMenuController` | `PUT` | `/api/scm/navigation/admin/menu-items/{menuItemId}` | `updateMenuItem` | `ApiResponse<NavigationMenuAdminResponse>` | `61` |
| `NavigationMenuController` | `POST` | `/api/scm/navigation/admin/menu-items/{menuItemId}/move` | `moveMenuItem` | `ApiResponse<NavigationMenuAdminResponse>` | `66` |
| `NavigationMenuController` | `POST` | `/api/scm/navigation/admin/menu-items/{menuItemId}/permissions` | `assignPermissions` | `ApiResponse<Void>` | `71` |
| `PhysicalStockCountController` | `POST` | `/api/scm/inventory/physical-counts` | `create` | `ApiResponse<Map<String, Object>>` | `16` |
| `PhysicalStockCountController` | `PUT` | `/api/scm/inventory/physical-counts/{physicalCountId}/counts` | `updateCounts` | `ApiResponse<Map<String, Object>>` | `17` |
| `PhysicalStockCountController` | `POST` | `/api/scm/inventory/physical-counts/{physicalCountId}/create-adjustments` | `createAdjustments` | `ApiResponse<Map<String, Object>>` | `18` |
| `PhysicalStockCountController` | `GET` | `/api/scm/inventory/physical-counts/page` | `getPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `19` |
| `PhysicalStockCountController` | `GET` | `/api/scm/inventory/physical-counts/{physicalCountId}` | `get` | `ApiResponse<Map<String, Object>>` | `20` |
| `PhysicalStockCountController` | `GET` | `/api/scm/inventory/physical-counts` | `getAll` | `ApiResponse<List<Map<String, Object>>>` | `21` |
| `PhysicalStockCountController` | `GET` | `/api/scm/inventory/physical-counts/{physicalCountId}/status-history` | `history` | `ApiResponse<List<Map<String, Object>>>` | `22` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders` | `create` | `ApiResponse<PurchaseOrderResponse>` | `45` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders/from-pr` | `createFromPurchaseRequisition` | `ApiResponse<PurchaseOrderResponse>` | `50` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders/{poId}/amendments` | `createAmendment` | `ApiResponse<PurchaseOrderResponse>` | `55` |
| `PurchaseOrderController` | `PUT` | `/api/scm/purchasing/orders/{poId}` | `update` | `ApiResponse<PurchaseOrderResponse>` | `60` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders/{poId}/issue` | `issue` | `ApiResponse<PurchaseOrderResponse>` | `65` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders/{poId}/submit` | `submit` | `ApiResponse<PurchaseOrderResponse>` | `70` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/{poId}` | `get` | `ApiResponse<PurchaseOrderResponse>` | `75` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/{poId}/attachments` | `getAttachments` | `ApiResponse<List<PurchaseOrderAttachmentResponse>>` | `80` |
| `PurchaseOrderController` | `POST` | `/api/scm/purchasing/orders/{poId}/attachments` | `uploadAttachment` | `ApiResponse<PurchaseOrderAttachmentResponse>` | `85` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/attachments/{attachmentId}/download` | `downloadAttachment` | `ResponseEntity<Resource>` | `90` |
| `PurchaseOrderController` | `DELETE` | `/api/scm/purchasing/orders/attachments/{attachmentId}` | `deleteAttachment` | `ApiResponse<Void>` | `96` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/{poId}/issues` | `getIssues` | `ApiResponse<List<PurchaseOrderIssueResponse>>` | `102` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/{poId}/status-history` | `getStatusHistory` | `ApiResponse<List<PurchaseOrderStatusHistoryResponse>>` | `107` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/issued-trend` | `getIssuedTrend` | `ApiResponse<List<PurchaseOrderTrendResponse>>` | `112` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders/page` | `getPage` | `ApiResponse<PagedResponse<PurchaseOrderResponse>>` | `120` |
| `PurchaseOrderController` | `GET` | `/api/scm/purchasing/orders` | `getAll` | `ApiResponse<List<PurchaseOrderResponse>>` | `130` |
| `PurchaseRequisitionController` | `POST` | `/api/scm/purchasing/requisitions` | `create` | `ApiResponse<PurchaseRequisitionResponse>` | `31` |
| `PurchaseRequisitionController` | `PUT` | `/api/scm/purchasing/requisitions/{prId}` | `update` | `ApiResponse<PurchaseRequisitionResponse>` | `37` |
| `PurchaseRequisitionController` | `POST` | `/api/scm/purchasing/requisitions/{prId}/submit` | `submit` | `ApiResponse<PurchaseRequisitionResponse>` | `42` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/due-soon` | `getDueSoon` | `ApiResponse<List<PurchaseRequisitionDueSoonResponse>>` | `47` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/{prId}` | `get` | `ApiResponse<PurchaseRequisitionResponse>` | `54` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/page` | `getPage` | `ApiResponse<PagedResponse<PurchaseRequisitionResponse>>` | `59` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions` | `getAll` | `ApiResponse<List<PurchaseRequisitionResponse>>` | `69` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/{prId}/attachments` | `getAttachments` | `ApiResponse<List<PurchaseRequisitionAttachmentResponse>>` | `77` |
| `PurchaseRequisitionController` | `POST` | `/api/scm/purchasing/requisitions/{prId}/attachments` | `uploadAttachment` | `ApiResponse<PurchaseRequisitionAttachmentResponse>` | `82` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/attachments/{attachmentId}/download` | `downloadAttachment` | `ResponseEntity<Resource>` | `87` |
| `PurchaseRequisitionController` | `DELETE` | `/api/scm/purchasing/requisitions/attachments/{attachmentId}` | `deleteAttachment` | `ApiResponse<Void>` | `96` |
| `PurchaseRequisitionController` | `GET` | `/api/scm/purchasing/requisitions/{prId}/status-history` | `getStatusHistory` | `ApiResponse<List<PurchaseRequisitionStatusHistoryResponse>>` | `102` |
| `ReferenceDataController` | `GET` | `/api/scm/reference/types/active` | `getActiveReferenceTypes` | `ApiResponse<List<ReferenceTypeResponse>>` | `37` |
| `ReferenceDataController` | `POST` | `/api/scm/reference/types` | `createReferenceType` | `ApiResponse<ReferenceTypeResponse>` | `43` |
| `ReferenceDataController` | `PUT` | `/api/scm/reference/types/{referenceTypeId}` | `updateReferenceType` | `ApiResponse<ReferenceTypeResponse>` | `53` |
| `ReferenceDataController` | `PATCH` | `/api/scm/reference/types/{referenceTypeId}/deactivate` | `deactivateReferenceType` | `ApiResponse<Void>` | `63` |
| `ReferenceDataController` | `GET` | `/api/scm/reference/{referenceTypeCode}/values` | `getActiveReferenceValues` | `ApiResponse<List<ReferenceValueResponse>>` | `71` |
| `ReferenceDataController` | `POST` | `/api/scm/reference/values` | `createReferenceValue` | `ApiResponse<ReferenceValueResponse>` | `81` |
| `ReferenceDataController` | `PUT` | `/api/scm/reference/values/{referenceValueId}` | `updateReferenceValue` | `ApiResponse<ReferenceValueResponse>` | `91` |
| `ReferenceDataController` | `PATCH` | `/api/scm/reference/values/{referenceValueId}/deactivate` | `deactivateReferenceValue` | `ApiResponse<Void>` | `101` |
| `ScmSecurityController` | `GET` | `/api/scm/security/me` | `me` | `ApiResponse<ScmUserSecurityResponse>` | `52` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users` | `createUser` | `ApiResponse<ScmUserSecurityResponse>` | `57` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/onboard-employee` | `onboardEmployee` | `ApiResponse<ScmUserSecurityResponse>` | `63` |
| `ScmSecurityController` | `GET` | `/api/scm/security/login-users/{userName}` | `getLoginUser` | `ApiResponse<AuthLoginUserResponse>` | `70` |
| `ScmSecurityController` | `GET` | `/api/scm/security/users` | `getUsers` | `ApiResponse<List<ScmUserSecurityResponse>>` | `76` |
| `ScmSecurityController` | `GET` | `/api/scm/security/users/{userName}` | `getUser` | `ApiResponse<ScmUserSecurityResponse>` | `81` |
| `ScmSecurityController` | `GET` | `/api/scm/security/users/{userName}/effective-access` | `getUserEffectiveAccess` | `ApiResponse<ScmUserEffectiveAccessResponse>` | `86` |
| `ScmSecurityController` | `PATCH` | `/api/scm/security/users/{userName}/status` | `updateUserStatus` | `ApiResponse<ScmUserSecurityResponse>` | `91` |
| `ScmSecurityController` | `POST` | `/api/scm/security/roles` | `createRole` | `ApiResponse<ScmRoleResponse>` | `98` |
| `ScmSecurityController` | `PUT` | `/api/scm/security/roles/{roleId}` | `updateRole` | `ApiResponse<ScmRoleResponse>` | `104` |
| `ScmSecurityController` | `GET` | `/api/scm/security/roles` | `getRoles` | `ApiResponse<List<ScmRoleResponse>>` | `111` |
| `ScmSecurityController` | `GET` | `/api/scm/security/roles/{roleId}/impact` | `getRoleImpact` | `ApiResponse<ScmRoleImpactResponse>` | `116` |
| `ScmSecurityController` | `POST` | `/api/scm/security/permissions` | `createPermission` | `ApiResponse<ScmPermissionResponse>` | `121` |
| `ScmSecurityController` | `GET` | `/api/scm/security/permissions` | `getPermissions` | `ApiResponse<List<ScmPermissionResponse>>` | `127` |
| `ScmSecurityController` | `GET` | `/api/scm/security/permissions/{permissionId}/impact` | `getPermissionImpact` | `ApiResponse<ScmPermissionImpactResponse>` | `132` |
| `ScmSecurityController` | `POST` | `/api/scm/security/roles/{roleId}/permissions` | `assignPermissionsToRole` | `ApiResponse<Void>` | `137` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/{userName}/roles` | `assignRolesToUser` | `ApiResponse<Void>` | `145` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/{userName}/business-units` | `assignBusinessUnits` | `ApiResponse<Void>` | `153` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/{userName}/warehouses` | `assignWarehouses` | `ApiResponse<Void>` | `161` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/{userName}/departments` | `assignDepartments` | `ApiResponse<Void>` | `169` |
| `ScmSecurityController` | `POST` | `/api/scm/security/users/{userName}/approval-authority` | `assignApprovalAuthority` | `ApiResponse<Void>` | `177` |
| `ScmSecurityController` | `DELETE` | `/api/scm/security/users/{userName}/approval-authority/{approvalAuthorityId}` | `deactivateApprovalAuthority` | `ApiResponse<Void>` | `185` |
| `StockAdjustmentController` | `POST` | `/api/scm/inventory/stock-adjustments` | `create` | `ApiResponse<Map<String, Object>>` | `16` |
| `StockAdjustmentController` | `POST` | `/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/submit` | `submit` | `ApiResponse<Map<String, Object>>` | `17` |
| `StockAdjustmentController` | `GET` | `/api/scm/inventory/stock-adjustments/{stockAdjustmentId}` | `get` | `ApiResponse<Map<String, Object>>` | `18` |
| `StockAdjustmentController` | `GET` | `/api/scm/inventory/stock-adjustments/page` | `getPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `19` |
| `StockAdjustmentController` | `GET` | `/api/scm/inventory/stock-adjustments` | `getAll` | `ApiResponse<List<Map<String, Object>>>` | `20` |
| `StockAdjustmentController` | `GET` | `/api/scm/inventory/stock-adjustments/{stockAdjustmentId}/status-history` | `history` | `ApiResponse<List<Map<String, Object>>>` | `21` |
| `StockRequestController` | `POST` | `/api/scm/inventory/stock-requests` | `create` | `ApiResponse<Map<String, Object>>` | `16` |
| `StockRequestController` | `PUT` | `/api/scm/inventory/stock-requests/{stockRequestId}` | `update` | `ApiResponse<Map<String, Object>>` | `17` |
| `StockRequestController` | `POST` | `/api/scm/inventory/stock-requests/{stockRequestId}/submit` | `submit` | `ApiResponse<Map<String, Object>>` | `18` |
| `StockRequestController` | `POST` | `/api/scm/inventory/stock-requests/{stockRequestId}/approve` | `approve` | `ApiResponse<Map<String, Object>>` | `19` |
| `StockRequestController` | `POST` | `/api/scm/inventory/stock-requests/{stockRequestId}/fulfill` | `fulfill` | `ApiResponse<Map<String, Object>>` | `20` |
| `StockRequestController` | `GET` | `/api/scm/inventory/stock-requests/fulfillment/page` | `getFulfillmentPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `21` |
| `StockRequestController` | `GET` | `/api/scm/inventory/stock-requests/{stockRequestId}` | `get` | `ApiResponse<Map<String, Object>>` | `22` |
| `StockRequestController` | `GET` | `/api/scm/inventory/stock-requests/page` | `getPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `23` |
| `StockRequestController` | `GET` | `/api/scm/inventory/stock-requests` | `getAll` | `ApiResponse<List<Map<String, Object>>>` | `24` |
| `StockRequestController` | `GET` | `/api/scm/inventory/stock-requests/{stockRequestId}/status-history` | `history` | `ApiResponse<List<Map<String, Object>>>` | `25` |
| `StockTransferController` | `POST` | `/api/scm/inventory/stock-transfers` | `create` | `ApiResponse<Map<String, Object>>` | `16` |
| `StockTransferController` | `POST` | `/api/scm/inventory/stock-transfers/{stockTransferId}/submit` | `submit` | `ApiResponse<Map<String, Object>>` | `17` |
| `StockTransferController` | `GET` | `/api/scm/inventory/stock-transfers/{stockTransferId}` | `get` | `ApiResponse<Map<String, Object>>` | `18` |
| `StockTransferController` | `GET` | `/api/scm/inventory/stock-transfers/page` | `getPage` | `ApiResponse<PagedResponse<Map<String, Object>>>` | `19` |
| `StockTransferController` | `GET` | `/api/scm/inventory/stock-transfers` | `getAll` | `ApiResponse<List<Map<String, Object>>>` | `20` |
| `StockTransferController` | `GET` | `/api/scm/inventory/stock-transfers/{stockTransferId}/status-history` | `history` | `ApiResponse<List<Map<String, Object>>>` | `21` |
| `SupplierController` | `POST` | `/api/scm/suppliers` | `create` | `ApiResponse<SupplierResponse>` | `16` |
| `SupplierController` | `PUT` | `/api/scm/suppliers/{supplierId}` | `update` | `ApiResponse<SupplierResponse>` | `17` |
| `SupplierController` | `PATCH` | `/api/scm/suppliers/{supplierId}/status` | `updateStatus` | `ApiResponse<SupplierResponse>` | `18` |
| `SupplierController` | `GET` | `/api/scm/suppliers/{supplierId}` | `get` | `ApiResponse<SupplierResponse>` | `19` |
| `SupplierController` | `GET` | `/api/scm/suppliers` | `getAll` | `ApiResponse<List<SupplierResponse>>` | `20` |
| `SupplierController` | `GET` | `/api/scm/suppliers/page` | `getPage` | `ApiResponse<PagedResponse<SupplierResponse>>` | `21` |
| `SupplierInvoiceController` | `POST` | `/api/scm/payables/invoices` | `create` | `ApiResponse<SupplierInvoiceResponse>` | `30` |
| `SupplierInvoiceController` | `PUT` | `/api/scm/payables/invoices/{invoiceId}` | `update` | `ApiResponse<SupplierInvoiceResponse>` | `31` |
| `SupplierInvoiceController` | `POST` | `/api/scm/payables/invoices/{invoiceId}/submit` | `submit` | `ApiResponse<SupplierInvoiceResponse>` | `32` |
| `SupplierInvoiceController` | `POST` | `/api/scm/payables/invoices/{invoiceId}/mark-paid` | `markPaid` | `ApiResponse<SupplierInvoiceResponse>` | `33` |
| `SupplierInvoiceController` | `POST` | `/api/scm/payables/invoices/{invoiceId}/cancel` | `cancel` | `ApiResponse<SupplierInvoiceResponse>` | `34` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/{invoiceId}` | `get` | `ApiResponse<SupplierInvoiceResponse>` | `35` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/summary` | `getSummary` | `ApiResponse<SupplierInvoiceSummaryResponse>` | `36` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/page` | `getPage` | `ApiResponse<PagedResponse<SupplierInvoiceResponse>>` | `37` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices` | `getAll` | `ApiResponse<List<SupplierInvoiceResponse>>` | `38` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/purchase-orders/{poId}/invoiceable-lines` | `getInvoiceableLines` | `ApiResponse<List<SupplierInvoiceLineResponse>>` | `39` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/{invoiceId}/editable-lines` | `getEditableLines` | `ApiResponse<List<SupplierInvoiceLineResponse>>` | `40` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/{invoiceId}/status-history` | `getStatusHistory` | `ApiResponse<List<SupplierInvoiceStatusHistoryResponse>>` | `41` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/{invoiceId}/payments` | `getPayments` | `ApiResponse<List<SupplierInvoicePaymentResponse>>` | `42` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/{invoiceId}/attachments` | `getAttachments` | `ApiResponse<List<SupplierInvoiceAttachmentResponse>>` | `43` |
| `SupplierInvoiceController` | `POST` | `/api/scm/payables/invoices/{invoiceId}/attachments` | `uploadAttachment` | `ApiResponse<SupplierInvoiceAttachmentResponse>` | `44` |
| `SupplierInvoiceController` | `GET` | `/api/scm/payables/invoices/attachments/{attachmentId}/download` | `downloadAttachment` | `ResponseEntity<Resource>` | `45` |
| `SupplierInvoiceController` | `DELETE` | `/api/scm/payables/invoices/attachments/{attachmentId}` | `deleteAttachment` | `ApiResponse<Void>` | `46` |
| `SupplierItemController` | `POST` | `/api/scm/supplier-items` | `create` | `ApiResponse<SupplierItemResponse>` | `21` |
| `SupplierItemController` | `PUT` | `/api/scm/supplier-items/{supplierItemId}` | `update` | `ApiResponse<SupplierItemResponse>` | `27` |
| `SupplierItemController` | `PATCH` | `/api/scm/supplier-items/{supplierItemId}/status` | `updateStatus` | `ApiResponse<SupplierItemResponse>` | `32` |
| `SupplierItemController` | `GET` | `/api/scm/supplier-items/{supplierItemId}` | `get` | `ApiResponse<SupplierItemResponse>` | `37` |
| `SupplierItemController` | `GET` | `/api/scm/supplier-items/page` | `getPage` | `ApiResponse<PagedResponse<SupplierItemResponse>>` | `43` |
| `SupplierItemController` | `GET` | `/api/scm/supplier-items` | `getAll` | `ApiResponse<List<SupplierItemResponse>>` | `55` |
| `UomController` | `POST` | `/api/scm/uoms/classes` | `createClass` | `ApiResponse<UomClassResponse>` | `38` |
| `UomController` | `PUT` | `/api/scm/uoms/classes/{uomClassId}` | `updateClass` | `ApiResponse<UomClassResponse>` | `44` |
| `UomController` | `PATCH` | `/api/scm/uoms/classes/{uomClassId}/status` | `updateClassStatus` | `ApiResponse<UomClassResponse>` | `49` |
| `UomController` | `GET` | `/api/scm/uoms/classes` | `getClasses` | `ApiResponse<List<UomClassResponse>>` | `54` |
| `UomController` | `POST` | `/api/scm/uoms` | `createUom` | `ApiResponse<UomResponse>` | `59` |
| `UomController` | `PUT` | `/api/scm/uoms/{uomId}` | `updateUom` | `ApiResponse<UomResponse>` | `65` |
| `UomController` | `PATCH` | `/api/scm/uoms/{uomId}/status` | `updateUomStatus` | `ApiResponse<UomResponse>` | `70` |
| `UomController` | `GET` | `/api/scm/uoms` | `getUoms` | `ApiResponse<List<UomResponse>>` | `75` |
| `UomController` | `POST` | `/api/scm/uoms/conversions` | `createConversion` | `ApiResponse<UomConversionResponse>` | `82` |
| `UomController` | `PUT` | `/api/scm/uoms/conversions/{uomConversionId}` | `updateConversion` | `ApiResponse<UomConversionResponse>` | `88` |
| `UomController` | `PATCH` | `/api/scm/uoms/conversions/{uomConversionId}/status` | `updateConversionStatus` | `ApiResponse<UomConversionResponse>` | `93` |
| `UomController` | `GET` | `/api/scm/uoms/conversions` | `getConversions` | `ApiResponse<List<UomConversionResponse>>` | `98` |
| `UserPreferenceController` | `GET` | `/api/scm/user-preferences` | `getPreferences` | `ApiResponse<List<UserPreferenceResponse>>` | `25` |
| `UserPreferenceController` | `PUT` | `/api/scm/user-preferences/{preferenceKey}` | `updatePreference` | `ApiResponse<UserPreferenceResponse>` | `30` |
