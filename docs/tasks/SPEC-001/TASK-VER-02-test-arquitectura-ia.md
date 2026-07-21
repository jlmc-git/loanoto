# TASK-VER-02 — Test de arquitectura (IA sin datos)

## 1. Objetivo
Verificar por reglas de arquitectura que los tipos de IA/adaptador no referencian repositorios ni `DbContext`.

## 2. Contexto funcional mínimo
La IA nunca accede a datos del usuario: solo interpreta el texto. Un test de arquitectura falla si el adaptador de IA toca repositorios o el `DbContext`.

## 3. Decisiones vinculantes aplicables
- **BD-007** (IA solo interpreta); DINV-004; VAL-007.

## 4. Contratos aplicables
- Los tipos de `Classifications`/`Ai` no dependen de repos ni `DbContext`.
- Salida: TEST-ARCH-001.

## 5. Invariantes aplicables
- VAL-007: IA sin acceso a datos.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.UnitTests/Architecture/AiIsolationTests.cs`
- Añadir paquete de reglas de arquitectura si es necesario.

## 8. Archivos prohibidos
- Permitir acceso a datos desde la IA.

## 9. Dependencias
- TASK-APP-05.

## 10. Implementación esperada
Test (p. ej. con NetArchTest/ArchUnitNET) que verifica que los namespaces de IA no dependen de repositorios/`DbContext`.

## 11. Pruebas exactas
- Falla si el adaptador toca datos.

## 12. Criterios de aceptación
- VAL-007.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- Tipos de `Classifications`/`Ai` no dependen de repos/DbContext.
- No permitir acceso a datos desde IA.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-02).
- `02-domain-model-and-states.md` §5 (DINV-004); `03-ai-contracts.md` §3; `09-tests-and-dataset.md` §2.5; `decisions.md` (BD-007).
