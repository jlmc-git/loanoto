# TASK-APP-16 — Comando interno `ExpireDraft`

## 1. Objetivo
Expirar drafts vencidos (proceso interno), transitando drafts no terminales con `ExpiresAt < now` a `Expired`.

## 2. Contexto funcional mínimo
`ExpireDraft` es un proceso interno por TTL, no un endpoint público. Es idempotente y seguro ante ejecución concurrente con `ConfirmExpense`: si el draft ya está `Confirmed`, la expiración no aplica.

## 3. Decisiones vinculantes aplicables
- **SUP-003** (TTL 24h); transición DST-011; invariante DINV-011; regla CC-005 (idempotente ante `Confirmed`).

## 4. Contratos aplicables
- Entrada: `draftId` (o barrido) + contexto interno.
- Salida: draft no terminal con `ExpiresAt < now` → `Expired`; emite EVT-011; idempotente ante `Confirmed`.

## 5. Invariantes aplicables
- DINV-010: no aplica sobre estados terminales.
- CC-005: si ya está `Confirmed`, la expiración no aplica; si expira primero, la confirmación falla con `draft_expired`.

## 6. Errores aplicables
- Ninguno hacia el cliente (proceso interno); no aplica a `Confirmed`.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Commands/ExpireDraft/ExpireDraftCommand.cs`
- `.../ExpireDraft/ExpireDraftCommandHandler.cs`
- Test unitario.

## 8. Archivos prohibidos
- Exponer un endpoint (es interno; el scheduler es infra/ops, fuera de esta tarea).

## 9. Dependencias
- TASK-DOM-07.

## 10. Implementación esperada
Handler que transita drafts vencidos no terminales a `Expired`, emite EVT-011, y es idempotente ante `Confirmed`.

## 11. Pruebas exactas
- Draft vencido no terminal → `Expired`.
- Draft `Confirmed` → la expiración no aplica (idempotente).

## 12. Criterios de aceptación
- CC-005 verificada a nivel unit.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-5.
- No exponer endpoint.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-16).
- `02-domain-model-and-states.md` §6/§8/§11; `04-api-and-events.md` §1 (nota interna).
