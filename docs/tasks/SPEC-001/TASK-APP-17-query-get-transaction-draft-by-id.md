# TASK-APP-17 — Query `GetTransactionDraftById`

## 1. Objetivo
Implementar la consulta de un draft propio por id, filtrando por `(userId, id)`.

## 2. Contexto funcional mínimo
Solo el propietario puede leer su draft. Un draft ajeno o inexistente devuelve `404 not_found` (indistinguible). No se exponen campos sensibles.

## 3. Decisiones vinculantes aplicables
- **BD-015:** aislamiento por usuario; ajeno → 404.
- Invariante DINV-003; SEC-REQ-005 (404 uniforme).

## 4. Contratos aplicables
- Entrada: `draftId`, `CallerId`.
- Salida: `Result<TransactionDraftDto>`; ajeno/inexistente → `not_found`.

## 5. Invariantes aplicables
- Filtro por `(userId, id)`.
- No exponer campos sensibles (semantic hash, original text).

## 6. Errores aplicables
- `not_found` (404) para ajeno/inexistente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Queries/GetTransactionDraftById/GetTransactionDraftByIdQuery.cs`
- `.../GetTransactionDraftById/GetTransactionDraftByIdQueryHandler.cs`
- Test unitario.

## 8. Archivos prohibidos
- Exponer campos sensibles.

## 9. Dependencias
- TASK-APP-04, TASK-DOM-11.

## 10. Implementación esperada
Handler que consulta por `(userId, id)` vía repositorio, mapea a DTO con `DraftMapper`, y devuelve `not_found` si no existe.

## 11. Pruebas exactas
- Draft propio → OK.
- Draft ajeno → `not_found`.

## 12. Criterios de aceptación
- 404 uniforme para ajeno/inexistente.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-10; filtro por `(userId, id)`.
- No exponer campos sensibles.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-17).
- `04-api-and-events.md` §1/§6.1; `06-security-and-privacy.md` (SEC-REQ-005).
