# Testing Standards

**Last updated:** 2026-12-04

## Testing Framework

- **Unit Tests:** xUnit 2.9.2 (`[Fact]`, `[Theory]`/`[InlineData]`)
- **Assertions:** FluentAssertions 6.12.1 (`.Should().Be(...)`, `.Should().Throw<T>().WithMessage("*...*")`, `.Should().ContainSingle()`)
- **Mocking:** NSubstitute 5.3.0 (`Substitute.For<T>()`, `.Received(1)`, `.DidNotReceive()`, `.Returns(...)`, `.ThrowsAsync(...)`)
- **In-memory persistence (ConsolidadoDiario only):** `Microsoft.EntityFrameworkCore.InMemory` 8.0.11
- **Integration/E2E tests:** none exist in this repo — only unit tests are present

## Test Organization

Mirrors `src/` 1:1, one test project per service, split into `Domain/` and `Application/` subfolders matching the layer under test:

```
tests/
├── Lancamentos.UnitTests/
│   ├── Domain/LancamentoTests.cs                          # Entity + Value Object (Dinheiro) tests
│   └── Application/
│       ├── CriarLancamentoCommandHandlerTests.cs
│       ├── CriarLancamentoCommandValidatorTests.cs
│       └── RemoverLancamentoCommandHandlerTests.cs
└── ConsolidadoDiario.UnitTests/
    └── Application/AtualizarConsolidadoEventHandlerTests.cs
```

There is no `tests/.../Infrastructure` or `tests/.../integration` folder — repository/DbContext implementations are not directly unit-tested; EventHandlers that touch persistence use the EF Core InMemory provider instead of mocks.

## Test Naming Conventions

Pattern: `<Método ou cenário>_<Condição>_<ResultadoEsperado>`, in Portuguese, matching the domain language:

```csharp
// LancamentoTests.cs
public void Criar_ComDadosValidos_DeveCriarLancamento()
public void Criar_ComValorInvalido_DeveLancarExcecao(decimal valor)
public void Criar_DevePublicarLancamentoCriadoEvent()
public void Remover_DevePublicarLancamentoRemovidoEvent()

// CriarLancamentoCommandHandlerTests.cs
public async Task Handle_ComDadosValidos_DeveRetornarLancamentoDto()
public async Task Handle_CommitAntesDaPublicacaoDoEvento()
public async Task Handle_FalhaNoCommit_DevePropagarExcecao()
```

File: `<TypeUnderTest>Tests.cs`. Test class: `public sealed class <TypeUnderTest>Tests`.

## Test Structure

Tests follow Arrange-Act-Assert without explicit comment headers — blank lines separate the three sections instead of `// Arrange`/`// Act`/`// Assert` labels:

```csharp
[Fact]
public async Task Handle_DeveFazerCommit()
{
    var command = new CriarLancamentoCommand(
        TipoLancamento.Credito, 200m, "TED recebida", DateOnly.FromDateTime(DateTime.Today));

    await _handler.Handle(command, CancellationToken.None);

    await _unitOfWork.Received(1).CommitAsync(Arg.Any<CancellationToken>());
}
```

A rare inline comment is used only to explain *why* a test exists when it's non-obvious (e.g. `// Garante que a persistência ocorre ANTES da publicação do evento (resiliência)` in `Handle_CommitAntesDaPublicacaoDoEvento`).

## Mocking Strategy

### Application-layer handler tests (both services)

- Dependencies (`I*Repository`, `IUnitOfWork`/`IConsolidadoUnitOfWork`, `IPublisher`) are NSubstitute fakes, constructed as `readonly` fields and wired in the test class constructor:
  ```csharp
  private readonly ILancamentoRepository _repository = Substitute.For<ILancamentoRepository>();
  private readonly IUnitOfWork _unitOfWork = Substitute.For<IUnitOfWork>();
  private readonly IPublisher _publisher = Substitute.For<IPublisher>();
  private readonly CriarLancamentoCommandHandler _handler;

  public CriarLancamentoCommandHandlerTests()
  {
      _handler = new CriarLancamentoCommandHandler(_repository, _unitOfWork, _publisher);
  }
  ```
- Verify side effects with `Received(n)` / `DidNotReceive()`, and verify call ordering by recording to a `List<string>` inside `.Returns(_ => { ordem.Add("commit"); ... })` callbacks (see `Handle_CommitAntesDaPublicacaoDoEvento`)
- Simulate failures with `.ThrowsAsync(new Exception("..."))` and assert propagation with `act.Should().ThrowAsync<Exception>().WithMessage(...)`

### Domain tests

- No mocking — `Lancamento.Criar(...)` and `Dinheiro.Criar(...)` are exercised directly as pure functions; assertions check resulting state and raised domain events (`lancamento.DomainEvents.Should().ContainSingle().Which.Should().BeOfType<LancamentoCriadoEvent>()`)

### Event handler tests (ConsolidadoDiario)

- Use `Microsoft.EntityFrameworkCore.InMemory` for the `ConsolidadoDbContext` rather than mocking the repository — this is the one place a real (in-memory) persistence layer is exercised in a unit test

## Coverage

No coverage tool or enforced coverage target is configured in this repo (no `coverlet` config file, no CI). The README documents current test counts informally (Lançamentos Domain: 11 tests, Lançamentos Application: 11 tests, ConsolidadoDiario: 10 tests) as a manual reference, not an enforced gate.

### Running tests with coverage (ad hoc, requires coverlet package if not already resolvable)

```bash
dotnet test fluxocaixa.sln --collect:"XPlat Code Coverage"
```

## CI/CD Integration

None — no `.github/workflows` or other CI pipeline exists in this repository. Tests are run manually via `dotnet test`.

## Test Data Management

- No shared fixtures, factories, or database seeding exist — each test constructs its own minimal data inline (e.g. `DateOnly.FromDateTime(DateTime.Today)`, literal decimals, literal strings)
- No teardown/cleanup logic is needed since NSubstitute fakes and EF Core InMemory providers are created fresh per test class instance (xUnit creates a new test class instance per test)

## Best Practices (as practiced in this codebase)

- One behavior per test; tests are short (typically 3-10 lines)
- `[Theory]`/`[InlineData]` used for parameterized edge cases (e.g. invalid `valor` values: `0`, `-1`, `-100`; invalid `descricao` values: `""`, `"   "`, `null`)
- Assertion messages use FluentAssertions wildcard matching against the real Portuguese validation/exception messages (`.WithMessage("*maior que zero*")`) rather than exact string equality — keep this pattern so tests stay resilient to minor message rewording
- When adding a handler test, always cover: success path (returns expected DTO), side-effect verification (repository/UoW/publisher called), commit-before-publish ordering, and failure propagation (commit throws → publish must not happen) — this is the existing pattern for `CriarLancamentoCommandHandlerTests` and should be replicated for new command handlers
