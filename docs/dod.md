# Definition of Done

Every task is only complete when **all commands below pass with zero errors**.

Before marking any task complete, run each command in order, wait for it to finish, and paste the full terminal output in your response. A task without this output is **incomplete**.

## Commands

```bash
# Restore dependencies
dotnet restore fluxocaixa.sln

# Build — must compile with zero errors/warnings introduced
dotnet build fluxocaixa.sln --no-restore

# Test — full unit test suite across both services
dotnet test fluxocaixa.sln --no-build
```

## Rules

- Run all commands even if an earlier one fails — report all failures together.
- Do not suppress, skip, or ignore any failure.
- Fix the root cause and re-run from step 1 until all commands pass.
- There is no lint/format command configured in this repository (no `.editorconfig`, no analyzers, no `dotnet format` config) — do not invent one; rely on `dotnet build` to surface compiler warnings (nullable reference warnings in particular, since `<Nullable>enable</Nullable>` is set in every project).
- There is no CI pipeline in this repo (no `.github/workflows`) — these commands are the full local gate.
- If a change touches only one service (e.g. `src/ConsolidadoDiario/**`), you may scope `dotnet test` to that project's test project for a faster inner loop (`dotnet test tests/ConsolidadoDiario.UnitTests/ConsolidadoDiario.UnitTests.csproj`), but the final DoD check before completing the task must still run the full `dotnet test fluxocaixa.sln` against the whole solution, since `Lancamentos.API` composes both bounded contexts and a change in one can break the other's event handlers.
- If a command is not applicable for the change, explain why in your response — do not silently skip it.
