# TASK-INT-08 — Pruebas de resiliencia

## 1. Objetivo
Verificar timeout de IA → `503`/draft `Failed`, ausencia de retry ante salida malformada, circuit breaker y reintento del outbox sin duplicar por `eventId`.

## 2. Contexto funcional mínimo
El sistema falla cerrado: ante timeout de IA no persiste gasto y responde 503, el draft queda `Failed`. No hay retry en malformado. El outbox reintenta ≥3 sin duplicar entregas por `eventId`.

## 3. Decisiones vinculantes aplicables
- **BD-018** (timeout/fallback), **BD-021** (outbox at-least-once); NFR-OBS-020/024; RT-002.

## 4. Contratos aplicables
- Timeout IA → 503 + draft `Failed`, sin persistir gasto.
- Sin retry ante `ai_output_invalid`/malformado.
- Outbox reintenta ≥3; consumidores dedupe por `eventId`.
- Salidas: TEST-AI-002, TEST-RES-001..004.

## 5. Invariantes aplicables
- Falla cerrada demostrada; no persistir gasto en fallo.

## 6. Errores aplicables
- `ai_provider_timeout` → 503.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Resilience/*.cs`

## 8. Archivos prohibidos
- Persistir gasto en fallo.

## 9. Dependencias
- TASK-INT-03, TASK-INF-14, TASK-INF-15.

## 10. Implementación esperada
Tests con el mock que expira/falla, verificando 503/Failed, sin retry en malformado, breaker y reintento del outbox.

## 11. Pruebas exactas
- SCN-024/042; outbox reintenta ≥3 sin duplicar por `eventId`.

## 12. Criterios de aceptación
- Falla cerrada demostrada.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Mock que expira/falla.
- No persistir gasto en fallo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-08).
- `03-ai-contracts.md` §15/§16/§17; `05-persistence.md` §21; `09-tests-and-dataset.md` §2.9; `decisions.md` (BD-018, BD-021).
