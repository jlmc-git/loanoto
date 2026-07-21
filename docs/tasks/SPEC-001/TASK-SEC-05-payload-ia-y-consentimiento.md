# TASK-SEC-05 — Pruebas de payload a IA y consentimiento

## 1. Objetivo
Verificar que el payload enviado a la IA está minimizado (sin datos prohibidos) y que la ausencia de consentimiento bloquea la llamada con `403`.

## 2. Contexto funcional mínimo
El payload a IA contiene solo los 6 campos permitidos. Sin consentimiento activo, `interpret` devuelve `403 consent_required` y el proveedor NO se invoca.

## 3. Decisiones vinculantes aplicables
- **BD-016** (minimización), **BD-017** (consentimiento); SEC-REQ-013/016; PRIV-REQ-015..018.

## 4. Contratos aplicables
- Payload construido sin `UserId`/token/historial/saldos.
- Sin consentimiento → `403 consent_required` y proveedor no invocado.
- Salidas: TEST-SEC-007, TEST-SEC-010.

## 5. Invariantes aplicables
- Whitelist verificada; gate de consentimiento verificado.

## 6. Errores aplicables
- `consent_required` → 403.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Security/AiPayloadTests.cs`
- `backend/tests/FinanceCore.IntegrationTests/Security/ConsentTests.cs`

## 8. Archivos prohibidos
- Loguear texto completo.

## 9. Dependencias
- TASK-INF-13, TASK-INT-03, TASK-INT-04.

## 10. Implementación esperada
Tests que capturan el payload construido y verifican ausencia de campos prohibidos (SCN-040) y que, sin consentimiento, se devuelve 403 sin invocar al proveedor (SCN-019).

## 11. Pruebas exactas
- Payload sin `UserId`/token/historial (SCN-040).
- Sin consentimiento → `403` y no se invoca proveedor (SCN-019).

## 12. Criterios de aceptación
- Whitelist y gate verificados.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Capturar el payload construido.
- No loguear texto completo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-05).
- `03-ai-contracts.md` §4/§5; `06-security-and-privacy.md` §17/§18; `09-tests-and-dataset.md` §2.5; `decisions.md` (BD-016, BD-017).
