# TASK-INT-07 — Pruebas de concurrencia

## 1. Objetivo
Verificar doble `confirm`, `interpret` paralelo, contadores atómicos y `row_version` bajo llamadas paralelas reales.

## 2. Contexto funcional mínimo
La concurrencia no debe romper invariantes: un `confirm` concurrente crea un solo `Transaction`; los contadores se incrementan atómicamente; la concurrencia optimista usa `row_version`.

## 3. Decisiones vinculantes aplicables
- DINV-007/008/011; CC-001..005.

## 4. Contratos aplicables
- Doble confirm concurrente → un solo `Transaction`.
- Incremento atómico de contadores.
- Salidas: TEST-CONC-001..005.

## 5. Invariantes aplicables
- Un solo `Transaction` ante confirm concurrente.

## 6. Errores aplicables
- Conflicto de concurrencia manejado (sin duplicar efectos).

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Concurrency/*.cs`

## 8. Archivos prohibidos
- Serializar artificialmente las llamadas.

## 9. Dependencias
- TASK-INT-05, TASK-INT-06.

## 10. Implementación esperada
Tests que lanzan operaciones en paralelo real y verifican los invariantes de concurrencia.

## 11. Pruebas exactas
- SCN-041; incremento atómico de contadores.

## 12. Criterios de aceptación
- Un solo `Transaction` ante confirm concurrente.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Llamadas paralelas reales.
- No serializar artificialmente.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-07).
- `05-persistence.md` §20; `09-tests-and-dataset.md` §2.7.
