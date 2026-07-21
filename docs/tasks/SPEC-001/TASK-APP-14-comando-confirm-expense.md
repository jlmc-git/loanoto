# TASK-APP-14 — Comando `ConfirmExpense`

## 1. Objetivo
Confirmar el draft creando exactamente un `Transaction` de forma atómica (una sola transacción de BD).

## 2. Contexto funcional mínimo
La confirmación es el acto del propietario que crea el gasto en el ledger. Dentro de una sola transacción de BD se hace: crear `Transaction` (unique `source_draft_id`), draft → `Confirmed`, auditoría, outbox `ExpenseConfirmed`, incremento de `usage_counters` (confirmaciones) y snapshot de idempotencia. Rollback total ante fallo.

## 3. Decisiones vinculantes aplicables
- **BD-009/010/019/021/024/025**; transición DST-009; invariantes DINV-007/011.

## 4. Contratos aplicables
- Entrada: `draftId`, `CallerId`, `confirmationMode` (`normal|reinforced`), `IdempotencyKey`.
- Salida: `Result<TransactionDto>`.
- Operación atómica (`05 §14`): 1) INSERT `transactions`; 2) UPDATE draft→`Confirmed` (+`source_transaction_id`); 3) INSERT `audit_entries`; 4) INSERT `outbox_messages` (EVT-005); 5) INSERT/UPDATE `usage_counters`; 6) INSERT snapshot en `idempotency_records`.
- Si la política marcó reforzada y se envía `normal` → `reinforced_confirmation_required` (422).
- Barrera final: unique `source_draft_id` (INF-05).

## 5. Invariantes aplicables
- DINV-007: máximo un `Transaction` por draft (unique `source_draft_id`).
- DINV-011: draft expirado no confirmable.
- Atomicidad: no hay transaction sin auditoría/evento, ni evento sin transaction.

## 6. Errores aplicables
- `reinforced_confirmation_required` (422), `draft_expired` (409), `usage_limit_reached` (429), `not_found` (ajeno), `idempotency_conflict` (409).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Commands/ConfirmExpense/ConfirmExpenseCommand.cs`
- `.../ConfirmExpense/ConfirmExpenseCommandHandler.cs`
- `.../ConfirmExpense/ConfirmExpenseCommandValidator.cs`
- Test unitario.

## 8. Archivos prohibidos
- Crear dos transactions; confirmar sin ownership.

## 9. Dependencias
- TASK-APP-10, TASK-APP-11, TASK-DOM-07, TASK-DOM-08, TASK-APP-01 (contrato UoW).

## 10. Implementación esperada
Handler que usa `IUnitOfWork.BeginTransactionAsync`, crea el `Transaction`, transita el draft, escribe auditoría/outbox/usage/idempotency snapshot, hace commit; rollback ante fallo.

## 11. Pruebas exactas
- Confirmación normal crea exactamente 1 `Transaction`.
- Modo `normal` cuando se exige reforzada → `reinforced_confirmation_required` (422).
- Draft expirado → `draft_expired`.
- Límite alcanzado → `usage_limit_reached`.

## 12. Criterios de aceptación
- Cubre SCN-011/017/025/027 a nivel unit.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-5; usar `BeginTransactionAsync`; barrera final unique `source_draft_id`.
- No crear dos transactions ni confirmar sin ownership.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-14).
- `02-domain-model-and-states.md` §6/§8/§11; `04-api-and-events.md` §5.3/§7; `05-persistence.md` §14.
