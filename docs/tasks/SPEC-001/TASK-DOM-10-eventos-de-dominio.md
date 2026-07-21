# TASK-DOM-10 — Eventos de dominio (records)

## 1. Objetivo
Definir los 11 eventos de dominio (EVT-001…EVT-011) como records con su payload mínimo y una interfaz marcador `IDomainEvent`.

## 2. Contexto funcional mínimo
Cada transición de la máquina de estados emite un evento de dominio que luego se escribe en el outbox (INF-11). Esta tarea solo define los records; no serializa, ni construye el envelope técnico, ni publica.

## 3. Decisiones vinculantes aplicables
- **BD-021:** outbox transaccional; catálogo de eventos cierra 1:1 con la máquina de estados.
- **BD-020:** EVT-007 = `TransactionInterpretationRejected` (nombre provisional; usar exacto).

## 4. Contratos aplicables
Eventos (nombres exactos, `02 §7` / `04 §14`):
- EVT-001 `TransactionDraftCreated`
- EVT-002 `TransactionInterpreted`
- EVT-003 `TransactionClarificationRequested`
- EVT-004 `TransactionAwaitingConfirmation`
- EVT-005 `ExpenseConfirmed`
- EVT-006 `TransactionRejectedByUser`
- EVT-007 `TransactionInterpretationRejected`
- EVT-008 `DuplicateTransactionDetected`
- EVT-009 `TransactionInterpretationFailed`
- EVT-010 `TransactionDraftCorrected`
- EVT-011 `TransactionDraftExpired`

Payload mínimo por evento (de `04 §15`), sin token ni texto completo. Ejemplos:
- EVT-005 `ExpenseConfirmed`: `transactionId, draftId, userId, amountCents, currency, categoryCode, occurredAt`.
- EVT-007 `TransactionInterpretationRejected`: `draftId, userId, reasonCode`.
- EVT-002 `TransactionInterpreted`: `draftId, userId, intent, overallConfidence, missingFields`.
- EVT-009 `TransactionInterpretationFailed`: `draftId, userId, errorCode, durationMs`.

## 5. Invariantes aplicables
- Nombres exactos; ningún payload incluye token ni texto completo del gasto.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/TransactionDrafts/Events/*.cs` (un archivo por evento) + `IDomainEvent.cs`.
- Test unitario de construcción por evento.

## 8. Archivos prohibidos
- Outbox/serialización/envelope técnico (INF-11).
- Publicar eventos.

## 9. Dependencias
- TASK-DOM-01.

## 10. Implementación esperada
Interfaz marcador `IDomainEvent`; 11 records con los campos mínimos de payload de `04 §15`.

## 11. Pruebas exactas
- Unit: construcción de cada evento con su payload mínimo.

## 12. Criterios de aceptación
- 11 eventos 1:1 con el catálogo de `04 §14`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2; nombres exactos (EVT-007 = `TransactionInterpretationRejected`).
- No publicar eventos.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-10).
- `02-domain-model-and-states.md` §7; `04-api-and-events.md` §14/§15; `decisions.md` (BD-021, BD-020).
