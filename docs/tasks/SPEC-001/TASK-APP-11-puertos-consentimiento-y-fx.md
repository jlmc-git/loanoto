# TASK-APP-11 — Puertos de consentimiento y FX

## 1. Objetivo
Definir `IConsentGate` (gate de consentimiento IA) e `INormalizedAmountCalculator` (cálculo de `NormalizedAmountCents` con tasa fija versionada).

## 2. Contexto funcional mínimo
Sin consentimiento activo, `interpret` responde `consent_required` y no llama al proveedor. El `NormalizedAmountCents` (USD) se calcula con una tasa fija versionada en configuración; el proveedor FX dinámico se difiere.

## 3. Decisiones vinculantes aplicables
- **BD-017:** consentimiento IA como precondición; sin consentimiento → `consent_required` (403), no se llama al proveedor.
- **BD-025:** `NormalizedAmountCents` con tasa fija versionada (`FX_COP_USD_RATE` + `FX_RATE_VERSION`); COP-only.

## 4. Contratos aplicables
- `IConsentGate.IsGrantedAsync(userId, ct) : Task<bool>`.
- `INormalizedAmountCalculator.ToUsdCents(long amountCents, string currency) : long` (usa tasa fija versionada; versión registrable en auditoría).

## 5. Invariantes aplicables
- Sin consentimiento → error `consent_required` (403) y NO se invoca proveedor.
- Tasa fija versionada; sin proveedor FX dinámico.

## 6. Errores aplicables
- `consent_required` (403).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Consent/IConsentGate.cs`
- `backend/src/FinanceCore.Application/Shared/Fx/INormalizedAmountCalculator.cs`
- Test del gate.

## 8. Archivos prohibidos
- Llamar a un proveedor FX dinámico (diferido).
- Implementación concreta de cifrado/FX (INF-12).

## 9. Dependencias
- TASK-APP-10, TASK-DOM-11.

## 10. Implementación esperada
Definir ambos puertos con las firmas de la sección 4 (la implementación FX concreta es INF-12).

## 11. Pruebas exactas
- Gate: usuario sin consentimiento → `false`.

## 12. Criterios de aceptación
- Contratos usables por APP-12 (interpret) y APP-14 (confirm).

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-6; sin consentimiento → `consent_required`.
- No llamar al proveedor FX dinámico.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-11).
- `decisions.md` (BD-017, BD-025); `04-api-and-events.md` §8 (`consent_required`).
