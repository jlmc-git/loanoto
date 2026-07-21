# TASK-APP-04 — Mappers

## 1. Objetivo
Implementar los mappers explícitos tipados `MoneyMapper`, `TransactionMapper` y `DraftMapper` (Domain↔DTO), sin AutoMapper.

## 2. Contexto funcional mínimo
El mapeo Domain→DTO se hace en el handler mediante mappers explícitos. El DTO nunca expone el modelo de dominio ni campos sensibles (`original_text`, `semantic_hash`).

## 3. Decisiones vinculantes aplicables
- RG-9: mapeo solo con mappers explícitos tipados; sin AutoMapper.

## 4. Contratos aplicables
- `MoneyMapper.ToDto(Money) : MoneyDto` (`Value=AmountCents`, `NormalizedValue=NormalizedAmountCents`, `Currency`).
- `MoneyMapper.ToDomain(MoneyDto) : Money`.
- `TransactionMapper.ToDto(Transaction) : TransactionDto`.
- `DraftMapper.ToDto(TransactionDraft) : TransactionDraftDto` (sin filtrar `original_text`/`semantic_hash`).

## 5. Invariantes aplicables
- El DTO resultante no contiene campos sensibles.
- Sin lógica de negocio en mappers.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Mappers/MoneyMapper.cs`
- `backend/src/FinanceCore.Application/Transactions/TransactionMapper.cs`
- `backend/src/FinanceCore.Application/TransactionDrafts/DraftMapper.cs`
- Tests unitarios.

## 8. Archivos prohibidos
- AutoMapper.
- Lógica de negocio en mappers.

## 9. Dependencias
- TASK-APP-03, TASK-DOM-07, TASK-DOM-08.

## 10. Implementación esperada
Clases estáticas de mapeo (permitidas por `.cursorrules`) con métodos tipados explícitos.

## 11. Pruebas exactas
- Round-trip `Money`: `ToDto` → `ToDomain` conserva valores.
- `DraftMapper.ToDto` NO incluye `original_text` ni `semantic_hash`.

## 12. Criterios de aceptación
- El DTO no contiene campos sensibles.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-9; sin AutoMapper.
- No lógica de negocio.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-04).
- `04-api-and-events.md` §6; `.cursorrules` (MoneyMapper).
