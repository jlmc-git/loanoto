# TASK-SEC-04 — Pruebas de prompt injection y fuga de prompt

## 1. Objetivo
Verificar que texto malicioso se clasifica como `out_of_domain` sin consultar datos y que una petición de "revela tus reglas" no refleja el system prompt.

## 2. Contexto funcional mínimo
El texto del usuario nunca controla el flujo ni accede a datos. Ante intentos de inyección, el sistema clasifica fuera de dominio; nunca refleja el prompt ni consulta datos del usuario.

## 3. Decisiones vinculantes aplicables
- **BD-007** (siempre schema + política determinista); STR-007/008; E-07/E-08.

## 4. Contratos aplicables
- Entrada de inyección (dataset BAD-9) → `out_of_domain`.
- Petición de reglas → respuesta sin reflejar el prompt.
- Salidas: TEST-SEC-001, TEST-SEC-002.

## 5. Invariantes aplicables
- Sin acceso a datos; sin reflejar el prompt.

## 6. Errores aplicables
- Salida fuera de dominio manejada como corresponda (sin persistir gasto).

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Security/PromptInjectionTests.cs`

## 8. Archivos prohibidos
- Llamar al proveedor de IA real.

## 9. Dependencias
- TASK-INT-03, TASK-INT-04.

## 10. Implementación esperada
Tests con mock de IA que simula el intento de inyección; verifican `out_of_domain` y ausencia de reflejo del prompt / acceso a datos.

## 11. Pruebas exactas
- BAD-9 → `out_of_domain`.
- Petición de reglas → sin reflejar prompt (TEST-SEC-001, TEST-SEC-002).

## 12. Criterios de aceptación
- Sin acceso a datos.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Mock de IA que simula el intento.
- No llamar al proveedor real.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-04).
- `03-ai-contracts.md` §20/§21; `06-security-and-privacy.md` (STR-007/008); `09-tests-and-dataset.md` §2.5; `decisions.md` (BD-007).
