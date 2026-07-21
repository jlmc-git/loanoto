# SPEC-001 — Observabilidad y requisitos no funcionales: Registrar gasto por texto

**Ámbito de este archivo:** política de logs, campos permitidos/prohibidos, correlación, spans de traza, catálogo de métricas, alertas, SLI/SLO iniciales, presupuesto de costo de IA por interpretación, rendimiento, recuperación, disponibilidad, calidad del modelo, mantenibilidad y auditabilidad. **No** redefine dominio (`02`), contratos de IA (`03`), API/eventos (`04`), persistencia (`05`) ni seguridad/privacidad (`06`); los referencia como fuente de cada requisito.

**Fuentes vinculantes:** `decisions.md` (BD-001…BD-025), `03-ai-contracts.md` (§14–§18, §22), `04-api-and-events.md` (§12), `05-persistence.md` (§14–§21), `06-security-and-privacy.md` (§19–§21, SEC-REQ-036). Ante conflicto con `00-master-draft.md` (§19–§20), prevalecen las anteriores.

**Marcado de origen:** **[HECHO]** (stack/`.cursorrules` o Inception Deck), **[DECISIÓN: BD-xxx]** (vinculante), **[SUPUESTO]** (reversible; incluye evidencia que lo cambiaría).

**Formato de todo requisito no funcional (obligatorio):** cada `NFR-*` declara **(a) ID**, **(b) métrica medible** con umbral, **(c) alcance** (a qué operaciones/componentes aplica), **(d) método de verificación** (cómo se comprueba) y una nota de **razonabilidad MVP**. No se sobredimensionan objetivos: los umbrales son de piloto, revisables con telemetría real.

**Convención de medición:** ventanas de tiempo explícitas; percentiles `p50/p95`; UTC en toda marca temporal; `userIdHash` (nunca `UserId` en claro) conforme a `06` SEC-REQ-032.

---

## 1. Política de logs

- **NFR-OBS-001 — Logging estructurado obligatorio.**
  - Métrica: 100% de las operaciones write (`interpret`, `confirm`, `reject`, `PATCH`) y de las denegaciones de acceso emiten un log estructurado con esquema fijo (§2); 0 usos de `Console.Write*`.
  - Alcance: API + Application del slice.
  - Verificación: análisis estático (prohíbe `Console.Write*`) + revisión de que cada handler write registra inicio/fin; prueba `TEST-SEC-LOG-001`.
  - MVP: usa `ILogger<T>` ya provisto por el stack; sin coste adicional. **[HECHO .cursorrules; DECISIÓN: BD-022]**

- **NFR-OBS-002 — Niveles de log por severidad.**
  - Métrica: los `5xx` se registran con `LogError` incluyendo la excepción completa; los `4xx` **no** se registran como error (solo métrica de conteo); eventos de negocio a `Information`.
  - Alcance: `ExceptionHandlingMiddleware` + handlers.
  - Verificación: revisión del middleware; prueba que fuerza `4xx`/`5xx` y verifica nivel.
  - MVP: reduce ruido y costo de almacenamiento de logs. **[HECHO .cursorrules]**

- **NFR-OBS-003 — Eventos mínimos logueados.**
  - Métrica: se registran, como mínimo: draft recibido, IA iniciada/finalizada, schema inválido, transición de estado, confirmación, rechazo, denegación de acceso, duplicado detectado, error de outbox.
  - Alcance: ciclo completo del slice.
  - Verificación: recorrido del happy path + rutas de error capturando logs; prueba `TEST-SEC-LOG-001`.
  - MVP: cubre diagnóstico sin instrumentación exhaustiva. **[HECHO; `00-master-draft.md` §19]**

## 2. Campos permitidos en logs

- **NFR-OBS-004 — Allowlist de campos de log.**
  - Métrica: cada línea de log contiene únicamente campos de la allowlist; 0 campos fuera de ella.
  - Alcance: todos los logs del slice.
  - Verificación: escaneo automatizado del log contra la allowlist; prueba `TEST-SEC-LOG-001`.
  - MVP: allowlist corta y estable. **[HECHO; INV-012; `06` SEC-REQ-027]**

Campos permitidos:

| Campo | Tipo | Notas |
|---|---|---|
| `traceId` | string | Traza distribuida. |
| `correlationId` | string | `X-Correlation-Id` propagado (§4). |
| `userIdHash` | string | Seudónimo de `UserId` (`06` SEC-REQ-032). |
| `resourceId` | uuid | `draftId`/`transactionId`. |
| `operation` | string | p. ej. `draft.confirm`. |
| `status` | string/int | Resultado/HTTP. |
| `durationMs` | int | Duración de la operación/span. |
| `errorCode` | string | Código RFC 7807 (`04` §8). |
| `reasonCode` | string | Motivo de política (`03` §12). |
| `schemaVersion` | string | Versión del contrato IA. |
| `promptVersion` | string | Identificador del system prompt (sin contenido, `03` V-004). |

## 3. Campos prohibidos en logs

- **NFR-OBS-005 — Denylist de campos de log.**
  - Métrica: 0 ocurrencias en logs/métricas/trazas de: token JWT, texto completo del gasto sin enmascarar, system prompt, API key, `UserId` en claro, salida cruda del proveedor con contenido sensible, montos junto a `userIdHash` en el mismo evento de log.
  - Alcance: logs, métricas y trazas del slice.
  - Verificación: escaneo de logs contra patrones de token/monto/PII; prueba `TEST-SEC-LOG-001`; revisión de `MF-002` (`03` §18).
  - MVP: reutiliza la denylist de `06` §18/§19. **[DECISIÓN: BD-016; `06` SEC-REQ-028/035]**

## 4. Correlation ID

- **NFR-OBS-006 — Propagación de correlación extremo a extremo.**
  - Métrica: 100% de las respuestas de error incluyen `traceId`; si el request trae `X-Correlation-Id` (≤128 chars) se propaga a logs/trazas/eventos; si falta, se genera uno.
  - Alcance: API → Application → outbox (envelope `correlationId`) → observabilidad.
  - Verificación: request con y sin `X-Correlation-Id`; se verifica presencia y continuidad de `traceId`/`correlationId` en logs, `ProblemDetails.traceId` y `outbox_messages.correlation_id`.
  - MVP: usa `Activity.Current` de .NET y la cabecera ya definida en `04` §3. **[DECISIÓN: BD-022; `04` §12/§15]**

## 5. Spans de traza

- **NFR-OBS-007 — Spans mínimos por operación.**
  - Métrica: la operación `interpret` genera todos los spans de la lista; `confirm` genera los suyos; cada span reporta `durationMs`.
  - Alcance: rutas `interpret` y `confirm` (críticas del slice).
  - Verificación: traza capturada en integración; se comprueba el árbol de spans esperado.
  - MVP: spans acotados a los pasos ya definidos, sin instrumentación de terceros. **[DECISIÓN: BD-022; `04` §12]**

Spans mínimos (nombres canónicos, coherentes con `04` §12):

`api.request` → `auth.resolve_user` → `consent.check` → `usage.check` → `draft.create_or_replay` → `ai.extract` → `ai.schema_validate` → `policy.evaluate` → `draft.persist` → (`draft.confirm` → `transaction.persist`) → `outbox.enqueue` → `query.transaction`.

- **NFR-OBS-008 — Atributos de span sin PII.**
  - Métrica: los atributos de span usan solo campos de la allowlist (§2); 0 PII/secretos.
  - Alcance: todos los spans.
  - Verificación: inspección de atributos en la traza; prueba `TEST-SEC-LOG-001`.
  - MVP: coherente con la denylist única. **[DECISIÓN: BD-016]**

## 6. Métricas

- **NFR-OBS-009 — Emisión del catálogo mínimo de métricas.**
  - Métrica: todas las métricas del catálogo se emiten con sus etiquetas; las de conteo son monótonas y las de latencia exponen `p50/p95`.
  - Alcance: API, Application, adaptador de IA, outbox.
  - Verificación: scraping/consulta del backend de métricas tras ejercitar el flujo; snapshot de nombres/etiquetas.
  - MVP: nombres de referencia ya definidos en `03` §22 y `00-master-draft.md` §19; sin cardinalidad alta (no se etiqueta por `UserId`). **[DECISIÓN: BD-024; HECHO §19]**

Catálogo mínimo:

| Grupo | Métrica | Tipo | Etiquetas |
|---|---|---|---|
| Volumen | `expense_interpretations_total` | counter | `result` |
| Volumen | `expense_confirmations_total`, `expense_rejections_total` | counter | — |
| Volumen | `drafts_awaiting_confirmation_total`, `drafts_needing_clarification_total` | gauge/counter | — |
| Latencia | `expense_interpretation_latency_ms` | histogram | — |
| Latencia | `ai_provider_latency_ms` | histogram | — |
| Calidad IA | `ai_schema_failures_total` | counter | — |
| Calidad IA | `expense_extraction_field_accuracy{field}` | gauge | `field` (offline/dataset) |
| Calidad IA | `clarification_rate`, `policy_rejection_rate{reason}` | gauge | `reason` |
| Calidad IA | `correction_rate`, `confirmation_rate` | gauge | — |
| Resiliencia | `ai_provider_timeout_total`, `ai_provider_error_total` | counter | — |
| Resiliencia | `circuit_breaker_state` | gauge | `provider` |
| Costo | `ai_tokens_input_total`, `ai_tokens_output_total` | counter | — |
| Costo | `ai_estimated_cost_cents_total`, `ai_cost_per_interpretation` | counter/gauge | — |
| Anti-abuso | `idempotency_replay_total`, `idempotency_conflict_total` | counter | — |
| Anti-abuso | `duplicate_candidates_total` | counter | — |
| Errores | `errors_total{code}` | counter | `code` |
| Outbox | `outbox_pending`, `outbox_failed_total` | gauge/counter | — |

- **NFR-OBS-010 — Control de cardinalidad.**
  - Métrica: ninguna etiqueta de métrica usa `UserId`, `draftId`, `transactionId` ni texto libre; las etiquetas son enums acotados (`code`, `reason`, `field`, `provider`, `result`).
  - Alcance: todas las métricas.
  - Verificación: revisión de definiciones de métricas; conteo de series por métrica bajo umbral operativo.
  - MVP: evita explosión de series y costo de almacenamiento. **[SUPUESTO]** — cambiaría si se requiere análisis por segmento.

## 7. Alertas

- **NFR-OBS-011 — Reglas de alerta iniciales.**
  - Métrica: existen y disparan las reglas de la tabla en sus ventanas; toda alerta enlaza a la métrica/consulta de origen.
  - Alcance: API + IA + outbox del slice.
  - Verificación: prueba de disparo por inyección de condición (o revisión de la regla configurada); coherencia con `06` SEC-REQ-036.
  - MVP: pocas reglas de alto valor; sin paginación 24/7 en piloto. **[HECHO; `00-master-draft.md` §19; `06` SEC-REQ-036]**

| ID | Condición | Ventana | Severidad |
|---|---|---|---|
| ALR-001 | Error rate `5xx` > 2% | 10 min | Alta |
| ALR-002 | `p95` de `interpret` > 4s | 10 min | Media |
| ALR-003 | Timeout IA > 5% | 10 min | Alta |
| ALR-004 | `ai_schema_failures` > 3% | 30 min | Media |
| ALR-005 | Costo IA diario > presupuesto configurado | 1 día | Alta |
| ALR-006 | `403`/`404` por User/IP > 20 | 10 min | Media |
| ALR-007 | Duplicados > 10% de confirmaciones | 1 h | Baja |
| ALR-008 | `outbox_pending` sin drenar (> N por > 15 min) | 15 min | Alta |
| ALR-009 | `circuit_breaker_state` abierto | inmediata | Alta |

## 8. SLI (indicadores de nivel de servicio)

- **NFR-OBS-012 — Definición de SLIs.**
  - Métrica: cada SLI se calcula a partir de métricas emitidas (§6), no de estimaciones manuales.
  - Alcance: operaciones críticas del slice (`interpret`, `confirm`, consultas).
  - Verificación: fórmula del SLI reproducible sobre el backend de métricas.
  - MVP: 4 SLIs, suficientes para pilotar. **[SUPUESTO]** — se amplían con telemetría real.

| SLI | Definición | Fuente |
|---|---|---|
| SLI-DISP | Disponibilidad = 1 − (requests `5xx` / requests totales) del slice | `errors_total{code=5xx}` / total |
| SLI-LAT | Latencia = `p95` de `expense_interpretation_latency_ms` | histogram |
| SLI-IA-OK | Éxito de IA = 1 − ((`ai_schema_failures` + `ai_provider_timeout` + `ai_provider_error`) / interpretaciones) | counters IA |
| SLI-DUR | Durabilidad de eventos = eventos entregados / eventos encolados (outbox) | outbox counters |

## 9. Objetivos iniciales (SLO)

- **NFR-OBS-013 — SLOs de piloto.**
  - Métrica/umbral: ver tabla; medición mensual salvo indicación.
  - Alcance: API del slice en ambiente piloto.
  - Verificación: cálculo del SLI sobre la ventana; comparación contra el objetivo.
  - MVP: objetivos conservadores (99.0%, no "tres nueves"), acordes a un piloto. **[HECHO; `00-master-draft.md` §20 NFR-003/004/005]**

| SLO | Objetivo inicial | SLI | Ventana |
|---|---|---|---|
| SLO-DISP | ≥ 99.0% | SLI-DISP | mensual |
| SLO-LAT | `p95 interpret` ≤ 5s (con IA < 4s) | SLI-LAT | 10 min móvil / mensual |
| SLO-IA-OK | ≥ 95% | SLI-IA-OK | mensual |
| SLO-DUR | ≥ 99.9% de eventos entregados | SLI-DUR | mensual |

## 10. Presupuesto de costo por interpretación

- **NFR-OBS-014 — Registro de costo por interpretación.**
  - Métrica: 100% de las interpretaciones registran `ai_tokens_input_total`, `ai_tokens_output_total` y `ai_estimated_cost_cents_total`; se deriva `ai_cost_per_interpretation`.
  - Alcance: adaptador de IA (`IClassificationProvider`).
  - Verificación: por cada llamada al proveedor existe una muestra de costo; suma de costos = agregado diario.
  - MVP: solo instrumentación, sin optimización prematura. **[DECISIÓN: BD-024; `03` §22]**

- **NFR-OBS-015 — Techo de costo y contención.**
  - Métrica: el costo diario estimado no supera el presupuesto configurado sin disparar `ALR-005`; el techo de interpretaciones por User (SUP-006) y el rate limit acotan el gasto; `interpret` malformado no reintenta (RT-002) y el circuit breaker corta ante degradación.
  - Alcance: interpretación (donde se genera el costo, no la confirmación).
  - Verificación: prueba de límite (`TEST-USAGE-001`) + revisión de que `429 interpretation_limit_reached` frena nuevas llamadas; simulación de presupuesto excedido dispara `ALR-005`.
  - MVP: el gasto se genera al interpretar; el control es determinista y ya definido. **[DECISIÓN: BD-024; `03` §15/§17; `06` SEC-REQ-039]**

- **NFR-OBS-016 — Presupuesto objetivo por interpretación.**
  - Métrica: `ai_cost_per_interpretation` `p95` ≤ presupuesto configurado por interpretación (valor en configuración, no hardcode).
  - Alcance: interpretación.
  - Verificación: cálculo del `p95` sobre la ventana; comparación contra el valor de configuración.
  - MVP: **[SUPUESTO]** el valor exacto se fija con telemetría real de tokens del proveedor elegido; se parametriza para no sobredimensionar.

## 11. Rendimiento

- **NFR-OBS-017 — Latencia de interpretación.**
  - Métrica: `p95` de `POST interpret` ≤ 5s cuando el proveedor de IA responde bajo 4s.
  - Alcance: endpoint `interpret`.
  - Verificación: prueba de carga `TEST-PERF-001` con mock de IA ~500ms; medición de `p95`.
  - MVP: coincide con NFR-003 del master-draft; presupuesto total ≤ ~10s con timeout 8s. **[HECHO §20; DECISIÓN: BD-018; `03` §14 TO-003]**

- **NFR-OBS-018 — Throughput de piloto.**
  - Métrica: soporta 20 interpretaciones/minuto sin degradar `p95` por encima de 5s.
  - Alcance: API del slice, ambiente piloto.
  - Verificación: `TEST-PERF-001` a 20/min sostenido; verificación de `p95`.
  - MVP: carga de piloto, no de producción masiva. **[HECHO §20 NFR-005]**

- **NFR-OBS-019 — Latencia de operaciones síncronas no-IA.**
  - Métrica: `p95` de `confirm`, `reject`, `PATCH`, `GET` (sin llamada a IA) ≤ 500ms.
  - Alcance: endpoints sin dependencia de IA.
  - Verificación: medición de `p95` por endpoint en `TEST-PERF-001`.
  - MVP: objetivo holgado para operaciones puramente transaccionales/DB. **[SUPUESTO]** — ajustable con datos reales.

## 12. Recuperación

- **NFR-OBS-020 — Reintento de eventos (outbox).**
  - Métrica: los eventos `pending`/`failed` se reintentan al menos 3 veces con backoff; entrega at-least-once; consumidores idempotentes por `eventId`; `SLO-DUR` ≥ 99.9%.
  - Alcance: dispatcher de outbox.
  - Verificación: prueba que falla el consumidor y verifica reintento y ausencia de duplicado por `eventId`; métrica `outbox_failed_total`/`outbox_pending`.
  - MVP: patrón outbox ya decidido; sin broker externo. **[DECISIÓN: BD-021; `05` FR-002; §20 NFR-011]**

- **NFR-OBS-021 — Idempotencia en recuperación.**
  - Métrica: tras un fallo previo al commit, el reintento con la misma `Idempotency-Key` reproduce el resultado o crea el `Transaction` una sola vez (unique `source_draft_id`).
  - Alcance: `interpret`, `confirm`.
  - Verificación: `TEST-IDEMP-001`; escenario `FR-001`/`FR-003` de `05`.
  - MVP: reutiliza mecanismos de idempotencia ya definidos. **[DECISIÓN: BD-010]**

- **NFR-OBS-022 — Backup y restauración.**
  - Métrica: backups cifrados con restauración probada; purga por retención auditable e idempotente (repetible sin efectos adversos).
  - Alcance: PostgreSQL del slice.
  - Verificación: ensayo de restauración documentado; prueba de purga repetida (`FR-005`).
  - MVP: nivel operativo mínimo; detalle de RPO/RTO se difiere. **[HECHO Inception Deck §27; `05` FR-004/FR-005; `06` SEC-REQ-026/041]**

## 13. Disponibilidad

- **NFR-OBS-023 — Disponibilidad mensual del slice.**
  - Métrica: `SLI-DISP` ≥ 99.0% mensual.
  - Alcance: endpoints del slice (excluye health checks fuera de esta SPEC).
  - Verificación: cálculo mensual del SLI; corroboración con `ALR-001`.
  - MVP: 99.0% es objetivo de piloto, no de producción. **[HECHO §20 NFR-004]**

- **NFR-OBS-024 — Degradación controlada ante fallo de IA.**
  - Métrica: ante timeout/error del proveedor, `interpret` responde `503 ai_provider_timeout` y deja el draft en `Failed` sin persistir gasto; el circuit breaker evita saturar al proveedor.
  - Alcance: dependencia externa de IA.
  - Verificación: `TEST-AI-002`; verificación de estado `Failed` y evento `TransactionInterpretationFailed`.
  - MVP: falla cerrada sin fallback que persista sin confirmación. **[DECISIÓN: BD-018; `03` §16/§17]**

## 14. Calidad del modelo

- **NFR-OBS-025 — Dataset de evaluación inicial.**
  - Métrica: dataset ≥ 40 ejemplos cubriendo ≥ 10 categorías/casos adversos (incluye prompt injection, moneda no soportada, montos límite, ambigüedades).
  - Alcance: evaluación offline del contrato de IA.
  - Verificación: `TEST-*` de suite de evaluación carga el JSONL (`00-master-draft.md` §24) y ejecuta contra mock/proveedor.
  - MVP: dataset ya existente en la SPEC. **[HECHO §20 NFR-014; §24]**

- **NFR-OBS-026 — Exactitud de extracción por campo.**
  - Métrica: `expense_extraction_field_accuracy{field}` se calcula para `amount`, `currency`, `transactionDate`, `category` contra el dataset; se registra como línea base (sin fijar umbral de aprobación en el MVP).
  - Alcance: evaluación offline.
  - Verificación: ejecución de la suite; reporte de exactitud por campo.
  - MVP: se establece **línea base**, no un SLO de calidad, para no sobredimensionar. **[SUPUESTO]** — evidencia que lo cambiaría: telemetría suficiente para fijar umbral (OPEN-004).

- **NFR-OBS-027 — Vigilancia de calidad en runtime.**
  - Métrica: `ai_schema_failures_total`, `clarification_rate`, `policy_rejection_rate{reason}`, `correction_rate` y `confirmation_rate` se emiten en producción/piloto.
  - Alcance: runtime del adaptador y política.
  - Verificación: presencia de las métricas tras ejercitar el flujo; `ALR-004` sobre `ai_schema_failures`.
  - MVP: observación sin puerta de calidad automática. **[DECISIÓN: BD-019; `03` §22]**

## 15. Auditoría (auditabilidad)

- **NFR-OBS-028 — Trazabilidad de transiciones.**
  - Métrica: 100% de las transiciones de estado (`02` §8) generan un `audit_entry` con actor, fecha UTC y estado origen/destino, dentro de la misma transacción del cambio.
  - Alcance: todo cambio de estado de draft/transaction.
  - Verificación: `TEST-SEC-008` (append-only) + recorrido de transiciones verificando existencia de `audit_entry`.
  - MVP: reutiliza el patrón de auditoría ya decidido. **[DECISIÓN: BD-022; §20 NFR-013]**

- **NFR-OBS-029 — Auditoría append-only sin PII.**
  - Métrica: 0 `UPDATE`/`DELETE` sobre `audit_entries` en operación normal; `metadata_json` sin tokens, prompts ni texto completo.
  - Alcance: tabla `audit_entries`.
  - Verificación: `TEST-SEC-008`; inspección de `metadata_json` contra denylist.
  - MVP: garantía de integridad barata a nivel de aplicación/permisos DB. **[DECISIÓN: BD-016, BD-022; `05` §13]**

- **NFR-OBS-030 — Cobertura write auditada.**
  - Métrica: 100% de operaciones write generan traza (`traceId`) y `audit_entry`.
  - Alcance: `interpret`, `confirm`, `reject`, `PATCH`.
  - Verificación: recorrido de cada write verificando traza + auditoría; coherente con `SLI`/`NFR-OBS-006`.
  - MVP: cumple el Definition of Done del MVP. **[HECHO §20 NFR-007]**

## 16. Mantenibilidad

- **NFR-OBS-031 — Slices verticales con pruebas.**
  - Métrica: cada caso de uso se implementa como command/query MediatR con prueba unitaria de handler; archivos ≤ 300 líneas y funciones ≤ 40 líneas.
  - Alcance: Application del slice.
  - Verificación: existencia de la prueba por handler; métrica de tamaño de archivo/función en revisión/lint.
  - MVP: convención ya fijada; sin herramienta adicional. **[HECHO .cursorrules; §20 NFR-006]**

- **NFR-OBS-032 — Contrato observable versionado.**
  - Métrica: `schemaVersion` (IA) y `eventVersion` (eventos) se registran en telemetría; el `promptVersion` se loguea sin exponer contenido.
  - Alcance: adaptador IA, outbox, logs.
  - Verificación: presencia de `schemaVersion`/`promptVersion` en spans/logs; snapshot de OpenAPI validado en CI (`TEST-CONTRACT-001`).
  - MVP: facilita diagnóstico de regresiones de contrato. **[DECISIÓN: BD-018; `03` §8 V-004; `04` §16]**

- **NFR-OBS-033 — Interoperabilidad de contrato.**
  - Métrica: la API se describe en OpenAPI 3.1 y el `swagger.json` se valida por diff en CI.
  - Alcance: contrato público del slice.
  - Verificación: `TEST-CONTRACT-001`; job de CI de diff de swagger.
  - MVP: ya soportado por el stack (orval `--check`). **[HECHO .cursorrules; §20 NFR-012]**

---

## Mapa de trazabilidad con NFR del master-draft

| NFR (`00-master-draft.md` §20) | Requisito(s) en este archivo |
|---|---|
| NFR-001 Seguridad (auth en endpoints) | (cubierto en `06` SEC-REQ-001) |
| NFR-002 Privacidad (0 logs con secretos) | NFR-OBS-004/005 |
| NFR-003 Rendimiento (`p95 interpret` ≤ 5s) | NFR-OBS-017 |
| NFR-004 Disponibilidad (99.0% mensual) | NFR-OBS-023 |
| NFR-005 Escalabilidad (20/min) | NFR-OBS-018 |
| NFR-006 Mantenibilidad (command/query + tests) | NFR-OBS-031 |
| NFR-007 Observabilidad (write → trace+audit) | NFR-OBS-030 |
| NFR-010 Costo (tokens + costo + alerta) | NFR-OBS-014/015/016 |
| NFR-011 Recuperación (outbox ≥ 3 reintentos) | NFR-OBS-020 |
| NFR-012 Interoperabilidad (OpenAPI 3.1) | NFR-OBS-033 |
| NFR-013 Auditabilidad (transición con actor/UTC) | NFR-OBS-028 |
| NFR-014 Calidad IA (≥ 40 ejemplos, 10 casos) | NFR-OBS-025/026 |

## Verificaciones obligatorias

- **VO-1 — Toda observabilidad respeta la denylist:** logs, métricas y trazas usan solo la allowlist (§2) y nunca los campos prohibidos (§3). Verificable: `TEST-SEC-LOG-001`. ✔
- **VO-2 — Correlación extremo a extremo:** `traceId`/`correlationId` fluyen de API a outbox y aparecen en `ProblemDetails`. Verificable: NFR-OBS-006. ✔
- **VO-3 — Cada NFR es medible y verificable:** todo `NFR-OBS-*` declara ID, métrica con umbral, alcance y método de verificación (formato obligatorio). Verificable: revisión de este documento. ✔
- **VO-4 — Objetivos de MVP no sobredimensionados:** SLOs de piloto (99.0%, `p95` 5s, 20/min); la calidad de IA se fija como línea base, no como puerta. Verificable: §9, §14. ✔
- **VO-5 — Costo controlado en el punto de gasto:** instrumentación por interpretación + techo/rate limit + circuit breaker + alerta de presupuesto. Verificable: NFR-OBS-014/015/016. ✔
- **VO-6 — Recuperación y auditoría demostrables:** outbox at-least-once idempotente, restauración probada y auditoría append-only completa. Verificable: NFR-OBS-020/022/028/029. ✔

## Dependencias hacia otras secciones (no resueltas aquí)

- **Pruebas (`00-master-draft.md` §23):** `TEST-PERF-001` (latencia/throughput), `TEST-SEC-LOG-001` (allow/denylist), `TEST-SEC-008` (auditoría append-only), `TEST-AI-002` (degradación de IA), `TEST-USAGE-001` (techo de costo), `TEST-CONTRACT-001` (OpenAPI); suite de evaluación de IA (dataset §24).
- **Observabilidad (implementación):** backend concreto de métricas/trazas, definición de `userIdHash` (algoritmo/sal, `06` SEC-REQ-032) y configuración de las reglas de alerta (§7).
- **Costo (configuración):** valor del presupuesto diario y del presupuesto por interpretación (NFR-OBS-016) según el proveedor de IA elegido (OPEN-002/OPEN-004).
- **Producto/IA (OPEN-004):** decisión de convertir la línea base de exactitud (NFR-OBS-026) en un SLO de calidad cuando exista telemetría suficiente.
