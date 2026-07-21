# TASK-VER-06 — Checklist de Definition of Done

## 1. Objetivo
Mapear las pruebas ejecutadas a VAL-001..007 y DoD-1..9, dejando constancia de que cada criterio tiene ≥1 prueba verde asociada.

## 2. Contexto funcional mínimo
Cierre de la SPEC: se construye una matriz de trazabilidad que asocia cada validación (VAL) y cada punto de DoD a pruebas concretas ya verdes, sin introducir trabajo futuro.

## 3. Decisiones vinculantes aplicables
- `08-functional-spec.md` §22/§27 (VAL/DoD).

## 4. Contratos aplicables
- Matriz VAL/DoD → prueba, todas cubiertas.
- Cada VAL-001..007 con ≥1 prueba verde asociada.

## 5. Invariantes aplicables
- No marcar como hecho sin prueba asociada.
- No introducir trabajo futuro.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Acceptance/DoDChecklistTests.cs` (test que agrega/verifica trazabilidad) o documento de traza en `backend/`.

## 8. Archivos prohibidos
- Marcar como hecho sin prueba asociada.

## 9. Dependencias
- TASK-INT-09, TASK-SEC-06, TASK-VER-03.

## 10. Implementación esperada
Test/documento que agrega la trazabilidad VAL/DoD → prueba y verifica cobertura completa.

## 11. Pruebas exactas
- Cada VAL-001..007 tiene ≥1 prueba verde asociada.

## 12. Criterios de aceptación
- DoD-1..9 satisfechos.

## 13. Definition of Done
- checklist completo y verde.

## 14. Restricciones
- No introducir trabajo futuro.
- No marcar como hecho sin prueba asociada.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-06).
- `08-functional-spec.md` §22/§27; `09-tests-and-dataset.md` §4.
