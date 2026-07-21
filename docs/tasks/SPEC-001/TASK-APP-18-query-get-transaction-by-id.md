# TASK-APP-18 — Query `GetTransactionById`

## 1. Objetivo
Implementar la consulta de un gasto propio por id, filtrando por `(userId, id)`.

## 2. Contexto funcional mínimo
Solo el propietario puede leer su gasto. Un gasto ajeno o inexistente devuelve `404 not_found`.

## 3. Decisiones vinculantes aplicables
- **BD-015:** aislamiento por usuario; ajeno → 404.

## 4. Contratos aplicables
- Entrada: `transactionId`, `CallerId`.
- Salida: `Result<TransactionDto>`; ajeno → `not_found`.

## 5. Invariantes aplicables
- Filtro por `(userId, id)`.

## 6. Errores aplicables
- `not_found` (404) para ajeno/inexistente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Transactions/Queries/GetTransactionById/GetTransactionByIdQuery.cs`
- `.../GetTransactionById/GetTransactionByIdQueryHandler.cs`
- Test unitario.

## 8. Archivos prohibidos
- Paginar aquí (eso es APP-19).

## 9. Dependencias
- TASK-APP-04, TASK-DOM-11.

## 10. Implementación esperada
Handler que consulta por `(userId, id)` y mapea a `TransactionDto`; `not_found` si no existe.

## 11. Pruebas exactas
- Gasto propio → OK.
- Gasto ajeno → `not_found` (SCN-029/030).

## 12. Criterios de aceptación
- 404 uniforme.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-10.
- No paginar aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-18).
- `04-api-and-events.md` §6.2.
