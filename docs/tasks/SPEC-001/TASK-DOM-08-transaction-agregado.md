# TASK-DOM-08 — Agregado `Transaction`

## 1. Objetivo
Implementar el agregado `Transaction` (gasto confirmado, inmutable) con factoría `Create(...)` que valida las invariantes.

## 2. Contexto funcional mínimo
`Transaction` es el gasto confirmado en el ledger; se crea como efecto de la confirmación de un draft. Es inmutable: no tiene métodos de edición ni borrado. La reversión es fase posterior (columnas reservadas, sin lógica).

## 3. Decisiones vinculantes aplicables
- **BD-001:** solo `Type = Expense`.
- **BD-013:** no se editan ni eliminan `Transaction`; reversión diferida.
- **BD-014:** el saldo no se almacena.

## 4. Contratos aplicables
Atributos (`02 §4.2`): `Id`, `UserId` (inmutable), `FinancialAccountId`, `SourceDraftId` (único), `Amount (Money)`, `Type (=Expense)`, `CategoryCode`, `MerchantOrCounterparty?`, `OccurredAt (UTC)`, `Description?`, `IsReversed (=false)`, `ReversalOfTransactionId?` (reservado), `RowVersion`, `CreatedAt`.

Factoría `Create(...)` valida: `AmountCents > 0`; `Currency == "COP"`; `OccurredAt` UTC (offset cero); `Type = Expense`; `SourceDraftId` presente; `IsReversed = false`.

## 5. Invariantes aplicables
- DINV-005: `Money.AmountCents > 0` y `Currency == "COP"` en gasto confirmado; `NormalizedAmountCents` calculado.
- DINV-006: `OccurredAt` en UTC (offset cero).
- DINV-007: unicidad por `SourceDraftId` (barrera en persistencia, INF-05).
- DINV-012: inmutable; sin edición ni borrado físico.

## 6. Errores aplicables
- `DomainException` si `AmountCents ≤ 0`, moneda distinta de COP o `OccurredAt` no UTC.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Transactions/Transaction.cs`
- Test unitario.

## 8. Archivos prohibidos
- Métodos `Update`/`Delete`; lógica de reversión.
- EF config (INF-05).

## 9. Dependencias
- TASK-DOM-02, TASK-DOM-03.

## 10. Implementación esperada
Entidad con ctor privado (EF) y factoría `Create(...)` con guard clauses (`DomainException`); sin métodos de mutación.

## 11. Pruebas exactas
- Monto ≤ 0 → `DomainException`.
- Moneda ≠ COP → `DomainException`.
- `OccurredAt` no UTC → `DomainException`.
- Caso válido construye `Type = Expense`, `IsReversed = false`.

## 12. Criterios de aceptación
- Invariantes DINV-005/006 cubiertas por tests.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-3, RG-4; inmutable (DINV-012).
- No métodos `Update`/`Delete` ni reversión.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-08).
- `02-domain-model-and-states.md` §3.2/§4.2; `decisions.md` (BD-001, BD-013, BD-014).
- `.cursorrules` (Entity Design).
