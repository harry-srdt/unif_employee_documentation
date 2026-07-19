# HRMS Module Overview

## Purpose

The HRMS module covers employee and HR operations served through the HRMS backend services and HRMS React application.

## Primary Components

| Component | Purpose |
|---|---|
| `UNIF_HRMS_Core` | Core HRMS business APIs |
| `UNIF_HRMS_Security` | HRMS security and access-related APIs |
| `z8_unif_hrms_ui` | HRMS frontend application |

## Gateway Paths

| Path | Target Service |
|---|---|
| `/api/hrms/core/**` | `unif-hrms-core` |
| `/api/hrms/**` | `unif-hrms-security` |
