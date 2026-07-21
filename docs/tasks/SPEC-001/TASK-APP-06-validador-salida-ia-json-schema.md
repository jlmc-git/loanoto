# TASK-APP-06 — Validador de salida IA (JSON Schema) → `ClassificationResult`

## 1. Objetivo
Validar el `ClassificationRawResult` contra el JSON Schema `ExpenseExtractionResult 1.0` (falla cerrada) y construir `ClassificationResult`, o devolver `ai_output_invalid`.

## 2. Contexto funcional mínimo
La salida del proveedor es no confiable. Se valida contra el esquema declarado por `schemaVersion`; una versión desconocida es inválida. `additionalProperties:false` en todos los niveles. No hay reparación heurística ni reintento (eso lo gobierna INF-14).

## 3. Decisiones vinculantes aplicables
- **BD-007:** validación obligatoria contra JSON Schema; falla cerrada.
- Invariante DINV-004: la salida solo se usa tras validación.
- SEC-REQ-014: falla cerrada; versión desconocida → inválida.

## 4. Contratos aplicables
JSON Schema `ExpenseExtractionResult 1.0` (`03 §6`), requeridos: `schemaVersion` (const `1.0`), `intent`, `amount` (obj|null), `transactionDate` (obj|null), `category` (obj|null), `merchantOrCounterparty`, `description`, `missingFields`, `ambiguities`, `overallConfidence`. `additionalProperties:false` en todos los niveles.
Secuencia de validación (`03 §10`):
1. VAL-AI-001: parsear JSON; si falla → `ai_output_invalid`.
2. VAL-AI-002: validar contra el schema de la `schemaVersion`; si falla → `ai_output_invalid`.
3. VAL-AI-003: rechazar cualquier propiedad prohibida/adicional.
4. VAL-AI-004: coherencia mínima (si `intent==register_expense`, `amount` no puede ser null salvo que figure en `missingFields`).
5. VAL-AI-005: construir `ClassificationResult` solo si 1–4 pasan.

## 5. Invariantes aplicables
- Falla cerrada: ante cualquier duda, no se construye `ClassificationResult`.
- Versión de schema desconocida → inválido.

## 6. Errores aplicables
- `ai_output_invalid` (mapeado a 422 en API).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Classifications/AiSchemaValidator.cs`
- `backend/src/FinanceCore.Application/Classifications/expense-extraction-result-1.0.schema.json` (recurso embebido)
- `backend/src/FinanceCore.Application/Classifications/ClassificationResultFactory.cs`
- Tests unitarios.
- Añadir un único paquete de validación JSON Schema a `FinanceCore.Application.csproj`.

## 8. Archivos prohibidos
- Reparación heurística (MF-003).
- Reintento (INF-14).
- Decidir el desenlace (APP-07).

## 9. Dependencias
- TASK-APP-05.

## 10. Implementación esperada
1. Incrustar el schema como recurso embebido.
2. `AiSchemaValidator` que ejecuta VAL-AI-001..005 y devuelve `Result<ClassificationResult>`.
3. `ClassificationResultFactory` que construye el VO desde la salida validada.

## 11. Pruebas exactas
- BAD-1 (sin `schemaVersion`) → `ai_output_invalid`.
- BAD-2 (propiedad prohibida como `userId`/`persist`) → `ai_output_invalid`.
- BAD-3 (`valueCents` como string) → `ai_output_invalid`.
- OK-1 (salida válida) → `ClassificationResult` construido (TEST-AI-001 unit).

## 12. Criterios de aceptación
- Falla cerrada demostrada por tests.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; `additionalProperties:false`; versión desconocida → inválido.
- No decidir desenlace (APP-07).

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-06).
- `03-ai-contracts.md` §6/§9/§10; `06-security-and-privacy.md` (SEC-REQ-014); `decisions.md` (BD-007).
