# Sports Facility Reservation and Waitlist Management System

**RO:** Sistem informatic pentru gestionarea rezervărilor și a listelor de așteptare pentru facilități sportive.

## Architecture

Hybrid architecture: a **modular monolith** built on **Clean Architecture** principles, with **event-driven**
communication between modules, and the **Notifications** module extracted into an independent microservice.

| Component | Technology |
|---|---|
| Language / runtime | C# / .NET 11 |
| Framework | ASP.NET Core Web API |
| Module communication | Domain events / integration events |
| Message broker | RabbitMQ (RabbitMQ.Client) |
| ORM / database | EF Core / PostgreSQL |
| External integration | Telegram Bot API |
| Tests | xUnit, Testcontainers, NetArchTest |
| Containers / cloud | Docker Compose / Microsoft Azure |

## Solution structure

| Project | Responsibility |
|---|---|
| `Shared` | Cross-cutting primitives (errors, results, base types) |
| `SportsReservation.Domain` | Entities, value objects, domain events, per module (`Facilities`, `Reservations`, `Waitlist`) |
| `SportsReservation.Application` | Use cases and interfaces per module, integration event contracts |
| `SportsReservation.Infrastructure` | EF Core persistence, RabbitMQ messaging, background services |
| `SportsReservation.API` | ASP.NET Core host and controllers for the monolith |
| `SportsReservation.Notifications` | Separate microservice: consumes events from RabbitMQ, sends Telegram messages |
| `SportsReservation.Application.UnitTests` | Unit tests for application and domain logic |
| `SportsReservation.Application.IntegrationTests` | API tests against PostgreSQL and RabbitMQ in Testcontainers |
| `SportsReservation.ArchitectureTests` | NetArchTest rules for layer and module dependencies |

Dependency direction: `API → Infrastructure → Application → Domain → Shared`.
`Notifications` depends only on `Shared` and talks to the monolith through RabbitMQ.

Architecture decisions are in [docs/adr](docs/adr), diagrams in [docs/diagrame](docs/diagrame).

## Running locally

Prerequisites: [.NET 11 SDK](https://dotnet.microsoft.com/download), Docker.

```bash
cp .env.example .env        # then edit the values
docker compose up -d        # PostgreSQL + RabbitMQ
dotnet build
dotnet run --project SportsReservation.API
dotnet run --project SportsReservation.Notifications
```

RabbitMQ management UI: http://localhost:15672

## Tests

```bash
dotnet test
```

Integration tests need Docker running (Testcontainers).
