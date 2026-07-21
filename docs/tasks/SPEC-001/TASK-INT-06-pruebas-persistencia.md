# TASK-INT-06 — Pruebas de persistencia/unicidad

## 1. Objetivo
Verificar uniques, almacenamiento UTC, borrado lógico y aislamiento por `user_id` contra PostgreSQL real.

## 2. Contexto funcional mínimo
Confirman las garantías de persistencia: el segundo insert de `source_draft_id` falla (barrera anti-duplicado), las fechas se guardan en UTC, y las queries filtran por `user_id`.

## 3. Decisiones vinculantes aplicables
- DINV-006/007/009/012; ISO-001/002.

## 4. Contratos aplicables
- Segundo insert con mismo `source_draft_id` → falla.
- Queries por `user_id` (aislamiento).
- Salidas: TEST-PERSIST-001..005.

## 5. Invariantes aplicables
- V-4 de `05-persistence.md`.

## 6. Errores aplicables
Ninguno hacia el cliente (nivel de persistencia).

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Persistence/*.cs`

## 8. Archivos prohibidos
- Mockear la BD.

## 9. Dependencias
- TASK-INT-02.

## 10. Implementación esperada
Tests que insertan/consultan contra Testcontainers verificando uniques, UTC, borrado lógico y aislamiento.

## 11. Pruebas exactas
- Segundo insert de `source_draft_id` falla; queries por `user_id`.

## 12. Criterios de aceptación
- V-4 de `05`.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Testcontainers.
- No mockear la BD.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-06).
- `05-persistence.md` §2.5/§2.6; `09-tests-and-dataset.md` §2.6.
