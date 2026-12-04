# Code Conventions

**Last updated:** 2026-12-04

## Naming Conventions

### Domain language: Portuguese

This codebase uses Portuguese for all domain concepts — entities, methods, commands, events, validation messages, variable names tied to business meaning (`Lancamento`, `ConsolidadoDiario`, `Criar`, `Remover`, `Valor`, `Descricao`, `TipoLancamento`). English is used only for technical/framework terms (`Handle`, `Repository`, `Command`, `Query`, `Event`, `DTO`). Keep new code consistent — do not mix English business nouns into these projects, and do not translate existing Portuguese names to English.

### Variables, methods, properties

- `camelCase` for local variables and private fields (private fields prefixed with `_`: `_repository`, `_unitOfWork`, `_publisher`)
- `PascalCase` for public methods and properties (`Handle`, `Criar`, `Remover`, `Valor`, `Descricao`)

### Classes, records, interfaces

- `PascalCase` for classes/records: `Lancamento`, `CriarLancamentoCommand`, `CriarLancamentoCommandHandler`, `CriarLancamentoCommandValidator`, `LancamentoDto`
- Interfaces prefixed with `I`: `ILancamentoRepository`, `IUnitOfWork`, `IConsolidadoUnitOfWork`

### Files

- One public type per file, filename matches the type exactly: `Lancamento.cs`, `CriarLancamentoCommand.cs`, `CriarLancamentoCommandHandler.cs`

### CQRS naming pattern (follow exactly for new use cases)

```
Commands/<UseCase>/
    <UseCase>Command.cs           # sealed record : IRequest<TResponse>
    <UseCase>CommandHandler.cs    # sealed class : IRequestHandler<TCommand, TResponse>
    <UseCase>CommandValidator.cs  # sealed class : AbstractValidator<TCommand>

Queries/<UseCase>/
    <UseCase>Query.cs
    <UseCase>QueryHandler.cs
```

## Code Formatting

- **Nullable reference types:** enabled everywhere (`<Nullable>enable</Nullable>`) — do not disable, and do not use `null!`/`!` casually; the existing uses (`Valor = null!`, `Descricao = string.Empty`) exist only to satisfy EF Core's private parameterless constructor pattern, not as a general style
- **Implicit usings:** enabled everywhere — do not add redundant `using System;` etc.
- **Braces:** Allman style (opening brace on its own line) throughout
- **No `.editorconfig` exists** — there is no enforced line-length or brace-style rule beyond what's visible in existing files; match surrounding code exactly rather than introducing a new style

## Immutability Patterns

- **Commands/Queries are `sealed record`s** (immutable, positional): `public sealed record CriarLancamentoCommand(TipoLancamento Tipo, decimal Valor, string Descricao, DateOnly Data) : IRequest<LancamentoDto>;`
- **Value Objects are `sealed class`** with a private constructor and a public static `Criar(...)` factory that validates and normalizes input, e.g. `Dinheiro`:
  ```csharp
  public sealed class Dinheiro : ValueObject
  {
      public decimal Valor { get; }
      private Dinheiro(decimal valor) => Valor = valor;

      public static Dinheiro Criar(decimal valor)
      {
          if (valor <= 0)
              throw new ArgumentException("O valor deve ser maior que zero.", nameof(valor));
          return new Dinheiro(Math.Round(valor, 2));
      }
  }
  ```
- **Aggregate roots** are `sealed class` extending `AggregateRoot<TId>`, with a private parameterless constructor (for EF Core) and a public static factory method (`Criar`) that enforces invariants and raises the creation domain event:
  ```csharp
  public sealed class Lancamento : AggregateRoot<Guid>
  {
      private Lancamento() { }

      public static Lancamento Criar(TipoLancamento tipo, decimal valor, string descricao, DateOnly data)
      {
          if (string.IsNullOrWhiteSpace(descricao))
              throw new ArgumentException("A descrição é obrigatória.", nameof(descricao));
          var lancamento = new Lancamento { Id = Guid.NewGuid(), ... };
          lancamento.AddDomainEvent(new LancamentoCriadoEvent(...));
          return lancamento;
      }
  }
  ```
- Never add a public settable property or constructor that bypasses the factory method's invariant checks.

## Async/Await Patterns

- Every I/O-bound method (handlers, repository methods, endpoint delegates) is `async Task<T>`/`async ValueTask<T>` and accepts a `CancellationToken ct` as the last parameter, threaded through every awaited call:
  ```csharp
  group.MapPost("/", async (CriarLancamentoRequest req, IMediator mediator, CancellationToken ct) =>
  {
      var command = new CriarLancamentoCommand(req.Tipo, req.Valor, req.Descricao, req.Data);
      var result = await mediator.Send(command, ct);
      return Results.Created($"/lancamentos/{result.Id}", result);
  });
  ```
- Commit-before-publish ordering is a deliberate invariant, not incidental: persist via `UnitOfWork.CommitAsync(ct)` **before** calling `_publisher.Publish(event, ct)`, then `ClearDomainEvents()`. This exists so a lançamento is never lost even if the Consolidado event handler fails — do not reorder this in any new command handler.

## Error Handling

- **Domain invariant violations** → throw `ArgumentException` with a Portuguese message and `nameof(param)`, e.g. `throw new ArgumentException("O valor deve ser maior que zero.", nameof(valor));`
- **Request/command validation** → FluentValidation rules in a `*CommandValidator : AbstractValidator<TCommand>`, each `RuleFor(...)` chained with `.WithMessage("...")` in Portuguese; invoked automatically by `ValidationBehavior<TRequest,TResponse>` (a MediatR `IPipelineBehavior`) which throws `SharedKernel.Behaviors.ValidationException` when any validator fails
- **Resource not found** → throw `KeyNotFoundException`, caught globally by `NotFoundExceptionHandler : IExceptionHandler`
- **Global exception handling** is registered centrally in each `Program.cs`:
  ```csharp
  builder.Services.AddExceptionHandler<ValidationExceptionHandler>();
  builder.Services.AddExceptionHandler<NotFoundExceptionHandler>();
  builder.Services.AddProblemDetails();
  ...
  app.UseExceptionHandler();
  ```
  Do not add local `try/catch` blocks in endpoint delegates or command handlers for these two cases — let the exception propagate to the registered `IExceptionHandler`.
- **Isolated/non-critical failures** (e.g. Consolidado event handler failing after a lançamento was already persisted) are caught locally and logged, not rethrown — this is the one place a `try/catch` swallowing an exception is intentional (see `AtualizarConsolidadoEventHandler`), because the README's resilience requirement (RN05) demands Lançamentos stays available even if Consolidado fails.

## Logging

- `ILogger<T>` injected via constructor, used in `IExceptionHandler` implementations with structured (named placeholder) logging:
  ```csharp
  _logger.LogWarning("Recurso não encontrado: {Message}", exception.Message);
  _logger.LogWarning("Requisição inválida: {Errors}", string.Join(", ", ...));
  ```
- No structured logging library (e.g. Serilog) is wired in yet — only the built-in `Microsoft.Extensions.Logging` — Serilog is listed only as a future improvement in the README's "Observabilidade" section, not current behavior.

## Comments and Docstrings

- **Default: no comments.** The codebase relies on descriptive Portuguese method/variable names instead of comments.
- **XML doc comments are not used** anywhere — do not introduce `/// <summary>` blocks; this is not this codebase's convention.
- The rare comment that does exist explains a **non-obvious invariant or trade-off**, e.g.:
  - `// Usuários fictícios para demo — em produção substituir por banco + hash de senha` (flags a known shortcut)
  - `// Garante que a persistência ocorre ANTES da publicação do evento (resiliência)` (explains *why* a test exists)
- `Program.cs` uses `// ── Section Name ──...` banner comments to delimit DI-registration sections (Auth, Swagger, Database, Repositories, Validação, MediatR, Rate Limiting, Cache, Health Checks, Middleware pipeline, Endpoints). Follow this exact banner style if adding a new registration section.

## Anti-Patterns to Avoid

- ❌ Bypassing a value object's or aggregate's factory method / adding public setters that skip invariant checks
- ❌ Publishing a domain event before the unit of work commits
- ❌ Mixing English domain vocabulary into Portuguese-named entities/methods
- ❌ Adding `try/catch` around validation or not-found scenarios instead of letting the registered `IExceptionHandler`s handle them
- ❌ Introducing XML doc comments or verbose explanatory comments where a clear name would do
- ❌ Adding a new cross-bounded-context `ProjectReference` without checking `docs/adr/ADR-011-limitacoes-sharedkernel-poc.md` first
