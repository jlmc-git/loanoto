# TASK-INF-14 — Adaptador `IClassificationProvider` (resiliencia)

## 1. Objetivo
Implementar `IClassificationProvider` con timeout duro 8s, ≤1 retry (no en malformado) y circuit breaker.

## 2. Contexto funcional mínimo
El adaptador llama al LLM tras el prompt builder (INF-13). Aplica timeout duro, un solo retry ante transitorios (timeout/5xx/red), y un circuit breaker. No valida el schema (eso es APP-06) ni persiste.

## 3. Decisiones vinculantes aplicables
- **BD-018:** timeout 8s, fallback a fallo sin persistir.
- TO-001..003, RT-001..004, CB-001..004.

## 4. Contratos aplicables
- Timeout duro 8s (TO-001); propagación de `CancellationToken` (TO-002).
- Retry ≤1 ante transitorios con backoff corto (RT-001); **sin** retry ante `ai_output_invalid`/malformado (RT-002).
- Circuit breaker por proveedor (CB-001..004): abierto → falla rápido → draft `Failed`.
- Devuelve `ClassificationRawResult` o error transitorio.
- API key desde env var.

## 5. Invariantes aplicables
- Sin retry en malformado.
- API key desde env var.
- No valida schema ni persiste.

## 6. Errores aplicables
- Error transitorio → mapeado a `ai_provider_timeout` (503) por el handler/API; draft `Failed`.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Ai/ClassificationProvider.cs`
- Wrapper de resiliencia; tests con handler falso.
- Añadir un único paquete de resiliencia a `FinanceCore.Infrastructure.csproj` si es necesario.

## 8. Archivos prohibidos
- Validar schema (APP-06); persistir.

## 9. Dependencias
- TASK-APP-05, TASK-INF-13.

## 10. Implementación esperada
Cliente HTTP hacia el LLM con timeout duro, política de 1 retry en transitorios (no en malformado) y circuit breaker; usa el prompt builder.

## 11. Pruebas exactas
- Timeout → error transitorio.
- Retry único ante 5xx.
- Sin retry ante salida malformada (TEST-RES-001 unit).

## 12. Criterios de aceptación
- Política de resiliencia de `03-ai-contracts.md` implementada.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-5/12; API key desde env var; sin retry en `ai_output_invalid`.
- No validar schema ni persistir.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-14).
- `03-ai-contracts.md` §14/§15/§16/§17; FND-05 (`AiProviderOptions`); `decisions.md` (BD-018).
