# TASK-INF-05 — Config EF `transactions`

## 1. Objetivo
Configurar en EF la tabla `transactions` con `Money` owned, la barrera anti-duplicado (unique `source_draft_id`) y sus checks.

## 2. Contexto funcional mínimo
El ledger es inmutable. `Money` se mapea como owned type (cents/normalized/currency). La unicidad de `source_draft_id` es la barrera final anti-duplicado. Las columnas de reversión quedan reservadas sin lógica.

## 3. Decisiones vinculantes aplicables
- **BD-010** (unique source_draft_id), **BD-013** (columnas reversión reservadas), **BD-025** (COP), invariante DINV-007.

## 4. Contratos aplicables
`transactions` (`05 §2.5`):
- `OwnsOne(Amount)` con columnas `amount_cents`, `normalized_amount_cents`, `currency (char3)`.
- **Unique `source_draft_id`**.
- Checks: `amount_cents > 0`, `type = 'Expense'`, `currency = 'COP'`.
- Índices: `(user_id, occurred_at)`, `(user_id, category_id)`.
- Columnas de reversión reservadas: `is_reversed (default false)`, `reversal_of_transaction_id (null)`.

## 5. Invariantes aplicables
- DINV-007: unique `source_draft_id` como barrera final.
- `Money` owned con las 3 columnas.

## 6. Errores aplicables
Ninguno (configuración; el conflicto lo observa APP-14/INF-08).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Transactions/TransactionConfiguration.cs`

## 8. Archivos prohibidos
- Lógica de reversión.
- Migración (INF-16).

## 9. Dependencias
- TASK-INF-02.

## 10. Implementación esperada
`IEntityTypeConfiguration<Transaction>` con `OwnsOne(Amount)`, unique `source_draft_id`, checks e índices de `05 §2.5`.

## 11. Pruebas exactas
- Validación del modelo EF; unique `source_draft_id` presente.

## 12. Criterios de aceptación
- Unique `source_draft_id` y `Money` owned correctos.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-3.
- No lógica de reversión.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-05).
- `05-persistence.md` §2.5; `.cursorrules` (Money EF config); `decisions.md` (BD-010, BD-013, BD-025).
