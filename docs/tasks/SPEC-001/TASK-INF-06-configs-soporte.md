# TASK-INF-06 — Configs EF de soporte

## 1. Objetivo
Configurar en EF las tablas de soporte `idempotency_records`, `usage_counters`, `audit_entries` y `outbox_messages`.

## 2. Contexto funcional mínimo
Estas tablas dan idempotencia, límites de uso, auditoría append-only y outbox transaccional. El dispatcher del outbox es INF-15.

## 3. Decisiones vinculantes aplicables
- **BD-010** (idempotencia), **BD-021** (outbox), **BD-022** (auditoría), **BD-024** (usage counters).

## 4. Contratos aplicables
- `idempotency_records` (`05 §2.6`): unique `(user_id, route, key)`; índice `(expires_at)`.
- `usage_counters` (`05 §2.7`): unique `(user_id, metric, period)`; incremento atómico.
- `audit_entries` (`05 §2.8`): append-only; índices `(user_id, occurred_at)`, `(resource_type, resource_id)`.
- `outbox_messages` (`05 §2.9`): PK = `eventId`; índice `(status, created_at)`.

## 5. Invariantes aplicables
- Uniques `(user_id,route,key)` y `(user_id,metric,period)`.
- Audit append-only.

## 6. Errores aplicables
Ninguno (configuración).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Idempotency/IdempotencyRecordConfiguration.cs`
- `.../Persistence/Usage/UsageCounterConfiguration.cs`
- `.../Persistence/Audit/AuditEntryConfiguration.cs`
- `.../Persistence/Outbox/OutboxMessageConfiguration.cs`

## 8. Archivos prohibidos
- Dispatcher (INF-15).
- Migración (INF-16).

## 9. Dependencias
- TASK-INF-02.

## 10. Implementación esperada
Cuatro `IEntityTypeConfiguration<T>` con columnas/uniques/índices de `05 §2.6/§2.7/§2.8/§2.9`.

## 11. Pruebas exactas
- Validación del modelo EF.

## 12. Criterios de aceptación
- Uniques/índices 1:1 con `05-persistence.md`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-4.
- No dispatcher.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-06).
- `05-persistence.md` §2.6/§2.7/§2.8/§2.9; `decisions.md` (BD-010, BD-021, BD-022, BD-024).
