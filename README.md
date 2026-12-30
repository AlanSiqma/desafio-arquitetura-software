# Financial Transactions Service

[Leia em português](README.pt-BR.md)

Software architecture challenge: a financial transactions service with separate write and query APIs, built with C#, .NET 9, and PostgreSQL with a read replica.

## Highlights

- **Separate Write and Query APIs**, so reads and writes can evolve and scale independently
- **PostgreSQL primary and read replica** with streaming replication
- **Idempotent creation** through the `Idempotency-Key` header
- **Optimistic concurrency control** and Unit of Work
- **Soft delete** for transactions
- **Entity Framework Core** for writes and **Dapper** for reads
- **Layered design**: Domain, Application, and Infrastructure
- **Global exception handling** and automated tests

## Architecture

```text
Client -> Write API -> PostgreSQL primary (port 5432)
                              |
                     streaming replication
                              v
Client -> Query API -> PostgreSQL replica (port 5433)
```

Replication is asynchronous, so a new transaction may take a moment to appear in the Query API.

## Getting Started

Requirements: .NET 9 SDK, Docker, and Git. Run all commands from the repository root.

```powershell
# 1. Start the PostgreSQL primary and replica
docker compose -f src/postgres-stack/docker-compose.yml up -d

# 2. Terminal 1: Write API (applies the EF Core migrations on startup)
dotnet run --project src/DesafioArquiteturaSoftware.Api

# 3. Terminal 2: Query API
dotnet run --project src/DesafioArquiteturaSoftware.Query
```

The connection strings in the `appsettings.json` files are for local development only.

## API

| API | Method | Endpoint |
| --- | --- | --- |
| Write | POST | `/api/transactions` |
| Write | PUT | `/api/transactions/{id}` |
| Write | DELETE | `/api/transactions/{id}` |
| Query | GET | `/api/accounts/{accountId}/balance` |
| Query | GET | `/api/accounts/{accountId}/balance?at=2026-09-29T19:00:00Z` |

Creating a transaction (`type`: 1 = credit, 2 = debit):

```http
POST /api/transactions
Content-Type: application/json
Idempotency-Key: <unique-key>

{
  "accountId": "00000000-0000-0000-0000-000000000001",
  "description": "Initial deposit",
  "amount": 1000.00,
  "type": 1
}
```

A Postman collection is available in [src/postman](src/postman).

## Tests

```powershell
dotnet test src/DesafioArquiteturaSoftware.sln
```

## Architecture Decisions

Each decision, with its alternatives and trade-offs, is recorded as an ADR in [docs/adr](docs/adr) (in Portuguese).
