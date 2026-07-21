# TASK-APP-10 — Puerto de contadores de uso y servicio de límites

## 1. Objetivo
Definir `IUsageCounterStore` e implementar `UsageLimitService` que verifica e incrementa los límites de interpretaciones (día) y confirmaciones (mes).

## 2. Contexto funcional mínimo
El costo de IA se genera al interpretar, por eso hay un techo de interpretaciones además del de confirmaciones. El incremento es atómico. La implementación del store es INF-10; aquí se define el puerto y la lógica de verificación.

## 3. Decisiones vinculantes aplicables
- **BD-024:** techo de interpretaciones (30/día por defecto) + rate limit; límite de confirmaciones (60/mes por defecto), contado al confirmar.
- SEC-REQ-017/018: límites por User; excedido → 429.

## 4. Contratos aplicables
- `IUsageCounterStore`: verificación/incremento atómico por `(userId, metric, period)` con `metric ∈ {interpretations, confirmations}`.
- `UsageLimitService`: aplica límites desde `UsageLimitOptions`; errores `interpretation_limit_reached` / `usage_limit_reached` (Result.Failure).
- `interpretations` se cuenta al llamar `interpret`; `confirmations` al confirmar (LIM-005).

## 5. Invariantes aplicables
- Incremento atómico (sin condiciones de carrera).
- Límites desde `UsageLimitOptions` (no hardcode).

## 6. Errores aplicables
- `interpretation_limit_reached` (429), `usage_limit_reached` (429).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Usage/IUsageCounterStore.cs`
- `backend/src/FinanceCore.Application/Shared/Usage/UsageLimitService.cs`
- Test unitario.

## 8. Archivos prohibidos
- Implementar el store (INF-10).

## 9. Dependencias
- TASK-APP-09.

## 10. Implementación esperada
Puerto `IUsageCounterStore` + `UsageLimitService` que verifica/incrementa y devuelve `Result.Failure` con el error correcto al exceder.

## 11. Pruebas exactas
- Unit con store mock: al exceder interpretaciones → `Result.Failure(interpretation_limit_reached)`.
- Al exceder confirmaciones → `Result.Failure(usage_limit_reached)`.

## 12. Criterios de aceptación
- Conteo al interpretar y al confirmar según LIM-005.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; límites desde `UsageLimitOptions`.
- No implementar el store.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-10).
- `04-api-and-events.md` §10; `05-persistence.md` §2.7; `06-security-and-privacy.md` (SEC-REQ-017/018); `decisions.md` (BD-024).
