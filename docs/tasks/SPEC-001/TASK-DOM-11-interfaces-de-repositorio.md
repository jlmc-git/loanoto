# TASK-DOM-11 — Interfaces de repositorio

## 1. Objetivo
Definir en Domain los contratos de repositorio, todos con `userId` y `CancellationToken`, devolviendo modelos de dominio (no `IQueryable`).

## 2. Contexto funcional mínimo
Los handlers dependen de estas interfaces (no de `DbContext`). Toda consulta filtra por `userId` del token. Los repositorios no llaman `SaveChanges`. Esta tarea solo define interfaces (la implementación es INF-08/09).

## 3. Decisiones vinculantes aplicables
- **BD-015:** aislamiento por usuario; toda consulta filtra por `UserId`.
- RG-10: repositorios devuelven modelos de dominio, reciben `userId`, no llaman `SaveChanges`, sin repositorio genérico.

## 4. Contratos aplicables
Interfaces y firmas (todas con `CancellationToken`):
- `ITransactionDraftRepository`: `GetByIdAsync(userId, id, ct)`, `GetActiveBySemanticHashAsync(userId, semanticHash, window, ct)`, `AddAsync(draft, ct)`, `UpdateAsync(draft, ct)`.
- `ITransactionRepository`: `GetByIdAsync(userId, id, ct)`, `GetByUserPagedAsync(userId, from, to, page, pageSize, ct)`, `AddAsync(transaction, ct)`.
- `ICategoryRepository`: lectura del catálogo activo.
- `IUserRepository`: consentimiento IA y país del usuario.
- `IFinancialAccountRepository`: cuenta por defecto del usuario.

## 5. Invariantes aplicables
- Toda firma incluye `userId` y `CancellationToken`.
- Sin `IQueryable` expuesto; sin repositorio genérico.

## 6. Errores aplicables
Ninguno (interfaces).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/TransactionDrafts/ITransactionDraftRepository.cs`
- `backend/src/FinanceCore.Domain/Transactions/ITransactionRepository.cs`
- `backend/src/FinanceCore.Domain/Categories/ICategoryRepository.cs`
- `backend/src/FinanceCore.Domain/Users/IUserRepository.cs`
- `backend/src/FinanceCore.Domain/FinancialAccounts/IFinancialAccountRepository.cs`

## 8. Archivos prohibidos
- Implementaciones (INF-08/09).
- Repositorio genérico.

## 9. Dependencias
- TASK-DOM-07, TASK-DOM-08, TASK-DOM-09.

## 10. Implementación esperada
Cinco interfaces con las firmas de la sección 4; todas propagan `CancellationToken` y reciben `userId` donde aplica.

## 11. Pruebas exactas
- No aplica (interfaces); `dotnet build` en verde.

## 12. Criterios de aceptación
- Todas las firmas incluyen `userId` y `CancellationToken`; ninguna expone `IQueryable`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5, RG-10; sin `IQueryable`.
- No implementar; no repositorio genérico.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-11).
- `05-persistence.md` §8; `.cursorrules` (Data Access Strategy, CancellationToken Forwarding).
