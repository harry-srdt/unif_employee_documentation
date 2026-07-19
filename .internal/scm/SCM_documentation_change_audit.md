# SCM Documentation Change Audit

This file is the working audit log for keeping SCM documentation aligned with code changes in the SCM backend and frontend repositories.

It is an internal documentation-control file. Do not add it to `mkdocs.yml` navigation.

## Repository Baseline

| Area | Local Path | GitHub Remote | Baseline Branch | Baseline Commit | Status |
|---|---|---|---|---|---|
| SCM backend service | `/home/jai/unif/unif_employee/Java/UNIF_SCM_Service` | `git@github.com:harry-srdt/UNIF_SCM_Service.git` | `main` / `origin/main` | `e4cd160` | Code aligned; local deleted `log/**` files ignored for documentation impact |
| SCM frontend app | `/home/jai/unif/unif_employee/React/z7_unif_scm_ui` | `git@github.com:harry-srdt/z7_unif_scm_ui.git` | `main` / `origin/main` | `1576ed6` | Clean |

Baseline captured on: `2026-07-09`

## Ground Rules

1. Treat code as the source of truth for technical documentation.
2. Treat the running UI and screenshots as the source of truth for end-user manual pages.
3. Ignore generated/build/runtime files when deciding documentation impact:
   - `target/**`
   - `log/**`
   - `*.log`
   - `*.class`
   - `*.tsbuildinfo`
4. Every code change audit must check both backend and frontend because API, role, menu and user workflow changes often cross both repos.
5. Role, permission and menu documentation must remain active-only unless a change is explicitly historical or migration-related.
6. If a changed file affects API behavior, update developer API documentation before considering the audit complete.
7. If a changed file affects screen flow, labels, statuses or screenshots, update user manual pages and screenshot tracker before considering the audit complete.

## Repeatable Audit Commands

Run these commands before starting a documentation update cycle.

```bash
git -C /home/jai/unif/unif_employee/Java/UNIF_SCM_Service fetch origin
git -C /home/jai/unif/unif_employee/React/z7_unif_scm_ui fetch origin
```

Check branch and local working tree state.

```bash
git -C /home/jai/unif/unif_employee/Java/UNIF_SCM_Service status --short --branch
git -C /home/jai/unif/unif_employee/React/z7_unif_scm_ui status --short --branch
```

List changed source files since the remote baseline. Review source files only; ignore generated output.

```bash
git -C /home/jai/unif/unif_employee/Java/UNIF_SCM_Service diff --name-only origin/main...HEAD
git -C /home/jai/unif/unif_employee/React/z7_unif_scm_ui diff --name-only origin/main...HEAD
```

If local uncommitted work exists, also inspect:

```bash
git -C /home/jai/unif/unif_employee/Java/UNIF_SCM_Service diff --name-only
git -C /home/jai/unif/unif_employee/React/z7_unif_scm_ui diff --name-only
```

## Documentation Impact Matrix

| Changed Area | Backend / Frontend Signals | Documentation To Review |
|---|---|---|
| API endpoint added/removed/path changed | `controller/**`, frontend `src/api/scm/**` | `docs/applications/scm/developer/*-apis.md`, `docs/applications/scm/developer/transaction-apis.md` |
| Request/response field changed | backend `dto/**`, frontend `src/types/**`, `src/api/scm/**` | API contract page for that domain; user manual if visible on screen |
| Business rule changed | backend `service/**`, frontend page validation | API docs validation/errors section; related user workflow page |
| Database table/write impact changed | backend `mapper/**`, `model/**`, `resources/sql/**` | `docs/applications/scm/developer/database.md`; DB impact section on API page |
| Role or permission changed | backend security service/SQL, frontend `security/**`, `routes/**` | `docs/applications/scm/developer/roles-and-permissions.md`; user manual role-based access page |
| Menu/navigation changed | backend navigation controller/service/SQL, frontend `navigation/**`, layout components | `docs/applications/scm/user-manual/navigation-guide.md`; role/menu documentation |
| Purchase requisition workflow changed | PR controller/service/DTO/API/page/types | PR API page; `purchase-requisitions.md`; screenshot tracker |
| Purchase order workflow changed | PO controller/service/DTO/API/page/types | PO API page; `purchase-orders.md`; screenshot tracker |
| Goods receipt workflow changed | GRN controller/service/DTO/API/page/types | GRN API page; `goods-receipts.md`; screenshot tracker |
| Supplier invoice workflow changed | invoice controller/service/DTO/API/page/types | Supplier Invoice API page; `supplier-invoices.md`; screenshot tracker |
| Stock request workflow changed | stock request controller/service/API/page/types | Stock Request API page; stock request user manual pages |
| Stock transfer workflow changed | stock transfer controller/service/API/page/types | Stock Transfer API page; stock transfer user manual page |
| Stock adjustment workflow changed | adjustment controller/service/API/page/types | Stock Adjustment API page; stock adjustment user manual page |
| Physical count workflow changed | physical count controller/service/API/page/types | Physical Count API page; physical count user manual page |
| Dashboard/landing/layout changed | frontend layout, dashboard, topbar, sidebar, landing pages | Getting Started, Navigation Guide, screenshots |
| Approval behavior changed | approval workflow backend/frontend | Approval APIs; My Approvals user manual; related transaction workflow pages |

## Per-Change Checklist

Use this checklist for each code change set.

| Step | Status | Notes |
|---|---|---|
| Fetch both SCM repos | Completed | Baseline fetched on `2026-07-09` |
| Confirm backend branch/status | Completed | Backend `main...origin/main`; only local `log/**` deletions visible |
| Confirm frontend branch/status | Completed | Frontend `main...origin/main`; clean |
| Capture changed backend source files | Pending | Run during next change review |
| Capture changed frontend source files | Pending | Run during next change review |
| Classify impacted domains | Pending | Use impact matrix above |
| Update developer API docs | Pending | Required for endpoint/DTO/business-rule changes |
| Update role/menu/permission docs | Pending | Required for security/navigation changes |
| Update user manual pages | Pending | Required for workflow/screen/status changes |
| Update screenshot tracker | Pending | Required when screen layout or workflow screenshots change |
| Run MkDocs strict build | Pending | `/home/jai/unif/unif_employee/unif_employee_documentation/.venv/bin/mkdocs build --strict` |
| Record audit result below | Pending | Add date, commits and completed documentation updates |

## Audit Log

| Date | Backend Commit | Frontend Commit | Change Summary | Documentation Action | Status |
|---|---|---|---|---|---|
| 2026-07-09 | `e4cd160` | `1576ed6` | Initial GitHub SSH baseline established for SCM backend and frontend repositories. | Created documentation change audit process. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Supplier Invoice documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Supplier Invoices user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for My Approvals documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded My Approvals user manual. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Stock Requests documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Stock Requests user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Stock Request Fulfillment documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Stock Request Fulfillment user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Stock On Hand documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Stock On Hand user manual. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Issue History documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Issue History user manual. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Stock Transfers documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Stock Transfers user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Stock Adjustments documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Stock Adjustments user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Physical Stock Count documentation. Local uncommitted Physical Count/Stock Adjustment changes intentionally ignored. | Expanded Physical Stock Count user manual and screenshot tracker. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for Physical Stock Count elaboration. | Expanded Physical Stock Count operational guidance and review/checklist content. | Completed |
| 2026-07-09 | `e4cd160` | `1576ed6` | Current pushed GitHub baseline used for My Approvals elaboration. | Expanded My Approvals operational guidance, decision checklist, approval-mode explanation and common issue handling. | Completed |

## Next Audit Target

The next documentation impact audit should start from the commits listed in the repository baseline. Compare future SCM backend and frontend changes against `origin/main`, classify them with the impact matrix, then update the affected SCM developer and user-manual pages.
