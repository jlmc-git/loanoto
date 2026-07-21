# TASK-DOM-03 — Value object `TransactionDate`

## 1. Objetivo
Implementar el value object `TransactionDate` con `OccurredAt` (UTC, offset cero) y `Source`.

## 2. Contexto funcional mínimo
Toda fecha del gasto se almacena y transmite en UTC. El VO exige offset cero en construcción y registra el origen de la fecha. No convierte zonas horarias (eso es del prompt/IA en Application).

## 3. Decisiones vinculantes aplicables
- Invariante DINV-006: `OccurredAt` en UTC (offset cero).

## 4. Contratos aplicables
- `TransactionDate { DateTimeOffset OccurredAt; TransactionDateSource Source }`.
- `Source` del enum `TransactionDateSource { Explicit, Inferred, Defaulted }` (DOM-01).
- Regla: si `OccurredAt.Offset != TimeSpan.Zero` → `DomainException`.

## 5. Invariantes aplicables
- `OccurredAt.Offset == TimeSpan.Zero` (UTC).
- Inmutable.

## 6. Errores aplicables
- `DomainException` si el offset no es cero.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Transactions/TransactionDate.cs`
- `backend/tests/FinanceCore.UnitTests/Domain/TransactionDateTests.cs`

## 8. Archivos prohibidos
- Converter EF (INF-01); mapper.

## 9. Dependencias
- TASK-DOM-01.

## 10. Implementación esperada
VO inmutable con guard de offset cero que lanza `DomainException`; `Source` del enum.

## 11. Pruebas exactas
- Offset no-UTC (p. ej. +05:00) → `DomainException` (TEST-DOM-004).
- Caso UTC válido construye con `Source` correcto.

## 12. Criterios de aceptación
- Invariante UTC verificada por test.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-4; `DomainException` si offset ≠ 0.
- No convertir zonas horarias.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-03).
- `02-domain-model-and-states.md` §3.4, §4.
