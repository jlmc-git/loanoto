# TASK-SEC-03 — Pruebas de IDOR/enumeración y 404 uniforme

## 1. Objetivo
Pruebas de integración que verifican que el acceso a recursos ajenos y a recursos inexistentes devuelven un `404` idéntico (sin oráculo de existencia).

## 2. Contexto funcional mínimo
El aislamiento por usuario implica que un `User` no puede distinguir "no existe" de "existe pero es de otro". Ambos casos → 404 uniforme, nunca 403 para recurso ajeno.

## 3. Decisiones vinculantes aplicables
- **BD-015** (aislamiento); SEC-REQ-005; STR-001/006.

## 4. Contratos aplicables
- Recurso ajeno → 404.
- Recurso inexistente (UUID aleatorio) → 404 idéntico.
- Salidas: TEST-AUTHZ-001, TEST-SEC-006.

## 5. Invariantes aplicables
- Sin oráculo de existencia; nunca 403 para recurso ajeno.

## 6. Errores aplicables
- `not_found` → 404 uniforme.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Security/IdorTests.cs`

## 8. Archivos prohibidos
- Usar 403 para recurso ajeno.

## 9. Dependencias
- TASK-INT-02, TASK-INT-04.

## 10. Implementación esperada
Tests con dos users: el user B solicita un recurso del user A y un UUID aleatorio; ambos deben devolver el mismo cuerpo/estado 404.

## 11. Pruebas exactas
- Ajeno e inexistente devuelven idéntico 404 (TEST-AUTHZ-001, TEST-SEC-006).

## 12. Criterios de aceptación
- Sin oráculo de existencia.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Dos users; UUID aleatorio.
- No usar 403 para recurso ajeno.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-03).
- `06-security-and-privacy.md` (STR-001/006, E-01/E-06); `09-tests-and-dataset.md` §2.4/§2.5; `decisions.md` (BD-015).
