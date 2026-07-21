# TASK-OBS-02 — Correlation ID

## 1. Objetivo
Middleware que propaga `X-Correlation-Id` hacia `traceId` y lo genera si no viene en el request.

## 2. Contexto funcional mínimo
Toda petición tiene un identificador de correlación que aparece en logs, en `ProblemDetails.traceId` y en el envelope del outbox. Si el cliente no lo envía, se genera.

## 3. Decisiones vinculantes aplicables
- **BD-022** (observabilidad); NFR-OBS-006.

## 4. Contratos aplicables
- Lee `X-Correlation-Id`; si falta, genera uno.
- Propaga a `Activity.Current`/`traceId` en logs, `ProblemDetails.traceId` y envelope de outbox.

## 5. Invariantes aplicables
- 100% de errores con `traceId`.
- No propagar PII en la correlación.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Middleware/CorrelationIdMiddleware.cs`
- registro en `Program.cs`.

## 8. Archivos prohibidos
- Propagar PII.

## 9. Dependencias
- TASK-API-04.

## 10. Implementación esperada
Middleware que establece el correlation id (leído o generado) en `Activity.Current` y lo hace disponible al resto del pipeline.

## 11. Pruebas exactas
- Con header y sin header → continuidad del `traceId`.

## 12. Criterios de aceptación
- 100% de errores con `traceId`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-11; usar `Activity.Current`.
- No propagar PII.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-02).
- `07-observability-and-nfr.md` §4; `04-api-and-events.md` §3/§12; `decisions.md` (BD-022).
