# TASK-INF-15 — Dispatcher de outbox

## 1. Objetivo
Implementar un `BackgroundService` que publica los mensajes `pending` del outbox y los marca `processed` solo tras éxito (at-least-once).

## 2. Contexto funcional mínimo
El dispatcher lee `outbox_messages` en estado `pending`, publica a un sink inyectable (en piloto: log/handler in-proc), reintenta ante fallo, y marca `processed` tras éxito. Los consumidores son idempotentes por `eventId`. Sin broker externo.

## 3. Decisiones vinculantes aplicables
- **BD-021:** outbox at-least-once; consumidores idempotentes por `eventId`.
- NFR-OBS-020 (≥3 reintentos con backoff); FR-002.

## 4. Contratos aplicables
- Lectura de `outbox_messages` por índice `(status, created_at)`.
- Publicación a sink inyectable; reintentos ≥3 con backoff.
- Marca `processed_at` solo tras éxito; incrementa `attempts` en fallo.

## 5. Invariantes aplicables
- Marca `processed` solo tras éxito; reintenta ante fallo.
- Entrega at-least-once; dedupe por `eventId` en consumidores.

## 6. Errores aplicables
Ninguno hacia el cliente (proceso de fondo).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Outbox/OutboxDispatcher.cs`

## 8. Archivos prohibidos
- Broker externo.

## 9. Dependencias
- TASK-INF-11.

## 10. Implementación esperada
`BackgroundService` que hace polling de `pending`, publica al sink, reintenta con backoff, y marca `processed` tras éxito.

## 11. Pruebas exactas
- Cubiertas en INT-08; aquí `dotnet build` verde.

## 12. Criterios de aceptación
- Marca `processed` solo tras éxito; reintenta ≥3.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5/11.
- No broker externo.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-15).
- `05-persistence.md` §14; `07-observability-and-nfr.md` (NFR-OBS-020); `decisions.md` (BD-021).
