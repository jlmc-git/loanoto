# SPEC-001 — Modelo de persistencia: Registrar gasto por texto

**Ámbito de este archivo:** modelo lógico de persistencia (tablas, columnas, tipos, claves, relaciones, índices, restricciones), aislamiento por usuario, concurrencia, idempotencia, auditoría, outbox, retención, borrado, reversión, saldo, ER, escenarios de concurrencia y recuperación. **No** redefine dominio (`02`), API/eventos (`04`) ni contratos de IA (`03`); los referencia.

**Fuentes vinculantes:** `decisions.md` (BD-001…BD-025), `02-domain-model-and-states.md`, `04-api-and-events.md`. Ante conflicto con `00-master-draft.md`, prevalecen las anteriores.

**Motor:** PostgreSQL 16 con Npgsql + EF Core 8. **[DECISIÓN: BD-004]**
**Convenciones:** dinero como `bigint` (cents); tiempos como `timestamptz` en UTC; identificadores `uuid`; concurrencia optimista con columna de versión; nombres de tabla y columna en `snake_case`. **[HECHO]** (`.cursorrules`)
**Marcado de origen:** **[HECHO]**, **[DECISIÓN: BD-xxx]**, **[SUPUESTO]**.

---

## 1. Tablas mínimas

Solo las necesarias para SPEC-001 (registrar y consultar un gasto por texto): **[DECISIÓN: BD-001, BD-002]**

| Tabla | Propósito | Agregado/soporte |
|---|---|---|
| `users` | Propietario, país, locale y consentimiento de IA | referencia (Identity) |
| `financial_accounts` | Cuenta lógica por defecto donde se registra el gasto | referencia |
| `categories` | Catálogo cerrado de categorías de Colombia | referencia |
| `transaction_drafts` | Ciclo de interpretación/confirmación (no afecta ledger) | agregado principal |
| `transactions` | Gasto confirmado e inmutable (ledger) | agregado |
| `idempotency_records` | Deduplicación de writes (replay HTTP) | soporte |
| `usage_counters` | Límites de interpretaciones y confirmaciones | soporte |
| `audit_entries` | Registro append-only de transiciones | soporte |
| `outbox_messages` | Publicación transaccional de eventos | soporte |

No se crean tablas de ingresos, transferencias, metas, presupuestos ni `merchants` (contraparte es texto). **[DECISIÓN: BD-002, BD-023]**

## 2–7. Definición de tablas (columnas, tipos, claves, relaciones, índices, restricciones)

### 2.1 `users`

| Columna | Tipo lógico | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. **[DECISIÓN: BD-006]** |
| `country_code` | char(2) | No | `CO` en este slice. **[DECISIÓN: BD-025]** |
| `locale` | text | No | `es-CO`. |
| `default_currency` | char(3) | No | `COP`. |
| `status` | text | No | `active`/`disabled`. |
| `ai_consent_granted_at` | timestamptz | Sí | Consentimiento IA; null = sin consentimiento. **[DECISIÓN: BD-017]** |
| `ai_consent_version` | text | Sí | Versión del consentimiento aceptado. **[DECISIÓN: BD-017]** |
| `created_at` | timestamptz | No | UTC. |
| `row_version` | xmin/bytea | No | Concurrencia optimista. |

- Restricción: `CHECK (status IN ('active','disabled'))`; `CHECK (default_currency = 'COP')` en este slice **[SUPUESTO — se relaja con multi-moneda]**.

### 2.2 `financial_accounts`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. |
| `name` | text | No | p. ej. "Efectivo". |
| `type` | text | No | `DefaultCash` en este slice. **[SUPUESTO SUP-001]** |
| `currency` | char(3) | No | `COP`. |
| `is_default` | boolean | No | Cuenta por defecto. |
| `is_active` | boolean | No | Borrado lógico. |
| `created_at` | timestamptz | No | UTC. |
| `row_version` | xmin/bytea | No | |

- Índice único parcial: `UNIQUE (user_id) WHERE is_default AND is_active` (una cuenta por defecto activa por usuario). **[SUPUESTO SUP-001]**
- Índice: `(user_id)`.

### 2.3 `categories`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `code` | text | No | Enum lógico (10 códigos). **[SUPUESTO SUP-002]** |
| `display_name` | text | No | Etiqueta es-CO. |
| `country_code` | char(2) | No | `CO`. |
| `is_active` | boolean | No | |
| `version` | int | No | Versionado de catálogo. |

- Único: `UNIQUE (code, country_code, version)`.
- `CHECK (code IN ('FOOD_GROCERIES','FOOD_OUT','TRANSPORT','UTILITIES','FAMILY','MERCHANDISE','HEALTH','EDUCATION','HOUSING','OTHER'))`. **[SUPUESTO SUP-002]**

### 2.4 `transaction_drafts`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. Ownership. **[DECISIÓN: BD-006, BD-015]** |
| `status` | text | No | Estados de `02` §8. |
| `original_text_encrypted` | bytea | No | Texto cifrado en reposo. **[DECISIÓN: BD-016]** |
| `classification_json` | jsonb | Sí | `ClassificationResult` validado. **[DECISIÓN: BD-007]** |
| `policy_reason_code` | text | Sí | Resultado de política. **[DECISIÓN: BD-019]** |
| `proposal_amount_cents` | bigint | Sí | Propuesta (no es saldo). |
| `proposal_normalized_amount_cents` | bigint | Sí | USD; tasa fija versionada. **[DECISIÓN: BD-025]** |
| `proposal_currency` | char(3) | Sí | `COP`. |
| `proposal_category_code` | text | Sí | |
| `proposal_occurred_at` | timestamptz | Sí | UTC. |
| `proposal_description` | text | Sí | ≤160. |
| `merchant_or_counterparty` | text | Sí | Texto libre; sin entidad. **[DECISIÓN: BD-023]** |
| `semantic_hash` | text | Sí | Duplicados deterministas. **[DECISIÓN: BD-011]** |
| `idempotency_key` | text | No | 16–128. **[DECISIÓN: BD-010]** |
| `confirmation_mode` | text | Sí | `normal`/`reinforced`. |
| `rejection_reason` | text | Sí | usuario o política. |
| `source_transaction_id` | uuid | Sí | Set tras confirmar. FK → `transactions.id`. |
| `expires_at` | timestamptz | No | TTL confirmación. **[SUPUESTO SUP-003: 24h]** |
| `is_deleted` | boolean | No | Borrado lógico. **[DECISIÓN: BD-016]** |
| `created_at` / `updated_at` | timestamptz | No | UTC. |
| `row_version` | xmin/bytea | No | Concurrencia. **[DECISIÓN: BD-021]** |

- Índices: `(user_id, status)`, `(user_id, semantic_hash)`, `(expires_at) WHERE status NOT IN (terminales)`.
- Único: `UNIQUE (user_id, idempotency_key)`. **[DECISIÓN: BD-010]**
- `CHECK (status IN ('Received','Interpreted','NeedsClarification','AwaitingConfirmation','Confirmed','RejectedByUser','RejectedByPolicy','Expired','Failed'))`. **[DECISIÓN: BD-020]**

### 2.5 `transactions`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. Inmutable. **[DECISIÓN: BD-006, BD-015]** |
| `financial_account_id` | uuid | No | FK → `financial_accounts.id`. |
| `source_draft_id` | uuid | No | FK → `transaction_drafts.id`. **Único.** **[DECISIÓN: BD-010]** |
| `category_id` | uuid | No | FK → `categories.id`. |
| `type` | text | No | `Expense`. **[DECISIÓN: BD-001]** |
| `amount_cents` | bigint | No | `> 0`. **[DECISIÓN: BD-025]** |
| `normalized_amount_cents` | bigint | No | USD. |
| `currency` | char(3) | No | `COP`. |
| `merchant_or_counterparty` | text | Sí | Texto libre. **[DECISIÓN: BD-023]** |
| `occurred_at` | timestamptz | No | UTC. **[HECHO]** |
| `description` | text | Sí | |
| `is_reversed` | boolean | No | Default false; reversión futura. **[DECISIÓN: BD-013]** |
| `reversal_of_transaction_id` | uuid | Sí | FK → `transactions.id` (autoref.); reservado para reversión futura. **[DECISIÓN: BD-013]** |
| `created_at` | timestamptz | No | UTC. |
| `row_version` | xmin/bytea | No | |

- **Único: `UNIQUE (source_draft_id)`** — barrera final anti-duplicado (un draft ⇒ máx. un transaction). **[DECISIÓN: BD-010, DINV-007]**
- Índices: `(user_id, occurred_at)`, `(user_id, category_id)`.
- `CHECK (amount_cents > 0)`, `CHECK (type = 'Expense')`, `CHECK (currency = 'COP')` **[SUPUESTO — se relaja con multi-moneda]**.

### 2.6 `idempotency_records`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. |
| `route` | text | No | Ruta lógica del write. |
| `key` | text | No | `Idempotency-Key`. |
| `request_hash` | text | No | Hash del payload. **[DECISIÓN: BD-010]** |
| `response_hash` | text | Sí | Hash de la respuesta previa. |
| `response_snapshot_json` | jsonb | Sí | Respuesta para replay. |
| `status_code` | int | Sí | HTTP previo. |
| `created_at` | timestamptz | No | UTC. |
| `expires_at` | timestamptz | No | 24h. **[SUPUESTO]** |

- **Único: `UNIQUE (user_id, route, key)`** — fuente de verdad del replay HTTP. **[DECISIÓN: BD-010]**
- Índice: `(expires_at)` para purga.

### 2.7 `usage_counters`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. |
| `period` | text | No | p. ej. `2026-07` (confirmaciones) o `2026-07-20` (interpretaciones). |
| `metric` | text | No | `confirmations` / `interpretations`. **[DECISIÓN: BD-024]** |
| `count` | bigint | No | Incremento atómico. |
| `limit_value` | bigint | No | Techo aplicable. |
| `updated_at` | timestamptz | No | UTC. |

- **Único: `UNIQUE (user_id, metric, period)`**; incremento atómico vía `INSERT ... ON CONFLICT DO UPDATE SET count = count + 1`. **[DECISIÓN: BD-024]**

### 2.8 `audit_entries`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK. |
| `user_id` | uuid | No | FK → `users.id`. |
| `action` | text | No | p. ej. `draft.confirmed`. |
| `resource_type` | text | No | `TransactionDraft`/`Transaction`. |
| `resource_id` | uuid | No | |
| `from_status` | text | Sí | Estado origen. |
| `to_status` | text | Sí | Estado destino. |
| `metadata_json` | jsonb | Sí | Metadata mínima, sin secretos ni texto completo. **[DECISIÓN: BD-016, BD-022]** |
| `correlation_id` | text | Sí | |
| `occurred_at` | timestamptz | No | UTC. |

- Append-only (sin UPDATE/DELETE en operación normal). **[DECISIÓN: BD-022]**
- Índice: `(user_id, occurred_at)`, `(resource_type, resource_id)`.

### 2.9 `outbox_messages`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| `id` | uuid | No | PK = `eventId`. |
| `event_name` | text | No | Catálogo `04` §14. |
| `event_version` | int | No | |
| `partition_key` | text | No | `userId`. **[DECISIÓN: BD-021]** |
| `payload_json` | jsonb | No | Envelope + payload; sin token ni texto completo. **[DECISIÓN: BD-016]** |
| `correlation_id` | text | Sí | |
| `status` | text | No | `pending`/`processed`/`failed`. |
| `attempts` | int | No | Reintentos. |
| `created_at` | timestamptz | No | UTC. |
| `processed_at` | timestamptz | Sí | |

- Índice: `(status, created_at)` para el dispatcher.
- Consumidores idempotentes por `id` (eventId). **[DECISIÓN: BD-021]**

## 8. Aislamiento por usuario

- ISO-001: toda tabla de datos del usuario incluye `user_id`; **toda** consulta y comando filtra por `user_id` del token. **[DECISIÓN: BD-006, BD-015]**
- ISO-002: los repositorios nunca exponen `IQueryable` sin filtro de usuario; los métodos reciben `userId` y lo aplican siempre (p. ej. `GetDraftByIdAsync(userId, draftId)`). **[HECHO]** (.cursorrules — repos devuelven modelos, no `IQueryable`)
- ISO-003: recurso ajeno → tratado como inexistente (`404`), sin filtrar existencia (coherente con `04` AUTH-004). **[DECISIÓN: BD-015]**
- ISO-004 **[SUPUESTO reversible]**: no se habilita Row-Level Security de PostgreSQL en el MVP; el aislamiento se garantiza en la capa de aplicación. Evidencia que lo cambiaría: multi-tenant estricto o requisito de defensa en profundidad a nivel de base de datos.

## 9. Control de concurrencia

- CC-001: concurrencia optimista con `row_version` en `transaction_drafts` y `transactions`; una escritura sobre versión obsoleta falla y se reintenta en aplicación. **[DECISIÓN: BD-021]**
- CC-002: la confirmación se ejecuta en una única transacción de base de datos (§14 atomicidad). **[DECISIÓN: BD-021]**
- CC-003: unicidad de `transactions.source_draft_id` como barrera final ante confirmaciones concurrentes. **[DECISIÓN: BD-010, DINV-007]**
- CC-004: `idempotency_records` con `UNIQUE (user_id, route, key)` resuelve carreras de replay (el segundo `INSERT` colisiona y se lee la respuesta previa). **[DECISIÓN: BD-010]**
- CC-005: `usage_counters` incrementa con `INSERT ... ON CONFLICT DO UPDATE` (atómico), evitando condiciones de carrera en el conteo. **[DECISIÓN: BD-024]**
- CC-006: nivel de aislamiento por defecto `READ COMMITTED`; los invariantes críticos se protegen con constraints únicos, no con `SERIALIZABLE` global (evita sobrediseño). **[SUPUESTO]**

## 10. Idempotency records

- Ver tabla 2.6. Flujo: antes de ejecutar un write, se intenta `INSERT` en `idempotency_records`; si la clave existe con el mismo `request_hash`, se devuelve `response_snapshot_json` (replay). Si existe con hash distinto → `409 idempotency_conflict`. **[DECISIÓN: BD-010; `04` §4]**
- El snapshot se escribe en la **misma** transacción que el efecto del write, para que replay y efecto sean consistentes. **[DECISIÓN: BD-021]**

## 11. Transaction drafts

- Ver tabla 2.4. Un draft **no** participa en ningún cálculo de saldo ni aparece en consultas de `transactions` (§18, DINV-002). Los campos `proposal_*` son la propuesta, no un asiento contable. **[DECISIÓN: BD-009, BD-014]**

## 12. Transactions

- Ver tabla 2.5. Inmutable tras crear: sin UPDATE de importes ni DELETE físico (§16). La única mutación admitida en fase futura es marcar `is_reversed` mediante un asiento de reversión (§17). **[DECISIÓN: BD-013, DINV-012]**

## 13. Auditoría

- Ver tabla 2.8. Cada transición de `02` §8 genera un `audit_entry` con `from_status`/`to_status`, dentro de la misma transacción del cambio (§14). Sin secretos ni texto completo. **[DECISIÓN: BD-022, BD-016]**

## 14. Outbox

- Ver tabla 2.9. **Atomicidad de la confirmación:** en la operación `ConfirmExpense`, dentro de **una sola transacción de base de datos** se realiza:
  1. `INSERT` en `transactions` (con unique `source_draft_id`),
  2. `UPDATE` de `transaction_drafts` a `Confirmed` (+ `source_transaction_id`),
  3. `INSERT` en `audit_entries`,
  4. `INSERT` en `outbox_messages` (`ExpenseConfirmed`),
  5. `INSERT/UPDATE` de `usage_counters` (confirmaciones),
  6. `INSERT` del snapshot en `idempotency_records`.
  Si algo falla, se hace rollback completo: no hay transaction sin auditoría ni evento, ni evento sin transaction. **[DECISIÓN: BD-021]** *(verificación V-2)*
- El dispatcher lee `pending` y publica; marca `processed` solo tras éxito; reintenta ante fallo (entrega at-least-once, consumidores idempotentes por eventId). **[DECISIÓN: BD-021]**

## 15. Retención

| Dato | Retención | Fuente |
|---|---|---|
| `transaction_drafts` no confirmados | 30 días, luego borrado lógico/purga | **[DECISIÓN: BD-016]** |
| `original_text_encrypted` de drafts confirmados | 90 días, luego se purga conservando el `transaction` | **[SUPUESTO SUP-004]** |
| `transactions` | hasta eliminación de cuenta / límite legal | **[HECHO]** |
| `idempotency_records` | 24h | **[SUPUESTO]** |
| `audit_entries` | 1 año inicial | **[SUPUESTO]** |
| `usage_counters` | 24 meses agregados | **[SUPUESTO]** |
| `outbox_messages` procesados | 30 días | **[SUPUESTO]** |

Cambiaría por decisión de privacidad/legal (OPEN-003).

## 16. Borrado lógico o físico

- DEL-001: `transaction_drafts` y `financial_accounts` usan **borrado lógico** (`is_deleted`/`is_active`). **[DECISIÓN: BD-016]**
- DEL-002: `transactions` confirmados **no** se borran físicamente ni se editan; no existe operación de DELETE en el slice. **[DECISIÓN: BD-013, DINV-012]** *(prohibición explícita de eliminación física silenciosa)*
- DEL-003: la purga por retención (§15) es un proceso operativo auditable, no un borrado silencioso disparado por el usuario. **[DECISIÓN: BD-022]**

## 17. Estrategia de reversión

- REV-001: en SPEC-001 **no** se implementa reversión; el esquema la habilita sin sobrediseñar: columnas `is_reversed` y `reversal_of_transaction_id` reservadas. **[DECISIÓN: BD-013]**
- REV-002: cuando se implemente (fase posterior), una corrección post-confirmación creará un **asiento de reversión** (nuevo `transaction` que referencia al original vía `reversal_of_transaction_id`) y, en su caso, un nuevo gasto corregido; el original permanece inmutable con `is_reversed = true`. **[DECISIÓN: BD-013]**
- REV-003: hasta entonces, cualquier intento de editar/eliminar un transaction confirmado devuelve `operation_not_supported` (DINV-012). **[DECISIÓN: BD-013]**

## 18. Cálculo o almacenamiento de saldo

- BAL-001: el saldo **no se almacena**; se **calcula** de forma determinista a partir de `transactions` confirmados con `is_reversed = false`. **[DECISIÓN: BD-014]**
- BAL-002: los `transaction_drafts` no intervienen en ningún cálculo de saldo (DINV-002). **[DECISIÓN: BD-009]** *(verificación V-3)*
- BAL-003: en este slice no se expone endpoint de saldo (fuera de alcance); la regla de cálculo se fija ahora para evitar decisiones improvisadas. **[DECISIÓN: BD-014]**

## 19. Diagrama Mermaid ER

```mermaid
erDiagram
    USERS ||--o{ FINANCIAL_ACCOUNTS : owns
    USERS ||--o{ TRANSACTION_DRAFTS : creates
    USERS ||--o{ TRANSACTIONS : owns
    USERS ||--o{ IDEMPOTENCY_RECORDS : uses
    USERS ||--o{ USAGE_COUNTERS : limited_by
    USERS ||--o{ AUDIT_ENTRIES : has
    FINANCIAL_ACCOUNTS ||--o{ TRANSACTIONS : records
    CATEGORIES ||--o{ TRANSACTIONS : classifies
    TRANSACTION_DRAFTS ||--o| TRANSACTIONS : confirms_to
    TRANSACTIONS |o--o| TRANSACTIONS : reversal_of

    USERS {
      uuid id PK
      char country_code
      text locale
      char default_currency
      text status
      timestamptz ai_consent_granted_at
      text ai_consent_version
    }
    FINANCIAL_ACCOUNTS {
      uuid id PK
      uuid user_id FK
      text type
      char currency
      boolean is_default
      boolean is_active
    }
    CATEGORIES {
      uuid id PK
      text code
      char country_code
      int version
      boolean is_active
    }
    TRANSACTION_DRAFTS {
      uuid id PK
      uuid user_id FK
      text status
      bytea original_text_encrypted
      jsonb classification_json
      text semantic_hash
      text idempotency_key
      uuid source_transaction_id FK
      timestamptz expires_at
      boolean is_deleted
    }
    TRANSACTIONS {
      uuid id PK
      uuid user_id FK
      uuid financial_account_id FK
      uuid source_draft_id FK
      uuid category_id FK
      text type
      bigint amount_cents
      bigint normalized_amount_cents
      char currency
      timestamptz occurred_at
      boolean is_reversed
      uuid reversal_of_transaction_id FK
    }
    IDEMPOTENCY_RECORDS {
      uuid id PK
      uuid user_id FK
      text route
      text key
      text request_hash
      timestamptz expires_at
    }
    USAGE_COUNTERS {
      uuid id PK
      uuid user_id FK
      text metric
      text period
      bigint count
    }
    AUDIT_ENTRIES {
      uuid id PK
      uuid user_id FK
      text action
      text resource_type
      uuid resource_id
      timestamptz occurred_at
    }
    OUTBOX_MESSAGES {
      uuid id PK
      text event_name
      int event_version
      text partition_key
      jsonb payload_json
      text status
    }
```

## 20. Escenarios de concurrencia

| # | Escenario | Mecanismo | Resultado |
|---|---|---|---|
| SC-001 | Doble `confirm` del mismo draft en paralelo | unique `source_draft_id` + tx atómica | Solo un `transaction`; el segundo observa conflicto → replay o `409`. **[verificación V-1]** |
| SC-002 | Reintento de `interpret` con misma `Idempotency-Key` | unique `(user_id, route, key)` | Se recupera el draft existente; no se crea otro. |
| SC-003 | `confirm` mientras el TTL expira | guardas de estado + tx | Si expira primero → `draft_expired`; si confirma primero → expiración no aplica (estado terminal). |
| SC-004 | Dos writes con misma key y payload distinto | `request_hash` en `idempotency_records` | `409 idempotency_conflict`. |
| SC-005 | Incremento simultáneo de `usage_counters` | `INSERT ... ON CONFLICT DO UPDATE count+1` | Conteo exacto sin pérdida. |
| SC-006 | Actualización de draft sobre versión obsoleta | `row_version` | Falla optimista; se reintenta con estado actual. |
| SC-007 | Duplicado semántico (mismo gasto reingresado) | `semantic_hash` + confirmación reforzada | No bloquea, exige refuerzo; idempotencia de transporte es independiente. |

## 21. Fallos y recuperación

- FR-001: fallo tras `INSERT transactions` pero antes de commit → rollback total; el draft sigue en `AwaitingConfirmation`; el reintento idempotente reproduce el resultado o crea el transaction una sola vez (unique `source_draft_id`). **[DECISIÓN: BD-021]**
- FR-002: fallo del dispatcher de outbox → los mensajes quedan `pending` y se reintentan; entrega at-least-once, consumidores idempotentes por `eventId`. **[DECISIÓN: BD-021]**
- FR-003: caída durante `interpret` tras crear el draft pero antes de responder → el cliente reintenta con la misma key y recupera el draft (idempotencia). **[DECISIÓN: BD-010]**
- FR-004: recuperación ante desastre — backups cifrados y restauración probada (nivel operativo; detalle fuera de este archivo). **[HECHO]** (Inception Deck §27)
- FR-005: purga por retención idempotente y auditable; una purga interrumpida puede repetirse sin efectos adversos. **[DECISIÓN: BD-022]**

---

## Verificaciones obligatorias

- **V-1 — No se duplican movimientos al repetir solicitudes:** `idempotency_records UNIQUE (user_id, route, key)` (replay HTTP) + `transactions UNIQUE (source_draft_id)` (barrera final). Confirmar dos veces produce un único `transaction` (SC-001, CC-003). ✔
- **V-2 — Confirmación, auditoría y outbox son atómicos:** todos los `INSERT/UPDATE` de la confirmación ocurren en una sola transacción de base de datos (§14); rollback total ante fallo (FR-001). No hay transaction sin auditoría/evento ni evento sin transaction. ✔
- **V-3 — Un draft no modifica saldos:** el saldo se calcula solo desde `transactions` confirmados no revertidos (BAL-001); los `transaction_drafts` no participan (BAL-002, DINV-002). ✔
- **V-4 — Consultas siempre filtradas por usuario autenticado:** toda tabla lleva `user_id`; los repositorios exigen `userId` del token y no exponen `IQueryable` sin filtro (ISO-001/002); recurso ajeno → `404` (ISO-003). ✔
- **V-5 — Estrategia migrable sin sobrediseñar el MVP:** relacional simple en PostgreSQL, sin RLS ni SERIALIZABLE global (ISO-004, CC-006); columnas de reversión reservadas pero inactivas (§17); saldo calculado (no materializado); retención por defaults reversibles. Permite evolución (multi-moneda, reversión, proyecciones) sin reescribir el núcleo. ✔

## Dependencias hacia otras secciones (no resueltas aquí)

- **Migraciones/EF:** configuración de value objects (`Money` owned), converter UTC de `DateTimeOffset`, índices y checks; comandos `dotnet ef` desde `/backend`.
- **Seguridad:** cifrado de `original_text_encrypted`, enmascaramiento de logs, rate limiting efectivo.
- **Pruebas:** integración con Testcontainers (PostgreSQL) para unicidad, atomicidad (V-2), idempotencia (V-1) y aislamiento (V-4).
- **Observabilidad:** métricas de outbox pendiente/fallido y de purga por retención.
