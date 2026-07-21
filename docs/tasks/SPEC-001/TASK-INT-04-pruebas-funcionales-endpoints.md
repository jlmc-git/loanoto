# TASK-INT-04 — Pruebas funcionales de endpoints

## 1. Objetivo
Cubrir el happy path de `interpret`/`confirm`/`reject`/`correct`/consulta con el mock de IA.

## 2. Contexto funcional mínimo
Validan el flujo E2E funcional de los endpoints (sin seguridad, que va en el grupo SEC), usando el harness y el fake de IA.

## 3. Decisiones vinculantes aplicables
- VAL-001/005; `09-tests-and-dataset.md` §2.2.

## 4. Contratos aplicables
- Escenarios SCN-001/011/012/013/029/031.
- Salidas: TEST-FUNC-001..007.

## 5. Invariantes aplicables
- Flujo E2E verde con mock de IA.

## 6. Errores aplicables
- Los del flujo, según cada escenario.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Functional/*.cs`

## 8. Archivos prohibidos
- Cubrir seguridad (grupo SEC).

## 9. Dependencias
- TASK-INT-02, TASK-INT-03.

## 10. Implementación esperada
Tests de integración que ejercitan interpret→confirm/reject/correct y las consultas, verificando estados y respuestas.

## 11. Pruebas exactas
- SCN-001/011/012/013/029/031 (TEST-FUNC-001..007).

## 12. Criterios de aceptación
- Flujo E2E verde.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Con mock de IA.
- No cubrir seguridad aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-04).
- `09-tests-and-dataset.md` §2.2; `04-api-and-events.md` §9.
