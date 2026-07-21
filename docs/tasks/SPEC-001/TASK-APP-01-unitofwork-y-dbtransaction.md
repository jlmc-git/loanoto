# TASK-APP-01 — `IUnitOfWork` e `IDbTransaction`

## 1. Objetivo
Definir los puertos de transacción/persistencia `IUnitOfWork` e `IDbTransaction` en Application (sin implementar).

## 2. Contexto funcional mínimo
Las operaciones multi-repositorio (p. ej. confirmar) requieren una transacción de BD atómica. Los handlers dependen de estos puertos; la implementación EF es INF-07. El nombre del handle de transacción es `IDbTransaction` (no `ITransaction`, para no confundir con el agregado `Transaction`).

## 3. Decisiones vinculantes aplicables
- **BD-021:** outbox transaccional; confirmación en una sola transacción de BD.
- RG-10: `SaveChanges` solo en el handler (vía UoW), nunca en repos.

## 4. Contratos aplicables
Interfaces canónicas (`.cursorrules`):
- `IDbTransaction : IAsyncDisposable` → `CommitAsync(ct)`, `RollbackAsync(ct)`.
- `IUnitOfWork` → `SaveChangesAsync(ct)`, `BeginTransactionAsync(ct) : Task<IDbTransaction>`.

## 5. Invariantes aplicables
- Toda firma async propaga `CancellationToken`.

## 6. Errores aplicables
Ninguno (interfaces).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/IUnitOfWork.cs`
- `backend/src/FinanceCore.Application/Shared/IDbTransaction.cs`

## 8. Archivos prohibidos
- Implementación (INF-07).

## 9. Dependencias
- TASK-FND-03, TASK-DOM-11.

## 10. Implementación esperada
Definir ambas interfaces con las firmas de la sección 4.

## 11. Pruebas exactas
- `dotnet build` en verde.

## 12. Criterios de aceptación
- Firmas 1:1 con `.cursorrules`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5.
- No implementar (INF-07).

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-01).
- `.cursorrules` (IDbTransaction for multi-repository operations); `decisions.md` (BD-021).
