# TASK-VER-01 — Contrato OpenAPI (diff) y eventos

## 1. Objetivo
Validar que el documento OpenAPI 3.1 es correcto y que los esquemas de eventos y `MoneyDto` cumplen el contrato (envelope sin token, `MoneyDto` en cents).

## 2. Contexto funcional mínimo
El `swagger.json` publicado ES el contrato consumido por el frontend. Un diff detecta cambios inesperados; el envelope de eventos no lleva token y `MoneyDto.value` está en cents.

## 3. Decisiones vinculantes aplicables
- NFR-OBS-033; `04-api-and-events.md` §13/§15/§6.

## 4. Contratos aplicables
- OpenAPI 3.1 válido.
- Envelope de eventos sin token.
- `MoneyDto` con `value`/`normalizedValue` en cents.
- Salidas: TEST-CONTRACT-001/002/003.

## 5. Invariantes aplicables
- El swagger publicado es el contrato; diff sin cambios inesperados.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Contract/*.cs`
- script de diff de swagger en `backend/` o CI.

## 8. Archivos prohibidos
- Editar el cliente del frontend.

## 9. Dependencias
- TASK-API-09.

## 10. Implementación esperada
Tests de contrato que validan el OpenAPI y los esquemas de eventos/`MoneyDto`, más un script de diff de swagger.

## 11. Pruebas exactas
- Swagger válido; envelope sin token; `MoneyDto` en cents (TEST-CONTRACT-001/002/003).

## 12. Criterios de aceptación
- Diff sin cambios inesperados.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- El swagger publicado es el contrato.
- No editar cliente frontend.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-01).
- `04-api-and-events.md` §13/§15/§6; `09-tests-and-dataset.md` §2.3.
