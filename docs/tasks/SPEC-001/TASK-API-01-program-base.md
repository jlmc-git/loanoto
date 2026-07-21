# TASK-API-01 — `Program.cs` base

## 1. Objetivo
Bootstrap de la API: registro de controllers, JSON options, MediatR, FluentValidation y DI de Application/Infrastructure. Sin auth (API-02) ni middleware (API-04) todavía.

## 2. Contexto funcional mínimo
La Api es delgada: despacha MediatR y devuelve HTTP. El bootstrap deja el pipeline base listo para que las demás tareas API añadan auth, middleware, filtros, controllers y Swagger.

## 3. Decisiones vinculantes aplicables
- **RG-1** (Api → Application; DI de Infrastructure vía extensión).
- JSON string enums (para que orval genere uniones de literales).

## 4. Contratos aplicables
- `AddControllers().AddJsonOptions(...)` con:
  - `PropertyNamingPolicy = CamelCase`
  - `DefaultIgnoreCondition = WhenWritingNull`
  - `Converters.Add(new JsonStringEnumConverter())`
- `AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(<CommandDeApplication>).Assembly))`.
- `AddValidatorsFromAssembly(...)` + `AddFluentValidationAutoValidation()`.
- `AddInfrastructure(configuration)` (TASK-INF-17).

## 5. Invariantes aplicables
- Los enums serializan como string (no numérico).
- Sin lógica de negocio en `Program.cs`.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Program.cs`

## 8. Archivos prohibidos
- Endpoints/controllers; auth (API-02); middleware (API-04).

## 9. Dependencias
- TASK-FND-05, TASK-INF-17, TASK-APP-12..19.

## 10. Implementación esperada
`Program.cs` con builder que registra controllers + JSON options, MediatR y validadores por ensamblado de Application, y `AddInfrastructure`. Pipeline base que arranca en un test host.

## 11. Pruebas exactas
- La app arranca en test host (WebApplicationFactory).

## 12. Criterios de aceptación
- Los enums serializan como string.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-1; no omitir `JsonStringEnumConverter`.
- No endpoints ni auth aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-01).
- `.cursorrules` (JSON serialization, MediatR/Validation registration).
