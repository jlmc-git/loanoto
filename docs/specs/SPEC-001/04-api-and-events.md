# SPEC-001 — API y eventos: Registrar gasto por texto

**Ámbito de este archivo:** endpoints, autenticación/autorización, headers, idempotencia, requests/responses, códigos HTTP, errores de dominio, límites, eventos de dominio e integración, telemetría, OpenAPI 3.1, catálogo de eventos, esquemas de payload, versionamiento, compatibilidad, retry y deduplicación. **No** redefine el modelo de dominio (ver `02`), los contratos de IA (ver `03`) ni la persistencia física (solo se referencia).

**Fuentes vinculantes:** `decisions.md` (BD-001…BD-025), `01-scope-and-domain.md`, `02-domain-model-and-states.md`, `03-ai-contracts.md`. Ante conflicto con `00-master-draft.md`, prevalecen las anteriores.

**Marcado de origen:** **[HECHO]**, **[DECISIÓN: BD-xxx]**, **[SUPUESTO]**.

---

## 1. Endpoints mínimos

API versionada bajo `/api/v1`. Todos los endpoints operan solo sobre recursos del `User` autenticado. **[DECISIÓN: BD-005, BD-015]**

| Método | Ruta | Propósito | Comando/consulta (dominio) |
|---|---|---|---|
| POST | `/api/v1/transaction-drafts/interpret` | Interpretar texto y crear draft | `InterpretExpenseText` → `ApplyInterpretation` → `EvaluatePolicy` |
| GET | `/api/v1/transaction-drafts/{draftId}` | Consultar draft propio | consulta |
| PATCH | `/api/v1/transaction-drafts/{draftId}` | Corregir draft antes de confirmar | `CorrectDraft` |
| POST | `/api/v1/transaction-drafts/{draftId}/confirm` | Confirmar gasto | `ConfirmExpense` |
| POST | `/api/v1/transaction-drafts/{draftId}/reject` | Rechazar draft (usuario) | `RejectByUser` |
| GET | `/api/v1/transactions` | Consultar gastos por periodo | consulta paginada |
| GET | `/api/v1/transactions/{transactionId}` | Consultar gasto propio | consulta |

Notas:
- No existe endpoint que exponga la salida cruda del LLM ni que persista a partir de ella; `interpret` siempre pasa por validación de esquema y política determinista (§ verificaciones). **[DECISIÓN: BD-007]**
- La expiración de drafts (`ExpireDraft`) no es un endpoint público: es un proceso interno por TTL. **[SUPUESTO SUP-003]**
- No hay endpoint de edición/eliminación de `Transaction` confirmados (reversión es fase posterior). **[DECISIÓN: BD-013]**

## 2. Autenticación y autorización

- AUTH-001: autenticación por JWT/OIDC (`Authorization: Bearer <token>`); `MapInboundClaims = false`, `sub` = GUID del `User`. **[DECISIÓN: BD-005]**
- AUTH-002: el `UserId` efectivo se obtiene **siempre** del claim `sub`; ningún identificador de la URL o del body lo reemplaza. **[DECISIÓN: BD-006]** *(verificación obligatoria V-1)*
- AUTH-003: autorización por ownership en la capa de aplicación (Handler): toda lectura/escritura filtra por `UserId` del token. **[DECISIÓN: BD-015]**
- AUTH-004: un recurso inexistente y uno ajeno devuelven **la misma** respuesta `404` (no se revela existencia). `403` se reserva para acciones prohibidas sobre recursos propios. **[DECISIÓN: BD-015; corrige REV-005]** *(verificación obligatoria V-3)*
- AUTH-005: falta o invalidez de token → `401`; claim `sub` ausente/malformado → `401` (`InvalidClaimException`). **[DECISIÓN: BD-005, BD-006]**

## 3. Headers

| Header | Dirección | Obligatorio | Uso |
|---|---|---|---|
| `Authorization: Bearer` | request | Sí (todos) | Autenticación. **[DECISIÓN: BD-005]** |
| `Idempotency-Key` | request | Sí en escrituras (POST/PATCH) | Deduplicación de writes (16–128 chars). **[DECISIÓN: BD-010]** |
| `X-Correlation-Id` | request | No | Correlación de trazas; se genera si falta. **[DECISIÓN: BD-022]** |
| `Content-Type: application/json` | request | Sí en body | — |
| `Content-Type: application/problem+json` | response de error | — | RFC 7807. **[HECHO]** |
| `Location` | response 201 | Sí en 201 de recursos | URL del recurso creado. |

## 4. Idempotency key

- IDEM-001: `Idempotency-Key` es obligatoria en `interpret`, `confirm`, `reject` y `PATCH`. **[DECISIÓN: BD-010]**
- IDEM-002: la tabla `idempotency_records` por `(user_id, route, key)` es la fuente de verdad del replay HTTP; almacena el hash del request y la respuesta previa. **[DECISIÓN: BD-010]**
- IDEM-003: misma key + mismo contenido → se devuelve la respuesta previa (200 en replay) sin repetir efectos. **[DECISIÓN: BD-010]** *(verificación obligatoria V-2)*
- IDEM-004: misma key + contenido distinto → `409 idempotency_conflict`. **[DECISIÓN: BD-010, DINV-009]**
- IDEM-005: la unicidad de `Transaction.SourceDraftId` es la barrera final: aunque el record de idempotencia expire, confirmar dos veces el mismo draft nunca crea un segundo `Transaction`. **[DECISIÓN: BD-010, DINV-007]** *(verificación obligatoria V-2)*
- IDEM-006: retención de records = 24h; expirado el record, se requiere nueva key. **[SUPUESTO]**

## 5. Requests

### 5.1 POST `/interpret`

```json
{ "text": "me gasté 25 lucas en mercado" }
```
Reglas: `text` 1–500 chars, sin propiedades adicionales. **[DECISIÓN: BD-001]**

### 5.2 PATCH `/{draftId}`

```json
{
  "amount": { "value": 3000000, "currency": "COP" },
  "categoryCode": "FOOD_GROCERIES",
  "transactionDate": "2026-07-20",
  "description": "Mercado quincenal"
}
```
Reglas: todos los campos opcionales pero al menos uno presente; `additionalProperties: false` (defensa Mass Assignment; nunca acepta `userId`, `status`, `id`). **[DECISIÓN: BD-012; corrige TH-011]**

### 5.3 POST `/{draftId}/confirm`

```json
{ "confirmationMode": "normal" }
```
`confirmationMode ∈ {normal, reinforced}`. Si la política marcó confirmación reforzada, `normal` se rechaza con `422 reinforced_confirmation_required`. **[DECISIÓN: BD-019]**

### 5.4 POST `/{draftId}/reject`

```json
{ "reason": "user_rejected" }
```

### 5.5 GET `/transactions`

Query: `from` (date, obligatorio), `to` (date, obligatorio), `page` (≥1, default 1), `pageSize` (1–100, default 20). `pageSize > 100` → `422`. **[DECISIÓN: BD-015; HECHO paginación .cursorrules]**

## 6. Responses

### 6.1 `TransactionDraftDto`

```json
{
  "draftId": "0f8b...uuid",
  "status": "AwaitingConfirmation",
  "requiredAction": "confirm",
  "confirmationMode": "normal",
  "proposal": {
    "amount": { "value": 2500000, "normalizedValue": 650, "currency": "COP" },
    "type": "Expense",
    "occurredAt": "2026-07-20T05:00:00+00:00",
    "categoryCode": "FOOD_GROCERIES",
    "description": "Mercado",
    "confidence": 0.92
  },
  "message": "Registraría $25.000 en mercado para hoy. ¿Está bien?",
  "reasonCode": "await_confirmation",
  "expiresAt": "2026-07-21T05:00:00+00:00"
}
```

- `status ∈ {Received, Interpreted, NeedsClarification, AwaitingConfirmation, Confirmed, RejectedByUser, RejectedByPolicy, Expired, Failed}` (coherente con `02` §8). **[DECISIÓN: BD-020]**
- `requiredAction ∈ {confirm, clarify, reject, none}`.
- En `NeedsClarification`/`RejectedByPolicy`, `reasonCode` trae el motivo de la política (§ `03` tabla de decisión). **[DECISIÓN: BD-019]**
- `amount.value` está en centavos; la conversión a moneda solo ocurre en la capa de presentación (nunca `/100` en el contrato). **[HECHO]**

### 6.2 `TransactionDto`

```json
{
  "id": "9a1c...uuid",
  "amount": { "value": 2500000, "normalizedValue": 650, "currency": "COP" },
  "type": "Expense",
  "occurredAt": "2026-07-20T05:00:00+00:00",
  "categoryCode": "FOOD_GROCERIES",
  "merchantOrCounterparty": null,
  "description": "Mercado"
}
```

### 6.3 Paginado `/transactions`

```json
{ "data": [ /* TransactionDto */ ], "meta": { "page": 1, "pageSize": 20, "totalItems": 42, "totalPages": 3 } }
```
**[HECHO]** (contrato de paginación .cursorrules; corrige REV-015 tipando `meta`).

## 7. Códigos HTTP por endpoint

| Endpoint | Éxito | Errores |
|---|---|---|
| POST `/interpret` | `201` (draft creado) / `200` (replay idempotente) | 401, 403 (`consent_required`), 409, 422, 429, 503 |
| GET `/{draftId}` | `200` | 401, 404 |
| PATCH `/{draftId}` | `200` | 401, 404, 409, 422 |
| POST `/{draftId}/confirm` | `201` (transaction) / `200` (replay) | 401, 404, 409, 422, 429 |
| POST `/{draftId}/reject` | `200` | 401, 404, 409 |
| GET `/transactions` | `200` | 401, 422 |
| GET `/transactions/{id}` | `200` | 401, 404 |

Notas:
- Recurso ajeno o inexistente siempre `404` (AUTH-004). **[corrige REV-005]**
- `consent_required` se mapea a `403` (acción no permitida sin consentimiento) con `type` específico. **[DECISIÓN: BD-017]** **[SUPUESTO: 403 vs 422 — validar con producto/legal]**

## 8. Errores de dominio (RFC 7807)

Todos los errores usan `application/problem+json` con `type`, `title`, `status`, `detail`, `instance`, `traceId`. **[HECHO]**

| Código (`title`) | HTTP | Origen (dominio/estado) | Notas |
|---|---|---|---|
| `unauthenticated` | 401 | AUTH-005 | Token ausente/ inválido. |
| `consent_required` | 403 | PRE-002 / BD-017 | Sin consentimiento IA activo. |
| `not_found` | 404 | AUTH-004, DINV-003 | Recurso inexistente o ajeno (indistinguible). |
| `ai_output_invalid` | 422 | DINV-004 / `03` §10 | Salida IA no conforme. |
| `unsupported_currency` | 422 | política (`03` §12 caso 5) → RejectedByPolicy | No es aclaración. **[corrige REV-003]** |
| `unsupported_intent` | 422 | política (caso 3) → RejectedByPolicy | Ingreso/transfer/query. |
| `out_of_domain` | 422 | política (caso 2) → RejectedByPolicy | Incluye prompt injection. |
| `amount_out_of_range` | 422 | política (caso 7) → RejectedByPolicy | > COP 100M. **[corrige REV-002]** |
| `low_confidence` | 422 | política (caso 8) → RejectedByPolicy | overall < 0.50. |
| `reinforced_confirmation_required` | 422 | confirm con modo `normal` | La política exigía reforzada. |
| `validation` | 422 | PATCH inválido (DST-007/008) | Corrección inválida. |
| `invalid_draft_state` | 409 | DINV-010 | Transición no válida desde estado actual. |
| `draft_expired` | 409 | DINV-011 | Draft vencido. |
| `idempotency_conflict` | 409 | DINV-009 | Key repetida, contenido distinto. |
| `operation_not_supported` | 409 | DINV-012 | Editar/eliminar transaction confirmado. |
| `usage_limit_reached` | 429 | BD-024 (confirmaciones) | Límite freemium. |
| `interpretation_limit_reached` | 429 | BD-024 (interpretaciones) | Techo de interpretaciones. |
| `ai_provider_timeout` | 503 | `03` §16 (FB-001) | Draft queda `Failed`; incluye `draftId` en extensión. **[corrige REV-021]** |

## 9. Ejemplos

### 9.1 Interpret exitoso (201)

Request: `POST /interpret` + `Idempotency-Key: 7f3a...`, body `{"text":"me gasté 25 lucas en mercado"}`
Response `201` + `Location: /api/v1/transaction-drafts/0f8b...`: `TransactionDraftDto` (§6.1, `status=AwaitingConfirmation`).

### 9.2 Confirmación idempotente (200 replay)

Primera: `POST /{id}/confirm` + `Idempotency-Key: K1` → `201 TransactionDto`.
Repetición con `K1` y mismo body → `200` con **el mismo** `TransactionDto` (sin segundo transaction). **[verificación V-2]**

### 9.3 Recurso ajeno (404)

`GET /transaction-drafts/{idDeOtroUser}` con token de User A → `404 not_found` (idéntico a inexistente). **[verificación V-3]**

### 9.4 Rechazo por política (422)

`POST /interpret` con "gasté 20 dólares de netflix" → `422` `unsupported_currency`; el draft queda `RejectedByPolicy`; se emite `TransactionInterpretationRejected`. **[verificación V-4]**

### 9.5 Timeout de IA (503)

`POST /interpret` sin respuesta del proveedor en 8s → `503 ai_provider_timeout` con `draftId` en extensión; draft `Failed`; evento `TransactionInterpretationFailed`.

## 10. Límites

- LIM-001: `text` ≤ 500 chars; excedido → `422`. **[DECISIÓN: BD-024]**
- LIM-002: `pageSize` ≤ 100; excedido → `422`. **[HECHO]**
- LIM-003: interpretaciones por User acotadas (p. ej. 30/día) + rate limit por User e IP → `429 interpretation_limit_reached`. **[DECISIÓN: BD-024]** **[SUPUESTO valores]**
- LIM-004: confirmaciones por User (p. ej. 60/mes) → `429 usage_limit_reached`. **[DECISIÓN: BD-024]** **[SUPUESTO valores]**
- LIM-005: el límite de confirmaciones se incrementa al confirmar (no al crear draft); el de interpretaciones se cuenta al llamar `interpret`. **[DECISIÓN: BD-024]**

## 11. Eventos emitidos por endpoint

| Endpoint / transición | Eventos |
|---|---|
| POST `/interpret` → Received | `TransactionDraftCreated` (EVT-001) |
| … → Interpreted | `TransactionInterpreted` (EVT-002) |
| … → NeedsClarification | `TransactionClarificationRequested` (EVT-003) |
| … → AwaitingConfirmation | `TransactionAwaitingConfirmation` (EVT-004) [+ `DuplicateTransactionDetected` (EVT-008) si aplica] |
| … → RejectedByPolicy | `TransactionInterpretationRejected` (EVT-007) |
| … → Failed | `TransactionInterpretationFailed` (EVT-009) |
| PATCH `/{draftId}` | `TransactionDraftCorrected` (EVT-010) |
| POST `/{draftId}/confirm` | `ExpenseConfirmed` (EVT-005) |
| POST `/{draftId}/reject` | `TransactionRejectedByUser` (EVT-006) |
| interno TTL | `TransactionDraftExpired` (EVT-011) |

Todos vía outbox en la misma transacción del cambio de estado (BD-021). Coherentes 1:1 con la máquina de estados de `02` §8. *(verificación obligatoria V-4)*

## 12. Telemetría

- Spans mínimos: `api.request`, `auth.resolve_user`, `consent.check`, `usage.check`, `draft.create_or_replay`, `ai.extract`, `ai.schema_validate`, `policy.evaluate`, `draft.persist`, `draft.confirm`, `transaction.persist`, `outbox.enqueue`, `query.transaction`. **[DECISIÓN: BD-022]**
- Métricas por endpoint: `*.duration`, `*.count`, `errors_total{code}`; más las de IA/costo definidas en `03` §22.
- Propagación de `X-Correlation-Id` → `traceId`; logs sin token ni texto completo (DINV-014, BD-016).

## 13. OpenAPI 3.1

```yaml
openapi: 3.1.0
info:
  title: Mi Plata Finance Core API
  version: 0.1.0
servers:
  - url: http://localhost:5000
paths:
  /api/v1/transaction-drafts/interpret:
    post:
      operationId: interpretTransactionDraft
      security: [{ bearerAuth: [] }]
      parameters:
        - $ref: '#/components/parameters/IdempotencyKey'
        - $ref: '#/components/parameters/CorrelationId'
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/InterpretDraftRequest' } } }
      responses:
        '201': { description: Draft creado, headers: { Location: { schema: { type: string } } }, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDraftDto' } } } }
        '200': { description: Replay idempotente, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDraftDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '403': { $ref: '#/components/responses/Problem' }
        '409': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
        '429': { $ref: '#/components/responses/Problem' }
        '503': { $ref: '#/components/responses/Problem' }
  /api/v1/transaction-drafts/{draftId}:
    get:
      operationId: getTransactionDraft
      security: [{ bearerAuth: [] }]
      parameters: [{ $ref: '#/components/parameters/DraftId' }]
      responses:
        '200': { description: OK, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDraftDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '404': { $ref: '#/components/responses/Problem' }
    patch:
      operationId: correctTransactionDraft
      security: [{ bearerAuth: [] }]
      parameters:
        - $ref: '#/components/parameters/DraftId'
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/CorrectDraftRequest' } } }
      responses:
        '200': { description: OK, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDraftDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '404': { $ref: '#/components/responses/Problem' }
        '409': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
  /api/v1/transaction-drafts/{draftId}/confirm:
    post:
      operationId: confirmTransactionDraft
      security: [{ bearerAuth: [] }]
      parameters:
        - $ref: '#/components/parameters/DraftId'
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/ConfirmDraftRequest' } } }
      responses:
        '201': { description: Transaction creado, headers: { Location: { schema: { type: string } } }, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDto' } } } }
        '200': { description: Replay idempotente, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '404': { $ref: '#/components/responses/Problem' }
        '409': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
        '429': { $ref: '#/components/responses/Problem' }
  /api/v1/transaction-drafts/{draftId}/reject:
    post:
      operationId: rejectTransactionDraft
      security: [{ bearerAuth: [] }]
      parameters:
        - $ref: '#/components/parameters/DraftId'
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/RejectDraftRequest' } } }
      responses:
        '200': { description: OK, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDraftDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '404': { $ref: '#/components/responses/Problem' }
        '409': { $ref: '#/components/responses/Problem' }
  /api/v1/transactions:
    get:
      operationId: getTransactions
      security: [{ bearerAuth: [] }]
      parameters:
        - { name: from, in: query, required: true, schema: { type: string, format: date } }
        - { name: to, in: query, required: true, schema: { type: string, format: date } }
        - { name: page, in: query, required: false, schema: { type: integer, minimum: 1, default: 1 } }
        - { name: pageSize, in: query, required: false, schema: { type: integer, minimum: 1, maximum: 100, default: 20 } }
      responses:
        '200': { description: OK, content: { application/json: { schema: { $ref: '#/components/schemas/PagedTransactions' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
  /api/v1/transactions/{transactionId}:
    get:
      operationId: getTransactionById
      security: [{ bearerAuth: [] }]
      parameters: [{ name: transactionId, in: path, required: true, schema: { type: string, format: uuid } }]
      responses:
        '200': { description: OK, content: { application/json: { schema: { $ref: '#/components/schemas/TransactionDto' } } } }
        '401': { $ref: '#/components/responses/Problem' }
        '404': { $ref: '#/components/responses/Problem' }
components:
  securitySchemes:
    bearerAuth: { type: http, scheme: bearer, bearerFormat: JWT }
  parameters:
    DraftId: { name: draftId, in: path, required: true, schema: { type: string, format: uuid } }
    IdempotencyKey: { name: Idempotency-Key, in: header, required: true, schema: { type: string, minLength: 16, maxLength: 128 } }
    CorrelationId: { name: X-Correlation-Id, in: header, required: false, schema: { type: string, maxLength: 128 } }
  responses:
    Problem:
      description: RFC 7807 problem
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/ProblemDetails' }
  schemas:
    InterpretDraftRequest:
      type: object
      additionalProperties: false
      required: [text]
      properties:
        text: { type: string, minLength: 1, maxLength: 500 }
    CorrectDraftRequest:
      type: object
      additionalProperties: false
      minProperties: 1
      properties:
        amount: { $ref: '#/components/schemas/MoneyInput' }
        categoryCode: { type: string }
        transactionDate: { type: string, format: date }
        description: { type: string, maxLength: 160 }
    ConfirmDraftRequest:
      type: object
      additionalProperties: false
      required: [confirmationMode]
      properties:
        confirmationMode: { enum: [normal, reinforced] }
    RejectDraftRequest:
      type: object
      additionalProperties: false
      required: [reason]
      properties:
        reason: { type: string, maxLength: 120 }
    MoneyInput:
      type: object
      additionalProperties: false
      required: [value, currency]
      properties:
        value: { type: integer, format: int64, minimum: 1 }
        currency: { type: string, minLength: 3, maxLength: 3 }
    MoneyDto:
      type: object
      required: [value, normalizedValue, currency]
      properties:
        value: { type: integer, format: int64, minimum: 1 }
        normalizedValue: { type: integer, format: int64, minimum: 0 }
        currency: { type: string, minLength: 3, maxLength: 3 }
    TransactionProposalDto:
      type: object
      properties:
        amount: { $ref: '#/components/schemas/MoneyDto' }
        type: { enum: [Expense] }
        occurredAt: { type: string, format: date-time }
        categoryCode: { type: string }
        description: { type: string }
        confidence: { type: number, minimum: 0, maximum: 1 }
    TransactionDraftDto:
      type: object
      required: [draftId, status, requiredAction, expiresAt]
      properties:
        draftId: { type: string, format: uuid }
        status: { enum: [Received, Interpreted, NeedsClarification, AwaitingConfirmation, Confirmed, RejectedByUser, RejectedByPolicy, Expired, Failed] }
        requiredAction: { enum: [confirm, clarify, reject, none] }
        confirmationMode: { enum: [normal, reinforced] }
        proposal: { $ref: '#/components/schemas/TransactionProposalDto' }
        message: { type: string }
        reasonCode: { type: string }
        expiresAt: { type: string, format: date-time }
    TransactionDto:
      type: object
      required: [id, amount, type, occurredAt, categoryCode]
      properties:
        id: { type: string, format: uuid }
        amount: { $ref: '#/components/schemas/MoneyDto' }
        type: { enum: [Expense] }
        occurredAt: { type: string, format: date-time }
        categoryCode: { type: string }
        merchantOrCounterparty: { type: string }
        description: { type: string }
    PaginationMeta:
      type: object
      required: [page, pageSize, totalItems, totalPages]
      properties:
        page: { type: integer }
        pageSize: { type: integer }
        totalItems: { type: integer }
        totalPages: { type: integer }
    PagedTransactions:
      type: object
      required: [data, meta]
      properties:
        data: { type: array, items: { $ref: '#/components/schemas/TransactionDto' } }
        meta: { $ref: '#/components/schemas/PaginationMeta' }
    ProblemDetails:
      type: object
      properties:
        type: { type: string }
        title: { type: string }
        status: { type: integer }
        detail: { type: string }
        instance: { type: string }
        traceId: { type: string }
        draftId: { type: string, format: uuid }
```

## 14. Catálogo de eventos

Cierra 1:1 con la máquina de estados de `02` §8 (corrige REV-004). Todos versión `1`, productor `Application`, entregados por outbox, partición `userId`, consumidores idempotentes por `eventId`. **[DECISIÓN: BD-021]**

| ID | Evento | Transición | Consumidores | Sensible |
|---|---|---|---|---|
| EVT-001 | `TransactionDraftCreated` | →Received | Audit, Analytics | UserId |
| EVT-002 | `TransactionInterpreted` | Received→Interpreted | Analytics, QA IA | Bajo |
| EVT-003 | `TransactionClarificationRequested` | →NeedsClarification | Conversation (futuro) | Bajo |
| EVT-004 | `TransactionAwaitingConfirmation` | →AwaitingConfirmation | Conversation | Sí |
| EVT-005 | `ExpenseConfirmed` | →Confirmed | Ledger projections, Analytics | Sí |
| EVT-006 | `TransactionRejectedByUser` | →RejectedByUser | Analytics | Bajo |
| EVT-007 | `TransactionInterpretationRejected` | →RejectedByPolicy | Analytics, Risk | Bajo |
| EVT-008 | `DuplicateTransactionDetected` | guard en →AwaitingConfirmation | Risk, Analytics | Sí |
| EVT-009 | `TransactionInterpretationFailed` | →Failed | Ops, Analytics | Bajo |
| EVT-010 | `TransactionDraftCorrected` | corrección | Analytics | Sí |
| EVT-011 | `TransactionDraftExpired` | →Expired | Analytics | Bajo |

## 15. Esquemas de payload (eventos)

Envelope común + payload específico. El envelope nunca incluye token ni texto completo. **[DECISIÓN: BD-016, BD-022]**

```json
{
  "eventId": "uuid",
  "eventName": "ExpenseConfirmed",
  "eventVersion": 1,
  "occurredAt": "2026-07-20T05:00:00+00:00",
  "partitionKey": "<userId>",
  "correlationId": "uuid",
  "payload": { }
}
```

Ejemplos de `payload`:

```json
// EVT-005 ExpenseConfirmed
{ "transactionId": "uuid", "draftId": "uuid", "userId": "uuid", "amountCents": 2500000, "currency": "COP", "categoryCode": "FOOD_GROCERIES", "occurredAt": "2026-07-20T05:00:00+00:00" }
```
```json
// EVT-007 TransactionInterpretationRejected
{ "draftId": "uuid", "userId": "uuid", "reasonCode": "unsupported_currency" }
```
```json
// EVT-002 TransactionInterpreted (incluye userId por partición)
{ "draftId": "uuid", "userId": "uuid", "intent": "register_expense", "overallConfidence": 0.92, "missingFields": [] }
```
```json
// EVT-009 TransactionInterpretationFailed
{ "draftId": "uuid", "userId": "uuid", "errorCode": "ai_provider_timeout", "durationMs": 8000 }
```

Regla: los payloads llevan `amountCents` (nunca importes decimales) y `userId` cuando la partición es por usuario (corrige REV-021). **[HECHO]**

## 16. Versionamiento

- VER-001: la API se versiona por ruta (`/api/v1`). Cambios incompatibles → `/api/v2`; nunca se rompe `v1` en silencio. **[HECHO]** (.cursorrules)
- VER-002: los eventos se versionan por `eventVersion`; un cambio incompatible incrementa la versión y mantiene consumidores previos hasta su migración. **[SUPUESTO]**
- VER-003: el contrato de extracción de IA se versiona aparte por `schemaVersion` (`03` §8) y no forma parte de la API pública.
- VER-004: el `swagger.json` publicado por el backend es el contrato para el cliente (orval); el diff se valida en CI. **[HECHO]** (.cursorrules)

## 17. Compatibilidad entre contratos

Verificación cruzada de que los cuatro contratos concuerdan:

| Elemento | API (este doc) | Dominio (`02`) | IA (`03`) | Coherente |
|---|---|---|---|---|
| Estados de `status` | 9 estados §6.1/OpenAPI | 9 estados §8 | — | ✔ |
| `RejectedByPolicy` + EVT-007 | §6/§14 | §8/§7 | tabla §12 | ✔ |
| `unsupported_currency` → 422/RejectedByPolicy | §8 | DST-006 | caso 5 | ✔ (corrige REV-003) |
| `amount_out_of_range` gobernado por política | §8 | — | caso 7 | ✔ (corrige REV-002) |
| Sin `possibleDuplicateHint` | no aparece | DINV-013 | eliminado §6 | ✔ (corrige REV-012) |
| `merchantOrCounterparty` como texto | `TransactionDto` §6.2 | BD-023 | §6 | ✔ (corrige REV-006) |
| Idempotencia por records + unique draft | §4 | DINV-007/008 | RT-004 | ✔ |
| Paginación tipada (`meta`) | §6.3/OpenAPI | — | — | ✔ (corrige REV-015) |

## 18. Retry y deduplicación

- RD-001: los clientes deben reintentar writes con **la misma** `Idempotency-Key`; el servidor devuelve el resultado previo sin duplicar (IDEM-003). **[DECISIÓN: BD-010]**
- RD-002: `interpret` reintentado con la misma key recupera el mismo draft (no crea otro). **[DECISIÓN: BD-010]**
- RD-003: `confirm` reintentado nunca crea un segundo `Transaction` (unique `SourceDraftId`, IDEM-005). **[DECISIÓN: BD-010, DINV-007]** *(verificación V-2)*
- RD-004: deduplicación semántica de gastos por `SemanticHash` → confirmación reforzada, independiente de la idempotencia de transporte. **[DECISIÓN: BD-011]**
- RD-005: los reintentos hacia el proveedor de IA se rigen por `03` §15 (máx. 1, no en malformado) y no son visibles al cliente.
- RD-006: consumidores de eventos deduplican por `eventId` (entrega at-least-once del outbox). **[DECISIÓN: BD-021]**

---

## Verificaciones obligatorias

- **V-1 — El id de la URL nunca reemplaza al usuario autenticado:** el `UserId` sale del claim `sub` (AUTH-002); `{draftId}`/`{transactionId}` solo seleccionan recurso y siempre se filtran por `UserId` del token (AUTH-003). Ningún request acepta `userId` en body (`additionalProperties:false`). ✔
- **V-2 — Una confirmación repetida no genera una segunda transacción:** idempotencia por `idempotency_records` (IDEM-003) y barrera final por unique `Transaction.SourceDraftId` (IDEM-005, RD-003, DINV-007). Reintento → `200` con el mismo `TransactionDto`. ✔
- **V-3 — Los errores de autorización no filtran existencia de recursos ajenos:** recurso ajeno e inexistente devuelven ambos `404 not_found` (AUTH-004; corrige REV-005); `403` solo para acciones sobre recursos propios. ✔
- **V-4 — Los eventos son coherentes con la máquina de estados:** el catálogo §14 mapea 1:1 con las transiciones de `02` §8; no hay eventos huérfanos ni transiciones sin evento (corrige REV-004). ✔
- **V-5 — Ninguna API permite persistencia directa desde la salida cruda del LLM:** `interpret` pasa siempre por validación de esquema (`03` §10) y política determinista (`03` §11) antes de crear el draft; no existe endpoint que reciba/persista la salida cruda del proveedor; la confirmación es un acto separado del propietario. ✔

## Dependencias hacia otras secciones (no resueltas aquí)

- **Persistencia:** tablas `idempotency_records`, `outbox_messages`, columnas de consentimiento en `users`, unique `source_draft_id`, retención.
- **Seguridad:** rate limiting efectivo (LIM-003), enmascaramiento de logs, pruebas TH.
- **Pruebas:** casos de contrato (OpenAPI), idempotencia (V-2), autorización/enumeración (V-3), coherencia de eventos (V-4) y no-persistencia-cruda (V-5).
- **Observabilidad:** definición formal de métricas y alertas referenciadas en §12.
