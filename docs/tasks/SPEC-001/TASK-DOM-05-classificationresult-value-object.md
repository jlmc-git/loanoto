# TASK-DOM-05 — VO `ClassificationResult`

## 1. Objetivo
Implementar el value object inmutable `ClassificationResult` que representa la salida de IA ya validada, con sus tipos anidados.

## 2. Contexto funcional mínimo
`ClassificationResult` es el insumo de la política determinista. Es la salida de IA **ya validada** contra el JSON Schema (la validación es APP-06). No contiene lógica de decisión (eso es política, APP-07) ni realiza llamadas al proveedor (INF-14).

## 3. Decisiones vinculantes aplicables
- **BD-007:** el LLM solo interpreta; su salida se usa tras validación de esquema.
- Invariante DINV-004: el LLM no persiste ni autoriza; su salida solo se usa tras validación.

## 4. Contratos aplicables
Estructura (de `03-ai-contracts.md` §6): VO inmutable con:
- `Intent` (enum de IA), `CategoryCode?` (string), `OverallConfidence` (double).
- `Amount?` (tipo anidado `AmountExtraction { long ValueCents, string Currency, string RawText, double Confidence }`).
- `OccurredAt?` (tipo anidado `DateExtraction { DateOnly/DateTimeOffset Value, TransactionDateSource Source, double Confidence }`).
- `Category?` (tipo anidado `CategoryExtraction { string Code, string Label, double Confidence }`).
- `MerchantOrCounterparty?`, `Description?`.
- `MissingFields` (colección), `Ambiguities` (colección).

## 5. Invariantes aplicables
- Inmutable; campos nulos permitidos (p. ej. `Amount` puede ser null si figura en `MissingFields`).
- Sin lógica de decisión.

## 6. Errores aplicables
Ninguno (la validación y `ai_output_invalid` ocurren en APP-06).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Classifications/ClassificationResult.cs` (con tipos anidados `AmountExtraction`, `DateExtraction`, `CategoryExtraction`).
- Test unitario de construcción.

## 8. Archivos prohibidos
- Validación JSON Schema (APP-06); llamada al proveedor (INF-14).

## 9. Dependencias
- TASK-DOM-02, TASK-DOM-03.

## 10. Implementación esperada
VO inmutable con los campos y tipos anidados de la sección 4; permite construir con campos opcionales nulos.

## 11. Pruebas exactas
- Unit: construcción con `Amount`/`OccurredAt`/`Category` nulos permitida.
- Unit: construcción con todos los campos presentes.

## 12. Criterios de aceptación
- Estructura 1:1 con `03-ai-contracts.md` §6.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2; sin lógica de decisión (eso es política).
- No decidir desenlace ni persistir.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-05).
- `02-domain-model-and-states.md` §3.4; `03-ai-contracts.md` §6; `decisions.md` (BD-007).
