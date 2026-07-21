# SPEC-001 — Modelo de dominio y máquina de estados: Registrar gasto por texto

**Ámbito de este archivo:** glosario, agregados, entidades, value objects, atributos/tipos, invariantes, comandos, eventos de dominio, máquina de estados, errores de dominio, concurrencia y decisiones abiertas. **No** cubre APIs, persistencia física, seguridad, pruebas ni backlog (solo se referencian como capa de aplicación cuando corresponde).

**Fuentes vinculantes:** `docs/specs/SPEC-001/decisions.md` (BD-001…BD-025) y `docs/specs/SPEC-001/01-scope-and-domain.md`. Ante conflicto con `00-master-draft.md`, prevalecen las anteriores.

**Convención de tipos:** se usan las convenciones del repositorio (`.cursorrules`): identificadores `Guid`; dinero como `long` cents mediante el value object `Money`; fechas como `DateTimeOffset` en UTC; invariantes de dominio lanzan `DomainException`; errores de negocio se devuelven como `Result<T>` desde la capa de Application.

**Marcado de origen:** **[HECHO]**, **[DECISIÓN: BD-xxx]**, **[SUPUESTO]**.

---

## 1. Glosario

| Término | Definición | Nunca usar |
|---|---|---|
| `User` | Persona autenticada propietaria de sus datos financieros. En este slice se referencia por `UserId`; su ciclo de vida pertenece al contexto Identity. **[HECHO]** | cliente, cuenta |
| `Transaction` | Movimiento financiero confirmado. En SPEC-001 solo del tipo gasto (`Expense`). **[DECISIÓN: BD-001]** | pago, gasto (como tipo), entry |
| `TransactionDraft` | Propuesta de gasto en proceso de interpretación/confirmación que **no** afecta el ledger. **[DECISIÓN: BD-009]** | borrador contable |
| `Category` | Clasificación de gasto de un catálogo cerrado para Colombia. **[SUPUESTO SUP-002]** | tag, etiqueta |
| `Money` | Value object de importe: `AmountCents` (long), `NormalizedAmountCents` (long, USD), `Currency`. **[HECHO]** | amount, decimal |
| `ClassificationResult` | Salida de IA ya validada contra esquema; insumo de la política determinista. **[DECISIÓN: BD-007]** | respuesta del modelo |
| `SemanticHash` | Huella determinista para detectar duplicados. **[DECISIÓN: BD-011]** | firma difusa |
| `Confirmation` | Acto del propietario que convierte un draft en `Transaction`. **[DECISIÓN: BD-009]** | aprobación IA |
| `Rechazo por política` | Desenlace terminal determinista (confianza insuficiente, moneda no soportada, monto fuera de rango), distinto del rechazo del usuario. **[DECISIÓN: BD-019, BD-020]** | rechazo (genérico) |
| `AuditEntry` | Registro append-only de cada transición. **[DECISIÓN: BD-022]** | log |

## 2. Agregados

Se definen dos agregados raíz, con límites transaccionales independientes conectados por eventos y por `SourceDraftId`.

- **Agregado principal: `TransactionDraft`** — gobierna todo el ciclo de interpretación, aclaración, corrección, confirmación y rechazo. Es el foco del slice. **[DECISIÓN: BD-001, BD-009]**
- **Agregado: `Transaction`** — el gasto confirmado e inmutable en el ledger; se crea como efecto de la confirmación de un draft. **[DECISIÓN: BD-009, BD-014]**

Entidades/objetos de referencia (no son raíces de este slice): `User` (contexto Identity, solo `UserId`), `FinancialAccount` (cuenta por defecto, referenciada por `Id`), `Category` (catálogo, referenciada por `Code`). **[DECISIÓN: BD-003]**

Regla de agregado: **`TransactionDraft` y `Transaction` se persisten en la misma transacción de base de datos durante la confirmación**, junto con la auditoría y el outbox, para garantizar atomicidad. **[DECISIÓN: BD-021]** *(dependencia de persistencia)*

## 3. Entidades y value objects

### 3.1 `TransactionDraft` (raíz de agregado)

- **Responsabilidad:** representar y controlar la interpretación de un texto de gasto hasta su desenlace terminal (confirmado, rechazado por usuario, rechazado por política, expirado o fallido), sin tocar el ledger. **[DECISIÓN: BD-009]**

### 3.2 `Transaction` (raíz de agregado)

- **Responsabilidad:** representar un gasto confirmado, inmutable, atribuido a un `User`, una `Category` y una `FinancialAccount`. **[DECISIÓN: BD-014]**

### 3.3 `Category` (entidad de referencia)

- **Responsabilidad:** proveer un código de clasificación estable y activo del catálogo colombiano. `OTHER` siempre disponible. **[SUPUESTO SUP-002]**

### 3.4 Value objects

- **`Money`** — `AmountCents: long`, `NormalizedAmountCents: long`, `Currency: string`. Inmutable; validado en construcción. **[HECHO]**
- **`TransactionDate`** — `OccurredAt: DateTimeOffset` (UTC), `Source: enum {Explicit, Inferred, Defaulted}`. **[HECHO]**
- **`ClassificationResult`** — resultado de IA validado: `Intent`, `CategoryCode`, `AmountCents?`, `Currency?`, `OccurredAt?`, `Confidence` por campo y `OverallConfidence`, `MissingFields`, `Ambiguities`. Nunca decide persistencia. **[DECISIÓN: BD-007]**
- **`PolicyOutcome`** — resultado determinista de la política: `enum {AwaitConfirmation, AwaitReinforcedConfirmation, NeedsClarification, RejectByPolicy}` + `ReasonCode`. **[DECISIÓN: BD-019]**
- **`SemanticHash`** — `Value: string` (SHA-256). **[DECISIÓN: BD-011]**
- **`IdempotencyKey`** — `Value: string` (16–128). Gobierna el replay de writes. **[DECISIÓN: BD-010]**

## 4. Atributos y tipos

### 4.1 `TransactionDraft`

| Atributo | Tipo | Oblig. | Notas |
|---|---|---|---|
| `Id` | `Guid` | Sí | Identidad no enumerable. |
| `UserId` | `Guid` | Sí | Proviene del token, nunca del LLM. **[DECISIÓN: BD-006]** |
| `OriginalText` | `string` (1–500) | Sí | Cifrado en reposo; nunca completo en logs. **[DECISIÓN: BD-016]** *(dep. persistencia)* |
| `Status` | `enum DraftStatus` | Sí | Ver §8. |
| `Classification` | `ClassificationResult?` | No | Presente desde `Interpreted`. |
| `Proposal` | `Money?` + `Category?` + `TransactionDate?` + `Description?` | No | Propuesta normalizada; presente desde `AwaitingConfirmation`. |
| `PolicyOutcome` | `PolicyOutcome?` | No | Registrado tras evaluar política. |
| `SemanticHash` | `SemanticHash?` | No | Calculado antes de proponer/confirmar. |
| `IdempotencyKey` | `IdempotencyKey` | Sí | Único por `(UserId, ruta)`. **[DECISIÓN: BD-010]** |
| `ExpiresAt` | `DateTimeOffset` | Sí | TTL de confirmación. **[SUPUESTO SUP-003: 24h]** |
| `RejectionReason` | `string?` | No | Motivo (usuario o política). |
| `SourceTransactionId` | `Guid?` | No | Set solo tras confirmar. |
| `RowVersion` | `byte[]`/token | Sí | Concurrencia optimista. **[DECISIÓN: BD-021]** |
| `CreatedAt` / `UpdatedAt` | `DateTimeOffset` | Sí | UTC. |

### 4.2 `Transaction`

| Atributo | Tipo | Oblig. | Notas |
|---|---|---|---|
| `Id` | `Guid` | Sí | |
| `UserId` | `Guid` | Sí | Inmutable. **[DECISIÓN: BD-006]** |
| `FinancialAccountId` | `Guid` | Sí | Cuenta por defecto. **[SUPUESTO SUP-001]** |
| `SourceDraftId` | `Guid` | Sí | Único (respaldo de idempotencia). **[DECISIÓN: BD-010]** |
| `Amount` | `Money` | Sí | `AmountCents > 0`. |
| `Type` | `enum {Expense}` | Sí | Solo gasto en SPEC-001. **[DECISIÓN: BD-001]** |
| `CategoryCode` | `string` | Sí | Del catálogo activo. |
| `MerchantOrCounterparty` | `string?` | No | Texto libre; sin entidad Merchant. **[DECISIÓN: BD-023]** |
| `OccurredAt` | `DateTimeOffset` | Sí | UTC. **[HECHO]** |
| `Description` | `string?` | No | |
| `IsReversed` | `bool` | Sí | Default `false`; la reversión es fase posterior. **[DECISIÓN: BD-013]** |
| `RowVersion` | token | Sí | Concurrencia optimista. |
| `CreatedAt` | `DateTimeOffset` | Sí | UTC. |

### 4.3 `Money` (value object)

| Atributo | Tipo | Reglas |
|---|---|---|
| `AmountCents` | `long` | `> 0` para gasto confirmado; nunca negativo. **[HECHO]** |
| `NormalizedAmountCents` | `long` | USD; tasa fija versionada. **[DECISIÓN: BD-025]** |
| `Currency` | `string(3)` | ISO 4217; solo `COP` en este slice. **[DECISIÓN: BD-025]** |

## 5. Invariantes numeradas

Cada invariante indica la capa que la aplica.

| ID | Invariante | Capa que la aplica | Error |
|---|---|---|---|
| DINV-001 | `TransactionDraft.UserId` y `Transaction.UserId` provienen del token; nunca del texto ni del LLM. | Application (resuelve identidad) | `InvalidClaimException` / `forbidden` |
| DINV-002 | Un `TransactionDraft` en cualquier estado no modifica saldos ni aparece en consultas de `Transaction`. | Domain + Application (consultas) | N/A (propiedad estructural) |
| DINV-003 | Solo el propietario puede leer, corregir, confirmar o rechazar un draft. | Application (autorización) | `not_found` (recurso ajeno) **[DECISIÓN: BD-015]** |
| DINV-004 | El LLM no persiste, no autoriza y no consulta datos; su salida solo se usa tras validación de esquema. | Application + Architecture test | `ai_output_invalid` |
| DINV-005 | `Money.AmountCents > 0` y `Currency == "COP"` en un gasto confirmado; `NormalizedAmountCents` calculado. | Domain (`Money`, factoría `Transaction`) | `DomainException` |
| DINV-006 | `OccurredAt` se almacena y transmite en UTC (offset cero). | Domain (factoría) + Infrastructure (converter) | `DomainException` |
| DINV-007 | La confirmación de un draft crea como máximo un `Transaction` (unicidad por `SourceDraftId`). | Domain + Persistence (unique) | `idempotency_conflict` / N/A |
| DINV-008 | Confirmar dos veces el mismo draft con la misma `IdempotencyKey` devuelve el mismo resultado sin duplicar. | Application (idempotency records) | N/A |
| DINV-009 | Una `IdempotencyKey` repetida con contenido distinto se rechaza. | Application | `idempotency_conflict` |
| DINV-010 | Un draft en estado terminal (`Confirmed`, `RejectedByUser`, `RejectedByPolicy`, `Expired`, `Failed`) no admite nuevas transiciones. | Domain (guardas de estado) | `invalid_draft_state` |
| DINV-011 | Un draft expirado no puede confirmarse. | Domain (guarda) + Application | `draft_expired` |
| DINV-012 | Un `Transaction` confirmado es inmutable: no se edita ni se elimina físicamente; solo puede marcarse `IsReversed` mediante un mecanismo de reversión explícito (fase posterior). | Domain | `operation_not_supported` |
| DINV-013 | La detección de duplicados usa exclusivamente `SemanticHash` determinista; la señal del LLM no influye en el flujo. | Application (política) | N/A **[DECISIÓN: BD-008, BD-011]** |
| DINV-014 | Toda transición de estado del draft genera un `AuditEntry` append-only sin secretos ni texto completo. | Application | N/A **[DECISIÓN: BD-022]** |
| DINV-015 | El `PolicyOutcome` lo decide la política determinista, no el LLM. | Application | N/A **[DECISIÓN: BD-019]** |

## 6. Comandos

Los comandos operan sobre los agregados; la capa de Application los orquesta (resuelve identidad, idempotencia, invoca al adaptador de IA, persiste y despacha eventos).

| Comando | Agregado | Precondición de estado | Efecto principal | Invariantes | Evento |
|---|---|---|---|---|---|
| `InterpretExpenseText` | TransactionDraft | (nuevo) | Crea el draft en `Received` con `OriginalText` e `IdempotencyKey`. | DINV-001, DINV-008/009 | EVT-001 |
| `ApplyInterpretation` | TransactionDraft | `Received` | Registra `ClassificationResult` validado. | DINV-004 | EVT-002 |
| `EvaluatePolicy` | TransactionDraft | `Interpreted` | Registra `PolicyOutcome`; transita a aclaración, confirmación (normal/reforzada) o rechazo por política. | DINV-013, DINV-015 | EVT-003 / EVT-004 / EVT-007 (+ EVT-008 si duplicado) |
| `CorrectDraft` | TransactionDraft | `NeedsClarification` o `AwaitingConfirmation` | Actualiza monto/fecha/categoría/descripción y recalcula propuesta. | DINV-003, DINV-005/006 | EVT-010 |
| `ConfirmExpense` | TransactionDraft → Transaction | `AwaitingConfirmation` | Crea el `Transaction`, fija `SourceTransactionId`, transita a `Confirmed`. | DINV-005, DINV-006, DINV-007, DINV-011 | EVT-005 |
| `RejectByUser` | TransactionDraft | `NeedsClarification` o `AwaitingConfirmation` | Cierra el draft en `RejectedByUser`. | DINV-003, DINV-010 | EVT-006 |
| `ExpireDraft` | TransactionDraft | no terminal y `ExpiresAt < now` | Cierra el draft en `Expired`. | DINV-010, DINV-011 | EVT-011 |
| `MarkInterpretationFailed` | TransactionDraft | `Received` | Cierra el draft en `Failed` por error/timeout del proveedor. | DINV-010 | EVT-009 |

Notas:
- `InterpretExpenseText`, `ApplyInterpretation` y `EvaluatePolicy` se ejecutan en secuencia dentro de la operación de interpretación; se listan separados para dejar explícitas las transiciones y eventos. **[DECISIÓN: BD-018]**
- La reversión de un `Transaction` confirmado **no** es un comando de este slice (DINV-012, BD-013).

## 7. Eventos de dominio

| ID | Evento | Emitido por (comando/transición) | Propósito de negocio |
|---|---|---|---|
| EVT-001 | `TransactionDraftCreated` | `InterpretExpenseText` (→ Received) | Inicio del registro. |
| EVT-002 | `TransactionInterpreted` | `ApplyInterpretation` (→ Interpreted) | Extracción disponible; calidad de IA. |
| EVT-003 | `TransactionClarificationRequested` | `EvaluatePolicy` (→ NeedsClarification) | Falta un dato crítico. |
| EVT-004 | `TransactionAwaitingConfirmation` | `EvaluatePolicy` (→ AwaitingConfirmation) | Propuesta lista para decisión. |
| EVT-005 | `ExpenseConfirmed` | `ConfirmExpense` (→ Confirmed) | Gasto registrado en el ledger. |
| EVT-006 | `TransactionRejectedByUser` | `RejectByUser` (→ RejectedByUser) | El usuario descarta la propuesta. |
| EVT-007 | `TransactionInterpretationRejected` | `EvaluatePolicy` (→ RejectedByPolicy) | Rechazo determinista por política. **[DECISIÓN: BD-020]** |
| EVT-008 | `DuplicateTransactionDetected` | `EvaluatePolicy` (guarda de duplicado) | Posible duplicado determinista. **[DECISIÓN: BD-011]** |
| EVT-009 | `TransactionInterpretationFailed` | `MarkInterpretationFailed` (→ Failed) | Fallo/timeout del proveedor de IA. |
| EVT-010 | `TransactionDraftCorrected` | `CorrectDraft` | Propuesta recalculada. |
| EVT-011 | `TransactionDraftExpired` | `ExpireDraft` (→ Expired) | Draft vencido sin confirmar. |

Todos los eventos se escriben en el outbox dentro de la transacción de la operación y son idempotentes por `eventId` para los consumidores. **[DECISIÓN: BD-021]** *(el payload técnico se define en la sección de eventos/persistencia).*

## 8. Máquina de estados

Estados del `TransactionDraft`:

- **No terminales:** `Received`, `Interpreted`, `NeedsClarification`, `AwaitingConfirmation`.
- **Terminales:** `Confirmed`, `RejectedByUser`, `RejectedByPolicy`, `Expired`, `Failed`.

El estado `RejectedByPolicy` resuelve el hallazgo BLOQUEANTE REV-001 y la decisión BD-020: separa el rechazo determinista del sistema del rechazo del usuario (`RejectedByUser`). **[DECISIÓN: BD-020]** *(nombre sujeto a validación de arquitectura — OPEN-001).*

| ID | Origen | Destino | Evento disparador (comando) | Guardas | Efectos | Errores |
|---|---|---|---|---|---|---|
| DST-001 | (inicio) | Received | `InterpretExpenseText` | Auth válida; longitud 1–500; consentimiento activo; límites disponibles; idempotencia | Crear draft; auditar | `message_too_long`, `consent_required`, `interpretation_limit_reached`, `idempotency_conflict` |
| DST-002 | Received | Interpreted | `ApplyInterpretation` | Salida de IA válida contra esquema | Guardar `ClassificationResult`; auditar | `ai_output_invalid` |
| DST-003 | Received | Failed | `MarkInterpretationFailed` | Timeout/error no recuperable del proveedor | Cerrar draft; auditar | — |
| DST-004 | Interpreted | NeedsClarification | `EvaluatePolicy` | Falta monto o fecha imposible, o confianza en zona de aclaración | Registrar `PolicyOutcome`; auditar | — |
| DST-005 | Interpreted | AwaitingConfirmation | `EvaluatePolicy` | Confianza suficiente; moneda `COP`; monto ≤ máximo | Calcular `SemanticHash`; fijar propuesta y modo (normal/reforzado); auditar | — |
| DST-006 | Interpreted | RejectedByPolicy | `EvaluatePolicy` | Confianza < mínimo, o moneda no soportada, o monto fuera de rango | Registrar motivo; cerrar draft; auditar | — |
| DST-007 | NeedsClarification | AwaitingConfirmation | `CorrectDraft` | Corrección válida completa la propuesta | Recalcular propuesta y `SemanticHash`; auditar | `validation` |
| DST-008 | AwaitingConfirmation | AwaitingConfirmation | `CorrectDraft` | Corrección válida antes de confirmar | Recalcular propuesta; auditar | `validation` |
| DST-009 | AwaitingConfirmation | Confirmed | `ConfirmExpense` | Propiedad; no expirado; idempotente; límite disponible | Crear `Transaction`; fijar `SourceTransactionId`; auditar | `draft_expired`, `usage_limit_reached`, `not_found` |
| DST-010 | NeedsClarification / AwaitingConfirmation | RejectedByUser | `RejectByUser` | Propiedad | Cerrar draft; auditar | `not_found` |
| DST-011 | Received / Interpreted / NeedsClarification / AwaitingConfirmation | Expired | `ExpireDraft` | `ExpiresAt < now` | Cerrar draft; auditar | — |

Notas de guarda:
- La detección de duplicado en DST-005 puede además emitir EVT-008 y forzar el modo de confirmación reforzada; no cambia el estado destino. **[DECISIÓN: BD-011]**
- No existe transición de salida desde ningún estado terminal (DINV-010). Una corrección posterior a `Confirmed` no está permitida (DINV-012); se rechaza en la capa de aplicación con `operation_not_supported`. **[DECISIÓN: BD-013; corrige REV-016]**

## 9. Diagrama Mermaid

```mermaid
stateDiagram-v2
    [*] --> Received: InterpretExpenseText
    Received --> Interpreted: ApplyInterpretation [schema válido]
    Received --> Failed: MarkInterpretationFailed [timeout/error]
    Interpreted --> NeedsClarification: EvaluatePolicy [falta dato / confianza media]
    Interpreted --> AwaitingConfirmation: EvaluatePolicy [confianza ok + COP + monto ok]
    Interpreted --> RejectedByPolicy: EvaluatePolicy [confianza baja / moneda / monto fuera de rango]
    NeedsClarification --> AwaitingConfirmation: CorrectDraft [propuesta completa]
    AwaitingConfirmation --> AwaitingConfirmation: CorrectDraft [antes de confirmar]
    AwaitingConfirmation --> Confirmed: ConfirmExpense [propietario + no expirado + idempotente]
    NeedsClarification --> RejectedByUser: RejectByUser
    AwaitingConfirmation --> RejectedByUser: RejectByUser
    Received --> Expired: ExpireDraft [ttl]
    Interpreted --> Expired: ExpireDraft [ttl]
    NeedsClarification --> Expired: ExpireDraft [ttl]
    AwaitingConfirmation --> Expired: ExpireDraft [ttl]
    Confirmed --> [*]
    RejectedByUser --> [*]
    RejectedByPolicy --> [*]
    Expired --> [*]
    Failed --> [*]
```

## 10. Errores de dominio

Distinción por capa: los `DomainException` protegen invariantes del modelo (→ 400); los errores de negocio se devuelven como `Result/Error` desde Application (mapeados a HTTP en la capa de API, fuera de este archivo).

| Código | Tipo | Origen | Significado |
|---|---|---|---|
| `DomainException` (monto) | Invariante | `Money` / factoría `Transaction` | `AmountCents ≤ 0` o moneda inválida (DINV-005). |
| `DomainException` (UTC) | Invariante | factoría `Transaction`/`TransactionDate` | `OccurredAt` con offset distinto de cero (DINV-006). |
| `invalid_draft_state` | Negocio | guarda de estado | Transición no permitida desde el estado actual (DINV-010). |
| `draft_expired` | Negocio | guarda de confirmación | Draft vencido (DINV-011). |
| `ai_output_invalid` | Negocio | validación de esquema | Salida de IA no conforme (DINV-004). |
| `idempotency_conflict` | Negocio | idempotencia | Misma clave con contenido distinto (DINV-009). |
| `validation` | Negocio | corrección | Corrección con datos inválidos (DST-007/008). |
| `operation_not_supported` | Negocio | Transaction | Intento de editar/eliminar un gasto confirmado (DINV-012). |
| `not_found` | Negocio | autorización/ownership | Recurso inexistente o ajeno (DINV-003, BD-015). |

*Dependencia:* los códigos HTTP (401/403/404/409/422/429/503) y `consent_required`, `usage_limit_reached`, `interpretation_limit_reached`, `unsupported_currency`, `amount_out_of_range` se fijan en las secciones de API y política; aquí se listan por su efecto de dominio.

## 11. Reglas de concurrencia

- CC-001: ambos agregados usan **concurrencia optimista** vía `RowVersion`; una transición sobre una versión obsoleta falla y se reintenta a nivel de aplicación. **[DECISIÓN: BD-021]**
- CC-002: la confirmación (`ConfirmExpense`) se ejecuta en una única transacción de base de datos que incluye la creación del `Transaction`, la actualización del draft a `Confirmed`, el `AuditEntry` y los mensajes de outbox. **[DECISIÓN: BD-021]**
- CC-003: la unicidad de `Transaction.SourceDraftId` es la barrera final contra duplicados por confirmación concurrente; dos confirmaciones simultáneas del mismo draft resultan en un solo `Transaction` (la segunda observa el conflicto). **[DECISIÓN: BD-010, DINV-007]**
- CC-004: la creación/recuperación idempotente del draft se resuelve con el unique de `IdempotencyKey` por `(UserId, ruta)`; una segunda solicitud con la misma clave y contenido recupera el draft existente. **[DECISIÓN: BD-010]**
- CC-005: `ExpireDraft` es idempotente y seguro ante ejecución concurrente con `ConfirmExpense`: si el draft ya está `Confirmed`, la expiración no aplica (DINV-010); si expira primero, la confirmación falla con `draft_expired`. **[DECISIÓN: BD-009]**

## 12. Decisiones abiertas

- DOPEN-001 (REQUIERE VALIDACIÓN — BD-020 / OPEN-001): confirmar el nombre definitivo del estado `RejectedByPolicy` y del evento `TransactionInterpretationRejected`. Responsable: Arquitectura. Impacto: §8, §7, diagrama y sección de eventos del master-draft.
- DOPEN-002 (SUP-003): TTL de confirmación del draft (asumido 24h). Responsable: Producto.
- DOPEN-003 (SUP-002): si la `Category` es catálogo fijo en dominio o configuración administrable. Responsable: Producto/Arquitectura.
- DOPEN-004 (SUP-001): si `FinancialAccount` por defecto se modela como referencia fija o el slice permite seleccionarla. Responsable: Arquitectura.
- DOPEN-005 (BD-019): fórmula exacta de `SemanticHash` y umbrales/rangos de la política (se consumen aquí como guardas, se definen en la sección de política). Responsable: Producto/IA.

---

## Verificación de coherencia (comandos ↔ invariantes ↔ estados ↔ eventos)

| Comando | Estado origen → destino | Evento | Invariantes verificadas |
|---|---|---|---|
| `InterpretExpenseText` | (inicio) → Received | EVT-001 | DINV-001, DINV-008, DINV-009 |
| `ApplyInterpretation` | Received → Interpreted | EVT-002 | DINV-004 |
| `EvaluatePolicy` | Interpreted → NeedsClarification | EVT-003 | DINV-013, DINV-015 |
| `EvaluatePolicy` | Interpreted → AwaitingConfirmation | EVT-004 (+EVT-008) | DINV-013, DINV-015 |
| `EvaluatePolicy` | Interpreted → RejectedByPolicy | EVT-007 | DINV-015 |
| `CorrectDraft` | NeedsClarification/AwaitingConfirmation → AwaitingConfirmation | EVT-010 | DINV-003, DINV-005, DINV-006 |
| `ConfirmExpense` | AwaitingConfirmation → Confirmed | EVT-005 | DINV-005, DINV-006, DINV-007, DINV-008, DINV-011, DINV-014 |
| `RejectByUser` | NeedsClarification/AwaitingConfirmation → RejectedByUser | EVT-006 | DINV-003, DINV-010 |
| `ExpireDraft` | (no terminal) → Expired | EVT-011 | DINV-010, DINV-011 |
| `MarkInterpretationFailed` | Received → Failed | EVT-009 | DINV-010 |

**Comprobaciones explícitas:**

- Todo estado terminal (`Confirmed`, `RejectedByUser`, `RejectedByPolicy`, `Expired`, `Failed`) tiene exactamente un comando de entrada y ninguna transición de salida (DINV-010). ✔
- Todo evento (EVT-001…EVT-011) tiene un comando/transición emisor; no hay eventos huérfanos ni transiciones sin evento (corrige REV-004). ✔
- Ningún comando permite que el LLM decida identidad, persistencia o autorización (DINV-001, DINV-004, DINV-015). ✔
- Ningún borrador afecta saldos en ningún estado (DINV-002). ✔
- La corrección posterior a la confirmación no existe como transición; se bloquea por DINV-012 con `operation_not_supported` (corrige REV-016). ✔
- No hay eliminación física de `Transaction` confirmados; solo `IsReversed` por mecanismo futuro explícito (DINV-012). ✔
- `unsupported_currency` y montos fuera de rango conducen a `RejectedByPolicy` (no a `NeedsClarification`), corrigiendo REV-003. ✔

## Dependencias hacia otras secciones (no resueltas aquí)

- **Eventos/Persistencia:** incorporar EVT-007, EVT-010, EVT-011 al catálogo técnico y asignar emisor a EVT-008; definir payloads e idempotencia; columnas de consentimiento y contraparte como texto.
- **Política de confianza / Contrato IA:** fórmula de `SemanticHash`, umbrales y rangos de monto (gobernados por la política, no por el esquema).
- **API:** mapeo de errores de dominio a códigos HTTP y errores `consent_required`, `usage_limit_reached`, `interpretation_limit_reached`, `unsupported_currency`, `amount_out_of_range`.
- **Pruebas:** cobertura de las 11 transiciones, de los estados terminales y de las invariantes DINV-001…DINV-015.
