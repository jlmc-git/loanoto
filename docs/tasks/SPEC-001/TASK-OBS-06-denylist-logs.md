# TASK-OBS-06 — Prueba de denylist de logs

## 1. Objetivo
Verificar mediante test de integración que los logs/trazas no contienen campos prohibidos (denylist).

## 2. Contexto funcional mínimo
Aunque un texto de usuario incluya cadenas sensibles (p. ej. "token secreto"), estas nunca deben aparecer completas en los logs. El test captura logs y escanea la denylist.

## 3. Decisiones vinculantes aplicables
- DINV-014; SEC-REQ-023/027/028; NFR-OBS-004/005.

## 4. Contratos aplicables
- Captura de logs + escaneo de denylist.
- Salida: TEST-SEC-LOG-001.

## 5. Invariantes aplicables
- 0 campos prohibidos en logs/trazas.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Observability/LogDenylistTests.cs`

## 8. Archivos prohibidos
- Relajar la denylist.

## 9. Dependencias
- TASK-OBS-01, TASK-INT-04.

## 10. Implementación esperada
Test que ejercita un flujo con texto sensible, captura logs y verifica que ningún campo de la denylist aparece completo.

## 11. Pruebas exactas
- Texto con "token secreto" no aparece completo en logs (SCN-036).

## 12. Criterios de aceptación
- 0 campos prohibidos.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Captura de logs + escaneo denylist.
- No relajar la denylist.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-06).
- `07-observability-and-nfr.md` §2/§3; `06-security-and-privacy.md` §19.
