# TASK-OBS-05 — Métricas de costo y breaker

## 1. Objetivo
Registrar tokens, costo estimado por interpretación y estado del circuit breaker en el adaptador de IA.

## 2. Contexto funcional mínimo
Cada interpretación produce una muestra de costo estimado (tokens × tarifa). El estado del circuit breaker se expone como métrica. Solo instrumentación, sin optimización de costo.

## 3. Decisiones vinculantes aplicables
- **BD-024**; NFR-OBS-014/015/016.

## 4. Contratos aplicables
- Métricas: `ai_tokens_*`, `ai_estimated_cost_cents_total`, `ai_cost_per_interpretation`, `circuit_breaker_state`.
- Instrumentación solo en el adaptador (`ClassificationProvider`).

## 5. Invariantes aplicables
- Por cada llamada existe una muestra de costo.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- Instrumentación en `backend/src/FinanceCore.Infrastructure/Ai/ClassificationProvider.cs` (solo métricas).
- `backend/src/.../Observability/AiCostMetrics.cs`

## 8. Archivos prohibidos
- Optimización de costo (fuera de alcance).

## 9. Dependencias
- TASK-INF-14, TASK-OBS-03.

## 10. Implementación esperada
Instrumentación de tokens/costo/estado de breaker en el adaptador, usando el catálogo de métricas.

## 11. Pruebas exactas
- Por llamada existe una muestra de costo.

## 12. Criterios de aceptación
- Costo instrumentado por interpretación.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-8.
- No optimización de costo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-05).
- `07-observability-and-nfr.md` §10; `03-ai-contracts.md` §22; `decisions.md` (BD-024).
