# Service Name

## Purpose

Describe what this service does, which module it belongs to and which business capability it owns.

## Runtime Details

| Property | Value |
|---|---|
| Service Directory |  |
| Service Name |  |
| Spring Application Name |  |
| Module/Domain |  |
| Port |  |
| Context Path |  |
| Gateway Path |  |
| Eureka URL |  |
| Health URL | `/actuator/health` |
| Swagger URL |  |

## Technology Stack

| Item | Value |
|---|---|
| Language | Java |
| Framework | Spring Boot |
| Database | MySQL |
| Security | OAuth2 Resource Server |
| Discovery | Eureka |
| Build Tool | Maven |

## Related Frontend Applications

| Frontend App | Usage |
|---|---|
|  |  |

## Dependencies

| Dependency | Purpose |
|---|---|
| MySQL | Primary data store |
| Redis | Cache/session if applicable |
| RabbitMQ | Messaging if applicable |
| Eureka | Service discovery |
| Authorization Server | JWT issuer / JWK metadata |
| API Gateway | Public route and token relay |

## Configuration

| Property | Description | Example |
|---|---|---|
| `server.port` | Service port | `6011` |
| `spring.application.name` | Service discovery name | `UNIF_EMPLOYEE` |
| `spring.datasource.url` | Database URL | `jdbc:mysql://localhost:3306/unif_employee` |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | JWT issuer | `http://localhost:9000` |
| `eureka.client.service-url.defaultZone` | Eureka registry URL | `http://localhost:8761/eureka/` |

## API Endpoints

| Method | Endpoint | Purpose | Auth Required | Roles/Permissions |
|---|---|---|---|---|
| GET | `/actuator/health` | Health check | No |  |

## Database Ownership

| Table | Purpose | Owned By Service |
|---|---|---|
|  |  |  |

## Integration Points

| System/Service | Direction | Purpose |
|---|---|---|
|  | Inbound/Outbound |  |

## Deployment

### Build

```bash
mvn clean package -DskipTests
```

### Run Manually

```bash
java -jar target/service-name.jar
```

### Systemd Commands

```bash
sudo systemctl status service-name
sudo systemctl restart service-name
sudo journalctl -u service-name -f
```

## Operational Checks

| Check | Expected Result |
|---|---|
| Health endpoint | Service returns `UP` |
| Eureka registration | Service appears under the expected application name |
| Gateway route | Gateway forwards the documented path to this service |
| JWT validation | Protected APIs accept valid tokens from the authorization server |

## Common Issues

| Symptom | Possible Cause | Fix |
|---|---|---|
| Service not visible in Eureka | Wrong Eureka URL or service name | Check `eureka.client.service-url.defaultZone` |
| API returns 401 | JWT issue or wrong issuer URI | Check Authorization Server and Resource Server config |
| Gateway returns 404 | Missing or incorrect route predicate | Check API Gateway route configuration |
| Database connection failure | Wrong DB credentials or MySQL down | Check datasource config and MySQL service |

## Change History

| Date | Change | Author |
|---|---|---|
|  |  |  |
