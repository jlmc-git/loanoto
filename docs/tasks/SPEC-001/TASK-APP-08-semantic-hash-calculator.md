# TASK-APP-08 — Servicio de cálculo de `SemanticHash` y detección de duplicado

## 1. Objetivo
Calcular el `SemanticHash` determinista y detectar si existe un duplicado del propio usuario en la ventana configurable.

## 2. Contexto funcional mínimo
La detección de duplicados es determinista y solo usa datos del propio usuario (nunca la señal del LLM). El hash se calcula con normalización exacta. El resultado (hash + bool de match) alimenta a la política (APP-07).

## 3. Decisiones vinculantes aplicables
- **BD-011:** `semantic_hash = SHA-256(userId + amountCents + occurredAt(fecha) + descripción normalizada)`, normalización NFD + minúsculas + colapso de espacios, ventana por defecto 24h configurable; match exige confirmación reforzada.
- Invariante DINV-013: duplicado exclusivamente determinista.
- SEC-REQ-033: `semantic_hash` es seudónimo; no se expone en API ni eventos.

## 4. Contratos aplicables
- `SemanticHashCalculator.Compute(userId, amountCents, occurredAtDate, description) : SemanticHash` (SHA-256; normalización NFD + minúsculas + colapso de espacios).
- `IDuplicateDetector.ExistsAsync(userId, semanticHash, window, ct) : Task<bool>` (usa `ITransactionDraftRepository`/`ITransactionRepository`; ventana 24h por defecto desde `PolicyOptions`).

## 5. Invariantes aplicables
- Determinismo: dos entradas equivalentes producen el mismo hash.
- Solo datos del propio usuario.

## 6. Errores aplicables
Ninguno (retorna hash + bool).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Duplicates/SemanticHashCalculator.cs` (+ interfaz)
- `backend/src/FinanceCore.Application/TransactionDrafts/Duplicates/IDuplicateDetector.cs` (+ impl)
- Tests unitarios.

## 8. Archivos prohibidos
- Similitud difusa.
- Usar la señal del LLM (`possibleDuplicateHint`).

## 9. Dependencias
- TASK-DOM-04, TASK-DOM-11.

## 10. Implementación esperada
1. Calculadora determinista con normalización exacta (NFD + minúsculas + colapso de espacios).
2. Detector que consulta por `semantic_hash` en la ventana (repos del propio usuario).

## 11. Pruebas exactas
- Dos entradas equivalentes producen el mismo hash.
- La normalización se aplica (espacios/mayúsculas/acentos).
- El match ignora cualquier hint de IA (TEST-POL-002).

## 12. Criterios de aceptación
- Determinismo verificado.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-8; normalización exacta; solo datos del propio usuario.
- No similitud difusa ni señal del LLM.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-08).
- `decisions.md` (BD-011); `06-security-and-privacy.md` (SEC-REQ-033); `05-persistence.md` §2.4.
