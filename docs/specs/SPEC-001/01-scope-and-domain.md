# SPEC-001 — Alcance y dominio: Registrar gasto por texto

**Estado:** borrador revisado (áreas de alcance y dominio).
**Ámbito de este archivo:** objetivo, valor, actor, alcance, precondiciones, flujo, excepciones, postcondiciones, eventos de negocio, supuestos, decisiones abiertas y criterios de validación. **No** cubre contratos de API, persistencia, seguridad, pruebas ni backlog (solo se señalan dependencias hacia ellos).
**Fuentes vinculantes:** `docs/specs/SPEC-001/decisions.md` (BD-001…BD-025). Ante conflicto con `00-master-draft.md`, prevalece `decisions.md`.

**Convención de trazabilidad:** cada afirmación se marca como **[HECHO]** (derivado del Inception Deck o del stack fijado), **[DECISIÓN]** (decisión vinculante de `decisions.md`) o **[SUPUESTO]** (supuesto reversible; incluye evidencia que lo cambiaría).

---

## 1. Objetivo

Permitir que un `User` autenticado registre un gasto expresado en lenguaje natural colombiano, revise la interpretación propuesta por el sistema, la confirme explícitamente y pueda consultarlo después.

- La interpretación del texto la realiza un modelo de IA; las decisiones de identidad, autorización, persistencia, límites y cálculos son deterministas y ocurren fuera del modelo. **[DECISIÓN: BD-007]**
- El gasto solo se persiste tras confirmación explícita del propietario. **[DECISIÓN: BD-009]**

## 2. Valor de negocio

- Reduce la fricción de registro, que el Inception Deck identifica como el principal competidor ("La fricción de registrar"). **[HECHO]**
- Habilita la métrica de activación "primer movimiento registrado" y sienta la base del flywheel (registrar → valor → mayor frecuencia). **[HECHO]**
- Entrega un registro financiero confiable en una interacción corta, sin exigir conocimientos contables ni formularios. **[HECHO]**

Meta verificable de valor para el incremento: ver sección 15 (criterios de validación).

## 3. Actor principal

- **User autenticado:** persona colombiana de ingresos bajos o medios que registra y consulta sus propias finanzas. Es el único actor humano del slice. **[HECHO]** (Inception Deck §15, §28)

Actores de sistema que participan pero no son usuarios (se listan por completitud; su detalle pertenece a otras secciones):

- Servicio de aplicación/API de entrada, adaptador de IA (`IClassificationProvider`), servicio de validación/política determinista, ledger financiero, auditoría y despachador de eventos. **[DECISIÓN: BD-003, BD-007, BD-018, BD-021]**

## 4. Alcance

El slice incluye exactamente estas capacidades funcionales, expresadas como requisitos verificables:

- **REQ-001 — Entrada textual:** el sistema acepta un texto de 1 a 500 caracteres que representa un gasto. **[DECISIÓN: BD-001]**
- **REQ-002 — Identidad y aislamiento:** toda operación se ejecuta bajo el `UserId` del token y solo sobre recursos propios del User. **[DECISIÓN: BD-006, BD-015]**
- **REQ-003 — Interpretación por IA:** el adaptador de IA extrae intención, monto, moneda, fecha, categoría propuesta y contraparte/descripción opcional, devolviendo una estructura validable. **[DECISIÓN: BD-007, BD-018]**
- **REQ-004 — Validación determinista:** la salida de IA se valida y una política determinista decide el desenlace (proponer, aclarar o rechazar). **[DECISIÓN: BD-007, BD-019]**
- **REQ-005 — Borrador sin efecto en el ledger:** se crea un `TransactionDraft` que no altera saldos ni consultas de transacciones. **[DECISIÓN: BD-009, BD-014]**
- **REQ-006 — Propuesta y confirmación:** el sistema presenta una propuesta confirmable (normal o reforzada) o una solicitud de aclaración. **[DECISIÓN: BD-009, BD-019]**
- **REQ-007 — Corrección antes de confirmar:** el User puede corregir monto, fecha, categoría y descripción del draft antes de confirmar. **[DECISIÓN: BD-012]**
- **REQ-008 — Confirmación idempotente:** confirmar crea exactamente un `Transaction` de tipo gasto, de forma idempotente. **[DECISIÓN: BD-010]**
- **REQ-009 — Rechazo y expiración:** el User puede rechazar el draft; un draft no atendido expira sin crear transacción. **[DECISIÓN: BD-009]**
- **REQ-010 — Consulta:** el User puede consultar sus gastos confirmados por identificador y por periodo. **[DECISIÓN: BD-001, BD-015]**
- **REQ-011 — Consentimiento de IA:** la interpretación requiere consentimiento de IA activo del User. **[DECISIÓN: BD-017]**
- **REQ-012 — Moneda y localización:** el slice opera solo en `COP`/`es-CO`. **[DECISIÓN: BD-025]**

Dependencias hacia otras secciones (no se resuelven aquí): contratos de API (§ API), esquema de extracción y umbrales (§ Contrato IA / Política de confianza), tablas e idempotencia (§ Persistencia), controles y aislamiento técnico (§ Seguridad), pruebas y dataset (§ Pruebas), tareas (§ Backlog).

## 5. Fuera de alcance

Se excluyen explícitamente, por pertenecer a fases posteriores o a otros slices: **[DECISIÓN: BD-002]**

- Ingresos, transferencias internas, metas, presupuestos y recomendaciones. **[HECHO]** (Inception Deck §17)
- Corrección o edición de un `Transaction` ya confirmado, y reversión de transacciones. **[DECISIÓN: BD-013]**
- Eliminación de transacciones confirmadas (SPEC-010, fase posterior). **[HECHO]**
- Saldos proyectados, dashboard web y consultas conversacionales libres del historial.
- WhatsApp productivo, banca abierta, captura multimodal (OCR/voz), SMS y correo. **[HECHO]** (Inception Deck §17)
- Registro automático sin confirmación. **[DECISIÓN: BD-009]**
- Entidad `Merchant` normalizada (en este slice la contraparte es texto libre). **[DECISIÓN: BD-023]**
- Multi-moneda y tasa de cambio dinámica. **[DECISIÓN: BD-025]**

## 6. Precondiciones

Todas verificables antes del disparador:

- PRE-001: el User existe, está activo y tiene país `CO`. **[HECHO/DECISIÓN: BD-025]**
- PRE-002: el User tiene consentimiento de IA activo (`ai_consent_granted_at` no nulo). **[DECISIÓN: BD-017]**
- PRE-003: el User tiene una cuenta lógica por defecto donde se registra el gasto. **[SUPUESTO]** — creada en onboarding o fixture; cambiaría si se introduce selección de cuenta en el slice.
- PRE-004: existe un catálogo de categorías activo para Colombia. **[SUPUESTO]** — cambiaría si la taxonomía se externaliza a configuración administrable.
- PRE-005: el User no ha superado sus límites de uso (interpretaciones y confirmaciones). **[DECISIÓN: BD-024]**

## 7. Disparador

El User envía un texto que representa un gasto (por ejemplo, "me gasté 25 lucas en mercado") a la operación de interpretación del sistema. **[DECISIÓN: BD-001]**

*Dependencia:* la ruta y el contrato concretos se definen en la sección de API.

## 8. Flujo principal

Expresado en pasos verificables y sin lógica de IA en decisiones críticas:

1. El sistema recibe el texto junto con la clave de idempotencia y el identificador de correlación. **[DECISIÓN: BD-010]**
2. El sistema resuelve el `UserId` desde el token autenticado. **[DECISIÓN: BD-006]**
3. El sistema aplica validaciones **deterministas** previas a la IA: longitud (1–500), consentimiento activo (PRE-002) y límites de uso (PRE-005). *No* se evalúa aquí si el texto es "financiero"; el dominio lo determina la interpretación posterior. **[DECISIÓN: BD-017, BD-024; corrige REV-014]**
4. El sistema crea (o recupera, si la clave de idempotencia se repite) un draft en estado inicial. **[DECISIÓN: BD-010]**
5. El adaptador de IA recibe únicamente el texto actual, el locale, el país y las categorías permitidas (nunca `UserId`, token ni historial) y devuelve una estructura de extracción. **[DECISIÓN: BD-007, BD-016, BD-018]**
6. El sistema valida la estructura y aplica la política determinista de confianza, que decide entre: presentar propuesta confirmable, presentar propuesta con confirmación reforzada, solicitar aclaración o rechazar. **[DECISIÓN: BD-019]**
7. En el desenlace "propuesta", el sistema guarda el draft interpretado con la propuesta normalizada y lo deja a la espera de confirmación. **[DECISIÓN: BD-009]**
8. El User confirma la propuesta. **[DECISIÓN: BD-009]**
9. El sistema verifica propiedad, estado válido, no expiración, idempotencia, duplicados y límite disponible, y crea exactamente un `Transaction` de gasto. **[DECISIÓN: BD-008, BD-010, BD-011, BD-015, BD-024]**
10. El sistema registra auditoría y encola los eventos de negocio de forma transaccional. **[DECISIÓN: BD-021, BD-022]**
11. El User consulta el gasto por identificador o por periodo. **[DECISIÓN: BD-010→BD-015]**

## 9. Flujos alternativos

- ALT-001 — Falta de dato crítico: si falta el monto (o la fecha es imposible), el sistema solicita aclaración en lugar de proponer. **[DECISIÓN: BD-019]**
- ALT-002 — Categoría de baja confianza: el sistema propone la categoría `OTHER` e informa la baja confianza, manteniendo la propuesta confirmable. **[DECISIÓN: BD-019]**
- ALT-003 — Monto alto: entre COP 10.000.000 y COP 100.000.000 la propuesta exige confirmación reforzada. **[DECISIÓN: BD-019]**
- ALT-004 — Posible duplicado: si el hash semántico coincide con un gasto reciente, la propuesta exige confirmación reforzada (la señal proviene de la detección determinista, no del modelo). **[DECISIÓN: BD-008, BD-011]**
- ALT-005 — Corrección antes de confirmar: el User corrige monto, fecha, categoría o descripción; el sistema recalcula la propuesta y la mantiene a la espera de confirmación. **[DECISIÓN: BD-012]**
- ALT-006 — Rechazo por el User: el User rechaza la propuesta y el draft queda en un estado terminal de rechazo de usuario, sin crear transacción. **[DECISIÓN: BD-009]**
- ALT-007 — Reintento idempotente: una clave de idempotencia repetida con el mismo contenido devuelve el mismo resultado sin duplicar. **[DECISIÓN: BD-010]**

## 10. Excepciones

Cada excepción indica el resultado observable de negocio (el código HTTP concreto se fija en la sección de API):

- EXC-001 — User no autenticado: la operación se rechaza sin procesarse. **[DECISIÓN: BD-005, BD-006]**
- EXC-002 — Acceso a recurso ajeno: se responde como "no encontrado" (indistinguible de inexistente), sin revelar existencia. **[DECISIÓN: BD-015; corrige REV-005]**
- EXC-003 — Sin consentimiento de IA: la interpretación no se ejecuta y se informa `consent_required`. **[DECISIÓN: BD-017]**
- EXC-004 — Salida de IA inválida: se rechaza la interpretación (falla cerrada) y no se crea transacción. **[DECISIÓN: BD-007]**
- EXC-005 — Rechazo por política: cuando la confianza es insuficiente, la moneda no es soportada o el monto excede el máximo, el sistema rechaza la interpretación en un **estado terminal de rechazo por política, distinto del rechazo del usuario**, con su propio evento. **[DECISIÓN: BD-019, BD-020, BD-025; corrige REV-001, REV-003]** *(REQUIERE VALIDACIÓN: nombre del estado/evento — BD-020.)*
- EXC-006 — Timeout o error del proveedor de IA: la interpretación falla sin crear transacción; el draft queda en estado de fallo. **[DECISIÓN: BD-018]**
- EXC-007 — Límite alcanzado: si se supera el límite de interpretaciones o de confirmaciones, la operación se rechaza por cuota. **[DECISIÓN: BD-024]**
- EXC-008 — Draft expirado: un draft vencido no puede confirmarse. **[SUPUESTO]** — expiración 24h (BD-016 fija retención; el TTL de confirmación se detalla en la máquina de estados).
- EXC-009 — Intento de corrección post-confirmación: un `Transaction` confirmado no se modifica; la corrección por reversión es de fase posterior. **[DECISIÓN: BD-013; corrige REV-016]**

## 11. Postcondiciones

- POST-001: un draft confirmado produce exactamente un `Transaction`. **[DECISIÓN: BD-010]**
- POST-002: un draft no confirmado (aclaración, rechazo de usuario, rechazo por política, expiración o fallo) no altera saldo ni consultas de transacciones. **[DECISIÓN: BD-009, BD-014]**
- POST-003: toda transición de estado queda auditada (actor, fecha UTC, origen/destino), sin secretos ni texto completo. **[DECISIÓN: BD-022]**
- POST-004: todo evento de negocio queda encolado transaccionalmente y es reprocesable de forma idempotente. **[DECISIÓN: BD-021]**
- POST-005: el gasto confirmado es consultable únicamente por su propietario. **[DECISIÓN: BD-015]**

## 12. Eventos de negocio esperados

Se listan los eventos de negocio del slice; su payload, versión y contrato técnico se definen en la sección de eventos. El catálogo debe cerrar 1:1 con las transiciones de estado. **[DECISIÓN: BD-021; ver dependencia REV-004]**

- EVT-001 — Borrador de transacción creado.
- EVT-002 — Transacción interpretada.
- EVT-003 — Aclaración solicitada.
- EVT-004 — Propuesta a la espera de confirmación.
- EVT-005 — Gasto confirmado.
- EVT-006 — Borrador rechazado por el usuario.
- EVT-007 — Interpretación rechazada por política. **[DECISIÓN: BD-020 — nombre por validar]**
- EVT-008 — Posible duplicado detectado (determinista). **[DECISIÓN: BD-011]**
- EVT-009 — Interpretación fallida (proveedor de IA). **[DECISIÓN: BD-018]**
- EVT-010 — Borrador corregido. **[DECISIÓN: BD-012]**
- EVT-011 — Borrador expirado. **[SUPUESTO — ligado a EXC-008]**

*Dependencia:* la sección de eventos debe incorporar EVT-007, EVT-010 y EVT-011 (hoy ausentes del catálogo técnico) y asignar un emisor concreto a EVT-008 (hallazgo REV-004).

## 13. Supuestos

Reversibles; cada uno indica la evidencia que obligaría a cambiarlo:

- SUP-001 (PRE-003): existe una cuenta por defecto por User. Cambiaría si el slice debe permitir elegir cuenta/bolsillo.
- SUP-002 (PRE-004): la taxonomía de categorías es un catálogo mínimo fijo para Colombia. Cambiaría si se requiere administración dinámica de categorías. **(BD referencia: catálogo mínimo)**
- SUP-003 (EXC-008): el TTL de confirmación de un draft es 24h. Cambiaría si producto define otra ventana de vigencia.
- SUP-004 (BD-016): retención del texto original: 30 días si no se confirma, 90 días si se confirma. Cambiaría por decisión de privacidad/legal.
- SUP-005 (BD-019): umbrales de confianza (confirmar ≥ 0.80; aclarar [0.50, 0.80); rechazar < 0.50) y rangos de monto (reforzada 10M–100M; rechazo > 100M). Cambiarían con la evaluación de calidad de IA.
- SUP-006 (BD-024): límite de interpretaciones (p. ej. 30/día) y de confirmaciones (60/mes). Cambiarían con telemetría real de costo y abuso.
- SUP-007 (BD-025): `NormalizedAmountCents` se calcula con tasa fija versionada en configuración. Cambiaría al habilitar multi-moneda.

## 14. Decisiones abiertas

- OPEN-001 (BLOQUEANTE, BD-020): definir el nombre y la semántica del **estado terminal de rechazo por política** y su evento (EVT-007), separados del rechazo de usuario. Debe resolverse antes de reescribir máquina de estados, política y catálogo de eventos. Responsable: Arquitectura. **[corrige REV-001]**
- OPEN-002 (Producto): confirmar el límite freemium (60 confirmaciones/mes) y el techo de interpretaciones. Referencia: SUP-006, BD-024.
- OPEN-003 (Privacidad/Legal): validar la retención del texto original (SUP-004) y el modelo de consentimiento estructural (BD-017).
- OPEN-004 (Producto/IA): validar umbrales de confianza y rangos de monto (SUP-005) contra el dataset de evaluación.
- OPEN-005 (Producto): confirmar si "le presté / fié / le di a" debe tratarse como gasto, préstamo o aclaración en el primer slice (hoy: aclaración). Referencia: Inception Deck §7.3.

## 15. Criterios para validar el incremento

El incremento se considera validado cuando, de forma verificable:

- VAL-001: un User piloto registra, confirma y consulta al menos tres gastos por texto con monto y fecha correctos. **[HECHO — alineado con Inception Deck §32]**
- VAL-002: la salida de IA que no cumple el esquema se rechaza siempre (falla cerrada), sin crear transacción. **[DECISIÓN: BD-007]**
- VAL-003: confirmar dos veces el mismo draft produce un único `Transaction` (idempotencia demostrada). **[DECISIÓN: BD-010]**
- VAL-004: un User no puede consultar ni confirmar drafts o transacciones de otro User; el recurso ajeno responde como inexistente. **[DECISIÓN: BD-015]**
- VAL-005: los rechazos (usuario, política, expiración, fallo) no dejan efectos en el ledger. **[DECISIÓN: BD-009, BD-014]**
- VAL-006: cada transición queda auditada y cada evento encolado transaccionalmente. **[DECISIÓN: BD-021, BD-022]**
- VAL-007: ningún camino del flujo permite a la IA decidir persistencia, identidad, autorización o límites. **[DECISIÓN: BD-007]**

---

## Informe de revisión

### Hallazgos corregidos (en estas áreas)

- **REV-005 (ALTO):** el acceso a recursos ajenos se unifica como "no encontrado" (EXC-002, VAL-004), eliminando la fuga de existencia por 403.
- **REV-014 (MEDIO):** se elimina la validación de "dominio financiero" antes de la IA; el paso 3 solo hace validaciones deterministas y el dominio se decide tras la interpretación (EXC-005/ALT).
- **REV-016 (MEDIO):** el escenario de corrección post-confirmación se reformula como excepción verificable (EXC-009): un `Transaction` confirmado no se modifica; la reversión es fase posterior.
- **REV-001 / REV-003 (BLOQUEANTE/ALTO):** se introduce explícitamente el rechazo por política como estado/evento terminal propio (EXC-005, EVT-007) y se retira `unsupported_currency` del camino de aclaración, dejándolo como rechazo por política.
- **REV-004 (ALTO, dependencia señalada):** se listan EVT-007, EVT-010 y EVT-011 como eventos de negocio esperados y se marca la necesidad de asignar emisor a EVT-008, para que la sección de eventos cierre 1:1.
- **Ambigüedades convertidas en condiciones verificables:** longitud de texto (1–500), consentimiento como precondición estructural, límites de uso como precondición, criterios de validación medibles (VAL-001…VAL-007).

### Decisiones preservadas

- Se preservan íntegras las decisiones vinculantes aplicables a estas áreas: BD-001 (alcance), BD-002 (fuera de alcance), BD-006 (identidad), BD-007 (responsabilidad del LLM), BD-009 (confirmación antes de persistir), BD-010 (idempotencia), BD-012 (correcciones), BD-013 (reversión diferida), BD-014 (saldo calculado), BD-015 (aislamiento), BD-016/BD-017 (mensajes y consentimiento), BD-018 (adaptador de IA), BD-019 (política de confianza), BD-021/BD-022 (outbox y auditoría), BD-024 (límites) y BD-025 (moneda/FX).

### Contradicciones pendientes

- **OPEN-001 / BD-020 (REQUIERE VALIDACIÓN):** persiste hasta que Arquitectura nombre el estado/evento de rechazo por política. Este archivo ya asume su existencia; la máquina de estados y el catálogo de eventos deben alinearse.
- La contradicción de rango de montos (schema vs política, REV-002) queda resuelta a nivel de decisión (la política gobierna el rango, BD-019), pero requiere ajuste efectivo en las secciones de Contrato IA y Política (fuera del ámbito de este archivo).

### Secciones que deberán actualizarse como consecuencia

- **Máquina de estados (§9 del master-draft):** añadir estado terminal de rechazo por política; quitar `unsupported_currency` de la transición a aclaración; confirmar el TTL (SUP-003).
- **Política de confianza y contrato de IA (§10–§11):** mover el control de rango de monto a la política; retirar/degradar `possibleDuplicateHint` (BD-008).
- **Eventos (§14):** incorporar EVT-007, EVT-010, EVT-011 y asignar emisor a EVT-008.
- **API (§12–§13):** fijar códigos HTTP de EXC-001…EXC-009, especialmente 404 para recurso ajeno (EXC-002) y el error `consent_required` (EXC-003).
- **Persistencia (§15):** columnas de consentimiento en `users`; contraparte como texto (BD-023); precedencia de idempotencia (BD-010).
- **Pruebas (§22–§23):** reformular el escenario de corrección post-confirmación y añadir cobertura de rechazo por política y de límite de interpretaciones.
