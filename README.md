# Eureka Discovery Server

A microservice of the Gym CRM System (Gym CRM itself: https://github.com/SamalBaiturina/gym-crm). It is the service registry:
Gym CRM and the Trainer Workload service register here under their logical names (`spring.application.name`)
and look each other up by these names, so no host names or ports of other services are hard-coded.

- Spring Boot 3.5, Spring Cloud 2025.0 (Netflix Eureka Server)
- Port 8761 (`SERVER_PORT` changes it)
- A single server: it does not register in itself, and self-preservation is off,
  so an instance that stops sending heartbeats is removed from the registry.

## Run

```
mvn spring-boot:run
```

- Dashboard with the registered services: http://localhost:8761
- Health: http://localhost:8761/actuator/health

## Test

```
mvn clean verify
```

## Docker

The image is built in two stages (Maven build, then a JRE image) and runs as a non-root user:

```
docker build -t gym-crm-eureka:1.0 .
```

The whole system (PostgreSQL, this server, the Trainer Workload service and Gym CRM) runs from `compose.yml` in the Gym CRM repository.
Clone the three repositories into the same folder, so that `gym-crm/`, `eureka-server/` and `trainer-workload-service/`
are side by side; Compose builds this server from `../eureka-server` (see the Gym CRM `README.md`).
In Docker the server reports its name as `EUREKA_HOSTNAME=eureka-server`, and the other containers reach it at
`http://eureka-server:8761/eureka/`.
