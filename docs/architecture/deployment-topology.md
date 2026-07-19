# Deployment Topology

## Purpose

This page describes the logical deployment topology for the active UNIF Employee Facing stack.

## Logical Topology

```mermaid
flowchart TD
    USERS[Users] --> NGINX[Nginx / Public Web Entry]
    NGINX --> FRONTENDS[React Static Applications]
    FRONTENDS --> GATEWAY[API Gateway :8080]

    GATEWAY --> AUTH[Authorization Server :9000]
    GATEWAY --> EUREKA[Discovery Server :8761]
    GATEWAY --> SERVICES[Spring Boot Business Services]

    GATEWAY --> REDIS[(Redis)]
    SERVICES --> MYSQL[(MySQL)]
    SERVICES --> MQ[(RabbitMQ, where used)]
```

## Startup Order

1. MySQL
2. Redis
3. RabbitMQ, where required
4. Discovery Server
5. Authorization Server
6. API Gateway
7. Business services
8. React frontend applications / Nginx static hosting

## Documentation Rule

Deployment documentation should separate local development ports from pre-production and production hostnames. Environment-specific values should be documented in environment tables, not hard-coded into service descriptions unless they are examples.
