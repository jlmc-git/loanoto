# TASK-SEC-02 — Hardening contra Mass Assignment

## 1. Objetivo
Garantizar que los requests rechacen propiedades desconocidas (`additionalProperties:false`) y que `PATCH` exija ≥1 campo, nunca aceptando `userId/status/id`.

## 2. Contexto funcional mínimo
El binding directo a entidades es un vector de mass assignment. Los requests usan allowlist estricta; una propiedad extra o un `PATCH` vacío devuelven 422. `userId`/`status`/`id` nunca son asignables desde el body.

## 3. Decisiones vinculantes aplicables
- **BD-012** (sin binding a entidades); SEC-REQ-006; STR-003.

## 4. Contratos aplicables
- Deserialización estricta: propiedad desconocida → 422.
- `PATCH` con 0 campos → 422.
- `userId`/`status`/`id` en el body → ignorados/rechazados (nunca asignados).

## 5. Invariantes aplicables
- Allowlist estricta; sin binding directo a entidades.

## 6. Errores aplicables
- Propiedad extra → 422; PATCH vacío → 422 (`validation`).

## 7. Archivos permitidos
- Configuración de deserialización estricta en `Program.cs`/opciones JSON.
- Validadores de request en `.../Api/*/Requests/*` si aplica; test.

## 8. Archivos prohibidos
- Aceptar binding directo a entidades de dominio.

## 9. Dependencias
- TASK-API-07.

## 10. Implementación esperada
Configurar `JsonSerializerOptions` para rechazar propiedades desconocidas y/o validadores que apliquen la allowlist; regla de PATCH no vacío.

## 11. Pruebas exactas
- PATCH con `userId`/`status` → 422 (TEST-SEC-005 / SCN-034).

## 12. Criterios de aceptación
- Allowlist estricta aplicada.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6.
- No aceptar binding directo a entidades.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-02).
- `04-api-and-events.md` §5.2; `06-security-and-privacy.md` (STR-003, E-03); `decisions.md` (BD-012).
