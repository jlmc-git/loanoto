# TASK-API-04 — `ExceptionHandlingMiddleware`

## 1. Objetivo
Middleware que traduce excepciones a RFC 7807 Problem Details según `.cursorrules`, cubriendo `ValidationException`, `DomainException`, `AppException` y el resto.

## 2. Contexto funcional mínimo
Toda excepción no controlada se convierte en `application/problem+json`. Los 500 se loggean con `LogError`; los 4xx no se loggean. Nunca se expone `detail` crudo del proveedor de IA.

## 3. Decisiones vinculantes aplicables
- **RG-6** (modelo de excepciones); mapeo de `04-api-and-events.md` §8.
- RG-11 (logging: 500 con LogError, 4xx sin LogError).

## 4. Contratos aplicables
- Mapeo:
  - `ValidationException` → 422 (`validation-failed`, join de errores)
  - `DomainException` → 400 (`domain-rule-violation`)
  - `AppException` → su `StatusCode`/`ErrorType`
  - resto → 500 (`internal`) con `LogError`
- `ProblemDetails` con `Status`, `Type`, `Title`, `Detail`, `Instance` y `Extensions["traceId"]`.
- `ContentType = application/problem+json`.
- Registro en `Program.cs` ANTES de routing/auth.

## 5. Invariantes aplicables
- 4xx sin `LogError`; 500 con `LogError`.
- No exponer `detail` crudo del proveedor.

## 6. Errores aplicables
- Todos los mapeos anteriores.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Middleware/ExceptionHandlingMiddleware.cs`
- Registro en `Program.cs`.
- Test unit.

## 8. Archivos prohibidos
- Exponer `detail` crudo del proveedor de IA.

## 9. Dependencias
- TASK-API-01, TASK-FND-04.

## 10. Implementación esperada
Middleware con `try/catch` que hace el switch de excepciones a `ProblemDetails` (exacto de `.cursorrules`), con `traceId` en extensión.

## 11. Pruebas exactas
- Unit que fuerza cada rama (ValidationException, DomainException, AppException, genérica).

## 12. Criterios de aceptación
- Devuelve `application/problem+json` con los campos correctos.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-11; 4xx sin LogError.
- No exponer detalle crudo del proveedor.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-04).
- `.cursorrules` (ExceptionHandlingMiddleware); `04-api-and-events.md` §8.
