# Local Setup

## Purpose

This guide explains how to set up the UNIF Employee application stack on a developer machine.

## Required Software

| Software | Purpose |
|---|---|
| Java | Backend services |
| Maven | Build tool |
| Node.js | React frontend |
| MySQL | Database |
| Redis | Cache/session |
| RabbitMQ | Messaging |
| Git | Source control |

## Recommended Startup Order

```mermaid
flowchart TD
    DB[Start MySQL] --> REDIS[Start Redis]
    REDIS --> MQ[Start RabbitMQ]
    MQ --> DISCOVERY[Start Discovery Server]
    DISCOVERY --> AUTH[Start Authorization Server]
    AUTH --> GATEWAY[Start API Gateway]
    GATEWAY --> SERVICES[Start Business Services]
    SERVICES --> UI[Start React Frontend]
```

## Common Commands

### Check Java

```bash
java -version
```

### Check Maven

```bash
mvn -version
```

### Check Node

```bash
node -v
npm -v
```

### Check MySQL

```bash
sudo systemctl status mysql
```

### Check Redis

```bash
sudo systemctl status redis-server
```

### Check RabbitMQ

```bash
sudo systemctl status rabbitmq-server
```