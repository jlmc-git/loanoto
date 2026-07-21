# TASK-INF-07 — `UnitOfWork` y `EfDbTransaction`

## 1. Objetivo
Implementar los puertos `IUnitOfWork` e `IDbTransaction` (APP-01) sobre EF Core.

## 2. Contexto funcional mínimo
El `UnitOfWork` expone `SaveChangesAsync` y `BeginTransactionAsync`; `EfDbTransaction` envuelve la transacción de EF con commit/rollback. `SaveChanges` solo se llama aquí (por el handler), nunca en repos.

## 3. Decisiones vinculantes aplicables
- **BD-021:** confirmación atómica en una transacción de BD.

## 4. Contratos aplicables
- `UnitOfWork : IUnitOfWork` → `SaveChangesAsync(ct)`, `BeginTransactionAsync(ct) : Task<IDbTransaction>`.
- `EfDbTransaction : IDbTransaction` → `CommitAsync(ct)`, `RollbackAsync(ct)`, `DisposeAsync`.

## 5. Invariantes aplicables
- `SaveChanges` solo aquí (no en repos).
- Toda firma propaga `CancellationToken`.

## 6. Errores aplicables
Ninguno (infra).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/UnitOfWork.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/EfDbTransaction.cs`

## 8. Archivos prohibidos
- Lógica de negocio.

## 9. Dependencias
- TASK-APP-01, TASK-INF-02.

## 10. Implementación esperada
Implementar ambos puertos sobre `FinanceCoreDbContext` con commit/rollback y `SaveChangesAsync`.

## 11. Pruebas exactas
- Integración ligera (se cubre a fondo en INT); `dotnet build` verde.

## 12. Criterios de aceptación
- Transacción atómica utilizable por APP-14.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5; `SaveChanges` solo aquí.
- No lógica de negocio.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-07).
- `.cursorrules` (IDbTransaction); `05-persistence.md` §14; `decisions.md` (BD-021).
