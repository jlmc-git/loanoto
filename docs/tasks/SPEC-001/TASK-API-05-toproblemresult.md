# TASK-API-05 — `ResultExtensions.ToProblemResult`

## 1. Objetivo
Mapear `Error.Code` de un `Result<T>` fallido a la respuesta HTTP correspondiente, 1:1 con la tabla de `04-api-and-events.md` §8.

## 2. Contexto funcional mínimo
Los handlers devuelven `Result.Failure(Error.X(...))` para errores de negocio. El controller usa `ToProblemResult()` para traducir el código a HTTP como `ProblemDetails`.

## 3. Decisiones vinculantes aplicables
- `04-api-and-events.md` §7/§8 (tabla de errores de dominio → HTTP).

## 4. Contratos aplicables
Switch por `Error.Code` (subconjunto del slice):
- `not_found` → 404
- `idempotency_conflict` / `draft_expired` / `invalid_draft_state` / `operation_not_supported` → 409
- `consent_required` → 403
- `usage_limit_reached` / `interpretation_limit_reached` → 429
- `ai_provider_timeout` → 503
- `validation` / `ai_output_invalid` / política / `reinforced_confirmation_required` → 422
- default → 500
Cada uno produce `ProblemDetails` con `Status`/`Title`/`Detail`.

## 5. Invariantes aplicables
- Tabla 1:1 con `04 §8`; no inventar códigos.

## 6. Errores aplicables
- Todos los códigos del slice mapeados.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Shared/Extensions/ResultExtensions.cs`
- Test.

## 8. Archivos prohibidos
- Inventar códigos nuevos.

## 9. Dependencias
- TASK-FND-03, TASK-API-04.

## 10. Implementación esperada
`static ActionResult ToProblemResult<T>(this Result<T> result)` con el switch completo por código.

## 11. Pruebas exactas
- Test parametrizado: cada código → status esperado.

## 12. Criterios de aceptación
- Todos los códigos del slice mapeados.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; tabla 1:1 con `04 §8`.
- No inventar códigos.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-05).
- `04-api-and-events.md` §7/§8; `.cursorrules` (ResultExtensions).
