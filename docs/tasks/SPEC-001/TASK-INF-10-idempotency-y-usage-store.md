# TASK-INF-10 — `IdempotencyStore` y `UsageCounterStore`

## 1. Objetivo
Implementar los puertos `IIdempotencyStore` (APP-09) y `IUsageCounterStore` (APP-10) sobre PostgreSQL/EF.

## 2. Contexto funcional mínimo
El idempotency store resuelve replay (mismo `request_hash`) y conflicto (hash distinto). El usage counter store incrementa de forma atómica con `INSERT ... ON CONFLICT DO UPDATE`.

## 3. Decisiones vinculantes aplicables
- **BD-010** (idempotencia), **BD-024** (contadores), reglas CC-004/CC-005.

## 4. Contratos aplicables
- `IdempotencyStore`: replay por `request_hash`; conflicto si hash distinto; snapshot en la misma transacción del efecto.
- `UsageCounterStore`: incremento atómico `INSERT ... ON CONFLICT (user_id, metric, period) DO UPDATE SET count = count + 1`.

## 5. Invariantes aplicables
- Replay vs conflicto según `request_hash`.
- Incremento atómico (sin condiciones de carrera).

## 6. Errores aplicables
- `idempotency_conflict` (cuando la key existe con hash distinto).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Idempotency/IdempotencyStore.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/Usage/UsageCounterStore.cs`

## 8. Archivos prohibidos
- Purga por retención (proceso ops).

## 9. Dependencias
- TASK-APP-09, TASK-APP-10, TASK-INF-06.

## 10. Implementación esperada
Implementar ambos puertos con EF/SQL parametrizado; incremento atómico con upsert.

## 11. Pruebas exactas
- Cubiertas en INT-05/INT-07; aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Conflicto y replay implementados; incremento atómico.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5.
- No purga por retención.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-10).
- `05-persistence.md` §10/§2.6/§2.7; `decisions.md` (BD-010, BD-024).
