# TASK-API-08 — `TransactionsController`

## 1. Objetivo
Exponer los endpoints de consulta de `Transaction`: listado paginado por periodo y detalle por id.

## 2. Contexto funcional mínimo
Controllers delgados que despachan queries MediatR con `CallerId` del token. No hay endpoint de saldo ni de edición/eliminación (fuera de alcance).

## 3. Decisiones vinculantes aplicables
- `04-api-and-events.md` §1/§5.5/§6; RG-1.

## 4. Contratos aplicables
Rutas (`04 §1`):
- `GET /api/v1/transactions?page&pageSize&from&to` → paginado → 200.
- `GET /api/v1/transactions/{transactionId}` → 200 / 404.

## 5. Invariantes aplicables
- Rutas 1:1 con `04 §1`.

## 6. Errores aplicables
- 401, 404, 422 (mapeados por `ToProblemResult`).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Transactions/TransactionsController.cs`

## 8. Archivos prohibidos
- Endpoint de saldo (fuera de alcance).

## 9. Dependencias
- TASK-API-03, TASK-API-05, TASK-APP-18, TASK-APP-19.

## 10. Implementación esperada
Controller con `GET` de listado (paginado) y `GET` por id, despachando queries con `CallerId` del token.

## 11. Pruebas exactas
- Cubiertas en INT-04/09; aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Rutas 1:1 con `04 §1`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-1.
- No endpoint de saldo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-08).
- `04-api-and-events.md` §1/§5.5/§6/§13.
