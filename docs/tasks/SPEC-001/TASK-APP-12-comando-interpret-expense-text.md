# TASK-APP-12 — Comando `InterpretExpenseText`

## 1. Objetivo
Orquestar interpret → apply → policy: crear/recuperar draft, validar consentimiento y límite, invocar IA, validar schema, aplicar política, persistir y encolar eventos + auditoría.

## 2. Contexto funcional mínimo
Es la operación principal del slice (`POST /interpret`). El `UserId` se toma del `CallerId` (token). Falla cerrada ante salida IA inválida. Timeout/breaker se gestionan en INF-14; aquí solo se consume el puerto. El handler llama `IUnitOfWork.SaveChangesAsync`.

## 3. Decisiones vinculantes aplicables
- **BD-006** (identidad del token), **BD-007** (validación IA falla cerrada), **BD-009** (no persistir sin confirmación), **BD-010** (idempotencia), **BD-017** (consentimiento), **BD-018** (adaptador IA), **BD-019** (política), **BD-024** (límite de interpretaciones).
- Transiciones DST-001/002/004/005/006.

## 4. Contratos aplicables
- Entrada: `{ text }` (1–500 chars), `CallerId` (token), `IdempotencyKey`.
- Salida: `Result<TransactionDraftDto>`.
- Secuencia (`03 §10/§11`, `04 §5.1/§7`): validar consentimiento → límite de interpretaciones → idempotencia → crear draft (`Received`) → IA (`ExtractExpenseAsync`) → validar schema (APP-06) → política (APP-07) → persistir draft + auditoría + outbox → mapear DTO.
- Eventos según camino: EVT-001 (creado), EVT-002 (interpretado), EVT-003 (aclaración), EVT-004 (await confirm) [+EVT-008 duplicado], EVT-007 (rechazo por política), EVT-009 (fallo).
- Códigos HTTP relevantes (mapeo API): 201/200; `consent_required` 403; `ai_output_invalid` 422; rechazos por política 422; `interpretation_limit_reached` 429; `ai_provider_timeout` 503.

## 5. Invariantes aplicables
- DINV-001: `UserId` solo del `CallerId`.
- DINV-004: falla cerrada ante salida IA inválida.
- DINV-002: el draft no afecta saldos.
- No persiste gasto en fallo de IA.

## 6. Errores aplicables
- `consent_required`, `interpretation_limit_reached`, `idempotency_conflict`, `ai_output_invalid`, `unsupported_currency`/`unsupported_intent`/`out_of_domain`/`amount_out_of_range`/`low_confidence`, `ai_provider_timeout`.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Commands/InterpretExpenseText/InterpretExpenseTextCommand.cs`
- `.../InterpretExpenseText/InterpretExpenseTextCommandHandler.cs`
- `.../InterpretExpenseText/InterpretExpenseTextCommandValidator.cs`
- `backend/tests/FinanceCore.UnitTests/Application/InterpretExpenseTextHandlerTests.cs`

## 8. Archivos prohibidos
- Acceso a HTTP/controllers; `DbContext` directo.
- Confirmar (APP-14); gestionar timeout/breaker más allá de mapear el resultado del puerto.

## 9. Dependencias
- TASK-APP-06, TASK-APP-07, TASK-APP-08, TASK-APP-11, TASK-DOM-07, TASK-DOM-10.

## 10. Implementación esperada
Handler MediatR que ejecuta la secuencia de la sección 4, escribe auditoría y outbox vía puertos, llama `SaveChangesAsync` y mapea a `TransactionDraftDto`.

## 11. Pruebas exactas
- Happy path → `AwaitingConfirmation`.
- Consentimiento ausente → `consent_required` (y no invoca proveedor).
- Schema inválido → `ai_output_invalid`.
- `unsupported_currency` → draft `RejectedByPolicy`.

## 12. Criterios de aceptación
- Cubre SCN-001/019/021/025 a nivel unit; no persiste en fallo de IA.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-1/5/6; `UserId` solo del `CallerId`; falla cerrada.
- No confirmar ni llamar HTTP.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-12).
- `02-domain-model-and-states.md` §6/§8; `03-ai-contracts.md` §10/§11; `04-api-and-events.md` §1/§5.1/§7/§11.
