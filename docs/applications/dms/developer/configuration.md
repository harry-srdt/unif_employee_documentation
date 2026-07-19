# DMS Configuration and Troubleshooting

## Configuration Areas

| Area | Details To Document |
|---|---|
| Service ports | Backend ports and gateway routes |
| Discovery | Spring application names and Eureka registration |
| Database | Datasource configuration and schema assumptions |
| File storage | Upload path, storage backend and size limits |
| Security | Required roles, token claims and gateway behavior |

## Troubleshooting Topics

| Symptom | Likely Area |
|---|---|
| DMS page opens but APIs fail | Gateway route, token relay or service registration |
| Approval list is empty | Role mapping, approver assignment or API filter |
| Upload fails | File size, storage path or backend validation |
| Approval history missing | DMS Service V1 approval history endpoint or database record chain |
