# TASK-SEC-01 — Rate limiting (User + IP)

## 1. Objetivo
Limitar `interpret` por `User` e IP (además del techo de `usage_counters`), devolviendo `429 interpretation_limit_reached` al exceder.

## 2. Contexto funcional mínimo
El rate limiting protege contra abuso/DoS del endpoint costoso de IA, complementando el límite persistente de `usage_counters`. Los valores provienen de `UsageLimitOptions` (solo lectura).

## 3. Decisiones vinculantes aplicables
- **BD-024** (límites freemium); SEC-REQ-017; STR-010.

## 4. Contratos aplicables
- Política de rate limit por `User` e IP sobre `interpret`.
- Excedido → `429 interpretation_limit_reached`.
- Valores desde `UsageLimitOptions`.

## 5. Invariantes aplicables
- Limita por User e IP.
- No romper la paginación normal de lecturas.

## 6. Errores aplicables
- Excedido → `429 interpretation_limit_reached`.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Api/RateLimiting/*.cs`
- registro en `Program.cs`; `UsageLimitOptions` (solo lectura).

## 8. Archivos prohibidos
- Limitar consultas de lectura de forma que rompa la paginación normal.

## 9. Dependencias
- TASK-API-02.

## 10. Implementación esperada
Política de rate limiting (`AddRateLimiter`) por User e IP para `interpret`, con valores desde options; respuesta 429 mapeada al código correcto.

## 11. Pruebas exactas
- Integración: ráfaga sobre `interpret` → 429.

## 12. Criterios de aceptación
- Limita por User e IP.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; valores desde options.
- No romper la paginación de lecturas.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §8 (SEC-01).
- `04-api-and-events.md` §10; `06-security-and-privacy.md` (STR-010, SEC-REQ-017); `decisions.md` (BD-024).
