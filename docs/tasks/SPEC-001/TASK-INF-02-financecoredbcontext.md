# TASK-INF-02 — `FinanceCoreDbContext`

## 1. Objetivo
Implementar el `FinanceCoreDbContext` con `ConfigureConventions` (converter UTC global) y los `DbSet` de todas las tablas.

## 2. Contexto funcional mínimo
El `DbContext` vive solo en Infrastructure. Registra el converter global de `DateTimeOffset` y aplica configuraciones por ensamblado. Las configuraciones por entidad son INF-03..06; la migración es INF-16.

## 3. Decisiones vinculantes aplicables
- **BD-004:** PostgreSQL + EF Core 8.
- Invariante DINV-006: convención UTC global.

## 4. Contratos aplicables
- `DbSet` de: `users`, `financial_accounts`, `categories`, `transaction_drafts`, `transactions`, `idempotency_records`, `usage_counters`, `audit_entries`, `outbox_messages` (`05 §1`).
- `ConfigureConventions`: `configurationBuilder.Properties<DateTimeOffset>().HaveConversion<DateTimeOffsetUtcConverter>()`.
- `OnModelCreating`: `ApplyConfigurationsFromAssembly(...)`.

## 5. Invariantes aplicables
- DbContext solo en Infrastructure.
- Convención UTC registrada globalmente.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/FinanceCoreDbContext.cs`

## 8. Archivos prohibidos
- Configuraciones por entidad (INF-03..06); migración (INF-16).

## 9. Dependencias
- TASK-INF-01, TASK-DOM-07/08/09.

## 10. Implementación esperada
`DbContext` con los `DbSet`, `ConfigureConventions` con el converter global y `ApplyConfigurationsFromAssembly`.

## 11. Pruebas exactas
- `dotnet build` en verde; instanciación en memoria sin excepción.

## 12. Criterios de aceptación
- Convención UTC registrada; todos los `DbSet` presentes.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-1; DbContext solo en Infrastructure.
- No configuraciones por entidad ni migración.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-02).
- `05-persistence.md` §1; `.cursorrules` (DbContext conventions); `decisions.md` (BD-004).
