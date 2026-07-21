# TASK-INF-16 — Migración inicial EF

## 1. Objetivo
Generar la migración `InitialCreate` con todo el esquema (tablas, uniques, checks e índices).

## 2. Contexto funcional mínimo
Con las configuraciones EF (INF-03..06) y el registro DI (INF-17) listos, se genera la migración inicial. Es la ÚNICA tarea autorizada a tocar `Migrations/**` (PROH-5 levantado).

## 3. Decisiones vinculantes aplicables
- **BD-004:** PostgreSQL + EF Core.
- Esquema completo de `05-persistence.md`.

## 4. Contratos aplicables
- Comandos `dotnet ef` desde `/backend`:
  - `dotnet ef migrations add InitialCreate --project src/FinanceCore.Infrastructure --startup-project src/FinanceCore.Api`
- Migración con las 9 tablas, uniques (`source_draft_id`, `(user_id,idempotency_key)`, `(user_id,route,key)`, `(user_id,metric,period)`), checks e índices de `05 §1..§2`.

## 5. Invariantes aplicables
- El esquema coincide con `05-persistence.md`.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Migrations/**` (única tarea con PROH-5 levantado).

## 8. Archivos prohibidos
- Editar tablas fuera de `05-persistence.md`.

## 9. Dependencias
- TASK-INF-03, TASK-INF-04, TASK-INF-05, TASK-INF-06, TASK-INF-17.

## 10. Implementación esperada
Ejecutar `dotnet ef migrations add InitialCreate` desde `/backend`; verificar que la migración compila y refleja todas las tablas/uniques/checks/índices.

## 11. Pruebas exactas
- `dotnet ef migrations add` + `dotnet build` verdes.
- La aplicación contra Testcontainers se valida en INT-06.

## 12. Criterios de aceptación
- El esquema generado coincide con `05-persistence.md`.

## 13. Definition of Done
- La migración compila y aplica.

## 14. Restricciones
- Comandos `dotnet ef` desde `/backend`.
- No editar tablas fuera de `05`.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-16).
- `05-persistence.md` §1..§2; `.cursorrules` (Migrations); `decisions.md` (BD-004).
