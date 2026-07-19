# Frontend Application Catalog

## Purpose

This catalog documents active React applications in the UNIF Employee Facing stack.

Documentation UI applications are intentionally excluded because they are obsolete and scheduled for removal.

## Active React Applications

| Application | Directory | Dev Port | Primary Backend Entry Point | Notes |
|---|---|---:|---|---|
| UNIF Landing Page | `React/z1_unif_landing_page_ui` | `5173` | API Gateway `:8080` | Entry application for employee-facing navigation and login handoff |
| MGA Admin Grievance | `React/z2_mga-admin-grievance` | `4004` | API Gateway `:8080` | Grievance administration user interface |
| MGA SRM Experience Admin | `React/z3_mga_srmexperience_admin` | `5202` | API Gateway `:8080` | SRM/admin experience interface |
| MGA My Assessment Admin | `React/z4_mga_myassessment_admin` | `5201` | API Gateway `:8080` | Assessment administration interface |
| HCM Self Service UI | `React/z5_unif_hcm_selfserviceui` | `3000` | API Gateway `:8080` | Employee self-service interface |
| DMS Application UI | `React/z6_dms_application_ui` | `6065` | API Gateway `:8080` | Document management user interface |
| UNIF SCM UI | `React/z7_unif_scm_ui` | `6067` | API Gateway `:8080` | Supply chain management user interface |
| UNIF HRMS UI | `React/z8_unif_hrms_ui` | `6066` | API Gateway `:8080` | HRMS user interface |

## Common Frontend Pattern

Most active React applications use Vite and read backend/auth configuration from environment variables such as:

| Variable | Purpose |
|---|---|
| `VITE_GATEWAY_BASE` | API Gateway base URL |
| `VITE_API_BASE` | Backend API base URL, usually the gateway |
| `VITE_OAUTH2_REGISTRATION_ID` | OAuth2 client registration ID used by the gateway |
| `VITE_HOME_URL` | Application home or redirect URL |

## Documentation Rule

Each active frontend application should eventually have its own page that covers user scope, route structure, backend APIs, environment variables, build command, deployment path and known operational notes.
