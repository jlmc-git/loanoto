# TASK-INF-13 — Prompt builder (whitelist)

## 1. Objetivo
Construir el payload al proveedor de IA por whitelisting, auditable en un punto único, con un system prompt versionado sin secretos.

## 2. Contexto funcional mínimo
El adaptador construye el request con solo los 6 campos permitidos. Nunca incluye `UserId`, token, historial ni saldos. El system prompt se versiona en un recurso.

## 3. Decisiones vinculantes aplicables
- **BD-016** (minimización); PRIV-REQ-015/018; SEC-REQ-013.

## 4. Contratos aplicables
Payload permitido (`03 §4`): `schemaVersion`, `locale` (`es-CO`), `countryCode` (`CO`), `allowedCategories`, `referenceDate`, `userText`.
Prohibido en el prompt (`06 §18`): `UserId`/`sub`, token, correo/teléfono, historial u otros drafts, saldos/límites/totales, API keys/connection strings/env vars, system prompt con secretos, reglas de negocio críticas filtrables.
System prompt versionado en recurso `.../Ai/system-prompt-1.0.txt`.

## 5. Invariantes aplicables
- El payload contiene solo los 6 campos permitidos; nunca campos prohibidos.
- El system prompt no contiene secretos.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Ai/ExpensePromptBuilder.cs`
- `backend/src/FinanceCore.Infrastructure/Ai/system-prompt-1.0.txt` (recurso)
- Test.

## 8. Archivos prohibidos
- Incluir reglas de negocio filtrables o secretos.
- Incluir `UserId`/token/historial/saldos.

## 9. Dependencias
- TASK-APP-05.

## 10. Implementación esperada
Builder que construye el `ClassificationRequest`/payload solo con los 6 campos; carga el system prompt versionado; auditable en un punto único.

## 11. Pruebas exactas
- El payload construido NO contiene campos prohibidos (TEST-SEC-007 unit).

## 12. Criterios de aceptación
- Whitelist verificada.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-12; nunca `UserId`/token/historial/saldos.
- No incluir reglas filtrables.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-13).
- `03-ai-contracts.md` §4/§5; `06-security-and-privacy.md` §17/§18; `decisions.md` (BD-016).
