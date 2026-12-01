# Dealers Auto Center backend

A multi-tenant dealer and vehicle inventory API, built as a modular monolith with Java 21, Spring Boot 3, PostgreSQL and MongoDB.

It began as a two-day technical assessment. The parts worth reading are how it keeps tenants apart and how it stops two people from buying the same car.

## Design decisions

| Problem | Decision | Cost |
|---|---|---|
| One database, many tenants | `tenant_id` on every row, bound to the request through a `ThreadLocal` | Isolation depends on application code, not on database row-level security |
| Two buyers, one car | `POST /vehicles/{id}/checkout` reserves for 15 minutes with JPA optimistic locking; the loser gets `409` | The client must handle the conflict |
| Abandoned checkouts | A scheduled sweeper returns expired reservations every 60 seconds | A hold can last up to a minute longer than promised |
| Logging out with stateless JWT | HS256 tokens with a `jti` that can be revoked | Each request checks the revocation list |
| Audit without slowing writes | Append-only entries in MongoDB through AOP | A second store to run |
| Email and SMS | Spring application events, sent after the sale | Events live in memory, so a crash can lose one |

More detail: [architecture](docs/architecture_design.md), [database schema](docs/database_schema.md).

## Run it

Needs Java 21, Maven 3.9 and Docker.

```bash
cp .env.example .env          # set JWT_SECRET to a base64 string
docker-compose up -d db mongodb
mvn spring-boot:run
```

Swagger UI: http://localhost:8080/swagger-ui.html

## Checkout flow

```
POST  /vehicles/{id}/checkout            -> RESERVED_PENDING_PAYMENT, expires in 15 minutes
PATCH /vehicles/{id} {"status":"SOLD"}   -> sold, reservation cleared
no action                                -> sweeper sets it back to AVAILABLE
```

## Tests

```bash
mvn test      # unit tests, no Docker
mvn verify    # adds integration tests on PostgreSQL and MongoDB with Testcontainers
```

## Roles

| Role | Access |
|---|---|
| `TENANT_USER` | Dealers and vehicles of its own tenant |
| `GLOBAL_ADMIN` | Cross-tenant report: `GET /admin/dealers/countBySubscription` |
