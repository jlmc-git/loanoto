# TASK-API-07 — `TransactionDraftsController`

## 1. Objetivo
Exponer los endpoints de drafts (interpret, get, patch, confirm, reject) como acciones finas que despachan MediatR y devuelven HTTP.

## 2. Contexto funcional mínimo
Los controllers no contienen lógica ni validación; solo despachan MediatR con `CallerId` del token y traducen el `Result<T>` a HTTP.

## 3. Decisiones vinculantes aplicables
- `04-api-and-events.md` §1/§5/§7/§13; RG-1 (controllers delgados).

## 4. Contratos aplicables
Rutas (`04 §1`) bajo `/api/v1/transaction-drafts`:
- `POST /interpret` → `InterpretExpenseText` → 201 + `Location` / 200 en replay.
- `GET /{draftId}` → query → 200.
- `PATCH /{draftId}` → `CorrectDraft` → 200.
- `POST /{draftId}/confirm` → `ConfirmExpense` → 201 + `Location` / 200 en replay.
- `POST /{draftId}/reject` → `RejectByUser` → 200.
Patrón: `command with { CallerId = GetCurrentUserId() }` + `result.IsSuccess ? ... : result.ToProblemResult()`.

## 5. Invariantes aplicables
- Rutas/verbos 1:1 con `04 §1`.
- Sin lógica ni validación en el controller.

## 6. Errores aplicables
- Los que devuelvan los handlers, mapeados por `ToProblemResult()` (API-05).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/TransactionDrafts/TransactionDraftsController.cs`

## 8. Archivos prohibidos
- Validar o poner lógica de negocio en el controller.

## 9. Dependencias
- TASK-API-03, TASK-API-05, TASK-API-06, TASK-APP-12..15, TASK-APP-17.

## 10. Implementación esperada
Controller `[ApiController]` con las 5 acciones que despachan MediatR y devuelven HTTP (201 con `Location` en interpret/confirm; 200 en replay).

## 11. Pruebas exactas
- Cubiertas en INT-04/05/09; aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Rutas/verbos 1:1 con `04 §1`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-1; controllers sin lógica; `CallerId` del token.
- No validar en el controller.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-07).
- `04-api-and-events.md` §1/§5/§6/§7/§9/§13; `.cursorrules` (Controller pattern).
