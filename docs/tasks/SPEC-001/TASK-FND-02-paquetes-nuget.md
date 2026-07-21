# TASK-FND-02 — Fijar paquetes NuGet (versiones pinneadas)

## 1. Objetivo
Añadir los `PackageReference` con versiones exactas por proyecto, dejando `dotnet restore` y `dotnet build` en verde.

## 2. Contexto funcional mínimo
La solución y los 6 proyectos ya existen (FND-01). Esta tarea solo fija dependencias con versiones pinneadas; no añade código.

## 3. Decisiones vinculantes aplicables
- **BD-004 (BD):** base de datos PostgreSQL accedida por EF Core 8 + Npgsql.

## 4. Contratos aplicables
Versiones STRICT (de `.cursorrules`):
| Paquete | Versión | Proyecto |
|---|---|---|
| MediatR | 12.x | Application |
| FluentValidation | 11.x | Application |
| EF Core | 8.x | Infrastructure |
| Npgsql.EntityFrameworkCore.PostgreSQL | 8.x | Infrastructure |
| Swashbuckle.AspNetCore | 6.x | Api |
| xUnit | 2.x | UnitTests, IntegrationTests |
| Moq | 4.x | UnitTests, IntegrationTests |
| FluentAssertions | 6.x | UnitTests, IntegrationTests |

## 5. Invariantes aplicables
- Versiones exactas, sin rangos flotantes.
- Ningún paquete extra fuera de la tabla (no AutoMapper, no Serilog aquí).

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- Los 6 `*.csproj` de `backend/src` y `backend/tests`.

## 8. Archivos prohibidos
- Código `.cs`.
- Cambiar referencias de proyecto (FND-01).
- `.cursorrules`, `docs/**`, `frontend/**`.

## 9. Dependencias
- TASK-FND-01.

## 10. Implementación esperada
1. `dotnet add package` con `--version` por proyecto según la tabla.
2. Application: MediatR 12, FluentValidation 11.
3. Infrastructure: EF Core 8, Npgsql EF 8.
4. Api: Swashbuckle 6.
5. Tests: xUnit 2, Moq 4, FluentAssertions 6.

## 11. Pruebas exactas
- `dotnet restore` en verde.
- `dotnet build` en verde.

## 12. Criterios de aceptación
- Las versiones coinciden 1:1 con la tabla; ningún paquete extra presente.

## 13. Definition of Done
- restore/build verdes; sin warnings nuevos.

## 14. Restricciones
- RG-1; versiones exactas (sin `*` ni rangos).
- No añadir paquetes no listados.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §3 (FND-02), §0.
- `decisions.md` (BD-004).
- `.cursorrules` (Pinned Versions).
