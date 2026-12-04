# Project Structure

**Last updated:** 2026-12-04

## Overview

Clean Architecture with DDD bounded contexts. Two independent services — `Lancamentos` and `ConsolidadoDiario` — each split into four layered projects (`Domain`, `Application`, `Infrastructure`, `API`), plus a shared `SharedKernel` project for cross-cutting DDD building blocks and auth infrastructure. See `docs/adr/ADR-001-clean-architecture.md` and `docs/adr/ADR-002-ddd-bounded-contexts.md`.

## Directory Layout

```
fluxocaixa/
├── fluxocaixa.sln
├── README.md
├── docs/
│   ├── adr/                                   # Architectural Decision Records (ADR-001..011)
│   ├── tech.md, structure.md, ...              # Steering files (this set)
├── src/
│   ├── SharedKernel/                           # Cross-cutting DDD contracts + auth infra
│   │   ├── Entity.cs                           # Entity<TId> base (identity equality)
│   │   ├── ValueObject.cs                      # ValueObject base (structural equality)
│   │   ├── AggregateRoot.cs                    # AggregateRoot<TId> (domain event list)
│   │   ├── IDomainEvent.cs
│   │   ├── IUnitOfWork.cs
│   │   ├── TipoLancamento.cs                   # Shared enum (Credito=1, Debito=2)
│   │   ├── Auth/                               # JwtExtensions, JwtSettings, TokenService
│   │   ├── Behaviors/                          # ValidationBehavior<T,R>, ValidationException
│   │   └── Http/                               # IExceptionHandler implementations
│   │
│   ├── Lancamentos/
│   │   ├── Lancamentos.Domain/
│   │   │   ├── Entities/Lancamento.cs          # Aggregate Root + static factory Criar()
│   │   │   ├── Entities/TipoLancamentoEntity.cs
│   │   │   ├── ValueObjects/Dinheiro.cs        # Immutable money Value Object
│   │   │   ├── Events/LancamentoCriadoEvent.cs
│   │   │   ├── Events/LancamentoRemovidoEvent.cs
│   │   │   └── Repositories/ILancamentoRepository.cs
│   │   ├── Lancamentos.Application/
│   │   │   ├── Commands/CriarLancamento/       # Command + Handler + Validator (1 folder per use case)
│   │   │   ├── Commands/RemoverLancamento/
│   │   │   ├── Queries/GetLancamentoPorData/
│   │   │   ├── Queries/GetLancamentoPorId/
│   │   │   └── DTOs/LancamentoDto.cs
│   │   ├── Lancamentos.Infrastructure/
│   │   │   ├── Persistence/LancamentosDbContext.cs
│   │   │   ├── Persistence/Configurations/      # IEntityTypeConfiguration<T> per entity
│   │   │   ├── Repositories/LancamentoRepository.cs
│   │   │   └── UnitOfWork.cs
│   │   └── Lancamentos.API/
│   │       ├── Program.cs                      # Composition root for BOTH services
│   │       └── Endpoints/
│   │           ├── LancamentosEndpoints.cs
│   │           └── AuthEndpoints.cs
│   │
│   └── ConsolidadoDiario/
│       ├── ConsolidadoDiario.Domain/
│       │   ├── Entities/ConsolidadoDiario.cs   # Aggregate Root
│       │   └── Repositories/
│       │       ├── IConsolidadoDiarioRepository.cs
│       │       └── IConsolidadoUnitOfWork.cs
│       ├── ConsolidadoDiario.Application/
│       │   ├── EventHandlers/                  # INotificationHandler<T> for Lancamentos' events
│       │   │   ├── AtualizarConsolidadoEventHandler.cs
│       │   │   └── RecalcularConsolidadoEventHandler.cs
│       │   ├── Queries/GetConsolidadoPorData/
│       │   └── DTOs/ConsolidadoDto.cs
│       ├── ConsolidadoDiario.Infrastructure/
│       │   ├── Persistence/ConsolidadoDbContext.cs
│       │   ├── Persistence/Configurations/
│       │   ├── Repositories/ConsolidadoDiarioRepository.cs
│       │   └── ConsolidadoUnitOfWork.cs
│       └── ConsolidadoDiario.API/
│           ├── Program.cs                      # Standalone entrypoint, only this bounded context
│           └── Endpoints/ConsolidadoEndpoints.cs
│
└── tests/
    ├── Lancamentos.UnitTests/
    │   ├── Domain/LancamentoTests.cs
    │   └── Application/
    │       ├── CriarLancamentoCommandHandlerTests.cs
    │       ├── CriarLancamentoCommandValidatorTests.cs
    │       └── RemoverLancamentoCommandHandlerTests.cs
    └── ConsolidadoDiario.UnitTests/
        └── Application/AtualizarConsolidadoEventHandlerTests.cs
```

## Module Organization

### Per-service layering (`Domain` → `Application` → `Infrastructure` → `API`)

- **`*.Domain`** — Aggregate roots, value objects, domain events, repository interfaces (ports). No framework dependencies except `SharedKernel`.
- **`*.Application`** — CQRS: one folder per use case under `Commands/` or `Queries/`, each containing a `*Command`/`*Query` record, its `*Handler` (`IRequestHandler<TRequest,TResponse>`), and (for commands) a `*Validator` (`AbstractValidator<T>`). Event handlers for cross-context reactions live under `EventHandlers/`. DTOs live in a flat `DTOs/` folder.
- **`*.Infrastructure`** — EF Core `DbContext`, `IEntityTypeConfiguration<T>` classes under `Persistence/Configurations/`, repository implementations, and the `UnitOfWork`/`ConsolidadoUnitOfWork` concrete classes.
- **`*.API`** — `Program.cs` composition root + `Endpoints/*Endpoints.cs` static classes exposing `Map*Endpoints(this IEndpointRouteBuilder app)` extension methods.

### SharedKernel (`src/SharedKernel/`)

Holds DDD base types (`Entity<TId>`, `ValueObject`, `AggregateRoot<TId>`, `IDomainEvent`, `IUnitOfWork`) plus — as a known POC trade-off documented in `docs/adr/ADR-011-limitacoes-sharedkernel-poc.md` — JWT auth infrastructure (`Auth/`) and the shared `TipoLancamento` enum. Do not add new unrelated concerns here without checking that ADR.

## File Naming Conventions

- **Classes/records/files:** `PascalCase.cs`, one public type per file, filename matches the type name (`Lancamento.cs`, `CriarLancamentoCommand.cs`, `CriarLancamentoCommandHandler.cs`, `CriarLancamentoCommandValidator.cs`)
- **Interfaces:** `IPascalCase` prefix (`ILancamentoRepository`, `IConsolidadoUnitOfWork`, `IUnitOfWork`)
- **Test files:** `<TypeUnderTest>Tests.cs` (`LancamentoTests.cs`, `CriarLancamentoCommandHandlerTests.cs`)
- **Use-case folders:** one folder per command/query, named after the use case in PascalCase (`Commands/CriarLancamento/`, `Queries/GetLancamentoPorData/`)
- **Domain language is Portuguese:** entities, commands, events, and validation messages use Portuguese business terms (`Lancamento`, `Criar`, `Remover`, `Valor`, `Descricao`) — keep new code consistent with this, do not mix English domain terms into these projects.

## Import Patterns

- Namespaces follow folder structure (`Lancamentos.Domain.Entities`, `Lancamentos.Application.Commands.CriarLancamento`, `ConsolidadoDiario.Application.EventHandlers`)
- `ImplicitUsings` is enabled in every project — do not add explicit `using System;`/`using System.Linq;` etc. unless required for disambiguation
- Project references are explicit and layered: `API` → `Application` + `Infrastructure`; `Infrastructure` → `Application`; `Application` → `Domain`; `Domain` → `SharedKernel`. `Lancamentos.API` additionally references both ConsolidadoDiario projects (it is the shared composition root); `ConsolidadoDiario.Application` references `Lancamentos.Domain` directly (documented exception, see `docs/adr/ADR-011-limitacoes-sharedkernel-poc.md`)

## Configuration Files

- **Root:** `fluxocaixa.sln` (solution file, references every `.csproj`)
- **Per-project:** `<ProjectName>.csproj` (`PackageReference`/`ProjectReference`, `TargetFramework net8.0`)
- **Per-API runtime config:** `src/*/*.API/appsettings.json` (+ `appsettings.Development.json` for Lançamentos), `Properties/launchSettings.json` (ports, environment)
- **No** `.editorconfig`, linter config, or CI workflow files exist in this repo

## Architectural Patterns

- **Dependency Injection:** Constructor injection throughout handlers, repositories, and endpoint delegates; everything is registered in `Program.cs` (`AddScoped`, `AddDbContext`, `AddMediatR`, `AddValidatorsFromAssembly`)
- **CQRS via MediatR:** Commands mutate and return a DTO; Queries read-only return a DTO or `null`/list — see `docs/adr/ADR-003-cqrs-mediatr.md`
- **Domain Events for cross-context decoupling:** aggregates call `AddDomainEvent(...)`; handlers publish via `IPublisher.Publish` *after* `UnitOfWork.CommitAsync` succeeds, then call `ClearDomainEvents()` — see `docs/adr/ADR-004-domain-events-desacoplamento.md`
- **Unit of Work per bounded context:** `IUnitOfWork` (Lançamentos) and `IConsolidadoUnitOfWork` (Consolidado) wrap `SaveChangesAsync`
- **Async I/O:** all repository, handler, and EF Core calls are `async`/`await` with `CancellationToken` propagated end-to-end from the endpoint delegate
