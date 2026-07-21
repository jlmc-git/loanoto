# TASK-FND-05 — Opciones de configuración tipadas

## 1. Objetivo
Crear las clases `Options` (POCOs) para los valores parametrizables del slice, con los valores por defecto de la SPEC y sin secretos. Sin lógica y sin registro en DI.

## 2. Contexto funcional mínimo
Varias decisiones exigen valores parametrizables (no hardcode): umbrales de política, resiliencia de IA, límites de uso, tasa FX, TTL del draft y retención. Estas opciones se enlazan por sección de configuración (el binding en DI se hace en API-01/INF-17). Los secretos (`OPENAI_API_KEY`) NO viven aquí.

## 3. Decisiones vinculantes aplicables
- **BD-018:** timeout IA 8s, ≤1 retry, circuit breaker.
- **BD-019:** umbrales `overallConfidence` 0.80 (confirmar) / 0.50 (rechazar); `amount.confidence` ≥ 0.85; `category.confidence` < 0.70 → OTHER; rango monto: > COP 100.000.000 → fuera de rango; (10.000.000, 100.000.000] → reforzada.
- **BD-024:** límites por defecto 30 interpretaciones/día, 60 confirmaciones/mes; rate limit por User e IP.
- **BD-025:** tasa fija versionada `FX_COP_USD_RATE` + `FX_RATE_VERSION`.
- **SUP-003:** TTL de confirmación del draft = 24h.
- **BD-016:** retención (drafts no confirmados 30 días; texto de drafts confirmados 90 días; idempotency records 24h).

## 4. Contratos aplicables
POCOs de opciones sugeridos (una por área), con propiedades tipadas (`long` para montos en cents; enteros para conteos; `int` para segundos):
- `PolicyOptions`: `OverallConfirmThreshold=0.80`, `OverallRejectThreshold=0.50`, `CriticalFieldMinConfidence=0.85`, `CategoryMinConfidence=0.70`, `AmountOutOfRangeCentsExclusive=10_000_000_000` (COP 100M en cents), `ReinforcedFromCentsExclusive=1_000_000_000` (COP 10M en cents), `DuplicateWindowHours=24`.
- `AiProviderOptions`: `TimeoutSeconds=8`, `MaxRetries=1`, `BreakerFailureRatio`, `BreakerSamplingSeconds`, `PromptVersion`, `SchemaVersion="1.0"`.
- `UsageLimitOptions`: `InterpretationsPerDay=30`, `ConfirmationsPerMonth=60`.
- `FxRateOptions`: `CopToUsdRate`, `RateVersion` (valores desde `FX_COP_USD_RATE`/`FX_RATE_VERSION`).
- `DraftLifecycleOptions`: `TtlHours=24`.
- `RetentionOptions`: `UnconfirmedDraftDays=30`, `ConfirmedDraftTextDays=90`, `IdempotencyRecordHours=24`.

## 5. Invariantes aplicables
- Montos en cents como `long`; nunca `decimal`/`double`/`float`/`int` para importes.
- Cada umbral/valor de la SPEC tiene su propiedad.

## 6. Errores aplicables
Ninguno (POCOs sin lógica).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Configuration/PolicyOptions.cs`
- `.../Shared/Configuration/AiProviderOptions.cs`
- `.../Shared/Configuration/UsageLimitOptions.cs`
- `.../Shared/Configuration/FxRateOptions.cs`
- `.../Shared/Configuration/DraftLifecycleOptions.cs`
- `.../Shared/Configuration/RetentionOptions.cs`
- Test unitario que valida los valores por defecto.

## 8. Archivos prohibidos
- Leer `IConfiguration` en handlers.
- Poner valores reales de secretos (`OPENAI_API_KEY`, connection strings).
- Registrar en DI (API-01/INF-17).

## 9. Dependencias
- TASK-FND-04.

## 10. Implementación esperada
1. Definir un POCO `Options` por área con propiedades tipadas y valores por defecto = los de la SPEC.
2. Sin lógica, sin lectura de env vars.

## 11. Pruebas exactas
- Unit: cada `Options` recién construido expone los valores por defecto esperados (umbrales, límites, TTL, retención).

## 12. Criterios de aceptación
- Cada umbral/valor de la SPEC tiene su propiedad; sin secretos presentes.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2 (nombres explícitos, inglés), RG-8, RG-12 (secretos solo en env var).
- No registrar en DI ni leer env vars aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §3 (FND-05).
- `decisions.md` (BD-018, BD-019, BD-024, BD-025, BD-016).
- `03-ai-contracts.md` §11/§14/§15/§17; `04-api-and-events.md` §10; `05-persistence.md` §15.
