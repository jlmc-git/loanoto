# TASK-OBS-01 — Logging estructurado + `userIdHash`

## 1. Objetivo
Configurar logging estructurado con allowlist de campos y seudonimización de `UserId` mediante un `userIdHash` (hash con sal de despliegue).

## 2. Contexto funcional mínimo
Los logs nunca contienen `UserId` en claro ni datos sensibles. Se emite `userIdHash` (hash con sal desde env/config) y solo campos de la allowlist. No se combinan `userIdHash` y montos en un mismo evento.

## 3. Decisiones vinculantes aplicables
- **BD-016** (minimización), **BD-022** (auditoría/observabilidad); NFR-OBS-001/004; SEC-REQ-032.

## 4. Contratos aplicables
- `UserIdHasher` (Application/Shared/Observability): hash estable de `UserId` con sal de despliegue.
- Enriquecimiento de logs con campos de allowlist (NFR-OBS §2/§3).
- Sin `Console.Write*`; usar `ILogger<T>`.

## 5. Invariantes aplicables
- Nunca `UserId` en claro; hash estable.
- No combinar `userIdHash` con montos en un mismo evento.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Extensions/LoggingExtensions.cs` o config en `Program.cs`
- `backend/src/FinanceCore.Application/Shared/Observability/UserIdHasher.cs`
- Test.

## 8. Archivos prohibidos
- Combinar `userIdHash` con montos en el mismo evento.

## 9. Dependencias
- TASK-API-01.

## 10. Implementación esperada
Helper `UserIdHasher` (sal desde env/config) y configuración de logging con enriquecimiento por allowlist.

## 11. Pruebas exactas
- Hash estable para el mismo `UserId`; nunca aparece `UserId` en claro.

## 12. Criterios de aceptación
- Allowlist aplicada.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-11; sin `Console.Write*`; sal desde env/config.
- No combinar `userIdHash` con montos.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §9 (OBS-01).
- `07-observability-and-nfr.md` §1/§2/§3; `06-security-and-privacy.md` §19/§20; `decisions.md` (BD-016, BD-022).
