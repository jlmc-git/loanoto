# TASK-SEC-06 — Pruebas de auditoría append-only y payload de eventos

## 1. Objetivo
Verificar que la auditoría no es editable (append-only) y que el payload del outbox no contiene datos prohibidos.

## 2. Contexto funcional mínimo
Cada transición crea un `AuditEntry` inmutable. Los intentos de UPDATE/DELETE sobre audit deben fallar. El envelope del outbox es mínimo (sin token ni texto completo).

## 3. Decisiones vinculantes aplicables
- **BD-021** (outbox), **BD-022** (auditoría append-only); SEC-REQ-021/022; STR-017/018.

## 4. Contratos aplicables
- UPDATE/DELETE de `audit_entries` bloqueado.
- Cada transición crea un `AuditEntry`.
- Envelope de outbox sin token ni texto completo.
- Salidas: TEST-SEC-008, TEST-SEC-009.

## 5. Invariantes aplicables
- Append-only; payload mínimo.

## 6. Errores aplicables
Ninguno hacia el cliente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Security/AuditAppendOnlyTests.cs`
- `backend/tests/FinanceCore.IntegrationTests/Security/EventPayloadTests.cs`

## 8. Archivos prohibidos
- Modificar la auditoría.

## 9. Dependencias
- TASK-INT-04, TASK-INF-11.

## 10. Implementación esperada
Tests que verifican que UPDATE/DELETE de audit está bloqueado, que cada transición crea audit, y que el payload de outbox no contiene token/texto.

## 11. Pruebas exactas
- Cada transición crea audit; payload sin token/texto (TEST-SEC-008, TEST-SEC-009).

## 12. Criterios de aceptación
- Append-only y payload mínimo.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Intento UPDATE/DELETE de audit bloqueado; envelope mínimo.
- No modificar la auditoría.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-06).
- `05-persistence.md` §13/§14/§2.9; `06-security-and-privacy.md` (STR-017/018); `09-tests-and-dataset.md` §2.5; `decisions.md` (BD-021, BD-022).
