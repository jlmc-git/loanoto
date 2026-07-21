# TASK-INT-02 — Harness de integración

## 1. Objetivo
Construir el harness de integración: `WebApplicationFactory` + Testcontainers PostgreSQL, aplicando la migración a la BD del contenedor y sustituyendo el proveedor de IA por el mock.

## 2. Contexto funcional mínimo
Las pruebas de integración corren contra una BD PostgreSQL real efímera (Testcontainers) y la app completa vía `WebApplicationFactory`, con el proveedor de IA reemplazado por el fake (INT-03).

## 3. Decisiones vinculantes aplicables
- **BD-004** (PostgreSQL + EF Core); dependencias de `05-persistence.md`.

## 4. Contratos aplicables
- `ApiFactory` (`WebApplicationFactory`) que aplica migración al contenedor.
- `PostgresContainer` (Testcontainers).
- Sustitución de `IClassificationProvider` por el mock (INT-03).

## 5. Invariantes aplicables
- Migración aplicada en el contenedor; no BD compartida real.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Infrastructure/ApiFactory.cs`
- `backend/tests/FinanceCore.IntegrationTests/Infrastructure/PostgresContainer.cs`
- Añadir paquete Testcontainers a `IntegrationTests.csproj`.

## 8. Archivos prohibidos
- Usar una BD compartida real.

## 9. Dependencias
- TASK-API-09, TASK-INT-01.

## 10. Implementación esperada
Factory que levanta el contenedor, aplica la migración y registra el fake de IA.

## 11. Pruebas exactas
- Arranque + health de la BD.

## 12. Criterios de aceptación
- Migración aplicada en contenedor.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- RG-13.
- No usar BD compartida real.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-02).
- `.cursorrules` (Testing); `05-persistence.md` (dependencias); `decisions.md` (BD-004).
