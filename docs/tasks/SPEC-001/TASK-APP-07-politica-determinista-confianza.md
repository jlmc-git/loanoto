# TASK-APP-07 — Servicio de política determinista de confianza

## 1. Objetivo
Implementar la tabla de decisión (casos 1–12) que, a partir de un `ClassificationResult`, produce un `PolicyOutcome` de forma determinista.

## 2. Contexto funcional mínimo
La política, no el LLM, decide el desenlace (proponer/aclarar/rechazar/reforzar). Consume umbrales desde `PolicyOptions` (no hardcode). El flag `semanticDuplicateExists` se inyecta ya calculado (por APP-08); la política no consulta la BD ni llama a IA.

## 3. Decisiones vinculantes aplicables
- **BD-019:** umbrales `overallConfidence` 0.80/0.50; `amount.confidence` ≥ 0.85; `category.confidence` < 0.70 → OTHER; rango monto > COP 100M → fuera de rango; (10M, 100M] → reforzada.
- **BD-025:** moneda ≠ COP → `unsupported_currency` (rechazo por política).
- Invariantes DINV-013 (duplicado determinista) y DINV-015 (la política decide, no el LLM).

## 4. Contratos aplicables
Tabla de decisión (orden exacto, `03 §12`):
1. JSON inválido/propiedad prohibida/versión desconocida → `ai_output_invalid` (queda inválido).
2. `intent == out_of_domain` → RejectByPolicy `out_of_domain`.
3. `intent != register_expense` → RejectByPolicy `unsupported_intent`.
4. `amount == null` o `amount.confidence < 0.85` → NeedsClarification `amount_required`.
5. `amount.currency != COP` → RejectByPolicy `unsupported_currency`.
6. `transactionDate` inválida o futura > 1 día → NeedsClarification `date_unclear`.
7. `amount.valueCents > 100.000.000 * 100` → RejectByPolicy `amount_out_of_range`.
8. `overallConfidence < 0.50` → RejectByPolicy `low_confidence`.
9. `overallConfidence < 0.80` → NeedsClarification `needs_clarification`.
10. `category.confidence < 0.70` → proponer con `OTHER` (aviso) `category_low_confidence`.
11. `valueCents` en (10.000.000, 100.000.000] COP o match de `SemanticHash` → AwaitReinforcedConfirmation `reinforced_confirmation`.
12. Resto → AwaitConfirmation `await_confirmation`.

Interfaz: `IConfidencePolicy.Decide(ClassificationResult result, bool semanticDuplicateExists, PolicyOptions options) : PolicyOutcome`.

## 5. Invariantes aplicables
- DINV-015: desenlace determinista, no del LLM.
- DINV-013: el duplicado se decide por señal determinista (flag), nunca por el hint del LLM.
- Umbrales desde `PolicyOptions`; orden de evaluación idéntico a §12.

## 6. Errores aplicables
- `ReasonCode` de la tabla; los mapeos a HTTP (422/…) los hace API-05.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/TransactionDrafts/Policy/ConfidencePolicy.cs`
- `backend/src/FinanceCore.Application/TransactionDrafts/Policy/IConfidencePolicy.cs`
- `backend/tests/FinanceCore.UnitTests/Application/ConfidencePolicyTests.cs`

## 8. Archivos prohibidos
- Consulta a repos (salvo el flag ya calculado por APP-08).
- Llamada a IA; cálculo del hash.

## 9. Dependencias
- TASK-APP-06, TASK-DOM-06.

## 10. Implementación esperada
Servicio que evalúa los casos 1–12 en el orden exacto, con umbrales desde `PolicyOptions`, y retorna `PolicyOutcome`.

## 11. Pruebas exactas
- Test parametrizado por caso 1–12 (TEST-POL-001), incluyendo `unsupported_currency`, `amount_out_of_range` y `reinforced_confirmation`.
- Cada caso produce el `Kind`/`ReasonCode` esperados.

## 12. Criterios de aceptación
- Los 12 casos producen el `ReasonCode`/`Kind` esperados.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-8; umbrales desde options (no hardcode); orden idéntico a §12.
- No calcular el hash ni consultar la BD.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-07).
- `03-ai-contracts.md` §11/§12/§13; `decisions.md` (BD-019, BD-025); FND-05 (`PolicyOptions`).
