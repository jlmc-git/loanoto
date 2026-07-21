# TASK-FND-01 — Crear solución y proyectos

## 1. Objetivo
Crear la solución .NET 8 y los 6 proyectos vacíos (4 de `src`, 2 de `tests`) con el grafo de referencias correcto, dejando `dotnet build` en verde.

## 2. Contexto funcional mínimo
El repositorio aún no tiene backend. Se implementa un monolito modular con Clean Architecture (Controller → Handler → Repository) y CQRS. Esta tarea solo crea el andamiaje de proyectos; no incluye lógica ni paquetes NuGet.

## 3. Decisiones vinculantes aplicables
- **BD-003 (Arquitectura):** monolito modular con módulos internos y eventos de dominio, sin microservicios.

## 4. Contratos aplicables
Layout de solución STRICT (de `.cursorrules`):
```
/backend
  FinanceCore.sln
  /src
    /FinanceCore.Api            <- Controllers, middleware, Program.cs
    /FinanceCore.Application    <- Commands, Queries, Handlers, DTOs, Validators
    /FinanceCore.Domain         <- Modelos de dominio, interfaces, enums, VOs
    /FinanceCore.Infrastructure <- EF Core, repos, migraciones
  /tests
    /FinanceCore.UnitTests
    /FinanceCore.IntegrationTests
```
Grafo de dependencias entre proyectos (STRICT):
```
Api            -> Application -> Domain
Infrastructure -> Application -> Domain
Domain         -> (sin dependencias)
UnitTests        -> SUT que prueba
IntegrationTests -> SUT que prueba
```

## 5. Invariantes aplicables
- `FinanceCore.Domain` NO tiene dependencias de otros proyectos.
- `FinanceCore.Domain.csproj` NO referencia `Microsoft.EntityFrameworkCore`.
- `FinanceCore.Api` NO referencia `Infrastructure` directamente en esta tarea (la referencia solo-DI se añade en INF-17).

## 6. Errores aplicables
Ninguno (no hay lógica).

## 7. Archivos permitidos
- `backend/FinanceCore.sln`
- `backend/src/FinanceCore.Api/FinanceCore.Api.csproj`
- `backend/src/FinanceCore.Application/FinanceCore.Application.csproj`
- `backend/src/FinanceCore.Domain/FinanceCore.Domain.csproj`
- `backend/src/FinanceCore.Infrastructure/FinanceCore.Infrastructure.csproj`
- `backend/tests/FinanceCore.UnitTests/FinanceCore.UnitTests.csproj`
- `backend/tests/FinanceCore.IntegrationTests/FinanceCore.IntegrationTests.csproj`
- `backend/.gitignore`

## 8. Archivos prohibidos
- Cualquier archivo `.cs` de lógica (a lo sumo `Class1.cs` placeholder, preferible ninguno).
- `.cursorrules`, `docs/**`, `frontend/**`, archivos de secretos.
- Añadir paquetes NuGet (es FND-02).

## 9. Dependencias
Ninguna.

## 10. Implementación esperada
1. `dotnet new sln -n FinanceCore` en `/backend`.
2. Crear los 4 proyectos de `src` (`classlib` para Domain/Application/Infrastructure; `webapi` mínimo para Api).
3. Crear los 2 proyectos de `tests` (`xunit`).
4. `dotnet sln add` de los 6 proyectos.
5. `dotnet add reference` según el grafo: `Api→Application`, `Application→Domain`, `Infrastructure→Application`, `Infrastructure→Domain`, cada test → su SUT.
6. `.gitignore` de `bin/obj`.

## 11. Pruebas exactas
- `dotnet build` en verde (no hay unit tests todavía; los proyectos de test compilan vacíos).

## 12. Criterios de aceptación
- El grafo de referencias coincide 1:1 con `.cursorrules`.
- `Domain` no tiene ninguna referencia de proyecto ni paquete de EF.

## 13. Definition of Done
- `dotnet build` verde; estructura de carpetas creada; sin warnings nuevos.

## 14. Restricciones
- RG-1 (Clean Architecture), RG-13 (build verde por proyecto tocado).
- No añadir paquetes NuGet ni lógica.

## 15. Referencias a documentos fuente
- `docs/specs/SPEC-001/10-implementation-backlog.md` §3 (FND-01), §0.
- `docs/specs/SPEC-001/decisions.md` (BD-003).
- `.cursorrules` (Monorepo Filesystem Layout, Solution Layout, Project Dependency Rules).
