# TASK-INT-09 — Pruebas de autorización

## 1. Objetivo
Verificar que `UserId` se toma del token y que un token ausente o con `sub` malformado devuelve 401; el `userId` del body ajeno se ignora.

## 2. Contexto funcional mínimo
La identidad proviene exclusivamente del token. Un `userId` en el body no puede suplantar la identidad. Sin token o con `sub` inválido → 401.

## 3. Decisiones vinculantes aplicables
- **BD-005** (aislamiento), **BD-006** (`sub` GUID); SEC-REQ-001/002/003.

## 4. Contratos aplicables
- Token con `sub` GUID; `userId` ajeno en body ignorado.
- Token ausente/`sub` malformado → 401.
- Salidas: TEST-AUTH-001/002, TEST-AUTHZ-002.

## 5. Invariantes aplicables
- VS-1 de `06-security-and-privacy.md`.

## 6. Errores aplicables
- 401 (token ausente/`sub` malformado).

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Authorization/*.cs`

## 8. Archivos prohibidos
- Aceptar la identidad del body.

## 9. Dependencias
- TASK-INT-04.

## 10. Implementación esperada
Tests que ejercitan endpoints con y sin token válido y con body que intenta suplantar `userId`.

## 11. Pruebas exactas
- SCN-018; `sub` malformado → 401.

## 12. Criterios de aceptación
- VS-1 de `06`.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Token con `sub` GUID; body con `userId` ajeno se ignora.
- No aceptar identidad del body.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-09).
- `04-api-and-events.md` §2; `09-tests-and-dataset.md` §2.4.
