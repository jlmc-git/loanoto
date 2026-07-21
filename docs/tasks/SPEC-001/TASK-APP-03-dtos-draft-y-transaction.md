# TASK-APP-03 — DTOs de draft y transaction

## 1. Objetivo
Definir `TransactionDto`, `TransactionProposalDto` y `TransactionDraftDto` con los campos exactos del contrato.

## 2. Contexto funcional mínimo
Estos DTOs son la salida pública de la API. No exponen campos internos (semantic hash, texto original). Los enums viajan como string en el contrato.

## 3. Decisiones vinculantes aplicables
- RG-9: DTOs no exponen el modelo de dominio ni campos sensibles.
- **BD-020:** `status` incluye `RejectedByPolicy`.

## 4. Contratos aplicables
`TransactionDraftDto` (`04 §6.1`): `draftId`, `status` (enum string, 9 estados), `requiredAction` (`confirm|clarify|reject|none`), `confirmationMode` (`normal|reinforced`), `proposal` (`TransactionProposalDto`), `message`, `reasonCode`, `expiresAt`.
`TransactionProposalDto` (`04 §13`): `amount (MoneyDto)`, `type (=Expense)`, `occurredAt`, `categoryCode`, `description`, `confidence`.
`TransactionDto` (`04 §6.2`): `id`, `amount (MoneyDto)`, `type (=Expense)`, `occurredAt`, `categoryCode`, `merchantOrCounterparty?`, `description?`.

## 5. Invariantes aplicables
- No exponer `semantic_hash`, `original_text` ni campos internos.
- Enums serializan como string.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Transactions/TransactionDto.cs`
- `backend/src/FinanceCore.Application/TransactionDrafts/TransactionProposalDto.cs`
- `backend/src/FinanceCore.Application/TransactionDrafts/TransactionDraftDto.cs`

## 8. Archivos prohibidos
- Exponer campos internos (semantic hash, original text).
- Mappers (APP-04).

## 9. Dependencias
- TASK-APP-02.

## 10. Implementación esperada
Tres DTOs (records) con los campos exactos de `04 §6`.

## 11. Pruebas exactas
- `dotnet build` en verde.

## 12. Criterios de aceptación
- Campos 1:1 con `04 §6.1/§6.2` y OpenAPI `04 §13`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-9; enums como string.
- No exponer campos sensibles.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-03).
- `04-api-and-events.md` §6.1/§6.2/§13.
