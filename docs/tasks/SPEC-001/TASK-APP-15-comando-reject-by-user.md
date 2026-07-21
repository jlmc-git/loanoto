# TASK-APP-15 — Comando `RejectByUser`

## 1. Objetivo
Implementar el rechazo del draft por el usuario, sin crear `Transaction`.

## 2. Contexto funcional mínimo
El usuario puede descartar un draft en `NeedsClarification`/`AwaitingConfirmation`. El draft pasa a `RejectedByUser`, se audita y emite `TransactionRejectedByUser`. No afecta el ledger.

## 3. Decisiones vinculantes aplicables
- **BD-009**; transición DST-010; evento EVT-006.

## 4. Contratos aplicables
- Entrada: `draftId`, `CallerId`, `reason` (`04 §5.4`), `IdempotencyKey`.
- Salida: `Result<TransactionDraftDto>`; draft → `RejectedByUser`; audita; EVT-006; sin transaction.

## 5. Invariantes aplicables
- DINV-003: ownership → `not_found` para ajeno.
- DINV-010: no aplica sobre estados terminales.

## 6. Errores aplicables
- `not_found` (ajeno/inexistente), `invalid_draft_state` (409, si estado no permitido).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Commands/RejectByUser/RejectByUserCommand.cs`
- `.../RejectByUser/RejectByUserCommandHandler.cs`
- Test unitario.

## 8. Archivos prohibidos
- Afectar el ledger.

## 9. Dependencias
- TASK-DOM-07, TASK-DOM-10.

## 10. Implementación esperada
Handler que valida ownership/estado, transita el draft a `RejectedByUser`, audita, emite EVT-006 y guarda.

## 11. Pruebas exactas
- Rechazo válido → `RejectedByUser`, sin transaction.
- Recurso ajeno → `not_found` (SCN-013).

## 12. Criterios de aceptación
- Cubre VAL-005 parcial (rechazo no persiste ledger).

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; ownership → `not_found`.
- No afectar el ledger.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-15).
- `02-domain-model-and-states.md` §6/§8; `04-api-and-events.md` §5.4; `decisions.md` (BD-009).
