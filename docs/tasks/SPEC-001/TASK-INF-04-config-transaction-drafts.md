# TASK-INF-04 — Config EF `transaction_drafts`

## 1. Objetivo
Configurar en EF la tabla `transaction_drafts` con sus columnas, índices, uniques y checks.

## 2. Contexto funcional mínimo
El draft almacena el texto cifrado, la clasificación en JSON, el estado, la clave de idempotencia y el semantic hash. `row_version` para concurrencia optimista. El cifrado del texto en sí es INF-12.

## 3. Decisiones vinculantes aplicables
- **BD-010** (idempotencia), **BD-016** (texto cifrado), **BD-020** (estados incluye `RejectedByPolicy`).

## 4. Contratos aplicables
`transaction_drafts` (`05 §2.4`):
- `original_text_encrypted` (bytea), `classification_json` (jsonb), `policy_reason_code`, `proposal_*`, `merchant_or_counterparty`, `semantic_hash`, `idempotency_key`, `confirmation_mode`, `rejection_reason`, `source_transaction_id`, `expires_at`, `is_deleted`, `created_at`/`updated_at`, `row_version`.
- Índices: `(user_id, status)`, `(user_id, semantic_hash)`, `(expires_at) WHERE status NOT IN (terminales)`.
- Unique: `UNIQUE (user_id, idempotency_key)`.
- Check: `status IN ('Received','Interpreted','NeedsClarification','AwaitingConfirmation','Confirmed','RejectedByUser','RejectedByPolicy','Expired','Failed')`.

## 5. Invariantes aplicables
- `snake_case`; `row_version` para concurrencia optimista.
- Unique `(user_id, idempotency_key)`.

## 6. Errores aplicables
Ninguno (configuración; el conflicto de idempotencia lo maneja APP/INF-10).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/TransactionDrafts/TransactionDraftConfiguration.cs`

## 8. Archivos prohibidos
- Cifrado del texto (INF-12).
- Migración (INF-16).

## 9. Dependencias
- TASK-INF-02.

## 10. Implementación esperada
`IEntityTypeConfiguration<TransactionDraft>` con columnas/tipos/índices/uniques/checks de `05 §2.4`.

## 11. Pruebas exactas
- Validación del modelo EF; unique e índices presentes.

## 12. Criterios de aceptación
- Unique e índices 1:1 con `05 §2.4`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-4; `row_version` concurrencia optimista.
- No cifrado aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-04).
- `05-persistence.md` §2.4; `decisions.md` (BD-010, BD-016, BD-020).
