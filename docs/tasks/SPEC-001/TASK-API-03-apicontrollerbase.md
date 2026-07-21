# TASK-API-03 — `ApiControllerBase`

## 1. Objetivo
Base de controllers con `GetCurrentUserId()` que lee `sub` del token y lanza `InvalidClaimException` si falta o está mal formado.

## 2. Contexto funcional mínimo
`UserId` proviene EXCLUSIVAMENTE del token, nunca del body ni de la ruta. Los controllers derivan de esta base para obtenerlo de forma uniforme.

## 3. Decisiones vinculantes aplicables
- **BD-006** (`sub` = `UserId` GUID); SEC-REQ-002 (ownership por token).

## 4. Contratos aplicables
- `protected Guid GetCurrentUserId()`:
  - lee `ClaimTypes.NameIdentifier`/`sub`;
  - `Guid.TryParse`; si falla → `throw new InvalidClaimException()` (→ 401).

## 5. Invariantes aplicables
- `UserId` solo del token.

## 6. Errores aplicables
- Claim ausente/mal formado → `InvalidClaimException` → 401.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Shared/ApiControllerBase.cs`
- Test unit.

## 8. Archivos prohibidos
- Lógica de negocio.

## 9. Dependencias
- TASK-API-02, TASK-FND-04.

## 10. Implementación esperada
Clase base abstracta `ApiControllerBase : ControllerBase` con `GetCurrentUserId()`.

## 11. Pruebas exactas
- Unit del parseo del claim: válido → GUID; ausente/mal formado → `InvalidClaimException`.

## 12. Criterios de aceptación
- `UserId` solo del token.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; usar `InvalidClaimException`, nunca `UnauthorizedAccessException`.
- No lógica de negocio.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-03).
- `.cursorrules` (ApiControllerBase); `decisions.md` (BD-006).
