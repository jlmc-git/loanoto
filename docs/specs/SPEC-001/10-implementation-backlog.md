# SPEC-001 — Backlog de implementación: Registrar gasto por texto

**Propósito de este archivo:** dividir la implementación de SPEC-001 en **tareas atómicas** ejecutables por modelos de menor costo. Cada tarea tiene una sola responsabilidad, modifica pocos archivos, es revisable por diff, no requiere decisiones arquitectónicas (ya están tomadas en `decisions.md`), incluye pruebas y declara **exactamente** qué contexto pasar al modelo.

**Fuentes vinculantes:** `decisions.md` (BD-001…BD-025), `02-domain-model-and-states.md`, `03-ai-contracts.md`, `04-api-and-events.md`, `05-persistence.md`, `06-security-and-privacy.md`, `07-observability-and-nfr.md`, `08-functional-spec.md`, `09-tests-and-dataset.md`, `.cursorrules`. Ante conflicto con `00-master-draft.md`, prevalecen las anteriores.

**Regla de uso:** al ejecutar una tarea, pasa al modelo **solo** los documentos y secciones listados en su campo *Leer* más esta cabecera y la sección [§0 Convenciones globales](#0-convenciones-globales). Ninguna tarea necesita leer todos los documentos.

---

## 0. Convenciones globales

Estas convenciones aplican a **todas** las tareas. No se repiten en cada una; se referencian por su ID (`RG-*`, `PROH-*`, `DOC-*`).

### 0.1 Reglas globales de código (`RG-*`)

- **RG-1** — Cumplir `.cursorrules` sin excepción (Clean Architecture, CQRS con MediatR, capas y dependencias `Api → Application → Domain`, `Infrastructure → Application → Domain`).
- **RG-2** — Todo el código y los comentarios en inglés; nombres explícitos (nunca `data`, `info`, `helper`).
- **RG-3** — Dinero siempre como `long` (cents) vía `Money`/`MoneyDto`; prohibido `decimal`/`double`/`float`/`int` para importes. `/100` jamás fuera de la capa de presentación.
- **RG-4** — Tiempos como `DateTimeOffset` en UTC (offset cero); en BD `timestamptz`; columnas y tablas en `snake_case`.
- **RG-5** — Toda firma async pública propaga `CancellationToken` de extremo a extremo; prohibido `CancellationToken.None` en código de aplicación y `SaveChangesAsync()` sin token.
- **RG-6** — Errores de negocio → `Result<T>` con `Error` (ver FND-03). Invariantes de dominio → `DomainException`. Infra/auth → subtipos de `AppException`. Prohibido lanzar excepciones para flujo de negocio.
- **RG-7** — Sin `var` cuando el tipo no sea obvio; sin `dynamic`; sin clases estáticas (salvo helpers puros ya previstos en `.cursorrules` como `Result`, mappers y extensiones); sin service locator.
- **RG-8** — Archivos ≤ 300 líneas; funciones ≤ 40 líneas; una responsabilidad por archivo.
- **RG-9** — Mapeo Domain↔DTO solo con mappers explícitos tipados (sin AutoMapper). DTO nunca expone el modelo de dominio.
- **RG-10** — Repositorios: solo acceso a datos, devuelven modelos de dominio (no `IQueryable`), reciben `userId` y filtran por él; nunca llaman `SaveChanges`.
- **RG-11** — Logging solo con `ILogger<T>` estructurado; prohibido `Console.Write*`; 5xx con `LogError`, 4xx sin log de error.
- **RG-12** — Secretos solo en variables de entorno; nunca hardcodeados ni versionados.
- **RG-13** — Cada tarea deja `dotnet build` y `dotnet test` en verde para los proyectos que toca; sin nuevos warnings de lint.

### 0.2 Archivos prohibidos globales (`PROH-*`)

Ninguna tarea puede tocar (salvo que su campo *Permitidos* lo autorice explícitamente):

- **PROH-1** — `.cursorrules`, `docs/**` (documentación de especificación).
- **PROH-2** — `frontend/**` (fuera del alcance de este backlog backend).
- **PROH-3** — Archivos `.env`, `appsettings.*.json` con secretos reales, cualquier credencial.
- **PROH-4** — Archivos pertenecientes a otras tareas y no listados en *Permitidos*.
- **PROH-5** — `**/Migrations/**` salvo la tarea INF-16 (migración inicial).
- **PROH-6** — Cualquier archivo de proyecto (`*.csproj`, `*.sln`) salvo FND-01/FND-02 y las tareas que añaden un solo `PackageReference` explícitamente permitido.

### 0.3 Leyenda de documentos (`DOC-*`)

| Código | Archivo |
|---|---|
| DOC-DEC | `docs/specs/SPEC-001/decisions.md` |
| DOC-02 | `docs/specs/SPEC-001/02-domain-model-and-states.md` |
| DOC-03 | `docs/specs/SPEC-001/03-ai-contracts.md` |
| DOC-04 | `docs/specs/SPEC-001/04-api-and-events.md` |
| DOC-05 | `docs/specs/SPEC-001/05-persistence.md` |
| DOC-06 | `docs/specs/SPEC-001/06-security-and-privacy.md` |
| DOC-07 | `docs/specs/SPEC-001/07-observability-and-nfr.md` |
| DOC-08 | `docs/specs/SPEC-001/08-functional-spec.md` |
| DOC-09 | `docs/specs/SPEC-001/09-tests-and-dataset.md` |
| DOC-RULES | `.cursorrules` (secciones referenciadas) |

### 0.4 Nomenclatura de tareas

`ID` con prefijo de grupo: `FND` (foundation), `DOM` (domain), `APP` (application), `INF` (infrastructure), `API`, `SEC` (security), `OBS` (observability), `INT` (integration), `VER` (verification). Formato de cada tarea: Objetivo · Contexto mínimo · Decisiones · Leer · Permitidos · Prohibidos · Dependencias · Entradas · Salidas · Reglas · Pasos · Pruebas · Aceptación · DoD · No hacer.

### 0.5 Nota bloqueante (OPEN-001 / BD-020)

El estado terminal `RejectedByPolicy` y su evento `TransactionInterpretationRejected` (EVT-007) usan el **nombre provisional acordado** (DoR-8). Implementar con esos nombres exactos; si Arquitectura los renombra, será un cambio localizado. No re-decidir el nombre en ninguna tarea.

---

## 1. Grupos y orden macro

| # | Grupo | Alcance | Tareas |
|---|---|---|---|
| 1 | foundation | Solución, proyectos, paquetes, primitivas compartidas, opciones de config | FND-01…FND-05 |
| 2 | domain | Enums, value objects, agregados, eventos, interfaces de repositorio | DOM-01…DOM-11 |
| 3 | application | DTOs, mappers, puertos, política, comandos/consultas + handlers | APP-01…APP-19 |
| 4 | infrastructure | EF Core, configs, repos, UoW, adaptador IA, outbox, migración | INF-01…INF-17 |
| 5 | API | Program, auth, controllers, middleware, OpenAPI | API-01…API-09 |
| 6 | security | Rate limit, hardening, y pruebas de seguridad | SEC-01…SEC-06 |
| 7 | observability | Logs, correlación, métricas, trazas, costo | OBS-01…OBS-06 |
| 8 | integration | Fixtures, harness, mock IA, pruebas de integración | INT-01…INT-09 |
| 9 | verification | Contrato OpenAPI, arquitectura, dataset IA, rendimiento, CI, DoD | VER-01…VER-06 |

---

## 2. Grafo de dependencias (Mermaid)

```mermaid
graph TD
    subgraph FND[1. foundation]
        FND01[FND-01 solución+proyectos]
        FND02[FND-02 paquetes]
        FND03[FND-03 Result/Error]
        FND04[FND-04 excepciones]
        FND05[FND-05 options config]
    end
    subgraph DOM[2. domain]
        DOM01[DOM-01 enums]
        DOM02[DOM-02 Money]
        DOM03[DOM-03 TransactionDate]
        DOM04[DOM-04 SemanticHash/IdempotencyKey]
        DOM05[DOM-05 ClassificationResult]
        DOM06[DOM-06 PolicyOutcome]
        DOM07[DOM-07 TransactionDraft]
        DOM08[DOM-08 Transaction]
        DOM09[DOM-09 Category]
        DOM10[DOM-10 eventos]
        DOM11[DOM-11 repos interfaces]
    end
    subgraph APP[3. application]
        APP01[APP-01 UoW/DbTx]
        APP02[APP-02 DTOs base]
        APP03[APP-03 DTOs draft/tx]
        APP04[APP-04 mappers]
        APP05[APP-05 IClassificationProvider]
        APP06[APP-06 schema validator]
        APP07[APP-07 política]
        APP08[APP-08 semantic hash svc]
        APP09[APP-09 idempotencia port]
        APP10[APP-10 usage port]
        APP11[APP-11 consent/FX ports]
        APP12[APP-12 Interpret]
        APP13[APP-13 Correct]
        APP14[APP-14 Confirm]
        APP15[APP-15 Reject]
        APP16[APP-16 Expire]
        APP17[APP-17 GetDraft]
        APP18[APP-18 GetTx]
        APP19[APP-19 ListTx]
    end
    subgraph INF[4. infrastructure]
        INF01[INF-01 UTC converter]
        INF02[INF-02 DbContext]
        INF03[INF-03 cfg ref tables]
        INF04[INF-04 cfg drafts]
        INF05[INF-05 cfg transactions]
        INF06[INF-06 cfg soporte]
        INF07[INF-07 UoW/DbTx impl]
        INF08[INF-08 repos draft/tx]
        INF09[INF-09 repos ref]
        INF10[INF-10 idem/usage store]
        INF11[INF-11 audit/outbox writer]
        INF12[INF-12 cipher/FX calc]
        INF13[INF-13 prompt builder]
        INF14[INF-14 IA adapter]
        INF15[INF-15 outbox dispatcher]
        INF16[INF-16 migración]
        INF17[INF-17 DI infra]
    end
    subgraph APIG[5. API]
        API01[API-01 Program base]
        API02[API-02 JWT auth]
        API03[API-03 ControllerBase]
        API04[API-04 exception mw]
        API05[API-05 ToProblemResult]
        API06[API-06 Idempotency filter]
        API07[API-07 DraftsController]
        API08[API-08 TransactionsController]
        API09[API-09 OpenAPI/Swagger]
    end
    subgraph SECG[6. security]
        SEC01[SEC-01 rate limit]
        SEC02[SEC-02 mass-assignment]
        SEC03[SEC-03 IDOR/404 tests]
        SEC04[SEC-04 prompt-injection tests]
        SEC05[SEC-05 payload/consent tests]
        SEC06[SEC-06 audit/outbox tests]
    end
    subgraph OBSG[7. observability]
        OBS01[OBS-01 logging/userIdHash]
        OBS02[OBS-02 correlation id]
        OBS03[OBS-03 metrics]
        OBS04[OBS-04 spans]
        OBS05[OBS-05 AI cost metrics]
        OBS06[OBS-06 log denylist test]
    end
    subgraph INTG[8. integration]
        INT01[INT-01 fixtures/seed]
        INT02[INT-02 harness]
        INT03[INT-03 mock IA]
        INT04[INT-04 funcional]
        INT05[INT-05 idempotencia]
        INT06[INT-06 persistencia]
        INT07[INT-07 concurrencia]
        INT08[INT-08 resiliencia]
        INT09[INT-09 autorización]
    end
    subgraph VERG[9. verification]
        VER01[VER-01 OpenAPI diff]
        VER02[VER-02 arch test]
        VER03[VER-03 dataset runner]
        VER04[VER-04 performance]
        VER05[VER-05 CI backend.yml]
        VER06[VER-06 DoD checklist]
    end

    FND01 --> FND02 --> FND03 --> FND04 --> FND05
    FND02 --> DOM01
    DOM01 --> DOM02 --> DOM03 --> DOM04 --> DOM05 --> DOM06
    DOM06 --> DOM07 --> DOM08 --> DOM09 --> DOM10 --> DOM11
    FND03 --> APP01
    DOM11 --> APP01 --> APP02 --> APP03 --> APP04
    DOM05 --> APP05 --> APP06 --> APP07 --> APP08
    APP04 --> APP09 --> APP10 --> APP11
    APP07 --> APP12
    APP11 --> APP12 --> APP13 --> APP14 --> APP15 --> APP16
    APP04 --> APP17 --> APP18 --> APP19
    DOM11 --> INF02
    FND05 --> INF02
    INF01 --> INF02 --> INF03 --> INF04 --> INF05 --> INF06
    APP01 --> INF07 --> INF08 --> INF09
    APP09 --> INF10
    APP10 --> INF10 --> INF11
    APP11 --> INF12
    APP05 --> INF13 --> INF14
    INF11 --> INF15
    INF06 --> INF16
    INF17 --> INF16
    INF08 --> INF17
    INF14 --> INF17
    FND05 --> API01 --> API02 --> API03 --> API04 --> API05 --> API06
    APP12 --> API07
    APP19 --> API08
    API06 --> API07 --> API08 --> API09
    INF17 --> API01
    API02 --> SEC01
    API07 --> SEC02
    OBS01 --> OBS02 --> OBS03 --> OBS04 --> OBS05
    API04 --> OBS02
    INF14 --> OBS05
    INT01 --> INT02 --> INT03 --> INT04
    API09 --> INT02
    INT03 --> INT05 --> INT06 --> INT07 --> INT08 --> INT09
    INT04 --> SEC03 --> SEC04 --> SEC05 --> SEC06
    OBS03 --> OBS06
    API09 --> VER01
    APP05 --> VER02
    INT03 --> VER03
    INT02 --> VER04
    VER05 --> VER01
    INT09 --> VER06
    SEC06 --> VER06
    VER03 --> VER06
```

---

## 3. Grupo 1 — foundation

### FND-01 — Crear solución y proyectos
- **Objetivo:** crear la solución .NET 8 y los 6 proyectos vacíos con las referencias correctas.
- **Contexto mínimo:** monorepo sin backend; layout STRICT de `.cursorrules`.
- **Decisiones:** BD-003 (monolito modular).
- **Leer:** DOC-RULES (Monorepo Filesystem Layout, Solution Layout, Project Dependency Rules).
- **Permitidos:** `backend/FinanceCore.sln`, `backend/src/FinanceCore.{Api,Application,Domain,Infrastructure}/*.csproj`, `backend/tests/FinanceCore.{UnitTests,IntegrationTests}/*.csproj`, un `.gitignore` en `backend/`.
- **Prohibidos:** todo código `.cs` de lógica (solo `Class1.cs` placeholder o ninguno); PROH-1..6 salvo lo permitido.
- **Dependencias:** ninguna.
- **Entradas:** layout de `.cursorrules`.
- **Salidas:** solución compilable vacía con referencias `Api→Application→Domain`, `Infrastructure→Application→Domain`, tests referencian sus SUT.
- **Reglas:** RG-1, RG-13; `Domain.csproj` NO referencia EF Core; `Api` NO referencia `Infrastructure` directamente (se añade en INF-17 vía DI project reference permitida por `.cursorrules`; aquí NO).
- **Pasos:** 1) `dotnet new sln`; 2) crear 4 proyectos src (`classlib` salvo Api `webapi` mínimo); 3) crear 2 test projects (`xunit`); 4) `dotnet sln add`; 5) `dotnet add reference` según reglas.
- **Pruebas:** `dotnet build` en verde (no hay unit tests aún; test projects compilan vacíos).
- **Aceptación:** el grafo de referencias coincide con `.cursorrules`; `Domain` sin dependencias.
- **DoD:** build verde; estructura de carpetas creada.
- **No hacer:** añadir paquetes NuGet (es FND-02); crear lógica.

### FND-02 — Fijar paquetes NuGet (versiones pinneadas)
- **Objetivo:** añadir los `PackageReference` con versiones exactas por proyecto.
- **Contexto mínimo:** tabla de versiones STRICT.
- **Decisiones:** BD-004 (Npgsql/EF 8).
- **Leer:** DOC-RULES (Pinned Versions).
- **Permitidos:** los 6 `*.csproj`.
- **Prohibidos:** código `.cs`; cambiar referencias de proyecto (FND-01).
- **Dependencias:** FND-01.
- **Entradas:** tabla de versiones.
- **Salidas:** MediatR 12, FluentValidation 11, EF Core + Npgsql 8, Swashbuckle 6 (Api), xUnit 2/Moq 4/FluentAssertions 6 (tests); Application con MediatR+FluentValidation; Infrastructure con EF+Npgsql.
- **Reglas:** RG-1; versiones exactas, sin rangos flotantes.
- **Pasos:** `dotnet add package` con `--version` por proyecto.
- **Pruebas:** `dotnet restore` y `dotnet build` en verde.
- **Aceptación:** versiones coinciden 1:1 con la tabla; ningún paquete extra.
- **DoD:** restore/build verdes.
- **No hacer:** añadir paquetes no listados (p. ej. AutoMapper, Serilog aquí; Serilog se decide en OBS-01 si aplica).

### FND-03 — `Result<T>` y `Error`
- **Objetivo:** implementar el patrón `Result<T>`/`Error` exacto de `.cursorrules`.
- **Contexto mínimo:** contrato de resultados de negocio.
- **Decisiones:** RG-6.
- **Leer:** DOC-RULES (Result<T> Pattern).
- **Permitidos:** `backend/src/FinanceCore.Application/Shared/Results/Result.cs`, `.../Results/Error.cs`.
- **Prohibidos:** middleware/HTTP (API-05).
- **Dependencias:** FND-02.
- **Entradas:** definición canónica.
- **Salidas:** `Result<T>` (Success/Failure), `Result` helpers, `Error` record con factorías `NotFound`, `Forbidden`, `Validation` y añadir factorías para los códigos de negocio del slice: `Conflict`, `TooManyRequests`, `ServiceUnavailable`, `UnprocessableEntity` (con `code` string estable).
- **Reglas:** RG-6, RG-8; `Error.Code` es string estable (usar los códigos de DOC-04 §8 como valores, p. ej. `not_found`, `idempotency_conflict`).
- **Pasos:** copiar patrón canónico; añadir factorías de códigos del slice con su `code`.
- **Pruebas:** unit en `UnitTests/Shared/ResultTests.cs`: Success/Failure y cada factoría produce el `code` esperado.
- **Aceptación:** compila; tests verdes; códigos coinciden con DOC-04 §8.
- **DoD:** build+test verdes.
- **No hacer:** mapear a HTTP aquí.

### FND-04 — Excepciones base
- **Objetivo:** `DomainException`, `AppException` (abstracta), `InvalidClaimException`.
- **Decisiones:** RG-6; BD-005/BD-006 (claim inválido → 401).
- **Leer:** DOC-RULES (Exception Model).
- **Permitidos:** `backend/src/FinanceCore.Domain/Shared/Errors/DomainException.cs`, `backend/src/FinanceCore.Application/Exceptions/AppException.cs`, `.../Exceptions/InvalidClaimException.cs`.
- **Prohibidos:** middleware (API-04).
- **Dependencias:** FND-03.
- **Entradas:** contrato canónico.
- **Salidas:** clases exactas de `.cursorrules`.
- **Reglas:** RG-6; `UnauthorizedAccessException` prohibida.
- **Pasos:** implementar clases; `InvalidClaimException` 401.
- **Pruebas:** unit mínimas de construcción/propiedades.
- **Aceptación:** compila; `AppException` abstracta con `StatusCode`/`ErrorType`.
- **DoD:** build+test verdes.
- **No hacer:** capturar excepciones (middleware).

### FND-05 — Opciones de configuración tipadas
- **Objetivo:** clases `Options` para valores de configuración del slice (sin secretos), enlazadas por sección.
- **Contexto mínimo:** valores parametrizables (no hardcode) exigidos por varias decisiones.
- **Decisiones:** BD-018 (timeout 8s, 1 retry, breaker), BD-019 (umbrales/rangos), BD-024 (límites), BD-025 (FX), SUP-003 (TTL 24h), BD-016 (retención).
- **Leer:** DOC-DEC (BD-018, BD-019, BD-024, BD-025), DOC-03 §11/§14/§15/§17, DOC-04 §10, DOC-05 §15.
- **Permitidos:** `backend/src/FinanceCore.Application/Shared/Configuration/*Options.cs` (p. ej. `PolicyOptions`, `AiProviderOptions`, `UsageLimitOptions`, `FxRateOptions`, `DraftLifecycleOptions`, `RetentionOptions`).
- **Prohibidos:** leer `IConfiguration` directamente en handlers; poner valores reales de secretos.
- **Dependencias:** FND-04.
- **Entradas:** umbrales y valores por defecto de la SPEC (0.80/0.85/0.70/0.50; 10M/100M COP; timeout 8s; retries 1; TTL 24h; límites 30/día, 60/mes; `FX_COP_USD_RATE`+`FX_RATE_VERSION`).
- **Salidas:** POCOs con propiedades y valores por defecto documentados; sin lógica.
- **Reglas:** RG-2, RG-8; valores por defecto = los de la SPEC; secretos (`OPENAI_API_KEY`) NO viven aquí (env var, RG-12).
- **Pasos:** definir un `Options` por área; propiedades tipadas (`long` para montos en cents).
- **Pruebas:** unit que valida valores por defecto esperados.
- **Aceptación:** cada umbral/valor de la SPEC tiene su propiedad; sin secretos.
- **DoD:** build+test verdes.
- **No hacer:** registrar en DI (eso en API-01/INF-17); leer env vars aquí.

---

## 4. Grupo 2 — domain

### DOM-01 — Enums de dominio
- **Objetivo:** enums del slice.
- **Decisiones:** BD-001, BD-019, BD-020.
- **Leer:** DOC-02 §3.4/§8, DOC-03 §7.
- **Permitidos:** `backend/src/FinanceCore.Domain/Transactions/TransactionType.cs`, `.../TransactionDrafts/DraftStatus.cs`, `.../TransactionDrafts/ConfirmationMode.cs`, `.../TransactionDrafts/PolicyOutcomeKind.cs`, `.../Transactions/TransactionDateSource.cs`.
- **Prohibidos:** enum `intent` de IA (vive en Application con el contrato IA, APP-05/06).
- **Dependencias:** FND-02.
- **Entradas:** valores de estados/enums de DOC-02.
- **Salidas:** `TransactionType {Expense}`; `DraftStatus {Received,Interpreted,NeedsClarification,AwaitingConfirmation,Confirmed,RejectedByUser,RejectedByPolicy,Expired,Failed}`; `ConfirmationMode {Normal,Reinforced}`; `PolicyOutcomeKind {AwaitConfirmation,AwaitReinforcedConfirmation,NeedsClarification,RejectByPolicy}`; `TransactionDateSource {Explicit,Inferred,Defaulted}`.
- **Reglas:** RG-2; nombres PascalCase idénticos a la SPEC.
- **Pasos:** crear cada enum.
- **Pruebas:** unit trivial que verifica presencia/orden estable de valores.
- **Aceptación:** valores 1:1 con DOC-02.
- **DoD:** build+test verdes.
- **No hacer:** añadir estados fuera de alcance (ingresos, transfer).

### DOM-02 — Value object `Money`
- **Objetivo:** `Money` inmutable con invariantes.
- **Decisiones:** BD-025; DINV-005.
- **Leer:** DOC-RULES (Money Value Object), DOC-02 §4.3, DOC-DEC (BD-025).
- **Permitidos:** `backend/src/FinanceCore.Domain/Shared/ValueObjects/Money.cs`; test `UnitTests/Domain/MoneyTests.cs`.
- **Prohibidos:** EF config (INF-05); mapper (APP-04).
- **Dependencias:** DOM-01, FND-04.
- **Entradas:** contrato de `.cursorrules`.
- **Salidas:** record `Money(AmountCents, Currency, NormalizedAmountCents?)`; valida `AmountCents>=0`, moneda 3 letras; `Currency` en mayúsculas.
- **Reglas:** RG-3; lanza `DomainException`.
- **Pasos:** implementar record + guards.
- **Pruebas:** monto negativo/moneda inválida → `DomainException`; caso válido; normalized por defecto = amount (TEST-DOM-002 parcial).
- **Aceptación:** invariantes cubiertas por tests.
- **DoD:** build+test verdes.
- **No hacer:** validar `>0` aquí (el `>0` de gasto confirmado lo exige la factoría de `Transaction`).

### DOM-03 — Value object `TransactionDate`
- **Objetivo:** `TransactionDate {OccurredAt(UTC), Source}`.
- **Decisiones:** DINV-006.
- **Leer:** DOC-02 §3.4/§4.
- **Permitidos:** `.../Domain/Transactions/TransactionDate.cs`; test `UnitTests/Domain/TransactionDateTests.cs`.
- **Dependencias:** DOM-01.
- **Salidas:** VO que exige offset cero; `Source` del enum.
- **Reglas:** RG-4; `DomainException` si offset ≠ 0.
- **Pruebas:** offset no-UTC → `DomainException` (TEST-DOM-004).
- **Aceptación:** invariante UTC verificada.
- **DoD:** build+test verdes.
- **No hacer:** convertir zonas horarias (eso es del prompt/IA en app).

### DOM-04 — VOs `SemanticHash` e `IdempotencyKey`
- **Objetivo:** dos value objects de string validados.
- **Decisiones:** BD-011, BD-010.
- **Leer:** DOC-02 §3.4.
- **Permitidos:** `.../Domain/TransactionDrafts/SemanticHash.cs`, `.../IdempotencyKey.cs`; tests.
- **Dependencias:** DOM-01.
- **Salidas:** `SemanticHash{Value}` (SHA-256 hex); `IdempotencyKey{Value}` (16–128 chars).
- **Reglas:** RG-2; `DomainException` en formato inválido. La **fórmula** del hash NO se calcula aquí (APP-08); este VO solo encapsula el valor.
- **Pruebas:** longitudes límite de `IdempotencyKey`; hex de `SemanticHash`.
- **Aceptación:** validaciones cubiertas.
- **DoD:** build+test verdes.
- **No hacer:** calcular el hash ni consultar repos.

### DOM-05 — VO `ClassificationResult`
- **Objetivo:** representar la salida de IA ya validada.
- **Decisiones:** BD-007; DINV-004.
- **Leer:** DOC-02 §3.4, DOC-03 §6 (campos y tipos).
- **Permitidos:** `.../Domain/Classifications/ClassificationResult.cs` (+ tipos anidados `AmountExtraction`, `DateExtraction`, `CategoryExtraction`); test de construcción.
- **Prohibidos:** validación JSON Schema (APP-06); llamada al proveedor (INF-14).
- **Dependencias:** DOM-02, DOM-03.
- **Salidas:** VO inmutable con `Intent`, `CategoryCode?`, `Amount?`, `OccurredAt?`, confidencias por campo, `OverallConfidence`, `MissingFields`, `Ambiguities`.
- **Reglas:** RG-2; sin lógica de decisión (eso es política, APP-07).
- **Pruebas:** construcción con campos nulos permitida.
- **Aceptación:** estructura 1:1 con DOC-03 §6.
- **DoD:** build+test verdes.
- **No hacer:** decidir desenlace ni persistir.

### DOM-06 — VO `PolicyOutcome`
- **Objetivo:** resultado determinista de la política.
- **Decisiones:** BD-019; DINV-015.
- **Leer:** DOC-02 §3.4, DOC-03 §11/§12.
- **Permitidos:** `.../Domain/TransactionDrafts/PolicyOutcome.cs`; test.
- **Dependencias:** DOM-01.
- **Salidas:** `PolicyOutcome {Kind: PolicyOutcomeKind, ReasonCode: string}`.
- **Reglas:** RG-2; `ReasonCode` de la tabla de decisión (DOC-03 §12).
- **Pruebas:** construcción por cada `Kind`.
- **Aceptación:** VO usable por la política y por el draft.
- **DoD:** build+test verdes.
- **No hacer:** implementar la lógica de decisión.

### DOM-07 — Agregado `TransactionDraft`
- **Objetivo:** raíz de agregado con factoría y transiciones/guardas de estado.
- **Decisiones:** BD-009, BD-012, BD-020; DINV-010/011.
- **Leer:** DOC-02 §3.1/§4.1/§6/§8, DOC-DEC (BD-009, BD-012, BD-020).
- **Permitidos:** `.../Domain/TransactionDrafts/TransactionDraft.cs`; test `UnitTests/Domain/TransactionDraftTests.cs`.
- **Prohibidos:** EF config (INF-04); repositorio (DOM-11/INF-08).
- **Dependencias:** DOM-04, DOM-05, DOM-06.
- **Entradas:** máquina de estados DST-001…DST-011.
- **Salidas:** propiedades con setters privados; ctor privado (EF); factoría `Create(...)` (→ `Received`); métodos de transición: `ApplyInterpretation`, `EvaluatePolicyResult`, `Correct`, `Confirm`, `RejectByUser`, `Expire`, `MarkFailed`; cada método valida el estado origen y lanza `DomainException`/marca error de estado según guardas.
- **Reglas:** RG-6, RG-8; estados terminales sin salida (DINV-010); expirado no confirmable (DINV-011). Métodos ≤40 líneas: si excede, dividir por transición en archivo parcial `TransactionDraft.Transitions.cs`.
- **Pasos:** definir atributos (DOC-02 §4.1); implementar factoría y transiciones con guardas.
- **Pruebas:** cada transición válida cambia estado; transición desde estado terminal falla; expirado no confirma (TEST-DOM-003).
- **Aceptación:** las 11 transiciones y guardas verificadas por unit tests.
- **DoD:** build+test verdes.
- **No hacer:** emitir eventos a un bus (solo exponer intención; el outbox lo hace la app/infra); tocar saldo.

### DOM-08 — Agregado `Transaction`
- **Objetivo:** gasto confirmado inmutable con factoría.
- **Decisiones:** BD-001, BD-013, BD-014; DINV-005/006/007/012.
- **Leer:** DOC-02 §3.2/§4.2, DOC-RULES (Entity Design).
- **Permitidos:** `.../Domain/Transactions/Transaction.cs`; test.
- **Dependencias:** DOM-02, DOM-03.
- **Salidas:** entidad con `Create(...)` que valida `AmountCents>0`, `Currency=COP`, UTC; `Type=Expense`; `SourceDraftId`; `IsReversed=false`; sin métodos de edición/borrado.
- **Reglas:** RG-3, RG-4; `DomainException` en invariantes; inmutable (DINV-012).
- **Pruebas:** monto ≤0/moneda/UTC inválidos → `DomainException`; caso válido.
- **Aceptación:** invariantes DINV-005/006 cubiertas.
- **DoD:** build+test verdes.
- **No hacer:** métodos `Update`/`Delete`; lógica de reversión.

### DOM-09 — Entidad `Category`
- **Objetivo:** entidad de referencia de catálogo.
- **Decisiones:** SUP-002.
- **Leer:** DOC-02 §3.3, DOC-05 §2.3.
- **Permitidos:** `.../Domain/Categories/Category.cs`; test mínimo.
- **Dependencias:** DOM-01.
- **Salidas:** `Category {Id, Code, DisplayName, CountryCode, IsActive, Version}`; constante con los 10 códigos y `OTHER`.
- **Reglas:** RG-2.
- **Pruebas:** catálogo contiene los 10 códigos y `OTHER`.
- **Aceptación:** códigos 1:1 con DOC-03/DOC-05.
- **DoD:** build+test verdes.
- **No hacer:** entidad `Merchant` (BD-023).

### DOM-10 — Eventos de dominio (records)
- **Objetivo:** definir EVT-001…EVT-011 como records de dominio.
- **Decisiones:** BD-021; catálogo DOC-04 §14/§15.
- **Leer:** DOC-02 §7, DOC-04 §14/§15.
- **Permitidos:** `.../Domain/TransactionDrafts/Events/*.cs` (un archivo por evento) + interfaz marcador `IDomainEvent`.
- **Prohibidos:** outbox/serialización (INF-11); envelope técnico (INF-11).
- **Dependencias:** DOM-01.
- **Salidas:** 11 records con campos mínimos de payload (DOC-04 §15) sin token ni texto completo.
- **Reglas:** RG-2; nombres exactos (EVT-007 = `TransactionInterpretationRejected`, provisional BD-020).
- **Pruebas:** unit de construcción por evento (payload mínimo).
- **Aceptación:** 11 eventos 1:1 con el catálogo.
- **DoD:** build+test verdes.
- **No hacer:** publicar eventos.

### DOM-11 — Interfaces de repositorio
- **Objetivo:** contratos de repositorio en Domain.
- **Decisiones:** BD-015; RG-10.
- **Leer:** DOC-RULES (Data Access Strategy, CancellationToken Forwarding), DOC-05 §8.
- **Permitidos:** `.../Domain/{TransactionDrafts,Transactions,Categories,Users,FinancialAccounts}/I*Repository.cs`.
- **Dependencias:** DOM-07, DOM-08, DOM-09.
- **Salidas:** `ITransactionDraftRepository` (GetByIdAsync(userId,id,ct), GetActiveBySemanticHashAsync, Add, Update), `ITransactionRepository` (GetById(userId,id), GetByUserPaged, Add), `ICategoryRepository`, `IUserRepository` (consentimiento, país), `IFinancialAccountRepository` (default account). Todos con `userId` y `CancellationToken`.
- **Reglas:** RG-5, RG-10; sin `IQueryable`.
- **Pruebas:** no aplica (interfaces); build.
- **Aceptación:** firmas incluyen `userId` y `CancellationToken`.
- **DoD:** build verde.
- **No hacer:** implementar (INF-08/09); repositorio genérico.

---

## 5. Grupo 3 — application

### APP-01 — `IUnitOfWork` e `IDbTransaction`
- **Objetivo:** puertos de transacción/persistencia.
- **Decisiones:** BD-021; RG-10.
- **Leer:** DOC-RULES (IDbTransaction for multi-repository).
- **Permitidos:** `.../Application/Shared/IUnitOfWork.cs`, `.../Shared/IDbTransaction.cs`.
- **Dependencias:** FND-03, DOM-11.
- **Salidas:** interfaces canónicas con `CancellationToken`.
- **Reglas:** RG-5.
- **Pruebas:** build.
- **Aceptación:** firmas 1:1 con `.cursorrules`.
- **DoD:** build verde.
- **No hacer:** implementar (INF-07).

### APP-02 — DTOs base
- **Objetivo:** `MoneyDto`, `PaginationMeta`, `PagedResultDto<T>`.
- **Decisiones:** contrato de dinero/paginación.
- **Leer:** DOC-RULES (Money DTO, Pagination), DOC-04 §6.3.
- **Permitidos:** `.../Application/Shared/Dtos/MoneyDto.cs`, `.../Dtos/PaginationMeta.cs`, `.../Dtos/PagedResultDto.cs`.
- **Dependencias:** APP-01.
- **Salidas:** `MoneyDto{Value,NormalizedValue,Currency}`; `PagedResultDto{Data,Meta}`.
- **Reglas:** RG-3; `Value` en cents.
- **Pruebas:** build; snapshot trivial.
- **Aceptación:** campos 1:1 con DOC-04.
- **DoD:** build verde.
- **No hacer:** mapear (APP-04).

### APP-03 — DTOs de draft y transaction
- **Objetivo:** `TransactionDto`, `TransactionProposalDto`, `TransactionDraftDto`.
- **Leer:** DOC-04 §6.1/§6.2.
- **Permitidos:** `.../Application/Transactions/TransactionDto.cs`, `.../TransactionDrafts/TransactionProposalDto.cs`, `.../TransactionDrafts/TransactionDraftDto.cs`.
- **Dependencias:** APP-02.
- **Salidas:** DTOs con campos exactos de DOC-04 §6 (`status`, `requiredAction`, `confirmationMode`, `proposal`, `message`, `reasonCode`, `expiresAt`).
- **Reglas:** RG-9; enums como string en el contrato.
- **Pruebas:** build.
- **Aceptación:** 1:1 con DOC-04 §6.
- **DoD:** build verde.
- **No hacer:** exponer campos internos (semantic hash, original text).

### APP-04 — Mappers
- **Objetivo:** `MoneyMapper`, `TransactionMapper`, `DraftMapper`.
- **Decisiones:** RG-9.
- **Leer:** DOC-RULES (MoneyMapper), DOC-04 §6.
- **Permitidos:** `.../Application/Shared/Mappers/MoneyMapper.cs`, `.../Transactions/TransactionMapper.cs`, `.../TransactionDrafts/DraftMapper.cs`; tests.
- **Dependencias:** APP-03, DOM-07, DOM-08.
- **Salidas:** mapeos Domain→DTO explícitos; `MoneyMapper.ToDomain/ToDto`.
- **Reglas:** RG-9; sin AutoMapper.
- **Pruebas:** round-trip Money; draft→DTO no filtra `original_text`/`semantic_hash`.
- **Aceptación:** DTO no contiene campos sensibles.
- **DoD:** build+test verdes.
- **No hacer:** lógica de negocio en mappers.

### APP-05 — Puerto `IClassificationProvider` y contratos
- **Objetivo:** puerto de IA + `ClassificationRequest` + `ClassificationRawResult` + enum `intent`.
- **Decisiones:** BD-007, BD-016, BD-018.
- **Leer:** DOC-03 §3/§4/§7.
- **Permitidos:** `.../Application/Shared/Classifications/IClassificationProvider.cs`, `.../Classifications/ClassificationRequest.cs`, `.../Classifications/ClassificationRawResult.cs`, `.../Classifications/ExpenseIntent.cs`.
- **Prohibidos:** implementación concreta (INF-14).
- **Dependencias:** DOM-05.
- **Salidas:** puerto `ExtractExpenseAsync(request, ct)`; request con solo `schemaVersion, locale, countryCode, allowedCategories, referenceDate, userText`.
- **Reglas:** RG-5; puerto no expone repos/DbContext/UserId/saldos.
- **Pruebas:** build; test de arquitectura pendiente (VER-02).
- **Aceptación:** request minimizado 1:1 con DOC-03 §4.
- **DoD:** build verde.
- **No hacer:** incluir `UserId`/token en el request.

### APP-06 — Validador de salida IA (JSON Schema) → `ClassificationResult`
- **Objetivo:** validar `ClassificationRawResult` contra el JSON Schema `ExpenseExtractionResult 1.0` (falla cerrada) y construir `ClassificationResult` o devolver `ai_output_invalid`.
- **Decisiones:** BD-007; DINV-004.
- **Leer:** DOC-03 §6/§9/§10, DOC-06 (SEC-REQ-014).
- **Permitidos:** `.../Application/Classifications/AiSchemaValidator.cs`, recurso embebido `.../Classifications/expense-extraction-result-1.0.schema.json`, `.../Classifications/ClassificationResultFactory.cs`; tests; añadir un único paquete de validación JSON Schema al `Application.csproj`.
- **Prohibidos:** reparación heurística (MF-003); reintento (INF-14).
- **Dependencias:** APP-05.
- **Salidas:** `Result<ClassificationResult>`; secuencia VAL-AI-001…005.
- **Reglas:** RG-6; versión desconocida → inválido; `additionalProperties:false`.
- **Pruebas:** BAD-1/2/3 → `ai_output_invalid`; OK-1 → `ClassificationResult` (TEST-AI-001 unit).
- **Aceptación:** falla cerrada demostrada.
- **DoD:** build+test verdes.
- **No hacer:** decidir desenlace (APP-07).

### APP-07 — Servicio de política determinista de confianza
- **Objetivo:** implementar la tabla de decisión (casos 1–12) → `PolicyOutcome`.
- **Decisiones:** BD-019, BD-025; DINV-013/015.
- **Leer:** DOC-03 §11/§12/§13, FND-05 (`PolicyOptions`).
- **Permitidos:** `.../Application/TransactionDrafts/Policy/ConfidencePolicy.cs`, `.../Policy/IConfidencePolicy.cs`; test `UnitTests/Application/ConfidencePolicyTests.cs`.
- **Prohibidos:** consulta a repos salvo señal de duplicado (que se inyecta como bool ya calculado por APP-08); llamada a IA.
- **Dependencias:** APP-06, DOM-06.
- **Entradas:** `ClassificationResult`, flag `semanticDuplicateExists`, `PolicyOptions`.
- **Salidas:** `PolicyOutcome` con `Kind`+`ReasonCode` según orden exacto de casos.
- **Reglas:** RG-8; umbrales desde `PolicyOptions` (no hardcode); orden de evaluación idéntico a §12.
- **Pruebas:** parametrizada por caso 1–12 (TEST-POL-001), incluyendo unsupported_currency, amount_out_of_range, reinforced.
- **Aceptación:** los 12 casos producen el `ReasonCode`/`Kind` esperados.
- **DoD:** build+test verdes.
- **No hacer:** calcular el hash; consultar la BD.

### APP-08 — Servicio de cálculo de `SemanticHash`
- **Objetivo:** calcular el hash determinista y detectar duplicado por repositorio del propio usuario.
- **Decisiones:** BD-011; DINV-013.
- **Leer:** DOC-DEC (BD-011), DOC-06 (SEC-REQ-033), DOC-05 §2.4 (índice).
- **Permitidos:** `.../Application/TransactionDrafts/Duplicates/SemanticHashCalculator.cs` (+ interfaz), `.../Duplicates/IDuplicateDetector.cs` (+ impl que usa `ITransactionDraftRepository`/`ITransactionRepository`); tests.
- **Dependencias:** DOM-04, DOM-11.
- **Entradas:** `userId, amountCents, occurredAt(fecha), descripción`.
- **Salidas:** `SemanticHash` (SHA-256, NFD+minúsculas+colapso de espacios); `bool` de match en ventana configurable (24h por defecto, `PolicyOptions`).
- **Reglas:** RG-8; normalización exacta; solo datos del propio usuario.
- **Pruebas:** dos entradas equivalentes → mismo hash; normalización aplicada; match ignora hint IA (TEST-POL-002).
- **Aceptación:** determinismo verificado.
- **DoD:** build+test verdes.
- **No hacer:** similitud difusa; usar la señal del LLM.

### APP-09 — Puerto de idempotencia
- **Objetivo:** `IIdempotencyStore` + helper de replay.
- **Decisiones:** BD-010; DINV-008/009.
- **Leer:** DOC-04 §4, DOC-05 §2.6/§10.
- **Permitidos:** `.../Application/Shared/Idempotency/IIdempotencyStore.cs`, `.../Idempotency/IdempotencyRequest.cs`.
- **Prohibidos:** implementación (INF-10).
- **Dependencias:** APP-04.
- **Salidas:** contrato `TryBegin/GetPrevious/SaveSnapshot` por `(userId, route, key, requestHash)`; distingue replay vs conflicto.
- **Reglas:** RG-5.
- **Pruebas:** build.
- **Aceptación:** contrato cubre IDEM-002/003/004.
- **DoD:** build verde.
- **No hacer:** implementar SQL.

### APP-10 — Puerto de contadores de uso
- **Objetivo:** `IUsageCounterStore` + servicio de verificación de límites.
- **Decisiones:** BD-024.
- **Leer:** DOC-04 §10, DOC-05 §2.7, DOC-06 (SEC-REQ-017/018).
- **Permitidos:** `.../Application/Shared/Usage/IUsageCounterStore.cs`, `.../Usage/UsageLimitService.cs`; test.
- **Dependencias:** APP-09.
- **Salidas:** verificación/incremento atómico de `interpretations` (día) y `confirmations` (mes); errores `interpretation_limit_reached`/`usage_limit_reached`.
- **Reglas:** RG-6; límites desde `UsageLimitOptions`.
- **Pruebas:** unit con store mock: excede → `Result.Failure` correcto.
- **Aceptación:** conteo al interpretar y al confirmar (LIM-005).
- **DoD:** build+test verdes.
- **No hacer:** implementar el store (INF-10).

### APP-11 — Puertos de consentimiento y FX
- **Objetivo:** gate de consentimiento + cálculo de `NormalizedAmountCents`.
- **Decisiones:** BD-017, BD-025.
- **Leer:** DOC-DEC (BD-017, BD-025), DOC-04 §8 (`consent_required`).
- **Permitidos:** `.../Application/Shared/Consent/IConsentGate.cs`, `.../Fx/INormalizedAmountCalculator.cs`; test del gate.
- **Dependencias:** APP-10, DOM-11.
- **Salidas:** `IConsentGate.IsGranted(userId,ct)`; `INormalizedAmountCalculator.ToUsdCents(amountCents,currency)` con tasa fija versionada.
- **Reglas:** RG-6; sin consentimiento → `consent_required` (403).
- **Pruebas:** gate: sin consentimiento → false.
- **Aceptación:** contratos usables por APP-12/APP-14.
- **DoD:** build+test verdes.
- **No hacer:** llamar al proveedor FX dinámico (diferido).

### APP-12 — Comando `InterpretExpenseText`
- **Objetivo:** orquestar interpret→apply→policy (crea/recupera draft, valida consentimiento y límite, invoca IA, valida schema, aplica política, persiste, encola eventos).
- **Decisiones:** BD-006/007/009/010/017/018/019/024; DST-001/002/004/005/006.
- **Leer:** DOC-02 §6/§8, DOC-03 §10/§11, DOC-04 §1/§5.1/§7/§11, DOC-08 §11.
- **Permitidos:** `.../Application/TransactionDrafts/Commands/InterpretExpenseText/{Command,Handler,Validator}.cs`; test `UnitTests/Application/InterpretExpenseTextHandlerTests.cs`.
- **Prohibidos:** acceso a HTTP/controllers; DbContext directo.
- **Dependencias:** APP-06, APP-07, APP-08, APP-11, DOM-07, DOM-10.
- **Entradas:** `text`, `CallerId` (del token), `IdempotencyKey`.
- **Salidas:** `Result<TransactionDraftDto>`; draft en estado según política; eventos EVT-001/002/003/004/007 según camino; auditoría (vía puerto).
- **Reglas:** RG-1/5/6; `UserId` solo del `CallerId`; falla cerrada; timeout/breaker gestionados en INF-14 (aquí solo se consume el puerto). El handler llama `IUnitOfWork.SaveChangesAsync`.
- **Pasos:** validar consentimiento → límite interpretaciones → idempotencia → crear draft → IA → schema → política → persistir + auditoría + outbox → mapear DTO.
- **Pruebas:** con mocks: happy path AwaitingConfirmation; consentimiento ausente → `consent_required`; schema inválido → `ai_output_invalid`; unsupported_currency → `RejectedByPolicy`.
- **Aceptación:** cubre SCN-001/019/021/025 a nivel unit; no persiste en fallo de IA.
- **DoD:** build+test verdes.
- **No hacer:** confirmar; llamar HTTP; incluir MarkFailed de timeout aquí más allá de mapear el resultado del puerto.

### APP-13 — Comando `CorrectDraft`
- **Objetivo:** aplicar corrección (PATCH) y recalcular propuesta.
- **Decisiones:** BD-012; DST-007/008; EVT-010.
- **Leer:** DOC-02 §6/§8, DOC-04 §5.2, DOC-08 §12 (ALT-005).
- **Permitidos:** `.../Application/TransactionDrafts/Commands/CorrectDraft/{Command,Handler,Validator}.cs`; test.
- **Dependencias:** APP-08, APP-11, DOM-07.
- **Entradas:** `draftId`, `CallerId`, campos opcionales (al menos uno), `IdempotencyKey`.
- **Salidas:** `Result<TransactionDraftDto>`; recalcula `SemanticHash`; audita; EVT-010; draft `Confirmed` → `operation_not_supported`.
- **Reglas:** RG-6; ownership → `not_found`; `additionalProperties` se garantiza en API (SEC-02) pero el handler no acepta `userId/status/id`.
- **Pruebas:** corrección válida recalcula; en `Confirmed` → error; recurso ajeno → `not_found`.
- **Aceptación:** SCN-012/028 a nivel unit.
- **DoD:** build+test verdes.
- **No hacer:** permitir corrección tras confirmar.

### APP-14 — Comando `ConfirmExpense`
- **Objetivo:** confirmar el draft creando exactamente un `Transaction` de forma atómica.
- **Decisiones:** BD-009/010/019/021/024/025; DST-009; DINV-007/011.
- **Leer:** DOC-02 §6/§8/§11, DOC-04 §5.3/§7, DOC-05 §14, DOC-08 §11.
- **Permitidos:** `.../Application/TransactionDrafts/Commands/ConfirmExpense/{Command,Handler,Validator}.cs`; test.
- **Dependencias:** APP-10, APP-11, DOM-07, DOM-08, INF-07 (contrato UoW ya en APP-01).
- **Entradas:** `draftId`, `CallerId`, `confirmationMode`, `IdempotencyKey`.
- **Salidas:** `Result<TransactionDto>`; una sola transacción DB (transaction + draft→Confirmed + audit + outbox EVT-005 + usage + idempotency snapshot); `reinforced_confirmation_required` si aplica; `draft_expired`, `usage_limit_reached`.
- **Reglas:** RG-5; usar `IUnitOfWork.BeginTransactionAsync`; barrera final unique `source_draft_id` (INF-05).
- **Pruebas:** confirmación normal crea 1 transaction; modo normal cuando exige reforzada → 422; expirado → `draft_expired`; límite → `usage_limit_reached`.
- **Aceptación:** SCN-011/017/025/027 a nivel unit.
- **DoD:** build+test verdes.
- **No hacer:** crear dos transactions; confirmar sin ownership.

### APP-15 — Comando `RejectByUser`
- **Objetivo:** rechazo del draft por el usuario.
- **Decisiones:** BD-009; DST-010; EVT-006.
- **Leer:** DOC-02 §6/§8, DOC-04 §5.4.
- **Permitidos:** `.../Application/TransactionDrafts/Commands/RejectByUser/{Command,Handler}.cs`; test.
- **Dependencias:** DOM-07, DOM-10.
- **Salidas:** draft `RejectedByUser`, sin transaction; audita; EVT-006.
- **Reglas:** RG-6; ownership → `not_found`.
- **Pruebas:** rechazo válido; sin transaction; ajeno → `not_found` (SCN-013).
- **Aceptación:** VAL-005 parcial.
- **DoD:** build+test verdes.
- **No hacer:** afectar ledger.

### APP-16 — Comando interno `ExpireDraft`
- **Objetivo:** expirar drafts vencidos (proceso interno).
- **Decisiones:** SUP-003; DST-011; DINV-011; CC-005.
- **Leer:** DOC-02 §6/§8/§11, DOC-04 §1 (nota interna).
- **Permitidos:** `.../Application/TransactionDrafts/Commands/ExpireDraft/{Command,Handler}.cs`; test.
- **Dependencias:** DOM-07.
- **Salidas:** draft no terminal con `ExpiresAt<now` → `Expired`; EVT-011; idempotente ante `Confirmed`.
- **Reglas:** RG-5.
- **Pruebas:** expira vencido; no aplica a `Confirmed`.
- **Aceptación:** CC-005 verificada a nivel unit.
- **DoD:** build+test verdes.
- **No hacer:** exponer endpoint (es interno; el scheduler se decide en infra/ops, fuera de esta tarea).

### APP-17 — Query `GetTransactionDraftById`
- **Objetivo:** consulta de draft propio.
- **Decisiones:** BD-015; DINV-003.
- **Leer:** DOC-04 §1/§6.1, DOC-06 (SEC-REQ-005).
- **Permitidos:** `.../Application/TransactionDrafts/Queries/GetTransactionDraftById/{Query,Handler}.cs`; test.
- **Dependencias:** APP-04, DOM-11.
- **Salidas:** `Result<TransactionDraftDto>`; ajeno/inexistente → `not_found`.
- **Reglas:** RG-10; filtro por `(userId,id)`.
- **Pruebas:** propio → OK; ajeno → `not_found`.
- **Aceptación:** 404 uniforme.
- **DoD:** build+test verdes.
- **No hacer:** exponer campos sensibles.

### APP-18 — Query `GetTransactionById`
- **Objetivo:** consulta de gasto propio.
- **Decisiones:** BD-015.
- **Leer:** DOC-04 §6.2.
- **Permitidos:** `.../Application/Transactions/Queries/GetTransactionById/{Query,Handler}.cs`; test.
- **Dependencias:** APP-04, DOM-11.
- **Salidas:** `Result<TransactionDto>`; ajeno → `not_found`.
- **Reglas:** RG-10.
- **Pruebas:** propio OK; ajeno `not_found` (SCN-029/030).
- **Aceptación:** 404 uniforme.
- **DoD:** build+test verdes.
- **No hacer:** paginar aquí.

### APP-19 — Query `GetTransactionsByUser` (paginada)
- **Objetivo:** consulta por periodo paginada.
- **Decisiones:** BD-015; paginación `.cursorrules`.
- **Leer:** DOC-04 §5.5/§6.3, DOC-RULES (Pagination).
- **Permitidos:** `.../Application/Transactions/Queries/GetTransactionsByUser/{Query,Handler,Validator}.cs`; test.
- **Dependencias:** APP-02, APP-04, DOM-11.
- **Entradas:** `from`, `to` (obligatorios), `page`, `pageSize` (≤100).
- **Salidas:** `Result<PagedResultDto<TransactionDto>>`; `pageSize>100` → validación 422.
- **Reglas:** RG-10; default pageSize 20.
- **Pruebas:** paginación correcta; pageSize>100 → error (SCN-031/038).
- **Aceptación:** meta tipada.
- **DoD:** build+test verdes.
- **No hacer:** dump sin filtro de fechas.

---

## 6. Grupo 4 — infrastructure

### INF-01 — `DateTimeOffsetUtcConverter`
- **Objetivo:** converter EF exacto de `.cursorrules`.
- **Decisiones:** DINV-006.
- **Leer:** DOC-RULES (DateTimeOffsetUtcConverter).
- **Permitidos:** `.../Infrastructure/Persistence/Converters/DateTimeOffsetUtcConverter.cs`; test.
- **Dependencias:** FND-02.
- **Salidas:** converter canónico.
- **Reglas:** RG-4.
- **Pruebas:** round-trip conserva UTC.
- **Aceptación:** implementación 1:1.
- **DoD:** build+test verdes.
- **No hacer:** registrar aún (INF-02).

### INF-02 — `FinanceCoreDbContext`
- **Objetivo:** DbContext con `ConfigureConventions` (converter global) y `DbSet`s.
- **Decisiones:** BD-004; DINV-006.
- **Leer:** DOC-RULES (DbContext conventions), DOC-05 §1.
- **Permitidos:** `.../Infrastructure/Persistence/FinanceCoreDbContext.cs`.
- **Dependencias:** INF-01, DOM-07/08/09.
- **Salidas:** DbContext con `DbSet` de todas las tablas; converter global de `DateTimeOffset`; aplica configuraciones por ensamblado.
- **Reglas:** RG-1; DbContext solo en Infrastructure.
- **Pruebas:** build; instanciación en memoria.
- **Aceptación:** convención UTC registrada.
- **DoD:** build verde.
- **No hacer:** configuraciones por entidad (INF-03..06); migración (INF-16).

### INF-03 — Configs EF de tablas de referencia
- **Objetivo:** `users`, `financial_accounts`, `categories`.
- **Decisiones:** BD-017, BD-025, SUP-001/002.
- **Leer:** DOC-05 §2.1/§2.2/§2.3.
- **Permitidos:** `.../Infrastructure/Persistence/{Users,FinancialAccounts,Categories}/*Configuration.cs`.
- **Dependencias:** INF-02.
- **Salidas:** columnas, tipos, checks e índices de DOC-05 (incluye consentimiento y unique parcial de cuenta por defecto).
- **Reglas:** RG-4; snake_case; sin anotaciones en dominio.
- **Pruebas:** build; validación de modelo EF.
- **Aceptación:** columnas/índices 1:1 con DOC-05.
- **DoD:** build verde.
- **No hacer:** entidad Merchant.

### INF-04 — Config EF `transaction_drafts`
- **Objetivo:** mapear el draft con índices/uniques/checks.
- **Decisiones:** BD-010/016/020.
- **Leer:** DOC-05 §2.4.
- **Permitidos:** `.../Infrastructure/Persistence/TransactionDrafts/TransactionDraftConfiguration.cs`.
- **Dependencias:** INF-02.
- **Salidas:** `original_text_encrypted` bytea, `classification_json` jsonb, unique `(user_id, idempotency_key)`, índices, check de estados.
- **Reglas:** RG-4; `row_version` concurrencia optimista.
- **Pruebas:** validación de modelo.
- **Aceptación:** unique e índices 1:1.
- **DoD:** build verde.
- **No hacer:** cifrado (INF-12).

### INF-05 — Config EF `transactions`
- **Objetivo:** mapear el ledger con `Money` owned y barrera anti-duplicado.
- **Decisiones:** BD-010/013/025; DINV-007.
- **Leer:** DOC-05 §2.5, DOC-RULES (Money EF config).
- **Permitidos:** `.../Infrastructure/Persistence/Transactions/TransactionConfiguration.cs`.
- **Dependencias:** INF-02.
- **Salidas:** `OwnsOne(Amount)` con columnas cents/normalized/currency; **unique `source_draft_id`**; checks `amount_cents>0`, `type='Expense'`, `currency='COP'`; columnas de reversión reservadas.
- **Reglas:** RG-3.
- **Pruebas:** validación de modelo; unique presente.
- **Aceptación:** unique `source_draft_id` y Money owned correctos.
- **DoD:** build verde.
- **No hacer:** lógica de reversión.

### INF-06 — Configs EF de soporte
- **Objetivo:** `idempotency_records`, `usage_counters`, `audit_entries`, `outbox_messages`.
- **Decisiones:** BD-010/021/022/024.
- **Leer:** DOC-05 §2.6/§2.7/§2.8/§2.9.
- **Permitidos:** `.../Infrastructure/Persistence/{Idempotency,Usage,Audit,Outbox}/*Configuration.cs`.
- **Dependencias:** INF-02.
- **Salidas:** uniques `(user_id,route,key)`, `(user_id,metric,period)`; append-only audit; índice outbox `(status,created_at)`.
- **Reglas:** RG-4.
- **Pruebas:** validación de modelo.
- **Aceptación:** uniques/índices 1:1.
- **DoD:** build verde.
- **No hacer:** dispatcher (INF-15).

### INF-07 — `UnitOfWork` y `EfDbTransaction`
- **Objetivo:** implementar los puertos de APP-01.
- **Decisiones:** BD-021.
- **Leer:** DOC-RULES (IDbTransaction), DOC-05 §14.
- **Permitidos:** `.../Infrastructure/Persistence/UnitOfWork.cs`, `.../Persistence/EfDbTransaction.cs`.
- **Dependencias:** APP-01, INF-02.
- **Salidas:** `SaveChangesAsync`, `BeginTransactionAsync`; commit/rollback.
- **Reglas:** RG-5; SaveChanges solo aquí para el handler (no en repos).
- **Pruebas:** integración ligera (se cubre a fondo en INT).
- **Aceptación:** transacción atómica utilizable por APP-14.
- **DoD:** build verde.
- **No hacer:** lógica de negocio.

### INF-08 — Repositorios draft y transaction
- **Objetivo:** implementar `ITransactionDraftRepository`, `ITransactionRepository`.
- **Decisiones:** BD-015; RG-10.
- **Leer:** DOC-05 §8, DOC-RULES (Data Access, Query Rules).
- **Permitidos:** `.../Infrastructure/Persistence/TransactionDrafts/TransactionDraftRepository.cs`, `.../Transactions/TransactionRepository.cs`.
- **Dependencias:** DOM-11, INF-04, INF-05.
- **Salidas:** consultas siempre por `(user_id, …)`; `AsNoTracking` en lecturas; paginado en list; búsqueda por semantic_hash en ventana.
- **Reglas:** RG-5/10; sin `SaveChanges`; sin `IQueryable` expuesto.
- **Pruebas:** se validan en INT-06 (Testcontainers); aquí build.
- **Aceptación:** firmas 1:1 con interfaces.
- **DoD:** build verde.
- **No hacer:** filtrar sin `user_id`.

### INF-09 — Repositorios de referencia
- **Objetivo:** `ICategoryRepository`, `IUserRepository`, `IFinancialAccountRepository`.
- **Decisiones:** BD-017; SUP-001/002.
- **Leer:** DOC-05 §2.1/§2.2/§2.3.
- **Permitidos:** `.../Infrastructure/Persistence/{Categories,Users,FinancialAccounts}/*Repository.cs`.
- **Dependencias:** DOM-11, INF-03.
- **Salidas:** lectura de catálogo activo, consentimiento/país del user, cuenta por defecto.
- **Reglas:** RG-10.
- **Pruebas:** build (validación en INT).
- **Aceptación:** métodos usables por APP-11/APP-14.
- **DoD:** build verde.
- **No hacer:** escritura de usuarios (fuera de alcance).

### INF-10 — `IdempotencyStore` y `UsageCounterStore`
- **Objetivo:** implementar puertos APP-09/APP-10.
- **Decisiones:** BD-010/024; CC-004/005.
- **Leer:** DOC-05 §10/§2.6/§2.7.
- **Permitidos:** `.../Infrastructure/Persistence/Idempotency/IdempotencyStore.cs`, `.../Usage/UsageCounterStore.cs`.
- **Dependencias:** APP-09, APP-10, INF-06.
- **Salidas:** replay por `request_hash`; conflicto en hash distinto; incremento atómico `INSERT ... ON CONFLICT DO UPDATE`.
- **Reglas:** RG-5.
- **Pruebas:** cubiertas en INT-05/INT-07; build.
- **Aceptación:** conflicto y replay implementados.
- **DoD:** build verde.
- **No hacer:** purga por retención (proceso ops).

### INF-11 — Escritor de auditoría y outbox
- **Objetivo:** puertos de escritura de `AuditEntry` y de mensajes de outbox (envelope) en la misma transacción.
- **Decisiones:** BD-021/022; DOC-04 §15.
- **Leer:** DOC-05 §13/§14, DOC-04 §14/§15.
- **Permitidos:** `.../Application/Shared/Audit/IAuditWriter.cs`, `.../Shared/Outbox/IOutboxWriter.cs` (puertos), `.../Infrastructure/Persistence/Audit/AuditWriter.cs`, `.../Outbox/OutboxWriter.cs`, serializador de envelope.
- **Dependencias:** DOM-10, INF-06.
- **Salidas:** `AuditEntry` append-only por transición; envelope común (`eventId,eventName,version,occurredAt,partitionKey,correlationId,payload`) sin token ni texto completo.
- **Reglas:** RG-11; payload mínimo (SEC-REQ-021/022).
- **Pruebas:** unit: envelope no contiene texto completo/token; audit con from/to status.
- **Aceptación:** payloads mínimos verificados.
- **DoD:** build+test verdes.
- **No hacer:** publicar (dispatcher INF-15).

### INF-12 — Cifrado de texto y cálculo FX
- **Objetivo:** `ITextProtector` (cifrado en reposo) e `INormalizedAmountCalculator` (tasa fija versionada).
- **Decisiones:** BD-016/025; SEC-REQ-025.
- **Leer:** DOC-DEC (BD-016, BD-025), DOC-06 (SEC-REQ-025), FND-05 (`FxRateOptions`).
- **Permitidos:** `.../Application/Shared/Security/ITextProtector.cs`, `.../Infrastructure/Security/AesTextProtector.cs`, `.../Infrastructure/Fx/FixedRateNormalizedAmountCalculator.cs`; tests.
- **Dependencias:** APP-11.
- **Salidas:** cifrado/descifrado de `original_text`; USD cents con tasa de config; versión de tasa registrable en auditoría.
- **Reglas:** RG-12; clave desde env var, no junto al dato.
- **Pruebas:** round-trip cifrado; FX con tasa fija de config.
- **Aceptación:** clave no hardcodeada; versión de tasa disponible.
- **DoD:** build+test verdes.
- **No hacer:** proveedor FX dinámico.

### INF-13 — Prompt builder (whitelist)
- **Objetivo:** construir el payload al proveedor por whitelisting (auditable).
- **Decisiones:** BD-016; PRIV-REQ-015/018; SEC-REQ-013.
- **Leer:** DOC-03 §4/§5, DOC-06 §17/§18.
- **Permitidos:** `.../Infrastructure/Ai/ExpensePromptBuilder.cs`, system prompt versionado en recurso `.../Ai/system-prompt-1.0.txt`; test.
- **Dependencias:** APP-05.
- **Salidas:** request con solo los 6 campos permitidos; system prompt sin secretos.
- **Reglas:** RG-12; nunca `UserId`/token/historial/saldos.
- **Pruebas:** el payload construido NO contiene campos prohibidos (TEST-SEC-007 unit).
- **Aceptación:** whitelist verificada.
- **DoD:** build+test verdes.
- **No hacer:** incluir reglas de negocio filtrables.

### INF-14 — Adaptador `IClassificationProvider` (resiliencia)
- **Objetivo:** implementación con timeout 8s, ≤1 retry (no en malformado), circuit breaker.
- **Decisiones:** BD-018; TO-001..003, RT-001..004, CB-001..004.
- **Leer:** DOC-03 §14/§15/§16/§17, FND-05 (`AiProviderOptions`).
- **Permitidos:** `.../Infrastructure/Ai/ClassificationProvider.cs`, wrapper de resiliencia; añadir un único paquete de resiliencia si es necesario a `Infrastructure.csproj`; tests con handler falso.
- **Dependencias:** APP-05, INF-13.
- **Salidas:** llamada HTTP al LLM tras el prompt builder; timeout duro; 1 retry en transitorios; breaker; devuelve `ClassificationRawResult` o error transitorio.
- **Reglas:** RG-5/12; API key desde env var; sin retry en `ai_output_invalid`.
- **Pruebas:** timeout → error; retry único en 5xx; sin retry en malformado (TEST-RES-001 unit).
- **Aceptación:** política de resiliencia de DOC-03.
- **DoD:** build+test verdes.
- **No hacer:** validar schema (APP-06); persistir.

### INF-15 — Dispatcher de outbox
- **Objetivo:** `BackgroundService` que publica `pending` y marca `processed` tras éxito (at-least-once).
- **Decisiones:** BD-021; NFR-OBS-020; FR-002.
- **Leer:** DOC-05 §14, DOC-07 (NFR-OBS-020).
- **Permitidos:** `.../Infrastructure/Outbox/OutboxDispatcher.cs`.
- **Dependencias:** INF-11.
- **Salidas:** lectura de `outbox_messages`, publicación a un sink inyectable (en piloto: log/handler in-proc), reintentos ≥3 con backoff.
- **Reglas:** RG-5/11.
- **Pruebas:** cubiertas en INT-08; build.
- **Aceptación:** marca processed solo tras éxito; reintenta.
- **DoD:** build verde.
- **No hacer:** broker externo.

### INF-16 — Migración inicial EF
- **Objetivo:** generar la migración con todo el esquema.
- **Decisiones:** BD-004; DOC-05.
- **Leer:** DOC-RULES (Migrations), DOC-05 §1..§2.
- **Permitidos:** `backend/src/FinanceCore.Infrastructure/Migrations/**` (única tarea con PROH-5 levantado).
- **Dependencias:** INF-03..06, INF-17.
- **Salidas:** migración `InitialCreate` con tablas, uniques, checks e índices.
- **Reglas:** comandos `dotnet ef` desde `/backend`.
- **Pruebas:** `dotnet ef migrations add` + build; aplicar contra Testcontainers en INT-06.
- **Aceptación:** esquema coincide con DOC-05.
- **DoD:** migración compila y aplica.
- **No hacer:** editar tablas fuera de DOC-05.

### INF-17 — Registro DI de Infrastructure
- **Objetivo:** `AddInfrastructure` que registra DbContext, repos, UoW, stores, IA, outbox, options.
- **Decisiones:** BD-003/018.
- **Leer:** DOC-RULES (MediatR registration, DI), FND-05.
- **Permitidos:** `.../Infrastructure/Extensions/ServiceCollectionExtensions.cs`; permitir añadir referencia de proyecto `Api→Infrastructure` **solo para DI** (según `.cursorrules`).
- **Dependencias:** INF-07..14.
- **Salidas:** método de extensión de DI; binding de `Options` (FND-05) desde configuración.
- **Reglas:** RG-1; Api no usa tipos de Infrastructure salvo este registro.
- **Pruebas:** resolución del contenedor no lanza.
- **Aceptación:** todos los puertos tienen implementación registrada.
- **DoD:** build verde.
- **No hacer:** lógica de negocio.

---

## 7. Grupo 5 — API

### API-01 — `Program.cs` base
- **Objetivo:** bootstrap de la API (controllers, JSON options, MediatR, FluentValidation, DI infra/app).
- **Decisiones:** RG-1; JSON string enums.
- **Leer:** DOC-RULES (JSON serialization, MediatR/Validation registration).
- **Permitidos:** `backend/src/FinanceCore.Api/Program.cs`.
- **Dependencias:** FND-05, INF-17, APP-12..19.
- **Salidas:** pipeline base sin auth aún (API-02) ni middleware (API-04); `AddControllers().AddJsonOptions(...)` con camelCase, ignore null, `JsonStringEnumConverter`; MediatR y validadores por ensamblado de Application.
- **Reglas:** RG-1.
- **Pruebas:** la app arranca en test host.
- **Aceptación:** enums serializan como string.
- **DoD:** build verde.
- **No hacer:** endpoints (controllers); auth.

### API-02 — Autenticación JWT + Authorize global
- **Objetivo:** configurar JWT/OIDC (`MapInboundClaims=false`, `sub` GUID) y `AuthorizeFilter` global.
- **Decisiones:** BD-005/006; SEC-REQ-001/003.
- **Leer:** DOC-04 §2, DOC-06 §10.1, DOC-RULES (Authorization).
- **Permitidos:** `Program.cs` (bloque auth), `.../Api/Extensions/AuthenticationExtensions.cs`.
- **Dependencias:** API-01.
- **Salidas:** validación de token; `sub` como GUID; filtro global de autorización.
- **Reglas:** RG-12; `JWT_SECRET` desde env var.
- **Pruebas:** cubiertas en INT-09; build.
- **Aceptación:** endpoints requieren token.
- **DoD:** build verde.
- **No hacer:** resolver `UserId` en controller (eso ApiControllerBase, API-03).

### API-03 — `ApiControllerBase`
- **Objetivo:** base con `GetCurrentUserId()`.
- **Decisiones:** BD-006; SEC-REQ-002.
- **Leer:** DOC-RULES (ApiControllerBase).
- **Permitidos:** `.../Api/Shared/ApiControllerBase.cs`.
- **Dependencias:** API-02, FND-04.
- **Salidas:** método que lee `sub` y lanza `InvalidClaimException` si falta/mal formado.
- **Reglas:** RG-6.
- **Pruebas:** unit del parseo de claim.
- **Aceptación:** `UserId` solo del token.
- **DoD:** build+test verdes.
- **No hacer:** lógica de negocio.

### API-04 — `ExceptionHandlingMiddleware`
- **Objetivo:** middleware RFC 7807 exacto de `.cursorrules` + `AppException`/`DomainException`/`ValidationException`.
- **Decisiones:** RG-6; DOC-04 §8.
- **Leer:** DOC-RULES (ExceptionHandlingMiddleware), DOC-04 §8.
- **Permitidos:** `.../Api/Middleware/ExceptionHandlingMiddleware.cs`; registro en `Program.cs`.
- **Dependencias:** API-01, FND-04.
- **Salidas:** mapea ValidationException→422, DomainException→400, AppException→su status, resto→500 con `LogError`; `traceId` en extensión.
- **Reglas:** RG-11; 4xx sin LogError.
- **Pruebas:** unit que fuerza cada rama.
- **Aceptación:** `application/problem+json` con campos correctos.
- **DoD:** build+test verdes.
- **No hacer:** exponer `detail` crudo del proveedor.

### API-05 — `ResultExtensions.ToProblemResult`
- **Objetivo:** mapear `Error.Code` → HTTP según DOC-04 §8.
- **Decisiones:** DOC-04 §7/§8.
- **Leer:** DOC-04 §7/§8, DOC-RULES (ResultExtensions).
- **Permitidos:** `.../Api/Shared/Extensions/ResultExtensions.cs`; test.
- **Dependencias:** FND-03, API-04.
- **Salidas:** switch completo (`not_found`→404, `idempotency_conflict`/`draft_expired`/`invalid_draft_state`/`operation_not_supported`→409, `consent_required`→403, `*limit_reached`→429, `ai_provider_timeout`→503, validaciones/política→422…).
- **Reglas:** RG-6; tabla 1:1 con DOC-04 §8.
- **Pruebas:** parametrizada por código → status esperado.
- **Aceptación:** todos los códigos del slice mapeados.
- **DoD:** build+test verdes.
- **No hacer:** inventar códigos nuevos.

### API-06 — Filtro de `Idempotency-Key`
- **Objetivo:** exigir y extraer `Idempotency-Key` (16–128) en writes; 422 si falta.
- **Decisiones:** BD-010; IDEM-001; SEC-REQ-009.
- **Leer:** DOC-04 §3/§4.
- **Permitidos:** `.../Api/Filters/IdempotencyKeyFilter.cs` (o attribute) + registro.
- **Dependencias:** API-05.
- **Salidas:** valida presencia/longitud; expone la key al pipeline (comando).
- **Reglas:** RG-6.
- **Pruebas:** falta key → 422 (INT-05); unit de longitud.
- **Aceptación:** obligatoria en interpret/confirm/reject/PATCH.
- **DoD:** build+test verdes.
- **No hacer:** lógica de replay (APP-09/INF-10).

### API-07 — `TransactionDraftsController`
- **Objetivo:** endpoints de drafts (interpret, get, patch, confirm, reject).
- **Decisiones:** DOC-04 §1/§5/§7/§13.
- **Leer:** DOC-04 §1/§5/§6/§7/§9/§13, DOC-RULES (Controller pattern).
- **Permitidos:** `.../Api/TransactionDrafts/TransactionDraftsController.cs`.
- **Dependencias:** API-03, API-05, API-06, APP-12..15, APP-17.
- **Salidas:** acciones finas que despachan MediatR y devuelven HTTP; 201 con `Location` en interpret/confirm; 200 en replay.
- **Reglas:** RG-1; controllers sin lógica; `command with { CallerId = GetCurrentUserId() }`.
- **Pruebas:** cubiertas en INT-04/05/09; build.
- **Aceptación:** rutas/verbos 1:1 con DOC-04 §1.
- **DoD:** build verde.
- **No hacer:** validar/negocio en el controller.

### API-08 — `TransactionsController`
- **Objetivo:** endpoints de consulta (list, get by id).
- **Decisiones:** DOC-04 §1/§5.5/§6.
- **Leer:** DOC-04 §1/§5.5/§6/§13.
- **Permitidos:** `.../Api/Transactions/TransactionsController.cs`.
- **Dependencias:** API-03, API-05, APP-18, APP-19.
- **Salidas:** `GET /transactions` (paginado) y `GET /transactions/{id}`.
- **Reglas:** RG-1.
- **Pruebas:** INT-04/09; build.
- **Aceptación:** rutas 1:1.
- **DoD:** build verde.
- **No hacer:** endpoint de saldo (fuera de alcance).

### API-09 — OpenAPI/Swagger
- **Objetivo:** Swashbuckle con bearer, string enums, operationIds y `swagger.json` publicable.
- **Decisiones:** VER-004; NFR-OBS-033.
- **Leer:** DOC-04 §13, DOC-RULES (JSON/Swagger).
- **Permitidos:** `Program.cs` (bloque swagger), `.../Api/Extensions/SwaggerExtensions.cs`.
- **Dependencias:** API-07, API-08.
- **Salidas:** documento OpenAPI 3.1 coherente con DOC-04 §13; `operationId` por endpoint.
- **Reglas:** RG-1.
- **Pruebas:** genera swagger; diff en VER-01.
- **Aceptación:** operationIds 1:1 con DOC-08 §17.2.
- **DoD:** build verde.
- **No hacer:** editar cliente orval (frontend).

---

## 8. Grupo 6 — security

### SEC-01 — Rate limiting (User + IP)
- **Objetivo:** limitar `interpret` por User e IP (además del techo de `usage_counters`).
- **Decisiones:** BD-024; SEC-REQ-017; STR-010.
- **Leer:** DOC-04 §10, DOC-06 (STR-010, SEC-REQ-017).
- **Permitidos:** `.../Api/RateLimiting/*.cs`, registro en `Program.cs`; `UsageLimitOptions` (solo lectura).
- **Dependencias:** API-02.
- **Salidas:** política de rate limit; excedido → `429 interpretation_limit_reached`.
- **Reglas:** RG-6; valores desde options.
- **Pruebas:** integración: ráfaga → 429 (INT en SEC).
- **Aceptación:** limita por User e IP.
- **DoD:** build+test verdes.
- **No hacer:** limitar consultas de lectura de forma que rompa paginación normal.

### SEC-02 — Hardening contra Mass Assignment
- **Objetivo:** garantizar que requests rechazan propiedades desconocidas (`additionalProperties:false`) y `PATCH` exige ≥1 campo, sin aceptar `userId/status/id`.
- **Decisiones:** BD-012; SEC-REQ-006; STR-003.
- **Leer:** DOC-04 §5.2, DOC-06 (STR-003, E-03).
- **Permitidos:** configuración de deserialización estricta en `Program.cs`/opciones JSON, validadores de request en `.../Api/*/Requests/*` si aplica; test.
- **Dependencias:** API-07.
- **Salidas:** propiedad extra → 422; PATCH vacío → 422.
- **Reglas:** RG-6.
- **Pruebas:** PATCH con `userId`/`status` → 422 (TEST-SEC-005 / SCN-034).
- **Aceptación:** allowlist estricta.
- **DoD:** build+test verdes.
- **No hacer:** aceptar binding directo a entidades.

### SEC-03 — Pruebas de IDOR/enumeración y 404 uniforme
- **Objetivo:** pruebas de acceso ajeno/enumeración → `404` uniforme.
- **Decisiones:** BD-015; SEC-REQ-005; STR-001/006.
- **Leer:** DOC-06 (STR-001/006, E-01/E-06), DOC-09 §2.4/§2.5.
- **Permitidos:** `backend/tests/FinanceCore.IntegrationTests/Security/IdorTests.cs`.
- **Dependencias:** INT-02, INT-04.
- **Salidas:** TEST-AUTHZ-001, TEST-SEC-006.
- **Reglas:** dos users; UUID aleatorio.
- **Pruebas:** ajeno e inexistente devuelven idéntico 404.
- **Aceptación:** sin oráculo de existencia.
- **DoD:** tests verdes.
- **No hacer:** usar 403 para recurso ajeno.

### SEC-04 — Pruebas de prompt injection y fuga de prompt
- **Objetivo:** verificar clasificación `out_of_domain` sin consultar datos ni reflejar el prompt.
- **Decisiones:** BD-007; STR-007/008; E-07/E-08.
- **Leer:** DOC-03 §20/§21, DOC-06 (STR-007/008), DOC-09 §2.5.
- **Permitidos:** `.../IntegrationTests/Security/PromptInjectionTests.cs`.
- **Dependencias:** INT-03, INT-04.
- **Salidas:** TEST-SEC-001, TEST-SEC-002.
- **Reglas:** mock IA que simula intento.
- **Pruebas:** BAD-9 → out_of_domain; petición de reglas → sin reflejar prompt.
- **Aceptación:** sin acceso a datos.
- **DoD:** tests verdes.
- **No hacer:** llamar proveedor real.

### SEC-05 — Pruebas de payload a IA y consentimiento
- **Objetivo:** verificar payload minimizado (sin datos prohibidos) y bloqueo por consentimiento.
- **Decisiones:** BD-016/017; SEC-REQ-013/016; PRIV-REQ-015..018.
- **Leer:** DOC-03 §4/§5, DOC-06 §17/§18, DOC-09 §2.5.
- **Permitidos:** `.../IntegrationTests/Security/AiPayloadTests.cs`, `.../ConsentTests.cs`.
- **Dependencias:** INF-13, INT-03, INT-04.
- **Salidas:** TEST-SEC-007, TEST-SEC-010.
- **Reglas:** capturar el payload construido.
- **Pruebas:** payload sin `UserId`/token/historial (SCN-040); sin consentimiento → `403` y no se invoca proveedor (SCN-019).
- **Aceptación:** whitelist y gate verificados.
- **DoD:** tests verdes.
- **No hacer:** loguear texto completo.

### SEC-06 — Pruebas de auditoría append-only y payload de eventos
- **Objetivo:** verificar auditoría no editable y outbox sin datos prohibidos.
- **Decisiones:** BD-021/022; SEC-REQ-021/022; STR-017/018.
- **Leer:** DOC-05 §13/§14/§2.9, DOC-06 (STR-017/018), DOC-09 §2.5.
- **Permitidos:** `.../IntegrationTests/Security/AuditAppendOnlyTests.cs`, `.../EventPayloadTests.cs`.
- **Dependencias:** INT-04, INF-11.
- **Salidas:** TEST-SEC-008, TEST-SEC-009.
- **Reglas:** intento UPDATE/DELETE de audit bloqueado; envelope mínimo.
- **Pruebas:** cada transición crea audit; payload sin token/texto.
- **Aceptación:** append-only y payload mínimo.
- **DoD:** tests verdes.
- **No hacer:** modificar auditoría.

---

## 9. Grupo 7 — observability

### OBS-01 — Logging estructurado + `userIdHash`
- **Objetivo:** logging con allowlist de campos y seudonimización de `UserId`.
- **Decisiones:** BD-016/022; NFR-OBS-001/004; SEC-REQ-032.
- **Leer:** DOC-07 §1/§2/§3, DOC-06 §19/§20.
- **Permitidos:** `.../Api/Extensions/LoggingExtensions.cs` o config en `Program.cs`, `.../Application/Shared/Observability/UserIdHasher.cs`; test.
- **Dependencias:** API-01.
- **Salidas:** helper `userIdHash` (hash con sal de despliegue); enriquecimiento con campos de allowlist.
- **Reglas:** RG-11; sin `Console.Write*`; sal desde env/config.
- **Pruebas:** hash estable; nunca `UserId` en claro.
- **Aceptación:** allowlist aplicada.
- **DoD:** build+test verdes.
- **No hacer:** combinar `userIdHash` con montos en un mismo evento.

### OBS-02 — Correlation ID
- **Objetivo:** middleware que propaga `X-Correlation-Id`→`traceId` y lo genera si falta.
- **Decisiones:** BD-022; NFR-OBS-006.
- **Leer:** DOC-07 §4, DOC-04 §3/§12.
- **Permitidos:** `.../Api/Middleware/CorrelationIdMiddleware.cs`; registro.
- **Dependencias:** API-04.
- **Salidas:** correlación en logs/`ProblemDetails.traceId`/outbox envelope.
- **Reglas:** RG-11; `Activity.Current`.
- **Pruebas:** con y sin header → continuidad.
- **Aceptación:** 100% de errores con `traceId`.
- **DoD:** build+test verdes.
- **No hacer:** propagar PII.

### OBS-03 — Catálogo de métricas
- **Objetivo:** emitir el catálogo mínimo de métricas con etiquetas acotadas.
- **Decisiones:** BD-024; NFR-OBS-009/010.
- **Leer:** DOC-07 §6, DOC-03 §22.
- **Permitidos:** `.../Application/Shared/Observability/Metrics.cs` (o `.../Infrastructure/Observability/*`), instrumentación en handlers/adaptador.
- **Dependencias:** OBS-02.
- **Salidas:** counters/gauges/histograms del catálogo; sin cardinalidad por `UserId`.
- **Reglas:** RG-8; etiquetas enum acotadas.
- **Pruebas:** las métricas se emiten tras ejercitar el flujo (unit/integration ligera).
- **Aceptación:** nombres/etiquetas 1:1 con DOC-07 §6.
- **DoD:** build+test verdes.
- **No hacer:** etiquetar por id de recurso.

### OBS-04 — Spans de traza
- **Objetivo:** instrumentar la cadena canónica de spans.
- **Decisiones:** BD-022; NFR-OBS-007/008.
- **Leer:** DOC-07 §5, DOC-04 §12.
- **Permitidos:** instrumentación en handlers de `interpret`/`confirm` y adaptador; `.../Observability/Tracing.cs`.
- **Dependencias:** OBS-03.
- **Salidas:** spans `api.request…query.transaction` con `durationMs`; atributos sin PII.
- **Reglas:** allowlist en atributos.
- **Pruebas:** árbol de spans esperado (INT ligera).
- **Aceptación:** spans mínimos presentes.
- **DoD:** build+test verdes.
- **No hacer:** atributos con texto libre.

### OBS-05 — Métricas de costo y breaker
- **Objetivo:** registrar tokens, costo estimado por interpretación y estado del circuit breaker.
- **Decisiones:** BD-024; NFR-OBS-014/015/016.
- **Leer:** DOC-07 §10, DOC-03 §22.
- **Permitidos:** instrumentación en `.../Infrastructure/Ai/ClassificationProvider.cs` (solo métricas), `.../Observability/AiCostMetrics.cs`.
- **Dependencias:** INF-14, OBS-03.
- **Salidas:** `ai_tokens_*`, `ai_estimated_cost_cents_total`, `ai_cost_per_interpretation`, `circuit_breaker_state`.
- **Reglas:** RG-8.
- **Pruebas:** por llamada existe muestra de costo.
- **Aceptación:** costo instrumentado por interpretación.
- **DoD:** build+test verdes.
- **No hacer:** optimización de costo.

### OBS-06 — Prueba de denylist de logs
- **Objetivo:** verificar que logs/trazas no contienen campos prohibidos.
- **Decisiones:** DINV-014; SEC-REQ-023/027/028; NFR-OBS-004/005.
- **Leer:** DOC-07 §2/§3, DOC-06 §19.
- **Permitidos:** `.../IntegrationTests/Observability/LogDenylistTests.cs`.
- **Dependencias:** OBS-01, INT-04.
- **Salidas:** TEST-SEC-LOG-001.
- **Reglas:** captura de logs + escaneo denylist.
- **Pruebas:** texto que incluye "token secreto" no aparece completo en logs (SCN-036).
- **Aceptación:** 0 campos prohibidos.
- **DoD:** tests verdes.
- **No hacer:** relajar la denylist.

---

## 10. Grupo 8 — integration

### INT-01 — Fixtures y seed
- **Objetivo:** datos de prueba: catálogo de `Category`, cuenta por defecto, consentimiento, FX, JWT de prueba.
- **Decisiones:** SUP-001/002; BD-005/017/025; DoR-4..7.
- **Leer:** DOC-08 §26 (DoR), DOC-05 §2.1..2.3.
- **Permitidos:** `.../IntegrationTests/Fixtures/*.cs`, seed helper.
- **Dependencias:** INF-16.
- **Salidas:** builder de datos base; generador de JWT con `sub` GUID y `MapInboundClaims=false`.
- **Reglas:** RG-12; secretos de test no reales.
- **Pruebas:** el seed crea catálogo (10 códigos), cuenta por defecto, consentimiento activo.
- **Aceptación:** DoR-5/6/7 cubiertos.
- **DoD:** tests verdes.
- **No hacer:** usar proveedor IA real.

### INT-02 — Harness de integración
- **Objetivo:** `WebApplicationFactory` + Testcontainers PostgreSQL.
- **Decisiones:** BD-004; DOC-05 dependencias.
- **Leer:** DOC-RULES (Testing), DOC-05 (dependencias).
- **Permitidos:** `.../IntegrationTests/Infrastructure/ApiFactory.cs`, `.../PostgresContainer.cs`; añadir paquete Testcontainers a `IntegrationTests.csproj`.
- **Dependencias:** API-09, INT-01.
- **Salidas:** factory que aplica migración a la BD del contenedor y sustituye el proveedor IA por el mock (INT-03).
- **Reglas:** RG-13.
- **Pruebas:** arranque + health de la BD.
- **Aceptación:** migración aplicada en contenedor.
- **DoD:** tests verdes.
- **No hacer:** usar BD compartida real.

### INT-03 — Mock `IClassificationProvider`
- **Objetivo:** proveedor IA mockeable configurable por caso.
- **Decisiones:** BD-018; DoR-3.
- **Leer:** DOC-03 §6/§19/§20.
- **Permitidos:** `.../IntegrationTests/Fakes/FakeClassificationProvider.cs`.
- **Dependencias:** APP-05.
- **Salidas:** devuelve salidas OK/BAD y simula timeout.
- **Reglas:** no red real.
- **Pruebas:** devuelve el caso configurado.
- **Aceptación:** cubre OK-1..6 y BAD-1..9.
- **DoD:** tests verdes.
- **No hacer:** llamar red.

### INT-04 — Pruebas funcionales de endpoints
- **Objetivo:** happy path interpret/confirm/reject/correct/consulta.
- **Decisiones:** VAL-001/005; DOC-09 §2.2.
- **Leer:** DOC-09 §2.2, DOC-04 §9.
- **Permitidos:** `.../IntegrationTests/Functional/*.cs`.
- **Dependencias:** INT-02, INT-03.
- **Salidas:** TEST-FUNC-001..007.
- **Reglas:** con mock IA.
- **Pruebas:** SCN-001/011/012/013/029/031.
- **Aceptación:** flujo E2E verde.
- **DoD:** tests verdes.
- **No hacer:** cubrir seguridad (SEC group).

### INT-05 — Pruebas de idempotencia
- **Objetivo:** replay y conflicto de `Idempotency-Key`.
- **Decisiones:** BD-010; DINV-008/009.
- **Leer:** DOC-04 §4, DOC-09 §2.8.
- **Permitidos:** `.../IntegrationTests/Idempotency/*.cs`.
- **Dependencias:** INT-04, INF-10.
- **Salidas:** TEST-IDEMP-001/002/003.
- **Reglas:** verificar un solo transaction en replay.
- **Pruebas:** SCN-014/015; interpret repetido recupera draft.
- **Aceptación:** V-2 de DOC-04/DOC-05.
- **DoD:** tests verdes.
- **No hacer:** duplicar efectos.

### INT-06 — Pruebas de persistencia/unicidad
- **Objetivo:** uniques, UTC, borrado lógico, aislamiento.
- **Decisiones:** DINV-006/007/009/012; ISO-001/002.
- **Leer:** DOC-05 §2.5/§2.6, DOC-09 §2.6.
- **Permitidos:** `.../IntegrationTests/Persistence/*.cs`.
- **Dependencias:** INT-02.
- **Salidas:** TEST-PERSIST-001..005.
- **Reglas:** Testcontainers.
- **Pruebas:** segundo insert `source_draft_id` falla; queries por `user_id`.
- **Aceptación:** V-4 de DOC-05.
- **DoD:** tests verdes.
- **No hacer:** mockear la BD.

### INT-07 — Pruebas de concurrencia
- **Objetivo:** doble confirm, interpret paralelo, contadores atómicos, row_version.
- **Decisiones:** DINV-007/008/011; CC-001..005.
- **Leer:** DOC-05 §20, DOC-09 §2.7.
- **Permitidos:** `.../IntegrationTests/Concurrency/*.cs`.
- **Dependencias:** INT-05, INT-06.
- **Salidas:** TEST-CONC-001..005.
- **Reglas:** llamadas paralelas reales.
- **Pruebas:** SCN-041; incremento atómico.
- **Aceptación:** un solo transaction ante confirm concurrente.
- **DoD:** tests verdes.
- **No hacer:** serializar artificialmente.

### INT-08 — Pruebas de resiliencia
- **Objetivo:** timeout IA→503/Failed, sin retry en malformado, breaker, outbox reintento.
- **Decisiones:** BD-018/021; NFR-OBS-020/024; RT-002.
- **Leer:** DOC-03 §15/§16/§17, DOC-05 §21, DOC-09 §2.9.
- **Permitidos:** `.../IntegrationTests/Resilience/*.cs`.
- **Dependencias:** INT-03, INF-14, INF-15.
- **Salidas:** TEST-AI-002, TEST-RES-001..004.
- **Reglas:** mock que expira/falla.
- **Pruebas:** SCN-024/042; outbox reintenta ≥3 sin duplicar por `eventId`.
- **Aceptación:** falla cerrada demostrada.
- **DoD:** tests verdes.
- **No hacer:** persistir gasto en fallo.

### INT-09 — Pruebas de autorización
- **Objetivo:** `UserId` desde token, 401 por token ausente/`sub` malformado.
- **Decisiones:** BD-005/006; SEC-REQ-001/002/003.
- **Leer:** DOC-04 §2, DOC-09 §2.4.
- **Permitidos:** `.../IntegrationTests/Authorization/*.cs`.
- **Dependencias:** INT-04.
- **Salidas:** TEST-AUTH-001/002, TEST-AUTHZ-002.
- **Reglas:** token con `sub` GUID; body con `userId` ajeno se ignora.
- **Pruebas:** SCN-018; `sub` malformado → 401.
- **Aceptación:** VS-1 de DOC-06.
- **DoD:** tests verdes.
- **No hacer:** aceptar identidad del body.

---

## 11. Grupo 9 — verification

### VER-01 — Contrato OpenAPI (diff) y eventos
- **Objetivo:** validar OpenAPI 3.1 y esquemas de eventos/`MoneyDto`.
- **Decisiones:** NFR-OBS-033; DOC-04 §13/§15/§6.
- **Leer:** DOC-04 §13/§15/§6, DOC-09 §2.3.
- **Permitidos:** `.../IntegrationTests/Contract/*.cs`, script de diff de swagger en `backend/` o CI.
- **Dependencias:** API-09.
- **Salidas:** TEST-CONTRACT-001/002/003.
- **Reglas:** el swagger publicado es el contrato.
- **Pruebas:** swagger válido; envelope sin token; `MoneyDto` en cents.
- **Aceptación:** diff sin cambios inesperados.
- **DoD:** tests verdes.
- **No hacer:** editar cliente frontend.

### VER-02 — Test de arquitectura (IA sin datos)
- **Objetivo:** verificar que la IA/adaptador no referencia repositorios ni `DbContext`.
- **Decisiones:** BD-007; DINV-004; VAL-007.
- **Leer:** DOC-02 §5 (DINV-004), DOC-03 §3, DOC-09 §2.5.
- **Permitidos:** `backend/tests/FinanceCore.UnitTests/Architecture/AiIsolationTests.cs`; añadir paquete de reglas de arquitectura si es necesario.
- **Dependencias:** APP-05.
- **Salidas:** TEST-ARCH-001.
- **Reglas:** tipos de `Classifications`/`Ai` no dependen de repos/DbContext.
- **Pruebas:** falla si el adaptador toca datos.
- **Aceptación:** VAL-007.
- **DoD:** tests verdes.
- **No hacer:** permitir acceso a datos desde IA.

### VER-03 — Runner de dataset de evaluación IA
- **Objetivo:** ejecutar el dataset JSONL contra el mock y validar desenlaces/exactitud.
- **Decisiones:** BD-019; NFR-OBS-025/026.
- **Leer:** DOC-09 §3, DOC-03 §12/§19/§20, `expense-evaluation-dataset.jsonl`.
- **Permitidos:** `.../IntegrationTests/Evaluation/*.cs` (runner offline).
- **Dependencias:** INT-03, APP-07.
- **Salidas:** TEST-EVAL-001..004.
- **Reglas:** no llama proveedor real; línea base de exactitud (sin puerta).
- **Pruebas:** ≥40 casos cargan; `expectedOutcome`/`reasonCode` coinciden; adversos → out_of_domain.
- **Aceptación:** dataset ejecuta y reporta.
- **DoD:** tests verdes.
- **No hacer:** fijar umbral de aprobación de calidad.

### VER-04 — Rendimiento básico
- **Objetivo:** smoke de latencia p95.
- **Decisiones:** NFR-OBS-017/018/019.
- **Leer:** DOC-07 §11, DOC-09 §2.11.
- **Permitidos:** `.../IntegrationTests/Performance/*.cs`.
- **Dependencias:** INT-02, INT-03.
- **Salidas:** TEST-PERF-001/002.
- **Reglas:** mock IA ~500ms.
- **Pruebas:** p95 interpret ≤5s a 20/min; no-IA ≤500ms.
- **Aceptación:** umbrales de piloto.
- **DoD:** tests verdes.
- **No hacer:** carga de producción.

### VER-05 — CI `backend.yml`
- **Objetivo:** workflow de CI que compila, testea y publica el artefacto `swagger.json`.
- **Decisiones:** NFR-OBS-033; DOC-RULES (CI Path Rules).
- **Leer:** DOC-RULES (CI Path Rules), DOC-07 (NFR-OBS-033).
- **Permitidos:** `.github/workflows/backend.yml` (única tarea que toca `.github/`).
- **Dependencias:** VER-01.
- **Salidas:** CI corre desde `/backend`; jobs build+test; publica swagger.
- **Reglas:** no toca `/frontend`.
- **Pruebas:** el workflow valida (dry run) en PR.
- **Aceptación:** artefacto swagger disponible para el job de frontend (orval `--check`).
- **DoD:** workflow verde.
- **No hacer:** incluir pasos de frontend.

### VER-06 — Checklist de Definition of Done
- **Objetivo:** mapear las pruebas ejecutadas a VAL-001..007 y DoD-1..9 y dejar constancia.
- **Decisiones:** DOC-08 §22/§27.
- **Leer:** DOC-08 §22/§27, DOC-09 §4.
- **Permitidos:** `.../IntegrationTests/Acceptance/DoDChecklistTests.cs` (test que agrega/verifica trazabilidad) o documento de traza en `backend/`.
- **Dependencias:** INT-09, SEC-06, VER-03.
- **Salidas:** matriz VAL/DoD → prueba, todas cubiertas.
- **Reglas:** no introducir trabajo futuro.
- **Pruebas:** cada VAL-001..007 tiene ≥1 prueba verde asociada.
- **Aceptación:** DoD-1..9 satisfechos.
- **DoD:** checklist completo y verde.
- **No hacer:** marcar como hecho sin prueba asociada.

---

## 12. Trazabilidad tarea → pruebas estables

| Prueba (DOC-09) | Tarea(s) que la implementan |
|---|---|
| TEST-DOM-001..004 | DOM-02, DOM-03, DOM-07, DOM-08 |
| TEST-POL-001/002 | APP-07, APP-08 |
| TEST-AI-001 | APP-06 |
| TEST-AI-002, TEST-RES-001..004 | INF-14, INF-15, INT-08 |
| TEST-FUNC-001..007 | INT-04 |
| TEST-IDEMP-001..003 | INT-05 |
| TEST-PERSIST-001..005 | INT-06 |
| TEST-CONC-001..005 | INT-07 |
| TEST-AUTH-001/002, TEST-AUTHZ-001/002 | INT-09, SEC-03 |
| TEST-SEC-001/002 | SEC-04 |
| TEST-SEC-005 | SEC-02 |
| TEST-SEC-006 | SEC-03 |
| TEST-SEC-007, TEST-SEC-010 | SEC-05 |
| TEST-SEC-008/009 | SEC-06 |
| TEST-SEC-LOG-001 | OBS-06 |
| TEST-CONTRACT-001..003 | VER-01 |
| TEST-ARCH-001 | VER-02 |
| TEST-EVAL-001..004 | VER-03 |
| TEST-PERF-001/002 | VER-04 |

## 13. Reglas de ejecución del backlog

- **EX-1** — Respetar el orden del grafo (§2): una tarea no comienza hasta que sus dependencias estén en verde.
- **EX-2** — Una tarea = un commit revisable por diff, con mensaje Conventional Commits (`feat:`/`test:`/`chore:` según corresponda).
- **EX-3** — Si una tarea supera los límites de tamaño (RG-8), dividir por slice command/query antes de continuar, no relajar el límite.
- **EX-4** — Ninguna tarea introduce capacidades fuera de alcance (BD-002): ingresos, transferencias, metas, saldo expuesto, reversión, WhatsApp, OCR, voz, multi-moneda.
- **EX-5** — Ante ambigüedad de nombre de `RejectedByPolicy`/EVT-007, usar el provisional (§0.5) y NO abrir una decisión de arquitectura.
