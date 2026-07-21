# TASK-FND-04 — Excepciones base

## 1. Objetivo
Implementar `DomainException`, `AppException` (abstracta) e `InvalidClaimException` exactamente como en `.cursorrules`.

## 2. Contexto funcional mínimo
Las invariantes de dominio lanzan `DomainException` (→ 400). Los fallos de infraestructura/autenticación usan subtipos de `AppException`. El claim `sub` ausente o malformado lanza `InvalidClaimException` (→ 401). `UnauthorizedAccessException` (BCL) está prohibida.

## 3. Decisiones vinculantes aplicables
- **BD-005 / BD-006:** identidad desde el token; `sub` GUID; claim inválido → 401.
- RG-6: modelo de excepciones por capa.

## 4. Contratos aplicables
- `DomainException : Exception` con ctor `(string message)`.
- `AppException : Exception` abstracta con `int StatusCode`, `string ErrorType`, ctor protegido `(int statusCode, string errorType, string message)`.
- `InvalidClaimException : AppException` con `401`, `errorType = "https://financecore.dev/errors/invalid-claim"`, mensaje "The JWT subject claim is missing or malformed."

## 5. Invariantes aplicables
- `AppException` es abstracta y expone `StatusCode` y `ErrorType`.
- Nunca se lanza `UnauthorizedAccessException`.

## 6. Errores aplicables
- `InvalidClaimException` → 401 (mapeado por el middleware en API-04).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Shared/Errors/DomainException.cs`
- `backend/src/FinanceCore.Application/Exceptions/AppException.cs`
- `backend/src/FinanceCore.Application/Exceptions/InvalidClaimException.cs`
- Tests unitarios mínimos de construcción/propiedades.

## 8. Archivos prohibidos
- Middleware (API-04).
- Otros archivos no listados.

## 9. Dependencias
- TASK-FND-03.

## 10. Implementación esperada
1. `DomainException` en Domain.
2. `AppException` abstracta en Application/Exceptions.
3. `InvalidClaimException` que hereda de `AppException` con status 401.

## 11. Pruebas exactas
- Unit: construir `DomainException` con mensaje conserva `Message`.
- Unit: `InvalidClaimException` expone `StatusCode == 401` y `ErrorType` correcto.

## 12. Criterios de aceptación
- Compila; `AppException` abstracta con `StatusCode`/`ErrorType`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; `UnauthorizedAccessException` prohibida.
- No capturar excepciones aquí (eso es el middleware).

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §3 (FND-04).
- `decisions.md` (BD-005, BD-006).
- `.cursorrules` (Exception Model).
