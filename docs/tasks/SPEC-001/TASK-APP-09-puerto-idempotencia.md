# TASK-APP-09 — Puerto de idempotencia

## 1. Objetivo
Definir el puerto `IIdempotencyStore` y el tipo `IdempotencyRequest` que distinguen replay de conflicto por `(userId, route, key, requestHash)`.

## 2. Contexto funcional mínimo
`idempotency_records` por `(user_id, route, key)` es la fuente de verdad del replay HTTP. Misma key + mismo contenido → replay; misma key + contenido distinto → conflicto. Esta tarea solo define el contrato; la implementación SQL es INF-10.

## 3. Decisiones vinculantes aplicables
- **BD-010:** idempotencia por records + `Idempotency-Key` obligatoria en writes.
- Invariantes DINV-008 (replay sin duplicar) y DINV-009 (misma key con contenido distinto se rechaza).

## 4. Contratos aplicables
- `IdempotencyRequest { Guid UserId; string Route; string Key; string RequestHash }`.
- `IIdempotencyStore`:
  - `TryBeginAsync(IdempotencyRequest req, ct)` → indica si es nuevo, replay o conflicto.
  - `GetPreviousAsync(IdempotencyRequest req, ct)` → snapshot de respuesta previa.
  - `SaveSnapshotAsync(IdempotencyRequest req, responseSnapshot, statusCode, ct)`.

## 5. Invariantes aplicables
- Distingue replay (mismo requestHash) vs conflicto (hash distinto).
- Toda firma propaga `CancellationToken`.

## 6. Errores aplicables
- `idempotency_conflict` (mapeado a 409 en API) cuando la key existe con hash distinto.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Idempotency/IIdempotencyStore.cs`
- `backend/src/FinanceCore.Application/Shared/Idempotency/IdempotencyRequest.cs`

## 8. Archivos prohibidos
- Implementación (INF-10); SQL.

## 9. Dependencias
- TASK-APP-04.

## 10. Implementación esperada
Definir `IdempotencyRequest` y el puerto con los tres métodos de la sección 4.

## 11. Pruebas exactas
- `dotnet build` en verde.

## 12. Criterios de aceptación
- El contrato cubre IDEM-002/003/004 (replay, conflicto, snapshot).

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5.
- No implementar SQL.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-09).
- `04-api-and-events.md` §4; `05-persistence.md` §2.6/§10; `decisions.md` (BD-010).
