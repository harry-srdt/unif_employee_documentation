# Discovery and Registry

UNIF Employee backend services use the Discovery Server as the service registry. Business services register themselves with Eureka, and infrastructure components can use service names instead of hard-coded host/port combinations.

For the detailed service document, see [Discovery Server](../services/discovery-server.md).

## Registry Responsibilities

| Responsibility | Description |
|---|---|
| Service registration | Backend services publish their application name and network location |
| Service lookup | Gateway and service-to-service clients can resolve registered services |
| Runtime visibility | Operators can inspect which services are currently registered |

## Documentation Rule

Every backend service document should mention whether it registers with Discovery Server and what Spring application name it uses.
