# TASK-API-06 — Filtro de `Idempotency-Key`

## 1. Objetivo
Exigir y extraer el header `Idempotency-Key` (16–128 chars) en las escrituras; devolver 422 si falta o es inválido.

## 2. Contexto funcional mínimo
`Idempotency-Key` es obligatoria en `interpret`, `confirm`, `reject` y `PATCH` (IDEM-001). El filtro valida presencia/longitud y expone la key al pipeline (comando). La lógica de replay/conflicto vive en APP-09/INF-10, no aquí.

## 3. Decisiones vinculantes aplicables
- **BD-010** (idempotencia por header); IDEM-001; SEC-REQ-009.

## 4. Contratos aplicables
- Header `Idempotency-Key` (16–128 chars) requerido en POST/PATCH de escritura.
- Ausente/longitud inválida → 422.
- Expone la key al pipeline (para el comando).

## 5. Invariantes aplicables
- Obligatoria en interpret/confirm/reject/PATCH.
- Longitud 16–128.

## 6. Errores aplicables
- Falta/inválida → 422 (`validation`).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Filters/IdempotencyKeyFilter.cs` (o attribute) + registro.

## 8. Archivos prohibidos
- Lógica de replay (APP-09/INF-10).

## 9. Dependencias
- TASK-API-05.

## 10. Implementación esperada
Filtro/attribute que valida presencia y longitud del header y lo expone al pipeline.

## 11. Pruebas exactas
- Unit de longitud (fuera de 16–128 → 422).
- Falta key → 422 (cubierto también en INT-05).

## 12. Criterios de aceptación
- Obligatoria en interpret/confirm/reject/PATCH.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6.
- No implementar lógica de replay.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-06).
- `04-api-and-events.md` §3/§4; `decisions.md` (BD-010).
