# TASK-INT-01 — Fixtures y seed

## 1. Objetivo
Proveer datos de prueba: catálogo de `Category` (10 códigos), cuenta por defecto, consentimiento activo, FX y un generador de JWT de prueba.

## 2. Contexto funcional mínimo
Las pruebas de integración necesitan un estado base que cumpla las precondiciones (DoR): catálogo cerrado, cuenta por defecto, consentimiento activo y JWT con `sub` GUID.

## 3. Decisiones vinculantes aplicables
- SUP-001/002; BD-005 (aislamiento), BD-017 (consentimiento), BD-025 (FX fija); DoR-4..7.

## 4. Contratos aplicables
- Builder de datos base (catálogo, cuenta por defecto, consentimiento, FX).
- Generador de JWT con `sub` GUID y `MapInboundClaims=false`.
- Secretos de test no reales.

## 5. Invariantes aplicables
- Catálogo con 10 códigos; cuenta por defecto; consentimiento activo.
- DoR-5/6/7 cubiertos.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Fixtures/*.cs`
- seed helper.

## 8. Archivos prohibidos
- Usar proveedor de IA real.

## 9. Dependencias
- TASK-INF-16.

## 10. Implementación esperada
Fixtures/seed que crean el estado base y un helper de generación de JWT de prueba.

## 11. Pruebas exactas
- El seed crea catálogo (10 códigos), cuenta por defecto y consentimiento activo.

## 12. Criterios de aceptación
- DoR-5/6/7 cubiertos.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- RG-12; secretos de test no reales.
- No usar proveedor IA real.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-01).
- `08-functional-spec.md` §26 (DoR); `05-persistence.md` §2.1..2.3; `decisions.md` (BD-005, BD-017, BD-025).
