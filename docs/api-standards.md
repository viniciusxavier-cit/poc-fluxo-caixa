# API Standards

**Last updated:** 2026-12-04

## Summary

Two independent ASP.NET Core 8 Minimal API services. Lançamentos API runs on `http://localhost:5092`; Consolidado Diário API runs on `http://localhost:5093`. Both expose per-service Swagger UI at `/swagger` in Development only.

## REST Conventions

### HTTP Methods

- **GET** — retrieve resource(s): `GET /lancamentos?data=yyyy-MM-dd`, `GET /lancamentos/{id}`, `GET /consolidado/{data}`
- **POST** — create a resource or perform an action: `POST /lancamentos`, `POST /auth/token`
- **DELETE** — remove a resource: `DELETE /lancamentos/{id}`
- **PUT/PATCH** — not used anywhere in this codebase; there is no update-in-place endpoint (lançamentos are created or removed, never edited)

### URL Patterns (actual routes in this repo)

```
# Lançamentos API — http://localhost:5092
POST   /auth/token                      # Público — gera token JWT
GET    /health                          # Público — health check
POST   /lancamentos                     # Bearer — registra débito/crédito
GET    /lancamentos?data=yyyy-MM-dd     # Bearer — lista lançamentos de uma data
GET    /lancamentos/{id:guid}           # Bearer — busca por ID
DELETE /lancamentos/{id:guid}           # Bearer — remove

# Consolidado Diário API — http://localhost:5093
GET    /health                          # Público — health check
GET    /consolidado/{data}              # Bearer — saldo consolidado (cache 60s)
```

Route groups use `app.MapGroup("/lancamentos")` / `app.MapGroup("/consolidado")` with `.WithTags(...)`, `.RequireAuthorization()`, and `.RequireRateLimiting("api"|"consolidado")` applied at the group level — follow this pattern for any new endpoint group rather than annotating individual `Map*` calls.

### Status Codes actually used

- **200 OK** — successful GET (`Results.Ok(...)`)
- **201 Created** — successful POST that creates a resource (`Results.Created($"/lancamentos/{id}", dto)`)
- **204 No Content** — successful DELETE (`Results.NoContent()`)
- **400 Bad Request** — FluentValidation failures, surfaced as `ValidationProblemDetails` by `ValidationExceptionHandler`
- **401 Unauthorized** — bad login credentials (`Results.Unauthorized()`) or missing/invalid JWT
- **404 Not Found** — resource doesn't exist, surfaced as a `{ title, detail, status }` payload by `NotFoundExceptionHandler` (thrown via `KeyNotFoundException`), or `Results.NotFound(...)` directly in the Consolidado endpoint for a missing daily balance
- **429 Too Many Requests** — rate limiter rejection (`opt.RejectionStatusCode = StatusCodes.Status429TooManyRequests`)
- **500** — unhandled exceptions fall through to ASP.NET's default `AddProblemDetails()` handler

## Request Format

### Headers

```
Content-Type: application/json
Authorization: Bearer {token}
```

No `X-Request-ID` or custom correlation headers are implemented yet (see README "Evolução Futura" — distributed tracing is a documented future improvement, not current behavior).

### Body examples (real shapes from this repo)

`POST /lancamentos` — `CriarLancamentoRequest`:
```json
{
  "tipo": 1,
  "valor": 1500.00,
  "descricao": "Venda balcão - cliente João",
  "data": "2025-06-01"
}
```
`tipo`: `1` = Crédito, `2` = Débito (`TipoLancamento` enum in `SharedKernel`).

`POST /auth/token` — `LoginRequest`:
```json
{ "usuario": "comerciante", "senha": "senha123" }
```

## Response Format

### Success — single resource (`LancamentoDto`, `ConsolidadoDto`)

Responses are the DTO serialized directly — **not** wrapped in a `{ "data": ... }` envelope:
```json
{
  "id": "3fa85f64-...",
  "tipo": 1,
  "valor": 1500.00,
  "descricao": "Venda balcão - cliente João",
  "data": "2025-06-01",
  "criadoEm": "2025-06-01T14:32:10Z"
}
```

### Success — list (`GET /lancamentos?data=...`)

A bare JSON array (`IReadOnlyList<LancamentoDto>`) — there is **no pagination envelope** (`page`/`per_page`/`total`) implemented anywhere in this codebase.

### Error — validation (400)

Produced by `ValidationExceptionHandler` as an ASP.NET `ValidationProblemDetails`:
```json
{
  "title": "Dados inválidos",
  "detail": "Corrija os erros indicados e tente novamente.",
  "status": 400,
  "errors": {
    "Valor": ["O valor deve ser maior que zero."]
  }
}
```

### Error — not found (404)

Produced by `NotFoundExceptionHandler`:
```json
{ "title": "Não encontrado", "detail": "<exception message>", "status": 404 }
```

The Consolidado endpoint returns a simpler ad-hoc shape directly from the endpoint delegate instead of throwing:
```json
{ "mensagem": "Nenhum consolidado encontrado para 2025-06-01." }
```
When adding new "not found" cases, prefer throwing `KeyNotFoundException` so `NotFoundExceptionHandler` handles it consistently, unless you have a specific reason to match the Consolidado endpoint's existing inline shape.

## Authentication

- **Type:** JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`), issued by `SharedKernel.Auth.TokenService`
- **Obtaining a token:** `POST /auth/token` with `{ usuario, senha }` against an in-memory demo user dictionary in `AuthEndpoints.cs` (`comerciante/senha123`, `admin/admin123`) — **not a real user store**, documented as demo-only
- **Header:** `Authorization: Bearer {token}`
- **Token lifetime:** configured via `Jwt:ExpirationMinutes` in `appsettings.json` (currently 60 minutes)
- **Config keys:** `Jwt:Secret`, `Jwt:Issuer`, `Jwt:Audience`, `Jwt:ExpirationMinutes` — secret must be overridden via `Jwt__Secret` env var in production (placeholder value is committed in `appsettings.json`)
- **No refresh token mechanism** exists — re-authenticate via `/auth/token` when the token expires
- **Public endpoints** (`.AllowAnonymous()`): `POST /auth/token`, `GET /health`. Everything else requires `.RequireAuthorization()`.

## Versioning

- **No versioning strategy is implemented.** Routes are unversioned (`/lancamentos`, not `/api/v1/lancamentos`). Swagger doc is declared as `"v1"` internally (`SwaggerDoc("v1", ...)`) but this is not reflected in the URL path. Do not introduce `/api/v1/` prefixes without an explicit decision — follow existing route shapes for consistency.

## Rate Limiting

- Implemented via ASP.NET Core's built-in `AddRateLimiter` with a fixed-window limiter, applied per route group via `.RequireRateLimiting("api")` (Lançamentos) or `.RequireRateLimiting("consolidado")` (Consolidado)
- Lançamentos API: `PermitLimit = 100` per 1-second window, `QueueLimit = 10`, oldest-first queueing
- Rejection returns `429 Too Many Requests` (`opt.RejectionStatusCode`)
- See `docs/adr/ADR-010-rate-limiting-cache-health.md` for the rationale (target: Consolidado sustains 50 req/s with ≤5% loss)

## Caching

- `GET /consolidado/{data}` caches `ConsolidadoDto` in `IMemoryCache` for 60 seconds, keyed by `consolidado:{data:yyyy-MM-dd}`, including caching a "not found" (`null`) result to avoid repeated DB lookups for a missing date
- No other endpoint is cached

## Health Checks

- `GET /health` on both services, `.AllowAnonymous()`, backed by `AddHealthChecks().AddDbContextCheck<TContext>(...)` for each service's `DbContext`
