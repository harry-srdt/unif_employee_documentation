# SCM Approval APIs

Approval APIs document SCM approval setup and runtime approval actions. This page is reserved for endpoint-centric documentation of approval registry, approval rule, approval task and workflow action APIs.

Each approval API section should keep method, path, controller method, request body, response body, permission expectation, frontend usage, approval-state behavior and database impact together.

## Planned Sections

| Area | Current Target |
|---|---|
| Approval transaction registry | Approval registry controller/service |
| Approval rules | Approval rule controller/service |
| Approval tasks | Approval task endpoints used by approvers |
| Workflow actions | Submit, approve, reject and return actions across SCM documents |

## Documentation Rule

Document approval behavior from real code paths only. For transaction submit/approve actions, cross-link the relevant transaction API page once those pages are written.
