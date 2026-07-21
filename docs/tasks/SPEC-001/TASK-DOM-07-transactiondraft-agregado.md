# TASK-DOM-07 — Agregado `TransactionDraft`

## 1. Objetivo
Implementar la raíz de agregado `TransactionDraft` con factoría, propiedades de setters privados, ctor privado (EF) y los métodos de transición con guardas de estado.

## 2. Contexto funcional mínimo
`TransactionDraft` gobierna el ciclo de interpretación → aclaración → corrección → confirmación → rechazo sin tocar el ledger. Es el foco del slice. Cada método de transición valida el estado origen y lanza `DomainException`/marca fallo de estado según guardas. Los estados terminales no admiten salida.

## 3. Decisiones vinculantes aplicables
- **BD-009:** ningún draft afecta el ledger; solo la confirmación crea un `Transaction`.
- **BD-012:** corrección vía PATCH solo en `AwaitingConfirmation`/`NeedsClarification`.
- **BD-020:** `RejectedByPolicy` es estado terminal propio (nombre provisional; no re-decidir).

## 4. Contratos aplicables
Atributos (`02 §4.1`): `Id`, `UserId`, `OriginalText`, `Status (DraftStatus)`, `Classification (ClassificationResult?)`, `Proposal (Money? + Category? + TransactionDate? + Description?)`, `PolicyOutcome?`, `SemanticHash?`, `IdempotencyKey`, `ExpiresAt`, `RejectionReason?`, `SourceTransactionId?`, `RowVersion`, `CreatedAt`/`UpdatedAt`.

Máquina de estados (`02 §8`, DST-001..011):
- `Create(...)` → `Received`.
- `ApplyInterpretation` (`Received`→`Interpreted`).
- `EvaluatePolicyResult` (`Interpreted`→`NeedsClarification`/`AwaitingConfirmation`/`RejectedByPolicy`).
- `Correct` (`NeedsClarification`/`AwaitingConfirmation`→`AwaitingConfirmation`).
- `Confirm` (`AwaitingConfirmation`→`Confirmed`, fija `SourceTransactionId`).
- `RejectByUser` (`NeedsClarification`/`AwaitingConfirmation`→`RejectedByUser`).
- `Expire` (no terminal con `ExpiresAt<now`→`Expired`).
- `MarkFailed` (`Received`→`Failed`).

## 5. Invariantes aplicables
- DINV-010: un estado terminal (`Confirmed`, `RejectedByUser`, `RejectedByPolicy`, `Expired`, `Failed`) no admite nuevas transiciones.
- DINV-011: un draft expirado no puede confirmarse.
- Setters privados; ctor privado requerido por EF.

## 6. Errores aplicables
- `DomainException`/estado inválido en transiciones no permitidas (mapeado luego como `invalid_draft_state` 409, `draft_expired` 409 por Application/API).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/TransactionDrafts/TransactionDraft.cs`
- (si excede 40 líneas por método o 300 por archivo) `backend/src/FinanceCore.Domain/TransactionDrafts/TransactionDraft.Transitions.cs` (partial).
- `backend/tests/FinanceCore.UnitTests/Domain/TransactionDraftTests.cs`

## 8. Archivos prohibidos
- EF config (INF-04); repositorio (DOM-11/INF-08).
- Publicar eventos a un bus (el outbox lo hace app/infra).

## 9. Dependencias
- TASK-DOM-04, TASK-DOM-05, TASK-DOM-06.

## 10. Implementación esperada
1. Definir atributos con setters privados (según `02 §4.1`).
2. Ctor privado para EF.
3. Factoría `Create(...)` que inicializa en `Received`.
4. Métodos de transición con guardas de estado origen; los terminales no transitan; expirado no confirma.
5. Métodos ≤40 líneas; si excede, dividir en `TransactionDraft.Transitions.cs`.

## 11. Pruebas exactas
- Cada transición válida cambia el estado esperado.
- Transición desde estado terminal falla (DINV-010).
- Draft expirado no confirma (TEST-DOM-003, DINV-011).

## 12. Criterios de aceptación
- Las 11 transiciones (DST-001..011) y sus guardas verificadas por unit tests.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6, RG-8; estados terminales sin salida; expirado no confirmable.
- No emitir eventos a un bus ni tocar saldo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-07).
- `02-domain-model-and-states.md` §3.1/§4.1/§6/§8; `decisions.md` (BD-009, BD-012, BD-020).
