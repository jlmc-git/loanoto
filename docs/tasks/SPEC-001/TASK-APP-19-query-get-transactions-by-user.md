# TASK-APP-19 — Query `GetTransactionsByUser` (paginada)

## 1. Objetivo
Implementar la consulta paginada de gastos por periodo, filtrando por `userId`.

## 2. Contexto funcional mínimo
`GET /transactions` requiere `from` y `to`. La respuesta es paginada (`data` + `meta`). `pageSize > 100` es error de validación (422). Default pageSize 20.

## 3. Decisiones vinculantes aplicables
- **BD-015:** aislamiento por usuario.
- Contrato de paginación de `.cursorrules` (default 20, máx 100, 422 si excede).

## 4. Contratos aplicables
- Entrada: `from` (obligatorio), `to` (obligatorio), `page` (≥1, default 1), `pageSize` (1–100, default 20), `CallerId`.
- Salida: `Result<PagedResultDto<TransactionDto>>`.
- `pageSize > 100` → validación (422).

## 5. Invariantes aplicables
- Toda consulta filtrada por `userId`; siempre con filtro de fechas.
- Default pageSize 20; máx 100.

## 6. Errores aplicables
- `validation` (422) si `pageSize > 100` o faltan `from`/`to`.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Transactions/Queries/GetTransactionsByUser/GetTransactionsByUserQuery.cs`
- `.../GetTransactionsByUser/GetTransactionsByUserQueryHandler.cs`
- `.../GetTransactionsByUser/GetTransactionsByUserQueryValidator.cs`
- Test unitario.

## 8. Archivos prohibidos
- Dump sin filtro de fechas.

## 9. Dependencias
- TASK-APP-02, TASK-APP-04, TASK-DOM-11.

## 10. Implementación esperada
Handler que consulta paginado por `(userId, from, to, page, pageSize)` y devuelve `PagedResultDto<TransactionDto>` con `meta` tipada; validator para `pageSize` y fechas.

## 11. Pruebas exactas
- Paginación correcta (data + meta).
- `pageSize > 100` → error de validación (SCN-031/038).

## 12. Criterios de aceptación
- `meta` tipada y correcta.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-10; default pageSize 20.
- No dump sin filtro de fechas.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-19).
- `04-api-and-events.md` §5.5/§6.3; `.cursorrules` (Pagination Contract).
