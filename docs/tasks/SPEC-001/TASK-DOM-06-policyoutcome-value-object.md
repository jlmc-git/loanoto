# TASK-DOM-06 — VO `PolicyOutcome`

## 1. Objetivo
Implementar el value object `PolicyOutcome` que representa el resultado determinista de la política.

## 2. Contexto funcional mínimo
La política determinista (APP-07) produce un `PolicyOutcome` que el draft usa para transitar. Esta tarea solo define el VO; NO implementa la lógica de decisión.

## 3. Decisiones vinculantes aplicables
- **BD-019:** la política determinista decide el desenlace (no el LLM).
- Invariante DINV-015: el `PolicyOutcome` lo decide la política determinista.

## 4. Contratos aplicables
- `PolicyOutcome { PolicyOutcomeKind Kind; string ReasonCode }`.
- `Kind` del enum `PolicyOutcomeKind { AwaitConfirmation, AwaitReinforcedConfirmation, NeedsClarification, RejectByPolicy }` (DOM-01).
- `ReasonCode` proviene de la tabla de decisión (`03 §12`): p. ej. `await_confirmation`, `reinforced_confirmation`, `needs_clarification`, `amount_required`, `date_unclear`, `category_low_confidence`, `unsupported_currency`, `unsupported_intent`, `out_of_domain`, `amount_out_of_range`, `low_confidence`.

## 5. Invariantes aplicables
- Inmutable; `ReasonCode` es un string estable de la tabla de decisión.

## 6. Errores aplicables
Ninguno (VO puro).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/TransactionDrafts/PolicyOutcome.cs`
- Test unitario.

## 8. Archivos prohibidos
- La lógica de decisión de la política (APP-07).

## 9. Dependencias
- TASK-DOM-01.

## 10. Implementación esperada
Record/VO inmutable con `Kind` y `ReasonCode`, usable por la política y por el draft.

## 11. Pruebas exactas
- Unit: construcción por cada `Kind` con su `ReasonCode`.

## 12. Criterios de aceptación
- VO usable por la política (APP-07) y por el draft (DOM-07).

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2; `ReasonCode` de la tabla de decisión (`03 §12`).
- No implementar la lógica de decisión.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-06).
- `02-domain-model-and-states.md` §3.4; `03-ai-contracts.md` §11/§12; `decisions.md` (BD-019).
