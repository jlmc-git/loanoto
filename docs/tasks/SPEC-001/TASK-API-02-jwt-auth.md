# TASK-API-02 — Autenticación JWT + Authorize global

## 1. Objetivo
Configurar JWT/OIDC con `MapInboundClaims=false` y `sub` como GUID, y aplicar un `AuthorizeFilter` global a todos los controllers.

## 2. Contexto funcional mínimo
Todos los endpoints operan solo sobre recursos del `User` autenticado. El token porta `sub` (GUID) que se usará como `UserId`. La autorización es global por defecto.

## 3. Decisiones vinculantes aplicables
- **BD-005** (aislamiento por usuario), **BD-006** (`sub` = `UserId` GUID).
- SEC-REQ-001 (autenticación obligatoria), SEC-REQ-003.

## 4. Contratos aplicables
- `JwtBearerOptions.MapInboundClaims = false`.
- IdP populando `sub` como GUID string.
- `AuthorizeFilter` global (todos los endpoints requieren token).
- `JWT_SECRET` desde env var.

## 5. Invariantes aplicables
- Endpoints requieren token válido.
- `sub` se interpreta como GUID.

## 6. Errores aplicables
- Token ausente/ inválido → 401 (por el pipeline de auth).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Program.cs` (bloque auth)
- `backend/src/FinanceCore.Api/Extensions/AuthenticationExtensions.cs`

## 8. Archivos prohibidos
- Resolver `UserId` en el controller (eso es ApiControllerBase, API-03).

## 9. Dependencias
- TASK-API-01.

## 10. Implementación esperada
Extensión que configura autenticación JWT (`MapInboundClaims=false`), validación de token y filtro global de autorización; secreto desde env var.

## 11. Pruebas exactas
- Cubiertas en INT-09; aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Los endpoints requieren token.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-12; `JWT_SECRET` desde env var.
- No resolver `UserId` en el controller.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-02).
- `04-api-and-events.md` §2; `06-security-and-privacy.md` §10.1; `.cursorrules` (Authorization); `decisions.md` (BD-005, BD-006).
