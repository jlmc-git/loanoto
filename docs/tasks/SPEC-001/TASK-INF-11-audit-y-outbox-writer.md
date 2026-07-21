# TASK-INF-11 — Escritor de auditoría y outbox

## 1. Objetivo
Definir los puertos `IAuditWriter` e `IOutboxWriter` y sus implementaciones, que escriben `AuditEntry` y mensajes de outbox (envelope) en la misma transacción del cambio de estado.

## 2. Contexto funcional mínimo
Cada transición crea un `AuditEntry` append-only. Los eventos se escriben en `outbox_messages` con un envelope común, dentro de la misma transacción. Ningún payload contiene token ni texto completo.

## 3. Decisiones vinculantes aplicables
- **BD-021** (outbox transaccional), **BD-022** (auditoría append-only).
- SEC-REQ-021/022: audit y payloads sin secretos/texto completo.

## 4. Contratos aplicables
- `IAuditWriter`: escribe `AuditEntry` con `action`, `resource_type`, `resource_id`, `from_status`, `to_status`, `metadata_json` (mínima), `correlation_id`, `occurred_at`.
- `IOutboxWriter`: escribe envelope común `{ eventId, eventName, eventVersion, occurredAt, partitionKey (userId), correlationId, payload }` (`04 §15`), payload sin token ni texto completo.
- Serializador de envelope.

## 5. Invariantes aplicables
- Audit append-only; payload mínimo (SEC-REQ-021/022).
- Envelope sin token ni texto completo.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Audit/IAuditWriter.cs`
- `backend/src/FinanceCore.Application/Shared/Outbox/IOutboxWriter.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/Audit/AuditWriter.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/Outbox/OutboxWriter.cs`
- Serializador de envelope; tests.

## 8. Archivos prohibidos
- Publicar (dispatcher INF-15).

## 9. Dependencias
- TASK-DOM-10, TASK-INF-06.

## 10. Implementación esperada
Puertos en Application; implementaciones en Infrastructure que insertan audit y outbox en la transacción del handler; serializador de envelope.

## 11. Pruebas exactas
- Unit: el envelope no contiene texto completo ni token.
- Unit: el audit registra `from_status`/`to_status`.

## 12. Criterios de aceptación
- Payloads mínimos verificados.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-11; payload mínimo (SEC-REQ-021/022).
- No publicar (dispatcher).

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-11).
- `05-persistence.md` §13/§14; `04-api-and-events.md` §14/§15; `decisions.md` (BD-021, BD-022).
