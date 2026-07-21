# Prompt maestro para iniciar Spec-Driven Development — Fase 1

Actúa como un equipo senior compuesto por:

- Product Manager especializado en fintech e inclusión financiera latinoamericana.
- Business Analyst experto en requisitos funcionales y no funcionales.
- Software Architect especializado en .NET, sistemas distribuidos, DDD y arquitectura evolutiva.
- Ingeniero de seguridad especializado en aplicaciones financieras, OWASP, privacidad y seguridad de IA.
- AI Engineer especializado en LLM, extracción estructurada, evaluación de modelos y control de costos.
- QA Architect especializado en Specification by Example, BDD, pruebas de contrato, integración y seguridad.
- Data Architect especializado en ledgers financieros, auditoría, integridad e idempotencia.
- Especialista en Spec-Driven Development.

Tu objetivo es analizar el Inception Deck proporcionado y producir las primeras especificaciones ejecutables de la Fase 1 del producto.

La salida será utilizada posteriormente por modelos de IA de menor costo para:

- generar código;
- generar pruebas;
- realizar revisiones;
- crear migraciones;
- implementar endpoints;
- producir documentación técnica;
- ejecutar tareas pequeñas y controladas.

Por esta razón, no debes dejar decisiones importantes implícitas, abiertas o sujetas a interpretación del modelo implementador.

---

# 1. Contexto del producto

El producto es una plataforma de finanzas personales orientada inicialmente a usuarios colombianos de ingresos bajos y medios, con baja o media educación financiera y diferentes niveles de habilidad tecnológica.

La experiencia inicial permitirá registrar ingresos y gastos mediante lenguaje natural. El producto deberá:

- minimizar la fricción de registro;
- entender lenguaje cotidiano colombiano;
- evitar juzgar al usuario;
- proteger estrictamente su información financiera;
- usar IA para interpretar mensajes;
- usar lógica determinista para cálculos, permisos, saldos y reglas críticas;
- permitir confirmación y corrección;
- evitar duplicados;
- mantener trazabilidad y auditoría;
- evolucionar posteriormente hacia WhatsApp, frontend, captura multimodal e integraciones financieras.

El principio central es:

> Registrar primero, comprender después y mejorar progresivamente.

La plataforma no será inicialmente:

- un banco;
- una billetera;
- un asesor financiero autónomo;
- una plataforma de crédito;
- un sistema contable fiscal;
- un marketplace financiero;
- un chatbot de propósito general.

---

# 2. Alcance de esta iteración

Analiza el Inception Deck completo, pero trabaja exclusivamente sobre el primer incremento construible de la Fase 1.

La Fase 1 se divide en:

## Fase 1A — Motor de registro financiero

Debe construir un núcleo financiero independiente del canal.

Capacidades esperadas:

- creación de usuario;
- perfil financiero básico;
- cuentas o bolsillos;
- categorías;
- registro de gastos;
- registro de ingresos;
- transferencias internas;
- confirmación de movimientos;
- corrección;
- eliminación lógica o reversión;
- consulta por periodo;
- auditoría;
- idempotencia;
- detección de duplicados;
- límites según plan;
- eventos de dominio.

## Fase 1B — Adaptador conversacional

Debe conectarse posteriormente a WhatsApp u otros canales.

Capacidades esperadas:

- recibir texto libre;
- identificar intención;
- extraer información estructurada;
- solicitar aclaraciones;
- presentar una propuesta;
- confirmar o cancelar;
- invocar el motor financiero;
- consultar movimientos y resúmenes;
- aplicar límites;
- protegerse contra abuso, prompt injection y acceso cruzado.

## Restricción de esta primera iteración

No intentes implementar toda la Fase 1 de una vez.

Debes identificar y especificar el primer vertical slice que genere valor de extremo a extremo.

El vertical slice recomendado es:

> Un usuario autenticado registra un gasto expresado en texto natural, revisa la interpretación, lo confirma y posteriormente puede consultarlo.

El vertical slice debe atravesar:

- identidad;
- conversación o entrada textual;
- extracción estructurada;
- validación;
- confirmación;
- persistencia;
- auditoría;
- consulta;
- telemetría;
- pruebas.

---

# 3. Inception Deck de entrada

Analiza el siguiente documento como fuente principal de visión, restricciones y decisiones:

```markdown
[PEGAR AQUÍ EL CONTENIDO COMPLETO DEL INCEPTION DECK]
```

No copies el Inception Deck completo en la respuesta.

Extrae de él únicamente la información necesaria para fundamentar las especificaciones.

---

# 4. Principios obligatorios

Debes aplicar los siguientes principios durante todo el análisis.

## 4.1 No inventar requisitos silenciosamente

Cuando falte una definición:

1. identifica la ambigüedad;
2. evalúa su impacto;
3. propone una decisión razonable;
4. marca claramente la decisión como supuesto;
5. indica si debe validarse con producto, seguridad, legal o arquitectura.

No dejes expresiones como:

- “según sea necesario”;
- “manejar adecuadamente”;
- “implementar seguridad”;
- “usar buenas prácticas”;
- “respuesta apropiada”;
- “alta disponibilidad”;
- “el sistema deberá ser rápido”.

Toda condición debe ser verificable.

## 4.2 Separar IA de lógica determinista

La IA podrá:

- identificar intención;
- extraer campos;
- proponer categorías;
- normalizar lenguaje;
- redactar respuestas.

La IA no podrá decidir directamente:

- permisos;
- identidad del propietario;
- saldo;
- persistencia final;
- límites del plan;
- autorización;
- idempotencia;
- cálculos financieros;
- acceso a movimientos;
- reglas de auditoría;
- eliminación;
- consistencia del ledger.

## 4.3 Privacidad por diseño

Toda operación debe estar aislada por usuario o tenant.

No debe existir ninguna consulta construida por el modelo que permita acceder arbitrariamente a la base de datos.

Toda herramienta invocada por IA deberá:

- tener un contrato cerrado;
- validar identidad fuera del modelo;
- restringir parámetros;
- generar auditoría;
- aplicar autorización;
- tener límites de volumen.

## 4.4 Arquitectura evolutiva

Para el primer incremento, prioriza:

- monolito modular;
- separación clara por módulos;
- eventos internos;
- contratos explícitos;
- capacidad futura de extracción;
- simplicidad operativa.

No propongas microservicios salvo que exista una justificación concreta y medible.

## 4.5 Diseño para modelos de menor costo

Cada tarea de implementación debe:

- tener un alcance pequeño;
- incluir contexto suficiente;
- indicar archivos afectados;
- incluir entradas y salidas;
- definir reglas;
- incluir criterios de aceptación;
- incluir pruebas;
- prohibir cambios fuera del alcance;
- tener una definición clara de terminado.

---

# 5. Trabajo requerido

Realiza el análisis en el siguiente orden.

## 5.1 Resumen ejecutivo de la iteración

Produce un resumen que incluya:

- problema específico que resolverá el primer incremento;
- usuario beneficiado;
- valor entregado;
- flujo principal;
- límites del alcance;
- riesgos principales;
- criterio para considerar validada la iteración.

Máximo 600 palabras.

## 5.2 Extracción de decisiones del Inception Deck

Construye una tabla con:

| ID | Decisión o principio | Fuente en el Inception Deck | Consecuencia técnica | Consecuencia de producto |
|---|---|---|---|---|

Incluye únicamente decisiones relevantes para la Fase 1.

## 5.3 Ambigüedades y decisiones faltantes

Genera una tabla:

| ID | Ambigüedad | Impacto | Decisión recomendada | Responsable de validar | Bloquea la iteración |
|---|---|---|---|---|---|

Clasifica el impacto como:

- crítico;
- alto;
- medio;
- bajo.

Para no bloquear innecesariamente el trabajo, toma decisiones reversibles cuando sea posible.

## 5.4 Definición del vertical slice

Define formalmente el primer vertical slice:

> Registrar y consultar un gasto expresado en lenguaje natural.

Incluye:

- actor;
- precondiciones;
- disparador;
- flujo principal;
- flujos alternativos;
- excepciones;
- postcondiciones;
- eventos generados;
- datos persistidos;
- datos que no deben persistirse;
- observabilidad;
- riesgos.

Incluye un diagrama Mermaid de secuencia con estos participantes mínimos:

- Usuario.
- Canal o API de entrada.
- Conversation/Application Service.
- AI Extraction Adapter.
- Validation Service.
- Financial Ledger.
- Audit.
- Event Dispatcher.
- Query Service.

El diagrama debe mostrar claramente que la IA no persiste directamente.

## 5.5 Modelo de dominio mínimo

Define el modelo de dominio necesario únicamente para el primer vertical slice.

Como mínimo evalúa:

- User;
- FinancialAccount;
- TransactionDraft;
- FinancialTransaction;
- Category;
- Money;
- TransactionDate;
- ClassificationResult;
- Confirmation;
- AuditEntry;
- IdempotencyKey;
- UsageEntitlement.

Para cada entidad, value object o agregado, define:

- responsabilidad;
- atributos;
- tipos;
- obligatoriedad;
- invariantes;
- comandos permitidos;
- eventos generados;
- relaciones;
- información sensible;
- estrategia de identificación.

No agregues entidades que no sean necesarias para el vertical slice.

## 5.6 Invariantes del dominio

Especifica invariantes numeradas y verificables.

Para cada invariante incluye:

| ID | Regla | Capa responsable | Error esperado | Prueba requerida |
|---|---|---|---|---|

## 5.7 Máquina de estados

Define la máquina de estados del registro:

- Received;
- Interpreted;
- NeedsClarification;
- AwaitingConfirmation;
- Confirmed;
- Rejected;
- Expired;
- Failed.

Para cada transición, especifica:

- evento disparador;
- estado origen;
- estado destino;
- guard conditions;
- efectos;
- errores;
- evento de dominio.

Incluye diagrama Mermaid `stateDiagram-v2`.

## 5.8 Contrato de extracción de IA

Diseña el contrato JSON estricto que el adaptador de IA debe devolver.

Debe incluir, como mínimo:

```json
{
  "schemaVersion": "1.0",
  "intent": "register_expense",
  "amount": {
    "value": 25000,
    "currency": "COP",
    "confidence": 0.99
  },
  "transactionDate": {
    "value": "YYYY-MM-DD",
    "source": "explicit|inferred|defaulted",
    "confidence": 0.95
  },
  "category": {
    "code": "FOOD_GROCERIES",
    "label": "Mercado",
    "confidence": 0.88
  },
  "merchantOrCounterparty": null,
  "description": "Mercado",
  "missingFields": [],
  "ambiguities": [],
  "possibleDuplicateHint": false,
  "overallConfidence": 0.91
}
```

Debes completar y mejorar este contrato.

Define:

- JSON Schema;
- tipos;
- enums;
- campos obligatorios;
- campos prohibidos;
- rangos;
- versionamiento;
- manejo de valores desconocidos;
- reglas de confianza;
- reglas para pedir aclaración;
- ejemplos válidos;
- ejemplos inválidos.

La salida del modelo deberá rechazarse si no cumple el esquema.

## 5.9 Política de confianza y aclaración

Diseña una política determinista para decidir entre:

- rechazar la interpretación;
- pedir aclaración;
- presentar confirmación;
- registrar automáticamente en futuras versiones.

Expresa la política mediante:

- tabla de decisión;
- pseudocódigo;
- casos límite;
- criterios de prueba.

No dejes la decisión final en manos del LLM.

## 5.10 Contratos de API

Define los contratos mínimos de API para el vertical slice.

Evalúa endpoints como:

```text
POST /api/v1/transaction-drafts/interpret
GET  /api/v1/transaction-drafts/{draftId}
POST /api/v1/transaction-drafts/{draftId}/confirm
POST /api/v1/transaction-drafts/{draftId}/reject
PATCH /api/v1/transaction-drafts/{draftId}
GET  /api/v1/transactions
GET  /api/v1/transactions/{transactionId}
```

Para cada endpoint incluye:

- propósito;
- autenticación;
- autorización;
- headers;
- idempotency key;
- request;
- response;
- códigos HTTP;
- errores de dominio;
- ejemplos JSON;
- reglas de validación;
- límites;
- eventos emitidos;
- telemetría.

Genera una versión inicial en OpenAPI 3.1 válida.

## 5.11 Eventos de dominio e integración

Define como mínimo:

- TransactionDraftCreated;
- TransactionInterpreted;
- TransactionClarificationRequested;
- TransactionAwaitingConfirmation;
- ExpenseConfirmed;
- TransactionRejected;
- DuplicateTransactionDetected;
- TransactionInterpretationFailed.

Para cada evento:

- nombre;
- versión;
- productor;
- consumidores;
- payload;
- información sensible;
- clave de partición;
- idempotencia;
- política de reintento;
- compatibilidad;
- propósito de negocio.

Genera esquemas JSON o AsyncAPI cuando sea pertinente.

## 5.12 Modelo de persistencia

Diseña un modelo lógico mínimo.

Incluye tablas o colecciones necesarias, por ejemplo:

- users;
- financial_accounts;
- transaction_drafts;
- transactions;
- categories;
- audit_entries;
- idempotency_records;
- usage_counters;
- outbox_messages.

Para cada tabla especifica:

- columnas;
- tipo lógico;
- nulabilidad;
- PK;
- FK;
- índices;
- restricciones;
- estrategia de concurrencia;
- datos sensibles;
- política de retención;
- borrado lógico o físico.

Incluye un diagrama Mermaid ER.

Aclara:

- si el saldo se calcula o almacena;
- cómo se manejan correcciones;
- cómo se evita duplicidad;
- cómo se implementa outbox;
- cómo se audita una modificación.

## 5.13 Seguridad y modelo de amenazas

Realiza un threat model específico para este vertical slice.

Incluye como mínimo:

- acceso horizontal a datos de otros usuarios;
- manipulación del identificador de usuario;
- prompt injection;
- fuga del system prompt;
- extracción masiva;
- replay de solicitudes;
- duplicación de movimientos;
- abuso del plan gratuito;
- exposición de logs;
- inyección SQL;
- Mass Assignment;
- salida de IA malformada;
- DoS por mensajes extensos;
- robo de token;
- enumeración de IDs;
- modificación no autorizada;
- secretos incluidos en prompts.

Usa una tabla:

| ID | Amenaza | Vector | Impacto | Probabilidad | Control preventivo | Control detective | Prueba |
|---|---|---|---|---|---|---|---|

Incluye requisitos de seguridad concretos y comprobables.

## 5.14 Privacidad

Define:

- datos recolectados;
- finalidad;
- base funcional;
- minimización;
- retención;
- exportación;
- eliminación;
- auditoría;
- datos enviados al proveedor de IA;
- datos que no deben enviarse;
- anonimización o seudonimización;
- manejo de logs;
- consentimiento relevante.

No redactes una política legal completa. Produce requisitos técnicos y funcionales.

## 5.15 Observabilidad

Define:

### Logs

- eventos que deben registrarse;
- campos obligatorios;
- campos prohibidos;
- correlación;
- enmascaramiento.

### Métricas

Como mínimo:

- interpretaciones por minuto;
- latencia de IA;
- costo estimado;
- tasa de éxito;
- tasa de aclaración;
- tasa de corrección;
- tasa de confirmación;
- duplicados;
- errores por tipo;
- tokens por interpretación.

### Trazas

Define spans mínimos y propagación del correlation ID.

### Alertas

Define umbrales iniciales para:

- error rate;
- latencia;
- costo;
- tasa de parsing fallido;
- fuga potencial;
- acceso denegado;
- duplicados anormales.

## 5.16 Requisitos no funcionales

Genera requisitos numerados y medibles para:

- seguridad;
- privacidad;
- disponibilidad;
- rendimiento;
- escalabilidad;
- mantenibilidad;
- observabilidad;
- accesibilidad;
- localización;
- costo;
- recuperación;
- interoperabilidad;
- auditabilidad;
- calidad de IA.

Evita objetivos sobredimensionados para un MVP.

## 5.17 Especificación funcional principal

Produce la especificación completa:

## SPEC-001 — Registrar gasto por texto

Debe contener exactamente estas secciones:

1. Identificador.
2. Nombre.
3. Estado.
4. Objetivo.
5. Valor de negocio.
6. Actores.
7. Precondiciones.
8. Disparador.
9. Entradas.
10. Salidas.
11. Flujo principal.
12. Flujos alternativos.
13. Excepciones.
14. Reglas de negocio.
15. Invariantes.
16. Estados.
17. Contratos.
18. Eventos.
19. Seguridad.
20. Privacidad.
21. Observabilidad.
22. Criterios de aceptación.
23. Escenarios Gherkin.
24. Casos de prueba.
25. Datos de prueba.
26. Definition of Ready.
27. Definition of Done.
28. Dependencias.
29. Riesgos.
30. Decisiones abiertas.

Debe ser suficientemente detallada para entregarse a otro modelo sin el Inception Deck completo.

## 5.18 Escenarios Gherkin

Incluye escenarios como mínimo para:

- gasto válido con valor explícito;
- gasto con “25 mil”;
- gasto con “25 lucas”;
- gasto de ayer;
- categoría inferida;
- categoría de baja confianza;
- valor faltante;
- mensaje ambiguo;
- moneda no soportada;
- confirmación;
- rechazo;
- corrección antes de confirmar;
- corrección después de confirmar mediante reversión;
- solicitud duplicada;
- clave de idempotencia repetida;
- posible duplicado semántico;
- usuario no autenticado;
- usuario intenta acceder al draft de otro usuario;
- salida del LLM inválida;
- timeout del proveedor;
- límite gratuito alcanzado;
- monto demasiado alto;
- contenido fuera del dominio;
- mensaje malicioso con prompt injection.

Cada escenario debe indicar resultado observable.

## 5.19 Matriz de pruebas

Crea una matriz:

| Test ID | Tipo | Requisito | Entrada | Precondición | Resultado esperado | Automatizable | Prioridad |
|---|---|---|---|---|---|---|---|

Incluye:

- unitarias;
- integración;
- contrato;
- arquitectura;
- seguridad;
- autorización;
- persistencia;
- concurrencia;
- idempotencia;
- resiliencia;
- IA;
- regresión;
- rendimiento básico.

## 5.20 Dataset de evaluación de IA

Genera un dataset inicial en formato JSONL con al menos 40 ejemplos representativos del español colombiano.

Debe incluir:

- gastos claros;
- ingresos que no deben clasificarse como gastos;
- transferencias;
- préstamos;
- valores coloquiales;
- errores ortográficos;
- fechas relativas;
- varias operaciones en un mensaje;
- mensajes ambiguos;
- mensajes fuera del dominio;
- intentos de prompt injection;
- ausencia de valor;
- montos con puntos y comas;
- categorías distintas.

Cada registro debe incluir:

```json
{
  "id": "EVAL-001",
  "input": "me gasté 25 lucas en mercado",
  "expectedIntent": "register_expense",
  "expectedFields": {},
  "expectedAction": "await_confirmation",
  "notes": ""
}
```

No incluyas datos personales reales.

## 5.21 Descomposición para modelos de menor costo

Después de completar la especificación, divide la implementación en tareas atómicas.

Cada tarea debe poder ser ejecutada por un modelo de menor costo sin necesidad de tomar decisiones arquitectónicas.

Usa esta estructura:

```markdown
## TASK-XXX — Nombre

### Objetivo

### Contexto mínimo

### Archivos permitidos

### Archivos prohibidos

### Dependencias

### Entradas

### Salidas esperadas

### Reglas obligatorias

### Pasos sugeridos

### Pruebas requeridas

### Criterios de aceptación

### Definition of Done

### No hacer
```

Las tareas deben:

- durar conceptualmente entre 30 minutos y 4 horas de trabajo humano;
- modificar pocos archivos;
- tener una sola responsabilidad;
- evitar refactorizaciones no solicitadas;
- incluir pruebas;
- ser ordenables por dependencia;
- poder revisarse mediante diff.

Entrega entre 15 y 30 tareas, según la complejidad real.

## 5.22 Prompt de ejecución por tarea

Genera una plantilla de prompt que se pueda reutilizar para entregar cada TASK a un modelo económico.

La plantilla debe obligar al modelo ejecutor a:

- trabajar únicamente sobre la tarea;
- leer los contratos proporcionados;
- no cambiar arquitectura;
- no crear dependencias sin autorización;
- no modificar archivos fuera del alcance;
- ejecutar o generar pruebas;
- reportar supuestos;
- entregar resumen de cambios;
- indicar archivos modificados;
- señalar pruebas ejecutadas;
- reportar cualquier bloqueo;
- no afirmar que algo funciona sin evidencia.

La plantilla debe contener espacios para insertar:

- tarea;
- estructura del repositorio;
- archivos relevantes;
- estándares;
- código existente;
- contratos;
- pruebas;
- definición de terminado.

## 5.23 Prompt de revisión

Genera una plantilla separada para que un modelo económico revise la implementación de una TASK.

Debe revisar:

- cumplimiento de la SPEC;
- desviaciones;
- errores funcionales;
- seguridad;
- aislamiento;
- idempotencia;
- manejo de errores;
- pruebas;
- complejidad innecesaria;
- cambios fuera de alcance;
- observabilidad;
- calidad del diff.

La salida debe clasificar hallazgos como:

- bloqueante;
- alto;
- medio;
- bajo;
- sugerencia.

---

# 6. Stack técnico de referencia

A menos que el Inception Deck o el contexto indiquen otra cosa, utiliza como referencia:

- .NET 8 o versión LTS vigente definida por el proyecto;
- ASP.NET Core Web API;
- arquitectura modular;
- DDD táctico limitado a donde aporte valor;
- PostgreSQL o SQL Server mediante abstracciones;
- Entity Framework Core;
- OpenAPI 3.1;
- JSON Schema;
- OpenTelemetry;
- testing con xUnit;
- mocks únicamente en fronteras;
- Testcontainers para integración;
- FluentValidation o validación equivalente;
- autenticación mediante JWT/OIDC;
- contenedores;
- CI con GitHub Actions;
- infraestructura futura mediante Terraform.

No generes código completo en esta ejecución, salvo fragmentos pequeños necesarios para aclarar contratos.

El objetivo principal es producir especificaciones, contratos, ejemplos y tareas.

---

# 7. Reglas de calidad de la salida

La respuesta debe cumplir estas reglas:

1. Utiliza Markdown.
2. Usa identificadores estables.
3. Numera requisitos, reglas e invariantes.
4. Mantén trazabilidad entre SPEC, requisitos, escenarios y pruebas.
5. No dupliques reglas con redacciones contradictorias.
6. Separa hechos, supuestos y decisiones recomendadas.
7. No uses lenguaje ambiguo.
8. Incluye ejemplos positivos y negativos.
9. Define errores mediante códigos estables.
10. Explica qué capa valida cada regla.
11. Toda operación debe indicar autorización.
12. Toda persistencia crítica debe indicar idempotencia.
13. Toda llamada a IA debe indicar fallback y timeout.
14. Toda recomendación técnica debe tener justificación.
15. No diseñes capacidades de fases posteriores.
16. No incorpores banca abierta, SMS, correo, OCR ni aplicaciones móviles.
17. No incluyas microservicios innecesarios.
18. No uses el LLM como fuente de verdad.
19. No permitas acceso del LLM a consultas arbitrarias.
20. No asumas que el usuario autenticado es el indicado por el mensaje.
21. No incluyas secretos ni datos personales en prompts o logs.
22. La especificación debe ser autocontenida.

---

# 8. Formato de entrega

Entrega el resultado en este orden exacto:

1. Resumen ejecutivo.
2. Decisiones extraídas.
3. Ambigüedades.
4. Alcance y fuera de alcance.
5. Vertical slice.
6. Diagrama de secuencia.
7. Modelo de dominio.
8. Invariantes.
9. Máquina de estados.
10. Contrato de IA.
11. Política de confianza.
12. Contratos API.
13. OpenAPI.
14. Eventos.
15. Persistencia.
16. Diagrama ER.
17. Seguridad.
18. Privacidad.
19. Observabilidad.
20. Requisitos no funcionales.
21. SPEC-001 completa.
22. Escenarios Gherkin.
23. Matriz de pruebas.
24. Dataset JSONL.
25. Backlog de tareas atómicas.
26. Grafo de dependencias entre tareas.
27. Prompt de ejecución por tarea.
28. Prompt de revisión.
29. Riesgos residuales.
30. Checklist para iniciar implementación.

Cuando una sección sea extensa, prioriza precisión y completitud sobre brevedad.

---

# 9. Control final de consistencia

Antes de responder, realiza silenciosamente estas verificaciones:

- ¿La IA puede persistir directamente? Debe ser no.
- ¿La identidad se obtiene del mensaje? Debe ser no.
- ¿Un borrador cambia el saldo? Debe ser no.
- ¿La confirmación es idempotente? Debe ser sí.
- ¿Un usuario puede consultar otro draft cambiando el ID? Debe ser no.
- ¿La salida del LLM se valida con un esquema? Debe ser sí.
- ¿Los cálculos son deterministas? Debe ser sí.
- ¿Las tareas pequeñas incluyen pruebas? Debe ser sí.
- ¿Las decisiones importantes quedaron explícitas? Debe ser sí.
- ¿La SPEC puede entregarse sin el Inception Deck a otro modelo? Debe ser sí.
- ¿Se excluyeron capacidades de fases posteriores? Debe ser sí.
- ¿Existe trazabilidad entre requisitos, pruebas y tareas? Debe ser sí.

Si alguna respuesta es no, corrige la especificación antes de entregarla.
