# Eureka Discovery Server

A microservice of the Gym CRM System: the service registry. Java 21, Maven, Spring Boot 3.5, Spring Cloud 2025.0 (Netflix Eureka Server).
This file is the technical context for AI assistants. Setup instructions are in `README.md`.
The services that register here live in their own repositories: https://github.com/SamalBaiturina/gym-crm (Gym CRM) and https://github.com/SamalBaiturina/trainer-workload-service (Trainer Workload).

## Build and test

| Task | Command |
| --- | --- |
| Run all tests | `mvn clean test` |
| Build | `mvn clean package` |
| Run the server (port 8761) | `mvn spring-boot:run` |
| Build the Docker image | `docker build -t gym-crm-eureka:1.0 .` |

## Structure

- `EurekaServerApplication` (`@SpringBootApplication` and `@EnableEurekaServer`), package `com.epam.gymcrm.eureka`. No business code.
- `application.yml`: port `SERVER_PORT` (default 8761); `register-with-eureka` and `fetch-registry` are off (a single server, it does not
  register in itself); self-preservation is off and the eviction interval is 10 s, so an instance without heartbeats leaves the registry quickly.
- `eureka.instance.hostname` comes from `EUREKA_HOSTNAME` (default `localhost`); in Docker it is the Compose service name.
- Actuator exposes only `health` and `info`, with the probes enabled (used by the Docker health check).

## Docker

- Two-stage `Dockerfile` (Maven build, then a JRE image, non-root user), port 8761.
- The whole system runs from `compose.yml` in the Gym CRM repository, which builds this server from `../eureka-server`.

## Conventions

- Code, comments, commit messages and documentation are in English.
- Do not commit secrets, credentials or local settings.
