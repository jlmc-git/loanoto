# TASK-FND-03 — `Result<T>` y `Error`

## 1. Objetivo
Implementar el patrón `Result<T>`/`Error` canónico de `.cursorrules` y añadir las factorías de `Error` para los códigos de negocio del slice, con `Code` string estable.

## 2. Contexto funcional mínimo
Los errores de negocio se devuelven como `Result<T>` con un `Error` (no se lanzan excepciones para flujo de negocio). El `Error.Code` es un string estable que la capa de API mapeará a HTTP (API-05). Aquí NO se mapea a HTTP.

## 3. Decisiones vinculantes aplicables
- Regla global RG-6: errores de negocio → `Result<T>`; invariantes de dominio → `DomainException`; infra/auth → `AppException`.

## 4. Contratos aplicables
Patrón canónico (`.cursorrules`): `Result<T>` con `IsSuccess`, `Value`, `Error`, `Success`/`Failure`; clase estática `Result` con helpers `Success<T>`/`Failure<T>`; `Error` como `record (string Code, string Message)` con factorías.

Códigos de negocio estables del slice (valores de `Error.Code`, de `04-api-and-events.md` §8):
`not_found`, `forbidden`, `validation`, `consent_required`, `idempotency_conflict`, `draft_expired`, `invalid_draft_state`, `operation_not_supported`, `unsupported_currency`, `unsupported_intent`, `out_of_domain`, `amount_out_of_range`, `low_confidence`, `reinforced_confirmation_required`, `ai_output_invalid`, `usage_limit_reached`, `interpretation_limit_reached`, `ai_provider_timeout`.

## 5. Invariantes aplicables
- `Error.Code` es string estable e idéntico a los códigos de `04 §8`.
- Los handlers nunca lanzan excepciones para errores de negocio.

## 6. Errores aplicables
Esta tarea define las factorías; no ejecuta lógica de flujo.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Results/Result.cs`
- `backend/src/FinanceCore.Application/Shared/Results/Error.cs`
- `backend/tests/FinanceCore.UnitTests/Shared/ResultTests.cs`

## 8. Archivos prohibidos
- Middleware/HTTP (API-05).
- Otros archivos de Application no listados.

## 9. Dependencias
- TASK-FND-02.

## 10. Implementación esperada
1. Copiar el patrón canónico `Result<T>` y `Result` de `.cursorrules`.
2. `Error` record con factorías existentes `NotFound(Guid)`, `Forbidden(Guid)`, `Validation(string)`.
3. Añadir factorías para el resto de códigos del slice (`Conflict`/`idempotency_conflict`, `TooManyRequests`/`*_limit_reached`, `ServiceUnavailable`/`ai_provider_timeout`, `UnprocessableEntity`/validaciones y política), cada una con su `code` string estable.

## 11. Pruebas exactas
- `ResultTests.cs`: `Result.Success` produce `IsSuccess=true`, `Value` correcto; `Result.Failure` produce `IsSuccess=false`, `Error` correcto.
- Cada factoría de `Error` produce el `Code` esperado (parametrizado por código).

## 12. Criterios de aceptación
- Compila; tests verdes; los códigos coinciden 1:1 con `04 §8`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6, RG-8 (archivos ≤300 líneas).
- No mapear a HTTP aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §3 (FND-03).
- `04-api-and-events.md` §8 (tabla de errores).
- `.cursorrules` (Result<T> Pattern).
