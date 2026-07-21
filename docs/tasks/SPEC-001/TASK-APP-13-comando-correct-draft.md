# TASK-APP-13 — Comando `CorrectDraft`

## 1. Objetivo
Aplicar la corrección (PATCH) de un draft y recalcular la propuesta y el `SemanticHash`.

## 2. Contexto funcional mínimo
El usuario puede corregir monto, fecha, categoría y descripción mientras el draft esté en `AwaitingConfirmation`/`NeedsClarification`. Un draft `Confirmed` no admite corrección (`operation_not_supported`). La corrección se audita y emite `TransactionDraftCorrected`.

## 3. Decisiones vinculantes aplicables
- **BD-012:** corrección vía PATCH antes de confirmar; `Confirmed` → 409.
- Transiciones DST-007/008; evento EVT-010.

## 4. Contratos aplicables
- Entrada: `draftId`, `CallerId`, campos opcionales (al menos uno: `amount`, `categoryCode`, `transactionDate`, `description`), `IdempotencyKey`.
- El handler NO acepta `userId`/`status`/`id` (allowlist; `additionalProperties:false` se garantiza en API, SEC-02).
- Salida: `Result<TransactionDraftDto>`; recalcula `SemanticHash`; audita; EVT-010.

## 5. Invariantes aplicables
- DINV-003: ownership → `not_found` para recurso ajeno.
- DINV-012: draft `Confirmed` no corregible → `operation_not_supported`.

## 6. Errores aplicables
- `not_found` (ajeno/inexistente), `operation_not_supported` (409, sobre `Confirmed`), `validation` (422, corrección inválida).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Commands/CorrectDraft/CorrectDraftCommand.cs`
- `.../CorrectDraft/CorrectDraftCommandHandler.cs`
- `.../CorrectDraft/CorrectDraftCommandValidator.cs`
- Test unitario.

## 8. Archivos prohibidos
- Permitir corrección tras confirmar.
- Aceptar `userId`/`status`/`id` en el comando.

## 9. Dependencias
- TASK-APP-08, TASK-APP-11, TASK-DOM-07.

## 10. Implementación esperada
Handler que valida ownership y estado, aplica la corrección al draft, recalcula `SemanticHash`, audita, emite EVT-010 y guarda cambios.

## 11. Pruebas exactas
- Corrección válida recalcula la propuesta y queda `AwaitingConfirmation`.
- Corrección sobre `Confirmed` → `operation_not_supported`.
- Recurso ajeno → `not_found`.

## 12. Criterios de aceptación
- Cubre SCN-012/028 a nivel unit.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; ownership → `not_found`; el handler no acepta `userId/status/id`.
- No permitir corrección tras confirmar.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-13).
- `02-domain-model-and-states.md` §6/§8; `04-api-and-events.md` §5.2; `decisions.md` (BD-012).
