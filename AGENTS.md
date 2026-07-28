# AGENTS.md — RutaExpress Microservices

## Project Overview

RutaExpress: logistics microservices system (fleet + shipment management). Practice project for microservices architecture concepts.

## Structure

```
services/
  fleet-service/       # Spring Boot — vehicles, drivers, availability (PostgreSQL)
  shipment-service/    # Spring Boot — clients, packages, shipments (MySQL)
common/                # (empty, reserved for shared code)
infra/                 # (empty, reserved for infrastructure config)
docs/                  # Architecture (V&B C&C view) and user stories
compose.yaml           # Root Docker Compose — runs both services
```

## Commands

```bash
# Run all services (from repo root)
docker compose up -d --build

# Run a single service (from its directory)
./mvnw spring-boot:run          # Linux/Mac
mvnw.cmd spring-boot:run        # Windows

# Build a service
./mvnw clean package -DskipTests

# Run tests (from service directory)
./mvnw test

# Run a single test class
./mvnw test -Dtest=ClassName

# Run a single test method
./mvnw test -Dtest=ClassName#methodName
```

## Service Ports

| Service | Internal | External |
|---|---|---|
| fleet-service | 8080 | 8081 |
| shipment-service | 8080 | 8082 |

## Tech Stack (verify before assuming)

- Java 21, Spring Boot 4.0.7, Spring Cloud 2025.1.2
- Spring Data JPA, Spring AMQP, Resilience4j, Eureka Client
- H2 (dev), PostgreSQL (fleet), MySQL (shipment)
- Lombok, SpringDoc OpenAPI 3.0.2
- Testcontainers (PostgreSQL, MySQL, RabbitMQ, Grafana)

## Key Conventions

- **Package naming**: `com.nicle.fleet_service`, `com.nicle.shipment_service` (underscores, not hyphens)
- **Dockerfile context**: always repo root; Dockerfiles reference `services/<name>/` paths
- **Database per Service**: no cross-service DB access; all inter-service communication via REST or RabbitMQ
- **Profiles**: `SPRING_PROFILES_ACTIVE` defaults to `dev`; env vars override DB host/credentials
- **No CI/CD, no linter, no formatter** configured yet

## Gotchas

- Dockerfiles use underscore naming (`fleet_service`) while directory names use hyphens (`fleet-service`). Don't mix them.
- `common/` and `infra/` are empty placeholders — don't import from them.
- `application.properties` contains only `spring.application.name`. DB/RabbitMQ/Eureka config comes from env vars or Docker Compose.
- Each service has its own `compose.yaml` (for local dev with Testcontainers deps like Grafana, Postgres, MySQL, RabbitMQ) separate from the root `compose.yaml`.
- Services require running infrastructure (PostgreSQL, MySQL, RabbitMQ, Eureka) — they won't start standalone without it.
- Tests use Testcontainers, which requires Docker daemon running.

## Architecture Reference

Full C&C architecture doc: `docs/architecture/arquitectura.md`
User stories and context: `docs/context/rutaexpress-contexto-historias.md`
