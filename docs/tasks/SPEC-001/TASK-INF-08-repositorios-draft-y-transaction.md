# TASK-INF-08 — Repositorios draft y transaction

## 1. Objetivo
Implementar `ITransactionDraftRepository` e `ITransactionRepository` sobre EF Core, siempre filtrando por `user_id`.

## 2. Contexto funcional mínimo
Los repositorios solo hacen acceso a datos, devuelven modelos de dominio (no `IQueryable`), usan `AsNoTracking` en lecturas y nunca llaman `SaveChanges`. Las consultas siempre incluyen `user_id`.

## 3. Decisiones vinculantes aplicables
- **BD-015:** toda consulta filtra por `user_id`.
- RG-10: repos sin `SaveChanges`, sin `IQueryable` expuesto.

## 4. Contratos aplicables
- `TransactionDraftRepository`: `GetByIdAsync(userId,id,ct)`, `GetActiveBySemanticHashAsync(userId,hash,window,ct)`, `AddAsync`, `UpdateAsync`.
- `TransactionRepository`: `GetByIdAsync(userId,id,ct)`, `GetByUserPagedAsync(userId,from,to,page,pageSize,ct)`, `AddAsync`.
- `AsNoTracking` en lecturas; paginado en list; búsqueda por `semantic_hash` en ventana.

## 5. Invariantes aplicables
- Consultas siempre por `(user_id, …)`.
- Sin `SaveChanges`; sin `IQueryable` expuesto.

## 6. Errores aplicables
Ninguno directamente (el handler mapea a `not_found` cuando el repo retorna null).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/TransactionDrafts/TransactionDraftRepository.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/Transactions/TransactionRepository.cs`

## 8. Archivos prohibidos
- Filtrar sin `user_id`.
- Llamar `SaveChanges`.

## 9. Dependencias
- TASK-DOM-11, TASK-INF-04, TASK-INF-05.

## 10. Implementación esperada
Implementar ambas interfaces con EF Core; lecturas `AsNoTracking`; paginado; búsqueda por `semantic_hash` en la ventana.

## 11. Pruebas exactas
- Se validan en INT-06 (Testcontainers); aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Firmas 1:1 con las interfaces; todas incluyen `user_id`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5/10; sin `SaveChanges`; sin `IQueryable`.
- No filtrar sin `user_id`.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-08).
- `05-persistence.md` §8; `.cursorrules` (Data Access Strategy, Query Rules).
