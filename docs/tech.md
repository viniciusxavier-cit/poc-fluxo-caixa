# Technology Stack

**Last updated:** 2026-12-04

## Summary

Fluxo de Caixa is a .NET 8 solution with two independent bounded-context services (Lançamentos and Consolidado Diário) built on ASP.NET Core Minimal APIs, Clean Architecture, DDD, and CQRS via MediatR, each backed by its own SQLite database.

## Languages

- **Primary Language:** C# 12 / .NET 8.0 (`net8.0`, `Nullable` and `ImplicitUsings` enabled in every `.csproj`)
- **Secondary Languages:** None (no frontend; API-only solution)

## Frameworks

### Backend

- **Main Framework:** ASP.NET Core Minimal API 8.0 (`Microsoft.NET.Sdk.Web`, top-level `Program.cs`, `MapGroup`/`Map*` endpoints)
- **CQRS / Mediator:** MediatR 12.4.1 — commands, queries, domain events, and `IPipelineBehavior` validation pipeline
- **ORM/Database:** Entity Framework Core 8.0.11 (`Microsoft.EntityFrameworkCore.Sqlite`, `Microsoft.EntityFrameworkCore.Design`)
- **Validation:** FluentValidation 11.11.0 (`AbstractValidator<T>`, registered via `AddValidatorsFromAssembly` and invoked through `ValidationBehavior<TRequest,TResponse>`)
- **Authentication:** `Microsoft.AspNetCore.Authentication.JwtBearer` 8.0.11 + `System.IdentityModel.Tokens.Jwt` 8.3.3
- **API Documentation:** Swashbuckle.AspNetCore 6.6.2 (OpenAPI/Swagger UI, per-service, Development-only)

### Frontend

- Not applicable — this solution exposes HTTP APIs only, no UI project exists.

## Major Dependencies

### Runtime Dependencies

| Library | Version | Purpose |
|---|---|---|
| MediatR | 12.4.1 | CQRS command/query dispatch and in-process domain events |
| FluentValidation | 11.11.0 | Command/request validation rules |
| FluentValidation.DependencyInjectionExtensions | 11.11.0 | Validator auto-registration (API layer) |
| Microsoft.EntityFrameworkCore.Sqlite | 8.0.11 | SQLite provider for EF Core |
| Microsoft.EntityFrameworkCore.Design | 8.0.11 | EF Core design-time tooling (migrations) |
| Microsoft.AspNetCore.Authentication.JwtBearer | 8.0.11 | JWT Bearer authentication middleware |
| System.IdentityModel.Tokens.Jwt | 8.3.3 | JWT token creation/validation |
| Microsoft.AspNetCore.OpenApi | 8.0.11 | OpenAPI document generation |
| Swashbuckle.AspNetCore | 6.6.2 | Swagger UI and OpenAPI generation |
| Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore | 8.0.11 | `/health` DbContext checks |

### Development Dependencies

| Tool | Version | Purpose |
|---|---|---|
| xunit | 2.9.2 | Testing framework |
| xunit.runner.visualstudio | 2.8.2 | Test discovery/execution |
| Microsoft.NET.Test.Sdk | 17.11.1 | .NET test SDK |
| FluentAssertions | 6.12.1 | Expressive test assertions |
| NSubstitute | 5.3.0 | Mocking for unit tests |
| Microsoft.EntityFrameworkCore.InMemory | 8.0.11 | In-memory DbContext for ConsolidadoDiario tests |

## Build Tools

- **Package Manager:** NuGet (via `dotnet restore`)
- **Task Runner:** `dotnet` CLI (`dotnet build`, `dotnet run`, `dotnet test`) against `fluxocaixa.sln`
- **Bundler:** Not applicable (no frontend assets)

## Development Tools

- **Linter/Formatter:** None configured (no `.editorconfig`, no `dotnet format` config, no analyzers/rulesets present) — rely on C# compiler warnings (`Nullable` enabled) as the only automated check
- **Type Checker:** Built into the C# compiler (nullable reference types enabled solution-wide)
- **Pre-commit Hooks:** None configured

## Runtime Environment

- **Container:** None configured (no Dockerfile/docker-compose found)
- **Orchestration:** Not applicable
- **CI/CD:** None configured (no `.github/workflows` or other CI pipeline found in the repo)

## External Services

- **Database:** SQLite, one file per service — `lancamentos.db` (Lançamentos) and `consolidado.db` (Consolidado Diário), created automatically via `Database.EnsureCreatedAsync()` on startup
- **Cache:** `IMemoryCache` (in-process), 60s TTL on `GET /consolidado/{data}`
- **Message Queue:** None — domain events are dispatched in-process via MediatR's `IPublisher`. See `docs/adr/ADR-004-domain-events-desacoplamento.md` and the README's "Evolução Futura" section for the planned RabbitMQ/Azure Service Bus + Outbox upgrade path.
- **Object Storage:** None

## Constraints

- .NET 8 SDK required (`dotnet --version` must report `8.x.x`)
- Each service owns its own SQLite file; there is no shared database
- `Lancamentos.API` is the composition root for both bounded contexts — it registers both DbContexts and both MediatR assemblies (Lançamentos + ConsolidadoDiario) so that `LancamentoCriadoEvent`/`LancamentoRemovidoEvent` handlers run in-process. `ConsolidadoDiario.API` runs independently and only needs `ConsolidadoDbContext`.
- Passing `--urls` explicitly on `dotnet run` resets the environment to `Production` (Swagger disabled) unless `--environment Development` is also passed — see README "Como Rodar Localmente"
- JWT secret in `appsettings.json` is a placeholder (`TROQUE-ESTA-CHAVE-EM-PRODUCAO-MIN-32-CHARS!`) — production must override via `Jwt__Secret` environment variable
- `ConsolidadoDiario.Application` has a compile-time `ProjectReference` to `Lancamentos.Domain` (documented, deliberate POC trade-off; see `docs/adr/ADR-011-limitacoes-sharedkernel-poc.md`) — do not "fix" this without reading that ADR first
