# Service Not Starting

## Purpose

Use this runbook when a backend service does not start, exits immediately, or starts but does not become usable through the API Gateway.

## Quick Checks

| Check | Expected Result |
|---|---|
| Java version | Compatible with the service build, usually Java 21 for the active stack |
| Required port | Port is free before startup |
| Application config | `application.yml` is present and environment-specific values are correct |
| Database | MySQL is reachable when the service uses a datasource |
| Redis/RabbitMQ | Required infrastructure is running when used by the service |
| Discovery Server | Running before gateway/business services start |

## Discovery Registration Checks

If the service starts but cannot be reached through the gateway:

1. Open `http://<discovery-host>:8761`.
2. Confirm the service appears under its `spring.application.name`.
3. Confirm the API Gateway route uses the same name in its `lb://` URI.
4. Confirm the service points to the correct `eureka.client.service-url.defaultZone`.
5. Check whether the service is registering with an unexpected host/IP.

## Common Causes

| Symptom | Likely Cause | Fix |
|---|---|---|
| Process exits immediately | Port conflict or configuration error | Check logs and free the port |
| Service starts but gateway returns 503 | Service not registered in Eureka | Verify Discovery Server and service Eureka config |
| Service starts but gateway returns 404 | Gateway route missing or path mismatch | Check Gateway Routing documentation |
| Service starts but returns 401 | JWT issuer/JWK mismatch | Check Authorization Server and resource-server config |
| Service fails at datasource initialization | MySQL unreachable or schema mismatch | Check datasource config and schema/migrations |

## Useful Commands

```bash
java -version
mvn clean package -DskipTests
java -jar target/service-name.jar
sudo systemctl status service-name
sudo journalctl -u service-name -f
```
