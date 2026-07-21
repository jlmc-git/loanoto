# TASK-INT-05 — Pruebas de idempotencia

## 1. Objetivo
Verificar replay y conflicto de `Idempotency-Key`, garantizando un solo `Transaction` en replay.

## 2. Contexto funcional mínimo
Repetir un `confirm` con la misma key devuelve el mismo resultado sin crear un segundo `Transaction`; repetir `interpret` recupera el draft; una key reutilizada con otro request es conflicto.

## 3. Decisiones vinculantes aplicables
- **BD-010** (idempotencia); DINV-008/009.

## 4. Contratos aplicables
- Replay: mismo request/key → mismo resultado, un solo `Transaction`.
- Conflicto: misma key + request distinto → `idempotency_conflict` (409).
- Salidas: TEST-IDEMP-001/002/003.

## 5. Invariantes aplicables
- Un solo `Transaction` en replay (verificación V-2).

## 6. Errores aplicables
- `idempotency_conflict` → 409.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Idempotency/*.cs`

## 8. Archivos prohibidos
- Duplicar efectos.

## 9. Dependencias
- TASK-INT-04, TASK-INF-10.

## 10. Implementación esperada
Tests que ejercitan replay/conflicto en confirm/interpret y comprueban el número de `Transaction` creados.

## 11. Pruebas exactas
- SCN-014/015; interpret repetido recupera el draft.

## 12. Criterios de aceptación
- V-2 de `04`/`05`.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Verificar un solo `Transaction` en replay.
- No duplicar efectos.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-05).
- `04-api-and-events.md` §4; `09-tests-and-dataset.md` §2.8; `decisions.md` (BD-010).
