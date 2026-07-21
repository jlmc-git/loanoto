# TASK-VER-04 — Rendimiento básico

## 1. Objetivo
Smoke de latencia p95: `interpret` ≤5s a 20/min (con mock de IA ~500ms) y operaciones sin IA ≤500ms.

## 2. Contexto funcional mínimo
Un smoke de rendimiento de piloto (no carga de producción) que verifica los umbrales de latencia con el mock de IA simulando ~500ms.

## 3. Decisiones vinculantes aplicables
- NFR-OBS-017/018/019.

## 4. Contratos aplicables
- p95 `interpret` ≤5s a 20/min.
- p95 no-IA ≤500ms.
- Mock de IA ~500ms.
- Salidas: TEST-PERF-001/002.

## 5. Invariantes aplicables
- Umbrales de piloto satisfechos.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Performance/*.cs`

## 8. Archivos prohibidos
- Carga de producción.

## 9. Dependencias
- TASK-INT-02, TASK-INT-03.

## 10. Implementación esperada
Test que ejercita el endpoint a la tasa indicada y mide p95 contra los umbrales.

## 11. Pruebas exactas
- p95 interpret ≤5s a 20/min; no-IA ≤500ms.

## 12. Criterios de aceptación
- Umbrales de piloto.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Mock IA ~500ms.
- No carga de producción.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-04).
- `07-observability-and-nfr.md` §11; `09-tests-and-dataset.md` §2.11.
