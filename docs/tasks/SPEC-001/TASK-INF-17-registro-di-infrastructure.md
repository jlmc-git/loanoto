# TASK-INF-17 — Registro DI de Infrastructure

## 1. Objetivo
Implementar `AddInfrastructure` que registra DbContext, repos, UoW, stores, IA, outbox y hace el binding de `Options`.

## 2. Contexto funcional mínimo
Un método de extensión centraliza el registro DI de Infrastructure. La Api no usa tipos de Infrastructure salvo este registro. Se permite añadir la referencia de proyecto `Api→Infrastructure` solo para DI (según `.cursorrules`).

## 3. Decisiones vinculantes aplicables
- **BD-003** (monolito modular), **BD-018** (adaptador IA).

## 4. Contratos aplicables
- `ServiceCollectionExtensions.AddInfrastructure(IServiceCollection, IConfiguration)` que registra:
  - `FinanceCoreDbContext` (Npgsql).
  - Repositorios (INF-08/09), `UnitOfWork`/`EfDbTransaction` (INF-07).
  - `IdempotencyStore`/`UsageCounterStore` (INF-10), `AuditWriter`/`OutboxWriter` (INF-11).
  - `AesTextProtector`/`FixedRateNormalizedAmountCalculator` (INF-12), `ClassificationProvider`/`ExpensePromptBuilder` (INF-13/14), `OutboxDispatcher` (INF-15).
  - Binding de `Options` (FND-05) desde configuración.

## 5. Invariantes aplicables
- Api no usa tipos de Infrastructure salvo este registro.
- Todos los puertos tienen implementación registrada.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Extensions/ServiceCollectionExtensions.cs`
- Añadir referencia de proyecto `Api→Infrastructure` solo para DI.

## 8. Archivos prohibidos
- Lógica de negocio.

## 9. Dependencias
- TASK-INF-07..14.

## 10. Implementación esperada
Método de extensión que registra todos los servicios y hace binding de las `Options`.

## 11. Pruebas exactas
- La resolución del contenedor no lanza (build de contenedor de prueba).

## 12. Criterios de aceptación
- Todos los puertos tienen implementación registrada.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-1; Api no usa tipos de Infrastructure salvo el registro.
- No lógica de negocio.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-17).
- `.cursorrules` (MediatR registration, DI); FND-05; `decisions.md` (BD-003, BD-018).
