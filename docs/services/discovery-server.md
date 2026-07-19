# Discovery Server

## Purpose

The Discovery Server provides the Eureka service registry for the UNIF Employee Facing backend stack. The API Gateway uses Eureka service names in `lb://...` routes to locate active backend service instances.

## Runtime Details

| Property | Value |
|---|---|
| Service Directory | `Java/discovery-server` |
| Artifact | `discovery-server` |
| Spring Application Name | `discovery-server` |
| Port | `8761` |
| Java Version | `21` |
| Spring Boot Version | `3.3.0` |
| Spring Cloud Version | `2023.0.1` |
| Registry Type | Netflix Eureka Server |
| Cache | Spring Cache with Caffeine |

## Technology Stack

| Dependency | Purpose |
|---|---|
| Spring Cloud Netflix Eureka Server | Service registry and Eureka dashboard |
| Spring Boot Cache | Cache abstraction |
| Caffeine | Local cache provider |

## Responsibilities

| Responsibility | Description |
|---|---|
| Service registry | Receives service registrations from the API Gateway and business services |
| Service discovery | Allows gateway routes to use `lb://<spring.application.name>` targets |
| Operational visibility | Provides the Eureka registry dashboard for checking registered instances |
| Startup dependency | Must be available before gateway/business services can register reliably |

## Configuration

| Property | Value | Meaning |
|---|---|---|
| `server.port` | `8761` | Eureka server port |
| `spring.application.name` | `discovery-server` | Application name for the discovery service itself |
| `spring.cache.type` | `caffeine` | Uses Caffeine for local cache support |
| `eureka.client.register-with-eureka` | `false` | The server does not register itself as a client |
| `eureka.client.fetch-registry` | `false` | The server does not fetch another registry |
| `eureka.server.enable-self-preservation` | `false` | Self-preservation is disabled |

## Architecture Position

```mermaid
flowchart LR
    GW[API Gateway] --> EUREKA[Discovery Server :8761]
    SERVICES[Business Services] --> EUREKA
    GW --> HRMS[lb://unif-hrms-core]
    GW --> SCM[lb://unif-scm-service]
    GW --> DMS[lb://dms-service-v1]
    GW --> MGA[lb://MGA-AcademicStructure]
```

## Client Registration Pattern

Most backend services point to the same Eureka endpoint and register under their `spring.application.name`.

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://192.200.15.224:8761/eureka/
  instance:
    prefer-ip-address: true
```

For the gateway, this registration enables route targets such as:

```yaml
uri: lb://unif-scm-service
```

The `lb://` name must match the target service's `spring.application.name` exactly.

## Active Services Expected in Eureka

| Domain | Spring Application Name | Gateway Route Target |
|---|---|---|
| Platform | `api-gateway` | N/A |
| SCM | `unif-scm-service` | `lb://unif-scm-service` |
| HRMS | `unif-hrms-core` | `lb://unif-hrms-core` |
| HRMS | `unif-hrms-security` | `lb://unif-hrms-security` |
| DMS | `dms-service-v1` | `lb://dms-service-v1` |
| DMS | `dms-approval-service` | `lb://dms-approval-service` |
| DMS | `dms-hcm-integrator` | `lb://dms-hcm-integrator` |
| Examination | `MGA-AcademicStructure` | `lb://MGA-AcademicStructure` |
| Examination | `MGA-AdminGrievance` | `lb://MGA-AdminGrievance` |
| Examination | `MGA-BatchAndBulkDataProcessing` | `lb://MGA-BatchAndBulkDataProcessing` |
| Examination | `MGA-PlannedAssessmentV1` | `lb://MGA-PlannedAssessmentV1` |
| Examination | `MGA-AssessmentAdmin` | `lb://MGA-AssessmentAdmin` |
| Examination | `MGA-SubjectOfferingManagement` | `lb://MGA-SubjectOfferingManagement` |

## Startup Order

1. Start the Discovery Server.
2. Start the Authorization Server.
3. Start the API Gateway.
4. Start active business services.
5. Verify all expected services appear in the Eureka dashboard.

## Operational Checks

| Check | URL/Action | Expected Result |
|---|---|---|
| Eureka dashboard | `http://<discovery-host>:8761` | Dashboard loads |
| Registry endpoint | `http://<discovery-host>:8761/eureka/apps` | Registered apps are listed |
| Gateway registration | Dashboard contains `api-gateway` | Gateway has registered successfully |
| Business service registration | Dashboard contains expected `spring.application.name` | Service is discoverable by gateway |
| Gateway route call | Call route through gateway | Gateway resolves `lb://` target through Eureka |

## Common Issues

| Symptom | Likely Cause | What To Check |
|---|---|---|
| Service missing from Eureka dashboard | Service not running or wrong Eureka URL | Service logs and `eureka.client.service-url.defaultZone` |
| Gateway returns 503 for `lb://` route | Target service is not registered or registered under a different name | Eureka dashboard and gateway route target |
| Service appears with wrong host/IP | Instance metadata or IP preference issue | `eureka.instance.prefer-ip-address` and host networking |
| Service repeatedly registers/unregisters | Health instability or network issue | Service health, logs and network reachability |
| All clients fail to register | Discovery Server down or wrong port | Discovery process, port `8761`, firewall/network |

## Operational Note: Self-Preservation

`eureka.server.enable-self-preservation` is currently set to `false`. This makes registry changes visible quickly, but it also means Eureka can evict instances aggressively during network instability. For production hardening, review whether self-preservation should be enabled or tuned.

## Implementation Snippets

### Enable Eureka Server

> **Source provenance**  
> Repository: `discovery-server`  
> File: `src/main/java/in/co/srdt/discovery/DiscoveryServerApplication.java`  
> Starts near line: `5`  
> Last verified: `2026-07-10`

```java
@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServerApplication.class, args);
    }
}
```

Why it matters: `@EnableEurekaServer` turns the Spring Boot application into the service registry used by the gateway and backend services.

### Configure Standalone Eureka Server

> **Source provenance**  
> Repository: `discovery-server`  
> File: `src/main/resources/application.yml`  
> Starts near line: `1`  
> Last verified: `2026-07-10`

```yaml
server:
  port: 8761

spring:
  application:
    name: discovery-server
  cache:
    type: caffeine

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
  server:
    enable-self-preservation: false
```

Why it matters: the Discovery Server is configured as a standalone registry, not as a client of another Eureka server.

## Documentation Notes

Whenever a service's `spring.application.name` changes, update the gateway route matrix and this Discovery Server page together. Gateway `lb://` targets and Eureka registered names must stay aligned.
