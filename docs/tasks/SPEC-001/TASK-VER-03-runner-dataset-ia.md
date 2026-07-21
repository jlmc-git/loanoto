# TASK-VER-03 — Runner de dataset de evaluación IA

## 1. Objetivo
Ejecutar el dataset JSONL de evaluación contra el mock y validar desenlaces (`expectedOutcome`/`reasonCode`) y exactitud como línea base, sin puerta de calidad.

## 2. Contexto funcional mínimo
El dataset (`expense-evaluation-dataset.jsonl`) contiene casos OK/adversos. El runner offline los ejecuta contra el fake de IA + la política determinista y reporta exactitud; los adversos deben dar `out_of_domain`.

## 3. Decisiones vinculantes aplicables
- **BD-019** (confirmación reforzada); NFR-OBS-025/026.

## 4. Contratos aplicables
- Carga ≥40 casos; compara `expectedOutcome`/`reasonCode`.
- Adversos → `out_of_domain`.
- No llama al proveedor real; línea base de exactitud (sin puerta).
- Salidas: TEST-EVAL-001..004.

## 5. Invariantes aplicables
- Dataset ejecuta y reporta; sin umbral de aprobación.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Evaluation/*.cs` (runner offline).

## 8. Archivos prohibidos
- Fijar un umbral de aprobación de calidad.
- Llamar al proveedor real.

## 9. Dependencias
- TASK-INT-03, TASK-APP-07.

## 10. Implementación esperada
Runner que lee el JSONL, ejecuta cada caso por el fake + política, y reporta coincidencias/exactitud.

## 11. Pruebas exactas
- ≥40 casos cargan; `expectedOutcome`/`reasonCode` coinciden; adversos → `out_of_domain`.

## 12. Criterios de aceptación
- Dataset ejecuta y reporta.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- No llama proveedor real; sin puerta de calidad.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-03).
- `09-tests-and-dataset.md` §3; `03-ai-contracts.md` §12/§19/§20; `expense-evaluation-dataset.jsonl`; `decisions.md` (BD-019).
