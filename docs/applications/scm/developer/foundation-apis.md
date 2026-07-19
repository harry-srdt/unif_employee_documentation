# SCM Foundation APIs

Foundation APIs maintain the controlled configuration used by purchasing, inventory, assets, payables, approvals and security. The catalogue covers 79 endpoints across Reference Data, Business Units, Document Numbering, Module Transaction metadata, Calendars, UOM, Item Categories, Item Code Rules, Inventory Setup and Employee Directory.

Each endpoint keeps its request, response, permission expectation, frontend usage and database impact together. The operational sections explain setup order, cross-domain validation, lifecycle rules and safe rollout.

!!! warning "Foundation changes have broad impact"
    These APIs alter shared configuration rather than one isolated transaction. Deactivating a code, calendar, UOM, category or numbering rule can block later document creation even when historical records remain readable. Evaluate dependencies and test representative transactions before production rollout.

## Foundation Dependency Model

```mermaid
flowchart TB
  REF[Reference Data] --> BU[Business Units]
  REF --> CAL[Calendars]
  REF --> UOM[UOM Classes And Units]
  REF --> CAT[Item Categories]
  META[Module Transaction Metadata] --> NUM[Document Numbering Rules]
  BU --> NUM
  BU --> CAL_ASSIGN[BU Calendar Assignment]
  CAL --> FY[Financial Years]
  FY --> PERIOD[Calendar Periods]
  FY --> HOLIDAY[Holidays]
  UOM --> ITEM[Item Master]
  CAT --> CODE_RULE[Item Code Rules]
  BU --> CODE_RULE
  BU --> INV_SETUP[Inventory Setup Hierarchy]
  INV_SETUP --> STOCK[Inventory Transactions]
  CAT --> ITEM
  CODE_RULE --> ITEM
  DIRECTORY[Employee Directory View] --> SECURITY[SCM User Onboarding]
```

Recommended setup order:

1. confirm required system reference types and values;
2. configure active business units and data access;
3. confirm module/transaction metadata;
4. configure document numbering for numbered transactions;
5. create calendars, financial years, periods and BU assignments;
6. create UOM classes, units and conversions;
7. create item-category hierarchy and item-code rules; and
8. verify employee-directory visibility for user onboarding and assignment.

## Domain Catalogue

| Domain | Base Path | Endpoints | Read Permission | Write Permission |
|---|---|---:|---|---|
| Reference Data | `/api/scm/reference` | 7 | Platform gate only in current backend | Platform gate only in current backend |
| Business Units and Numbering | `/api/scm/business-units` | 9 | BU access or `BUSINESS_UNIT_MANAGE` | `BUSINESS_UNIT_MANAGE` |
| Module Transactions | `/api/scm/module-transactions` | 3 | Any supported setup permission | Read-only API |
| Calendars | `/api/scm/calendars` | 18 | `CALENDAR_VIEW` or `CALENDAR_MANAGE` | `CALENDAR_MANAGE` |
| UOM | `/api/scm/uoms` | 12 | `UOM_VIEW` or `UOM_MANAGE` | `UOM_MANAGE` |
| Item Categories | `/api/scm/item-categories` | 5 | `ITEM_CATEGORY_VIEW` or `ITEM_CATEGORY_MANAGE` | `ITEM_CATEGORY_MANAGE` |
| Item Code Rules | `/api/scm/item-code-rules` | 4 | `ITEM_CODE_RULE_VIEW` or `ITEM_CODE_RULE_MANAGE` | `ITEM_CODE_RULE_MANAGE` |
| Inventory Setup | `/api/scm/inventory` | 18 | Setup or consuming operational permission | `INVENTORY_SETUP_MANAGE` |
| Employee Directory | `/api/scm/employee-directory` | 3 | Active SCM profile | Read-only API |

!!! danger "Reference Data backend authorization gap"
    `ReferenceDataServiceImpl` currently performs no named SCM permission check. The menu is protected by `REFERENCE_VALUE_MANAGE`, but a caller with `ROLE_SCM_USER` can invoke the controller directly. UI visibility is not a security boundary. Treat this as an implementation gap and add backend read/manage enforcement before relying on the menu permission alone.

## Common Rules

| Area | Detail |
|---|---|
| Gateway prefix | `/api/scm` |
| Response wrapper | `ApiResponse<T>` with `statusCode`, `status`, `message`, `data` |
| Platform authority | `/api/scm/**` requires `ROLE_SCM_USER` |
| Frontend clients | `src/api/scm/referenceData.ts`, `src/api/scm/businessUnits.ts` |
| Primary pages | `ReferenceDataAdminPage`, `BusinessUnitAdminPage`, `DocumentNumberingRulesPage` |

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
| Authentication | Bearer JWT must satisfy the platform `ROLE_SCM_USER` gate |
| Create status | Successful creates normally return HTTP `201` |
| Codes | Business codes and configured flags are normalized/validated as uppercase values |
| Labels | UI displays reference `displayValue`; backend logic uses stable `referenceCode` |
| Active record model | Most masters retain rows and change status/`active_flag` rather than physically deleting them |
| Audit columns | Foundation tables carry creator/updater timestamps and active flags |
| Validation | Jakarta request validation runs before service-level dependency and lifecycle checks |
| Scope | A list may be filtered while an explicit inaccessible BU identifier returns `403` |

## Permission Notes

| Area | Current Enforcement |
|---|---|
| Reference Data page/menu | Active menu requires `REFERENCE_VALUE_MANAGE` |
| Reference Data backend service | No explicit `authorizationService.requirePermission(...)` observed in `ReferenceDataServiceImpl`; this should be treated as current implementation behavior and reviewed if backend enforcement is required |
| Business Unit writes | `BUSINESS_UNIT_MANAGE` |
| Business Unit reads | `BUSINESS_UNIT_MANAGE` sees all; otherwise service filters/checks accessible business units |
| Document Numbering | `BUSINESS_UNIT_MANAGE` |
| Business Unit audit | `BUSINESS_UNIT_MANAGE` |
| Module transaction reads | Allowed when user has one of approval/business/security permissions; otherwise requires `APPROVAL_REGISTRY_VIEW` |

## Reference Data APIs

Reference Data APIs use `ReferenceDataController` with base path `/api/scm/reference`.

### List Active Reference Types

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/reference/types/active` |
| Controller method | `getActiveReferenceTypes` |
| Frontend usage | `getReferenceTypes()` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads active rows from `scm_reference_type` |

Request body: none.

Response data: `List<ReferenceTypeResponse>`

| Field | Type |
|---|---|
| `referenceTypeId` | `Long` |
| `referenceTypeCode` | `String` |
| `referenceTypeName` | `String` |
| `moduleName` | `String` |
| `description` | `String` |

### Create Reference Type

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/reference/types` |
| Controller method | `createReferenceType` |
| Frontend usage | `createReferenceType(payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Checks duplicate type code; writes `scm_reference_type` |

Request body: `CreateReferenceTypeRequest`

| Field | Type | Validation |
|---|---|---|
| `referenceTypeCode` | `String` | Required, max 100, uppercase snake-case |
| `referenceTypeName` | `String` | Required, max 200 |
| `moduleName` | `String` | Required, max 100 |
| `description` | `String` | Optional, max 500 |

```json
{
  "referenceTypeCode": "SCM_SAMPLE_TYPE",
  "referenceTypeName": "SCM Sample Type",
  "moduleName": "FOUNDATION",
  "description": "Example reference type"
}
```

Response data: `ReferenceTypeResponse`.

### Update Reference Type

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/reference/types/{referenceTypeId}` |
| Controller method | `updateReferenceType` |
| Frontend usage | `updateReferenceType(referenceTypeId, payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads `scm_reference_type`; updates name/module/description for active type |

Path parameters:

| Name | Type |
|---|---|
| `referenceTypeId` | `Long` |

Request body: `UpdateReferenceTypeRequest`

| Field | Type | Validation |
|---|---|---|
| `referenceTypeName` | `String` | Required, max 200 |
| `moduleName` | `String` | Required, max 100 |
| `description` | `String` | Optional, max 500 |

Response data: `ReferenceTypeResponse`.

### Deactivate Reference Type

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/reference/types/{referenceTypeId}/deactivate` |
| Controller method | `deactivateReferenceType` |
| Frontend usage | `deactivateReferenceType(referenceTypeId, payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads type and active values; updates `scm_reference_type.active_flag` when no active values remain |

Request body: `DeactivateReferenceTypeRequest`

| Field | Type | Validation |
|---|---|---|
| `reason` | `String` | Required, max 500 |

Response data: `null`.

### List Active Reference Values

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/reference/{referenceTypeCode}/values` |
| Controller method | `getActiveReferenceValues` |
| Frontend usage | `getReferenceValues(referenceTypeCode, businessUnitId?)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE` for Reference Data page; many other pages use this lookup data |
| DB impact | Reads active `scm_reference_value` rows for type and optional business unit |

Path/query parameters:

| Name | Type | Required | Notes |
|---|---|---|---|
| `referenceTypeCode` | `String` | Yes | Uppercase reference type code in route |
| `businessUnitId` | `Long` | No | Optional BU-specific values |

Response data: `List<ReferenceValueResponse>`.

### Create Reference Value

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/reference/values` |
| Controller method | `createReferenceValue` |
| Frontend usage | `createReferenceValue(payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads reference type and duplicate value count; writes `scm_reference_value` |

Request body: `CreateReferenceValueRequest`

| Field | Type | Validation |
|---|---|---|
| `referenceTypeCode` | `String` | Required, max 100, uppercase snake-case |
| `referenceCode` | `String` | Required, max 100, uppercase snake-case |
| `displayValue` | `String` | Required, max 200 |
| `description` | `String` | Optional, max 500 |
| `sortOrder` | `Integer` | Optional, minimum 0 |
| `businessUnitId` | `Long` | Optional |

Response data: `ReferenceValueResponse`.

### Update Reference Value

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/reference/values/{referenceValueId}` |
| Controller method | `updateReferenceValue` |
| Frontend usage | `updateReferenceValue(referenceValueId, payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads reference value; updates display value, description and sort order |

Request body: `UpdateReferenceValueRequest`

| Field | Type | Validation |
|---|---|---|
| `displayValue` | `String` | Required, max 200 |
| `description` | `String` | Optional, max 500 |
| `sortOrder` | `Integer` | Optional, minimum 0 |

Response data: `ReferenceValueResponse`.

### Deactivate Reference Value

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/reference/values/{referenceValueId}/deactivate` |
| Controller method | `deactivateReferenceValue` |
| Frontend usage | `deactivateReferenceValue(referenceValueId, payload)` |
| Permission expectation | Menu/UI: `REFERENCE_VALUE_MANAGE`; no backend service permission check observed |
| DB impact | Reads reference value; updates `scm_reference_value.active_flag` unless value is system-managed |

Request body: `DeactivateReferenceValueRequest`

| Field | Type | Validation |
|---|---|---|
| `reason` | `String` | Required, max 500 |

Response data: `null`.

## Reference Value Response

| Field | Type | Notes |
|---|---|---|
| `referenceValueId` | `Long` | Value primary key |
| `referenceTypeCode` | `String` | Parent reference type |
| `referenceCode` | `String` | Value code |
| `displayValue` | `String` | UI label |
| `description` | `String` | Optional description |
| `sortOrder` | `Integer` | Display order |
| `systemFlag` | `String` | System-managed flag; system values cannot be deactivated through admin APIs |
| `businessUnitId` | `Long` | Optional BU-specific value |
| `activeFlag` | `String` | Active flag |

## Business Unit APIs

Business Unit APIs use `BusinessUnitController` with base path `/api/scm/business-units`.

### List Business Units

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/business-units` |
| Controller method | `getBusinessUnits` |
| Frontend usage | `getBusinessUnits(params?)` |
| Required permission | `BUSINESS_UNIT_MANAGE` sees all; otherwise returns only business units accessible to current user |
| DB impact | Reads `scm_business_unit`; may join/filter user BU access mappings |

Query parameters:

| Name | Type | Required |
|---|---|---|
| `statusCode` | `String` | No |
| `searchText` | `String` | No |

Response data: `List<BusinessUnitResponse>`.

### Create Business Unit

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/business-units` |
| Controller method | `createBusinessUnit` |
| Frontend usage | `createBusinessUnit(payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Validates `BUSINESS_UNIT_STATUS`; writes `scm_business_unit`; writes audit log |

Request body: `CreateBusinessUnitRequest`

| Field | Type | Validation |
|---|---|---|
| `businessUnitCode` | `String` | Required, max 50, uppercase code |
| `businessUnitName` | `String` | Required, max 200 |
| `legalEntityName` | `String` | Optional, max 200; required when activating |
| `defaultCurrencyCode` | `String` | Required, max 20, ISO uppercase currency code |
| `defaultTaxRegion` | `String` | Optional, max 100; required when activating |
| `defaultStateCode` | `String` | Optional, max 20; required when activating |
| `defaultWarehouseId` | `Long` | Optional |
| `statusCode` | `String` | Required, max 100, uppercase snake-case |

Response data: `BusinessUnitResponse`.

### Update Business Unit

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/business-units/{businessUnitId}` |
| Controller method | `updateBusinessUnit` |
| Frontend usage | `updateBusinessUnit(businessUnitId, payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Reads and updates `scm_business_unit`; writes audit entries for changed fields |

Request body: `UpdateBusinessUnitRequest` with editable name, legal entity, currency, tax region, state and default warehouse fields.

Response data: `BusinessUnitResponse`.

### Get Business Unit

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/business-units/{businessUnitId}` |
| Controller method | `getBusinessUnit` |
| Frontend usage | Detail/edit flows in Business Unit UI |
| Required permission | `BUSINESS_UNIT_MANAGE` or business unit access for the target BU |
| DB impact | Reads `scm_business_unit` |

Response data: `BusinessUnitResponse`.

### Update Business Unit Status

| Field | Value |
|---|---|
| Method | `PATCH` |
| Path | `/api/scm/business-units/{businessUnitId}/status` |
| Controller method | `updateBusinessUnitStatus` |
| Frontend usage | `updateBusinessUnitStatus(businessUnitId, payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Validates `BUSINESS_UNIT_STATUS`; updates BU status; writes audit log |

Request body: `UpdateBusinessUnitStatusRequest`

| Field | Type | Validation |
|---|---|---|
| `statusCode` | `String` | Required, max 100, uppercase snake-case |
| `reason` | `String` | Optional, max 1000; required when status is not `ACTIVE` |

Response data: `BusinessUnitResponse`.

### Assign Business Unit User Access

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/business-units/{businessUnitId}/user-access` |
| Controller method | `assignUserAccess` |
| Frontend usage | `assignBusinessUnitUserAccess(businessUnitId, payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Reads SCM user status and access type reference; writes BU access mapping; writes audit log |

Request body: `AssignBusinessUnitUserAccessRequest`

| Field | Type | Validation |
|---|---|---|
| `userName` | `String` | Required, max 150 |
| `accessTypeCode` | `String` | Required, max 100, uppercase snake-case |

Response data: `null`.

## Document Numbering APIs

Document numbering APIs are under `/api/scm/business-units` because rules are scoped by business unit.

### List Numbering Rules

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/business-units/{businessUnitId}/numbering-rules` |
| Controller method | `getNumberRules` |
| Frontend usage | `getBusinessUnitNumberRules(businessUnitId)` |
| Required permission | `BUSINESS_UNIT_MANAGE` or business unit access for the target BU |
| DB impact | Reads `scm_document_number_rule` for business unit |

Response data: `List<DocumentNumberRuleResponse>`.

### Create Numbering Rule

| Field | Value |
|---|---|
| Method | `POST` |
| Path | `/api/scm/business-units/{businessUnitId}/numbering-rules` |
| Controller method | `createNumberRule` |
| Frontend usage | `createNumberRule(businessUnitId, payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Validates active BU, module transaction and reset frequency; writes numbering rule; writes audit log |

Request body: `CreateNumberRuleRequest`

| Field | Type | Validation |
|---|---|---|
| `ruleCode` | `String` | Required, max 100, uppercase code |
| `moduleName` | `String` | Required, max 100, uppercase snake-case |
| `transactionType` | `String` | Required, max 100, uppercase snake-case |
| `prefix` | `String` | Required, max 50 |
| `includeYearFlag` | `String` | Optional, `Y` or `N` |
| `includeMonthFlag` | `String` | Optional, `Y` or `N`; year must be enabled if month is enabled |
| `sequenceLength` | `Integer` | Required, min 3, max 20 |
| `resetFrequencyCode` | `String` | Required, max 100, uppercase snake-case |
| `effectiveFrom` | `LocalDate` | Required |
| `effectiveTo` | `LocalDate` | Optional, future or present; cannot be before `effectiveFrom` |

Response data: `DocumentNumberRuleResponse`.

### Update Numbering Rule

| Field | Value |
|---|---|
| Method | `PUT` |
| Path | `/api/scm/business-units/numbering-rules/{numberRuleId}` |
| Controller method | `updateNumberRule` |
| Frontend usage | `updateNumberRule(numberRuleId, payload)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Reads existing rule; validates active BU/module transaction/reset frequency; updates numbering rule; writes audit log |

Request body: `UpdateNumberRuleRequest`, same as create plus optional `activeFlag` (`Y` or `N`).

Response data: `DocumentNumberRuleResponse`.

### Get Business Unit Audit

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/business-units/{businessUnitId}/audit` |
| Controller method | `getAudit` |
| Frontend usage | `getBusinessUnitAudit(businessUnitId)` |
| Required permission | `BUSINESS_UNIT_MANAGE` |
| DB impact | Reads BU audit log entries |

Response data: `List<AuditLogResponse>`.

## Module Transaction Metadata APIs

These APIs support approval configuration and document numbering setup.

### List Module Transactions

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/module-transactions` |
| Controller method | `getAll` |
| Frontend usage | `getModuleTransactions(params?)` |
| Required permission | Any of `APPROVAL_REGISTRY_VIEW`, `APPROVAL_REGISTRY_MANAGE`, `APPROVAL_RULE_VIEW`, `APPROVAL_RULE_MANAGE`, `BUSINESS_UNIT_MANAGE`, `SECURITY_ACCESS_MANAGE`; otherwise service requires `APPROVAL_REGISTRY_VIEW` |
| DB impact | Reads module transaction metadata |

Query parameters: `moduleCode`, `approvalEnabledFlag`, `documentNumberingEnabledFlag`.

Response data: `List<ModuleTransactionResponse>`.

### List Database Views

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/module-transactions/database-views` |
| Controller method | `getDatabaseViews` |
| Frontend usage | `getDatabaseViews(params?)` |
| Required permission | Same module transaction read permission behavior |
| DB impact | Reads database view metadata |

Query parameters: `searchText`.

Response data: `List<DatabaseViewResponse>`.

### List Database View Columns

| Field | Value |
|---|---|
| Method | `GET` |
| Path | `/api/scm/module-transactions/database-views/{viewName}/columns` |
| Controller method | `getDatabaseViewColumns` |
| Frontend usage | `getDatabaseViewColumns(viewName, params?)` |
| Required permission | Same module transaction read permission behavior |
| DB impact | Reads database view column metadata |

Path/query parameters: `viewName`, optional `searchText`.

Response data: `List<DatabaseViewColumnResponse>`.

## Calendar Setup APIs

Calendar APIs use `CalendarController` with base path `/api/scm/calendars`. Writes require `CALENDAR_MANAGE`; reads require `CALENDAR_VIEW` unless the user already has `CALENDAR_MANAGE`.

### Calendar Master

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `POST /api/scm/calendars` | `createCalendar` | `CreateCalendarRequest` | `CalendarResponse` | `createCalendar(payload)` | Inserts `scm_calendar`; checks duplicate calendar code and reference status |
| `PUT /api/scm/calendars/{calendarId}` | `updateCalendar` | `UpdateCalendarRequest` | `CalendarResponse` | `updateCalendar(calendarId, payload)` | Reads and updates `scm_calendar` |
| `GET /api/scm/calendars` | `getCalendars` | Query: `statusCode`, `searchText` | `List<CalendarResponse>` | `getCalendars(params?)` | Reads active `scm_calendar` |
| `GET /api/scm/calendars/{calendarId}` | `getCalendar` | None | `CalendarResponse` | Not directly used by current API client | Reads `scm_calendar` |
| `PATCH /api/scm/calendars/{calendarId}/status` | `updateCalendarStatus` | `UpdateCalendarStatusRequest` | `CalendarResponse` | `updateCalendarStatus(calendarId, payload)` | Updates `scm_calendar.status_code` |

Request fields:

| DTO | Fields |
|---|---|
| `CreateCalendarRequest` | `calendarCode`, `calendarName`, `description`, `fiscalYearStartMonth`, `statusCode` |
| `UpdateCalendarRequest` | `calendarName`, `description`, `fiscalYearStartMonth` |
| `UpdateCalendarStatusRequest` | `statusCode`, `reason` |

Response fields: `calendarId`, `calendarCode`, `calendarName`, `description`, `fiscalYearStartMonth`, `statusCode`, `activeFlag`.

### Financial Years, Periods, Holidays and BU Assignment

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `POST /api/scm/calendars/{calendarId}/financial-years` | `createFinancialYear` | `CreateFinancialYearRequest` | `FinancialYearResponse` | `createFinancialYear(calendarId, payload)` | Inserts `scm_financial_year`; validates date overlap |
| `PUT /api/scm/calendars/financial-years/{financialYearId}` | `updateFinancialYear` | `UpdateFinancialYearRequest` | `FinancialYearResponse` | `updateFinancialYear(financialYearId, payload)` | Updates `scm_financial_year` |
| `GET /api/scm/calendars/{calendarId}/financial-years` | `getFinancialYears` | None | `List<FinancialYearResponse>` | `getFinancialYears(calendarId)` | Reads active `scm_financial_year` |
| `PATCH /api/scm/calendars/financial-years/{financialYearId}/status` | `updateFinancialYearStatus` | `UpdateFinancialYearStatusRequest` | `FinancialYearResponse` | `updateFinancialYearStatus(financialYearId, payload)` | Updates `scm_financial_year.status_code` |
| `POST /api/scm/calendars/{calendarId}/periods` | `createPeriod` | `CreateCalendarPeriodRequest` | `CalendarPeriodResponse` | `createCalendarPeriod(calendarId, payload)` | Inserts `scm_calendar_period`; validates date overlap |
| `PUT /api/scm/calendars/periods/{periodId}` | `updatePeriod` | `UpdateCalendarPeriodRequest` | `CalendarPeriodResponse` | `updateCalendarPeriod(periodId, payload)` | Updates `scm_calendar_period` |
| `GET /api/scm/calendars/{calendarId}/periods` | `getPeriods` | None | `List<CalendarPeriodResponse>` | `getCalendarPeriods(calendarId)` | Reads active `scm_calendar_period` |
| `PATCH /api/scm/calendars/periods/{periodId}/status` | `updatePeriodStatus` | `UpdateCalendarPeriodStatusRequest` | `CalendarPeriodResponse` | `updateCalendarPeriodStatus(periodId, payload)` | Updates `scm_calendar_period.period_status_code` |
| `POST /api/scm/calendars/{calendarId}/holidays` | `createHoliday` | `CreateCalendarHolidayRequest` | `CalendarHolidayResponse` | `createCalendarHoliday(calendarId, payload)` | Inserts `scm_calendar_holiday`; validates period coverage |
| `PUT /api/scm/calendars/holidays/{holidayId}` | `updateHoliday` | `UpdateCalendarHolidayRequest` | `CalendarHolidayResponse` | `updateCalendarHoliday(holidayId, payload)` | Updates `scm_calendar_holiday` |
| `GET /api/scm/calendars/{calendarId}/holidays` | `getHolidays` | None | `List<CalendarHolidayResponse>` | `getCalendarHolidays(calendarId)` | Reads active `scm_calendar_holiday` |
| `GET /api/scm/calendars/{calendarId}/business-units` | `getBusinessUnitCalendarAssignments` | None | `List<BusinessUnitCalendarResponse>` | `getBusinessUnitCalendarAssignments(calendarId)` | Reads `scm_business_unit_calendar`, `scm_business_unit`, `scm_calendar` |
| `POST /api/scm/calendars/{calendarId}/business-units` | `assignBusinessUnitCalendar` | `AssignBusinessUnitCalendarRequest` | `null` | `assignBusinessUnitCalendar(calendarId, payload)` | Inserts or updates `scm_business_unit_calendar` assignment data |

Important request fields:

| DTO | Fields |
|---|---|
| `CreateFinancialYearRequest` | `financialYearCode`, `financialYearName`, `startDate`, `endDate`, `statusCode`, `fiscalYear` |
| `CreateCalendarPeriodRequest` | `financialYearId`, `periodCode`, `periodName`, `periodTypeCode`, `startDate`, `endDate`, `periodStatusCode`, `periodNumber` |
| `CreateCalendarHolidayRequest` | `financialYearId`, `holidayDate`, `holidayName`, `dayTypeCode`, `description` |
| `AssignBusinessUnitCalendarRequest` | `businessUnitId`, `effectiveFrom`, `effectiveTo` |

## Unit Of Measure APIs

UOM APIs use `UomController` with base path `/api/scm/uoms`. Writes require `UOM_MANAGE`; reads require `UOM_VIEW` unless the user already has `UOM_MANAGE`.

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `POST /api/scm/uoms/classes` | `createClass` | `CreateUomClassRequest` | `UomClassResponse` | `createUomClass(payload)` | Inserts `scm_uom_class`; checks duplicate class code |
| `PUT /api/scm/uoms/classes/{uomClassId}` | `updateClass` | `UpdateUomClassRequest` | `UomClassResponse` | `updateUomClass(uomClassId, payload)` | Updates `scm_uom_class` |
| `PATCH /api/scm/uoms/classes/{uomClassId}/status` | `updateClassStatus` | `UpdateUomStatusRequest` | `UomClassResponse` | `updateUomClassStatus(uomClassId, payload)` | Updates `scm_uom_class.status_code` |
| `GET /api/scm/uoms/classes` | `getClasses` | Query: `statusCode`, `searchText` | `List<UomClassResponse>` | `getUomClasses(params?)` | Reads active `scm_uom_class` |
| `POST /api/scm/uoms` | `createUom` | `CreateUomRequest` | `UomResponse` | `createUom(payload)` | Inserts `scm_uom`; validates one active base UOM per class |
| `PUT /api/scm/uoms/{uomId}` | `updateUom` | `UpdateUomRequest` | `UomResponse` | `updateUom(uomId, payload)` | Updates `scm_uom` |
| `PATCH /api/scm/uoms/{uomId}/status` | `updateUomStatus` | `UpdateUomStatusRequest` | `UomResponse` | `updateUomStatus(uomId, payload)` | Updates `scm_uom.status_code` |
| `GET /api/scm/uoms` | `getUoms` | Query: `uomClassId`, `statusCode`, `searchText` | `List<UomResponse>` | `getUoms(params?)` | Reads `scm_uom` joined to `scm_uom_class` |
| `POST /api/scm/uoms/conversions` | `createConversion` | `CreateUomConversionRequest` | `UomConversionResponse` | `createUomConversion(payload)` | Inserts `scm_uom_conversion`; validates overlap |
| `PUT /api/scm/uoms/conversions/{uomConversionId}` | `updateConversion` | `UpdateUomConversionRequest` | `UomConversionResponse` | `updateUomConversion(uomConversionId, payload)` | Updates `scm_uom_conversion` |
| `PATCH /api/scm/uoms/conversions/{uomConversionId}/status` | `updateConversionStatus` | `UpdateUomStatusRequest` | `UomConversionResponse` | `updateUomConversionStatus(uomConversionId, payload)` | Updates `scm_uom_conversion.status_code` |
| `GET /api/scm/uoms/conversions` | `getConversions` | Query: `fromUomId`, `toUomId`, `statusCode` | `List<UomConversionResponse>` | `getUomConversions(params?)` | Reads `scm_uom_conversion` joined to `scm_uom` |

Request fields:

| DTO | Fields |
|---|---|
| `CreateUomClassRequest` | `uomClassCode`, `uomClassName`, `description`, `statusCode` |
| `CreateUomRequest` | `uomCode`, `uomName`, `uomClassId`, `baseUomFlag`, `decimalPrecision`, `description`, `statusCode` |
| `CreateUomConversionRequest` | `fromUomId`, `toUomId`, `conversionFactor`, `effectiveFrom`, `effectiveTo`, `statusCode` |
| `UpdateUomStatusRequest` | `statusCode`, `reason` |

## Item Category APIs

Item Category APIs use `ItemCategoryController` with base path `/api/scm/item-categories`. Writes require `ITEM_CATEGORY_MANAGE`; reads require `ITEM_CATEGORY_VIEW` unless the user already has `ITEM_CATEGORY_MANAGE`.

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `POST /api/scm/item-categories` | `create` | `CreateItemCategoryRequest` | `ItemCategoryResponse` | `createItemCategory(payload)` | Inserts `scm_item_category`; validates category code and reference values |
| `PUT /api/scm/item-categories/{itemCategoryId}` | `update` | `UpdateItemCategoryRequest` | `ItemCategoryResponse` | `updateItemCategory(itemCategoryId, payload)` | Updates `scm_item_category` |
| `PATCH /api/scm/item-categories/{itemCategoryId}/status` | `updateStatus` | `UpdateItemCategoryStatusRequest` | `ItemCategoryResponse` | `updateItemCategoryStatus(itemCategoryId, payload)` | Updates `scm_item_category.status_code` |
| `GET /api/scm/item-categories/{itemCategoryId}` | `get` | None | `ItemCategoryResponse` | Not directly used by current API client | Reads `scm_item_category` with parent category details |
| `GET /api/scm/item-categories` | `getAll` | Query: `parentCategoryId`, `categoryLevelCode`, `itemTypeCode`, `statusCode`, `searchText` | `List<ItemCategoryResponse>` | `getItemCategories(params?)` | Reads active `scm_item_category`; self-joins parent category |

Request fields:

| DTO | Fields |
|---|---|
| `CreateItemCategoryRequest` | `categoryCode`, `categoryName`, `parentCategoryId`, `categoryLevelCode`, `itemTypeCode`, `description`, `statusCode` |
| `UpdateItemCategoryRequest` | `categoryName`, `parentCategoryId`, `categoryLevelCode`, `itemTypeCode`, `description` |
| `UpdateItemCategoryStatusRequest` | `statusCode`, `reason` |

Response fields: `itemCategoryId`, `categoryCode`, `categoryName`, `parentCategoryId`, `parentCategoryCode`, `parentCategoryName`, `categoryLevelCode`, `itemTypeCode`, `description`, `statusCode`, `activeFlag`.

## Item Code Rule APIs

Item Code Rule APIs use `ItemCodeRuleController` with base path `/api/scm/item-code-rules`. Writes require `ITEM_CODE_RULE_MANAGE`; reads require `ITEM_CODE_RULE_VIEW` unless the user already has `ITEM_CODE_RULE_MANAGE`.

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `POST /api/scm/item-code-rules` | `create` | `CreateItemCodeRuleRequest` | `ItemCodeRuleResponse` | `createItemCodeRule(payload)` | Inserts `scm_item_code_rule`; checks duplicate rule and active scope |
| `PUT /api/scm/item-code-rules/{itemCodeRuleId}` | `update` | `UpdateItemCodeRuleRequest` | `ItemCodeRuleResponse` | `updateItemCodeRule(itemCodeRuleId, payload)` | Updates `scm_item_code_rule` |
| `GET /api/scm/item-code-rules/{itemCodeRuleId}` | `get` | None | `ItemCodeRuleResponse` | Not directly used by current API client | Reads `scm_item_code_rule` joined to business unit and category |
| `GET /api/scm/item-code-rules` | `getAll` | Query: `businessUnitId`, `itemTypeCode`, `itemCategoryId`, `activeFlag`, `searchText` | `List<ItemCodeRuleResponse>` | `getItemCodeRules(params?)` | Reads `scm_item_code_rule`, `scm_business_unit`, `scm_item_category` |

Request fields:

| DTO | Fields |
|---|---|
| `CreateItemCodeRuleRequest` | `ruleCode`, `businessUnitId`, `itemTypeCode`, `itemCategoryId`, `manualCodeAllowedFlag`, `autoGenerateFlag`, `prefix`, `includeItemTypeFlag`, `includeCategoryFlag`, `includeYearFlag`, `includeMonthFlag`, `sequenceLength`, `resetFrequencyCode`, `effectiveFrom`, `effectiveTo` |
| `UpdateItemCodeRuleRequest` | `businessUnitId`, `itemTypeCode`, `itemCategoryId`, `manualCodeAllowedFlag`, `autoGenerateFlag`, `prefix`, `includeItemTypeFlag`, `includeCategoryFlag`, `includeYearFlag`, `includeMonthFlag`, `sequenceLength`, `resetFrequencyCode`, `effectiveFrom`, `effectiveTo`, `activeFlag` |

Response fields include the request fields plus `itemCodeRuleId`, `businessUnitCode`, `businessUnitName`, `categoryCode`, `categoryName`, `currentSequence`, and `activeFlag`.

## Inventory Setup APIs

Inventory Setup uses `InventorySetupController` under `/api/scm/inventory`. It defines the physical and organisational structure consumed by receiving, stock, issue, transfer, count and asset operations. Writes require `INVENTORY_SETUP_MANAGE`.

### Setup Endpoint Matrix

| Resource | List Endpoint | Create Endpoint | Update Endpoint |
|---|---|---|---|
| Departments | `GET /departments` | `POST /departments` | `PUT /departments/{departmentId}` |
| Rooms | `GET /rooms` | `POST /rooms` | `PUT /rooms/{roomId}` |
| Warehouses | `GET /warehouses` | `POST /warehouses` | `PUT /warehouses/{warehouseId}` |
| Sub-inventories | `GET /sub-inventories` | `POST /sub-inventories` | `PUT /sub-inventories/{subInventoryId}` |
| Locators | `GET /locators` | `POST /locators` | `PUT /locators/{locatorId}` |
| Item locations | `GET /item-locations` | `POST /item-locations` | `PUT /item-locations/{itemLocationId}` |

All paths above are relative to `/api/scm/inventory`. Creates return `201`; updates and reads return `200`. Responses use `Map<String,Object>` rather than typed DTO records. This weakens compile-time validation and OpenAPI discoverability, so clients must follow the field contract carefully.

### Read Permission Model

Warehouse, sub-inventory, locator and item-location lookups are allowed to `INVENTORY_SETUP_VIEW`, `INVENTORY_SETUP_MANAGE`, or a supported consuming permission such as GRN, stock, issue, request fulfillment, transfer, adjustment, physical count or asset operation permissions. Department and room lookups use a narrower but still shared set for stock/asset request and security flows.

This is deliberate lookup reuse: an operator may need to select a warehouse without receiving authority to maintain warehouse setup. All create/update operations still require `INVENTORY_SETUP_MANAGE`.

### Payload Fields And Defaults

| Resource | Required On Create | Optional / Defaulted Fields |
|---|---|---|
| Department | `departmentCode`, `departmentName`, `businessUnitId` | `departmentTypeCode=ACADEMIC`, `parentDepartmentId`, `statusCode=ACTIVE` |
| Room | `roomCode`, `roomName`, `businessUnitId` | `roomTypeCode=OFFICE`, `departmentId`, `statusCode=ACTIVE` |
| Warehouse | `warehouseCode`, `warehouseName`, `businessUnitId` | `warehouseTypeCode=CENTRAL_STORE`, `departmentId`, `statusCode=ACTIVE` |
| Sub-inventory | `subInventoryCode`, `subInventoryName`, `warehouseId` | `subInventoryTypeCode=GENERAL`, stockable/receivable/issuable flags default `Y`, `statusCode=ACTIVE` |
| Locator | `locatorCode`, `locatorName`, `subInventoryId` | `locatorTypeCode=BIN`, `roomId`, `capacityQuantity`, `statusCode=ACTIVE` |
| Item location | `itemId`, `warehouseId`, `subInventoryId` | `locatorId`, min/max/reorder quantities, receipt/issue defaults `N`, `statusCode=ACTIVE` |

List filters:

- departments: `businessUnitId`, `statusCode`, `searchText`;
- rooms: `businessUnitId`, `departmentId`, `statusCode`, `searchText`;
- warehouses: `businessUnitId`, `departmentId`, `statusCode`, `searchText`;
- sub-inventories: `warehouseId`, `statusCode`, `searchText`;
- locators: `subInventoryId`, `statusCode`, `searchText`; and
- item locations: `businessUnitId`, `itemId`, `warehouseId`, `statusCode`, `searchText`.

!!! caution "Map payload validation"
    The controller does not use typed `` request DTOs for Inventory Setup. Required fields and `Y`/`N` flags are checked manually in the service. Unknown fields may be ignored by mapper usage, while type-conversion mistakes become business/runtime errors. Migrating these APIs to typed request/response DTOs would improve contract safety.

### Physical Hierarchy

```mermaid
flowchart TB
  BU[Business Unit] --> DEPT[Department]
  BU --> ROOM[Room]
  DEPT --> ROOM
  BU --> WH[Warehouse]
  DEPT --> WH
  WH --> SUB[Sub-inventory]
  SUB --> LOC[Locator]
  ROOM --> LOC
  ITEM[Item] --> ITEM_LOC[Item Location]
  WH --> ITEM_LOC
  SUB --> ITEM_LOC
  LOC --> ITEM_LOC
```

Create parents before children. Item-location flags and replenishment quantities influence downstream defaults; they do not themselves create stock balances.

## Employee Directory APIs

Employee Directory APIs use `EmployeeDirectoryController` with base path `/api/scm/employee-directory`. The service calls `authorizationService.getCurrentUserProfile()` to require a valid active SCM user context, but it does not require a named permission such as `SECURITY_USER_READ`.

| Endpoint | Controller Method | Request | Response Data | Frontend Usage | DB Impact |
|---|---|---|---|---|---|
| `GET /api/scm/employee-directory` | `searchEmployees` | Query: `searchText`, `activeOnly`, `limit` | `List<EmployeeDirectoryResponse>` | `searchEmployees(params?)` | Reads `scm_employee_directory_v`; clamps `limit` to `1..100` |
| `GET /api/scm/employee-directory/page` | `searchEmployeesPage` | Query: `searchText`, `activeOnly`, `page`, `size` | `PagedResponse<EmployeeDirectoryResponse>` | `searchEmployeesPage(params?)` | Counts and reads `scm_employee_directory_v`; clamps `size` to `1..100` |
| `GET /api/scm/employee-directory/{personNumber}` | `getEmployee` | None | `EmployeeDirectoryResponse` | `getEmployee(personNumber)` | Reads `scm_employee_directory_v`; returns 404 when person is not found |

Query defaults: `activeOnly=Y`, `limit=25`, `page=0`, `size=25`. Only `activeOnly=N` includes inactive rows; any other value behaves as `Y`.

Response fields: `personNumber`, `displayName`, `currentDepartmentId`, `currentDepartmentName`, `currentDesignationId`, `currentDesignationName`, `currentActiveFlag`.

## Cross-Domain Lifecycle Rules

### Reference Data

Reference values are configuration dependencies, not free-form labels.

| Rule | Current Behavior |
|---|---|
| Type code uniqueness | Duplicate active/existing type code is rejected |
| Value uniqueness | Duplicate code within its type and BU scope is rejected |
| Type deactivation | Rejected while active values remain |
| System value deactivation | Rejected through admin API |
| Deactivation reason | Required for both type and value deactivation |
| Lookup result | Returns active values ordered for display, optionally scoped by BU |
| Business logic | Must compare `referenceCode`, never `displayValue` |

Changing a display value is generally safer than changing a code because codes participate in backend logic, filters and persisted transaction state. Codes are intentionally not editable through update endpoints.

### Business Units And Access

A business unit can be visible through `BUSINESS_UNIT_MANAGE` or through an active user-BU mapping.

```mermaid
flowchart TB
  REQUEST[Read Business Unit] --> MANAGE{BUSINESS_UNIT_MANAGE?}
  MANAGE -->|Yes| ALL[Allow All Business Units]
  MANAGE -->|No| ACCESS{Active BU Assignment?}
  ACCESS -->|Yes| ALLOW[Allow Target / Include In List]
  ACCESS -->|No| DENY[Filter From List Or Return 403]
```

Activation requires legal entity name, default currency, tax region and state code. A reason is mandatory when moving away from `ACTIVE`. New transactions call `requireActiveBusinessUnit`, so an inactive status blocks future operational use while historical references remain.

`POST /{businessUnitId}/user-access` adds/reactivates one access mapping. Unlike the security bulk-assignment API, this endpoint does not replace all BU assignments for the user. The target SCM user and access type reference must exist.

Business Unit writes generate audit records. General field edits are logged field-by-field; status, user-access and numbering-rule operations use explicit action entries.

### Document Numbering

A valid numbering rule requires all of the following:

- an active business unit;
- a unique rule code;
- an active module/transaction combination enabled for document numbering;
- no competing rule for the same BU/module/transaction scope;
- a valid reset-frequency reference value;
- `effectiveTo` not earlier than `effectiveFrom`;
- sequence length from 3 through 20; and
- year inclusion when month inclusion is enabled.

```json
{
  "ruleCode": "PO_BU01",
  "moduleName": "PURCHASING",
  "transactionType": "PURCHASE_ORDER",
  "prefix": "PO",
  "includeYearFlag": "Y",
  "includeMonthFlag": "N",
  "sequenceLength": 6,
  "resetFrequencyCode": "FINANCIAL_YEAR",
  "effectiveFrom": "2026-04-01",
  "effectiveTo": null
}
```

The rule update API does not reset `currentSequence`. Sequence allocation must remain atomic in the transaction service/mapper; clients must never calculate the next document number themselves. Deactivating or expiring a rule can block new document creation for its transaction type.

### Calendar Hierarchy

```mermaid
flowchart TB
  CAL[Calendar] --> FY[Financial Year]
  FY --> PERIOD[Periods]
  FY --> HOLIDAY[Holidays]
  CAL --> ASSIGN[Business Unit Assignment]
  ASSIGN --> TXN[Transaction Date Validation]
  PERIOD --> TXN
  TXN --> OPEN{Period OPEN?}
  OPEN -->|Yes| ALLOW[Allow Date]
  OPEN -->|No| REJECT[Reject Closed Or Locked Period]
```

| Object | Important Invariants |
|---|---|
| Calendar | Unique code; fiscal start month valid; activation requires configured calendar structure enforced by service |
| Financial year | Date range valid; cannot overlap another FY in calendar; locked year cannot be edited |
| Period | Must fall inside selected FY; cannot overlap another period; locked period cannot be edited |
| Holiday | Date must fall inside selected FY |
| BU assignment | Calendar and BU must be active; assignment dates valid; overlapping assignment rejected |
| Transaction-date check | Assignment must cover date and matching period must be `OPEN` |

Status changes away from `ACTIVE` or `OPEN` require a reason where implemented. Closing a period is operationally significant and should be tested against posting flows before rollout.

### UOM Model

A UOM class groups compatible units. One active base UOM is permitted per class. A conversion:

- cannot convert a UOM to itself;
- must use units from the same class;
- requires a positive conversion factor;
- requires a valid effective range; and
- cannot overlap an active conversion for the same pair.

```text
converted quantity = source quantity x conversion factor
```

Confirm the stored direction (`fromUomId` to `toUomId`) before using a factor. Reciprocal conversion is not implied unless separately configured or explicitly supported by consuming logic. Deactivation requires a reason when status moves away from `ACTIVE`.

### Item Category Hierarchy

Categories form a parent-child hierarchy. The service prevents a category from being its own parent and requires an active parent. A category with active children cannot be made inactive or blocked.

Before changing parent, category level or item type, review existing item masters and code-rule scopes. The API validates direct constraints but does not turn a hierarchy change into a transactional migration of dependent master data.

### Item Code Rules

An item-code rule is valid only when:

- at least one of manual entry or auto-generation is enabled;
- month sequence inclusion also enables financial-year inclusion;
- category inclusion supplies an item category;
- auto-generation has enough deterministic content through prefix, item type or category;
- effective dates are ordered; and
- no overlapping active rule exists for the same BU/item-type/category scope.

`currentSequence` is returned for administration but must not be edited by clients. Rule changes affect future item generation, not existing item codes.

### Inventory Setup Hierarchy

Inventory setup records should be activated from parent to child and deactivated in the reverse direction. Before deactivating a warehouse, sub-inventory or locator, inspect current stock balances, open receipts/issues/transfers, item-location defaults and asset custody references. The current Map-based service does not provide one universal dependency-preview endpoint.

| Change | Downstream Risk |
|---|---|
| Warehouse status/type/department | Receiving, transfers, stock visibility and user warehouse scope |
| Sub-inventory stockable/receivable/issuable flags | Transaction eligibility |
| Locator or room change | Physical put-away and traceability |
| Item-location defaults | Receipt/issue default selection |
| Min/max/reorder quantities | Replenishment analytics and controls |

### Employee Directory

The employee directory is a read-only projection over `scm_employee_directory_v`. It requires an active SCM profile but no dedicated directory permission.

| Query | Guardrail |
|---|---|
| Simple search | Default `limit=25`; clamped to `1..100` |
| Paged search | Default `page=0`, `size=25`; size clamped to `1..100` |
| Active filter | Only `activeOnly=N` includes inactive employees |
| Person lookup | Returns `404` when no matching person exists |

Do not treat directory output as proof that the employee has an Authorization Server login or an SCM security record. It is the source lookup used before onboarding.

## Error And Conflict Guide

| HTTP Status | Common Foundation Cause |
|---|---|
| `400 Bad Request` | Invalid payload, code/flag format, date ordering, unsupported reference code or invalid module/transaction pair |
| `401 Unauthorized` | Missing/invalid bearer token |
| `403 Forbidden` | Missing manage/view permission or BU scope |
| `404 Not Found` | Foundation record, employee, parent, UOM, BU or related target absent |
| `409 Conflict` | Duplicate code/scope, active-child dependency, overlapping dates/conversions, locked period/year or no update |
| `500 Internal Server Error` | Unhandled database/integration failure; inspect server logs |

A list returning no rows can mean no matching records or scope filtering. An explicit `GET /{id}` returning `403` distinguishes an inaccessible target from a missing one where the service checks scope after loading the record.

## Safe Configuration Procedure

1. Identify every dependent module and current active record.
2. Verify the operator has the domain manage permission and required BU scope.
3. Capture current response and audit evidence.
4. Validate reference codes and effective dates before mutation.
5. Apply one bounded configuration change.
6. Reload the changed record and dependent lists.
7. Test one downstream create/post operation that consumes it.
8. Test an invalid or out-of-scope operation is still rejected.
9. Review audit output where the domain supports it.
10. Roll out to additional BUs only after the representative flow passes.

## Verification Matrix

| Scenario | Expected Result |
|---|---|
| User has manage permission | Read and write APIs for that domain succeed |
| User has view permission only | Reads succeed; writes return `403` |
| BU-scoped user lists BUs | Only assigned business units appear |
| Direct inaccessible BU requested | `403` |
| Reference type has active values | Type deactivation rejected |
| System reference value deactivation attempted | Rejected |
| Duplicate numbering scope created | `409 Conflict` |
| Numbering month enabled without year | Request rejected |
| Financial-year or period dates overlap | `409 Conflict` |
| Locked year/period edited | Request rejected |
| Second active base UOM in class | Request rejected |
| Cross-class or overlapping conversion | Request rejected |
| Category with active children deactivated | Request rejected |
| Item code rule has neither manual nor auto mode | Request rejected |
| Inventory setup write without `INVENTORY_SETUP_MANAGE` | `403 Forbidden` |
| Operational user reads permitted warehouse lookup | Read succeeds without setup-manage authority |
| Inventory hierarchy changed with live stock | Must be dependency-reviewed before rollout |
| Employee search size exceeds 100 | Service clamps result size to 100 |
| Reference API called directly by basic SCM user | Currently reaches service; track backend authorization gap |

## Evidence Sources

| Evidence | Source |
|---|---|
| Reference endpoints | `ReferenceDataController.java` |
| Reference DTOs and behavior | `dto/reference/**`, `ReferenceDataServiceImpl.java` |
| Business unit endpoints | `BusinessUnitController.java` |
| Business unit DTOs and behavior | `dto/businessunit/**`, `BusinessUnitServiceImpl.java` |
| Module transaction endpoints | `ModuleTransactionController.java`, `ModuleTransactionServiceImpl.java` |
| Calendar endpoints | `CalendarController.java`, `CalendarServiceImpl.java`, `CalendarMapper.java` |
| UOM endpoints | `UomController.java`, `UomServiceImpl.java`, `UomMapper.java` |
| Item category endpoints | `ItemCategoryController.java`, `ItemCategoryServiceImpl.java`, `ItemCategoryMapper.java` |
| Item code rule endpoints | `ItemCodeRuleController.java`, `ItemCodeRuleServiceImpl.java`, `ItemCodeRuleMapper.java` |
| Inventory setup endpoints | `InventorySetupController.java`, `InventorySetupServiceImpl.java`, `InventorySetupMapper.java` |
| Employee directory endpoints | `EmployeeDirectoryController.java`, `EmployeeDirectoryServiceImpl.java`, `EmployeeDirectoryMapper.java` |
| Frontend usage | `src/api/scm/referenceData.ts`, `src/api/scm/businessUnits.ts`, `src/api/scm/calendars.ts`, `src/api/scm/uom.ts`, `src/api/scm/itemCategories.ts`, `src/api/scm/itemCodeRules.ts`, `src/api/scm/inventory.ts`, `src/api/scm/employeeDirectory.ts` |
| Active menu permission | `.internal/scm/SCM_active_menu_permission_matrix.md` |
| Platform API gate | `config/SecurityConfig.java` |
| Common response and errors | `common/ApiResponse.java`, `exception/GlobalExceptionHandler.java` |
| Request/response contracts | `dto/reference/**`, `dto/businessunit/**`, `dto/calendar/**`, `dto/uom/**`, `dto/itemcategory/**`, `dto/itemcoderule/**`, `dto/employee/**` |

## Related Pages

- [UNIF SCM Service](services/unif-scm-service.md)
- [SCM Frontend Guide](frontend.md)
- [SCM Roles, Permissions And Navigation](roles-and-permissions.md)
- [SCM Security APIs](security-apis.md)
- [SCM Configuration Reference](configuration.md)
- [Master Data APIs](master-data-apis.md)
- [Transaction API Index](transaction-apis.md)
