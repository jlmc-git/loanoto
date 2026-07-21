# TASK-DOM-01 — Enums de dominio

## 1. Objetivo
Crear los enums del slice en Domain con nombres PascalCase idénticos a la SPEC.

## 2. Contexto funcional mínimo
El slice registra un gasto (`Expense`) que pasa por una máquina de estados de draft. Los enums modelan tipo de transacción, estados del draft, modo de confirmación, tipo de desenlace de política y origen de la fecha. El enum `intent` de IA NO se crea aquí (vive en Application con el contrato IA, APP-05).

## 3. Decisiones vinculantes aplicables
- **BD-001:** solo tipo `Expense` en este slice.
- **BD-019:** la política determinista produce 4 tipos de desenlace.
- **BD-020:** `RejectedByPolicy` es estado terminal propio (nombre provisional; no re-decidir).

## 4. Contratos aplicables
Valores exactos:
- `TransactionType { Expense }`
- `DraftStatus { Received, Interpreted, NeedsClarification, AwaitingConfirmation, Confirmed, RejectedByUser, RejectedByPolicy, Expired, Failed }`
- `ConfirmationMode { Normal, Reinforced }`
- `PolicyOutcomeKind { AwaitConfirmation, AwaitReinforcedConfirmation, NeedsClarification, RejectByPolicy }`
- `TransactionDateSource { Explicit, Inferred, Defaulted }`

## 5. Invariantes aplicables
- Nombres PascalCase idénticos a la SPEC.
- No añadir estados fuera de alcance (ingresos, transferencias).

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Transactions/TransactionType.cs`
- `backend/src/FinanceCore.Domain/TransactionDrafts/DraftStatus.cs`
- `backend/src/FinanceCore.Domain/TransactionDrafts/ConfirmationMode.cs`
- `backend/src/FinanceCore.Domain/TransactionDrafts/PolicyOutcomeKind.cs`
- `backend/src/FinanceCore.Domain/Transactions/TransactionDateSource.cs`
- Test unitario trivial que verifica presencia/valores.

## 8. Archivos prohibidos
- Enum `intent` de IA (APP-05).
- Otros archivos no listados.

## 9. Dependencias
- TASK-FND-02.

## 10. Implementación esperada
Crear cada enum con exactamente los valores listados en la sección 4.

## 11. Pruebas exactas
- Unit: cada enum contiene exactamente los valores esperados (nombres y cantidad).

## 12. Criterios de aceptación
- Valores 1:1 con `02-domain-model-and-states.md` §3.4/§8.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2; sin estados fuera de alcance.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-01).
- `02-domain-model-and-states.md` §3.4, §8.
- `03-ai-contracts.md` §7; `decisions.md` (BD-001, BD-019, BD-020).
