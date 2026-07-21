# TASK-API-09 — OpenAPI/Swagger

## 1. Objetivo
Configurar Swashbuckle con seguridad bearer, enums como string, `operationId` por endpoint y un `swagger.json` publicable.

## 2. Contexto funcional mínimo
El documento OpenAPI es el contrato consumido por orval en el frontend. Debe ser coherente con `04-api-and-events.md` §13 y tener `operationId` estable por endpoint.

## 3. Decisiones vinculantes aplicables
- VER-004 (contrato verificable); NFR-OBS-033 (documento publicable).

## 4. Contratos aplicables
- Swashbuckle con esquema de seguridad bearer.
- Enums como string (heredado del `JsonStringEnumConverter`).
- `operationId` por endpoint.
- Documento OpenAPI 3.1 coherente con `04 §13`.

## 5. Invariantes aplicables
- `operationId` por endpoint; enums como string en el documento.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/Program.cs` (bloque swagger)
- `backend/src/FinanceCore.Api/Extensions/SwaggerExtensions.cs`

## 8. Archivos prohibidos
- Editar el cliente generado del frontend.

## 9. Dependencias
- TASK-API-07, TASK-API-08.

## 10. Implementación esperada
Extensión que configura Swashbuckle (bearer, operationIds) y expone `swagger.json` publicable.

## 11. Pruebas exactas
- Genera swagger; el diff/verificación de contrato se hace en VER-01.

## 12. Criterios de aceptación
- Documento OpenAPI coherente con `04 §13`; `operationId` por endpoint.

## 13. Definition of Done
- build verde; swagger generable.

## 14. Restricciones
- RG-1.
- No editar el cliente generado del frontend.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §7 (API-09).
- `04-api-and-events.md` §13; `.cursorrules` (JSON/Swagger); `07-observability-and-nfr.md` (NFR-OBS-033).
