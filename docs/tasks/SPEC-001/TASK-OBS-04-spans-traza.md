# TASK-OBS-04 — Spans de traza

## 1. Objetivo
Instrumentar la cadena canónica de spans (`api.request` … `query.transaction`) con `durationMs` y atributos sin PII.

## 2. Contexto funcional mínimo
Las operaciones clave (`interpret`, `confirm`, consultas) producen un árbol de spans con duración. Los atributos siguen una allowlist; nunca texto libre ni PII.

## 3. Decisiones vinculantes aplicables
- **BD-022** (observabilidad); NFR-OBS-007/008.

## 4. Contratos aplicables
- Cadena canónica de spans de `07-observability-and-nfr.md` §5.
- Atributos con allowlist; `durationMs` por span.

## 5. Invariantes aplicables
- Spans mínimos presentes; atributos sin PII/texto libre.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- Instrumentación en handlers de `interpret`/`confirm` y adaptador.
- `backend/src/.../Observability/Tracing.cs`

## 8. Archivos prohibidos
- Atributos con texto libre.

## 9. Dependencias
- TASK-OBS-03.

## 10. Implementación esperada
`ActivitySource`/spans en la cadena canónica con atributos de allowlist y `durationMs`.

## 11. Pruebas exactas
- Árbol de spans esperado (integración ligera).

## 12. Criterios de aceptación
- Spans mínimos presentes.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- Allowlist en atributos.
- No atributos con texto libre.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-04).
- `07-observability-and-nfr.md` §5; `04-api-and-events.md` §12; `decisions.md` (BD-022).
