# TASK-OBS-03 — Catálogo de métricas

## 1. Objetivo
Emitir el catálogo mínimo de métricas (counters/gauges/histograms) con etiquetas acotadas, sin cardinalidad por `UserId`.

## 2. Contexto funcional mínimo
Las métricas cubren volumen, latencia, calidad/costo de IA y resiliencia. Las etiquetas son enums acotados; nunca se etiqueta por id de recurso ni por `UserId`.

## 3. Decisiones vinculantes aplicables
- **BD-024** (límites/negocio); NFR-OBS-009/010.

## 4. Contratos aplicables
- Nombres/etiquetas 1:1 con `07-observability-and-nfr.md` §6.
- Etiquetas enum acotadas; sin cardinalidad por `UserId`/id de recurso.
- Instrumentación en handlers y adaptador.

## 5. Invariantes aplicables
- Nombres/etiquetas 1:1 con `07 §6`.
- Sin etiqueta por id de recurso.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Observability/Metrics.cs` (o `.../Infrastructure/Observability/*`)
- Instrumentación en handlers/adaptador.

## 8. Archivos prohibidos
- Etiquetar por id de recurso.

## 9. Dependencias
- TASK-OBS-02.

## 10. Implementación esperada
Definición del catálogo de métricas (`System.Diagnostics.Metrics`) y su instrumentación en los puntos del flujo.

## 11. Pruebas exactas
- Las métricas se emiten tras ejercitar el flujo (unit/integration ligera).

## 12. Criterios de aceptación
- Nombres/etiquetas 1:1 con `07 §6`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-8; etiquetas enum acotadas.
- No etiquetar por id de recurso.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-03).
- `07-observability-and-nfr.md` §6; `03-ai-contracts.md` §22; `decisions.md` (BD-024).
