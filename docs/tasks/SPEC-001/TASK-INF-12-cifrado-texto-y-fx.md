# TASK-INF-12 — Cifrado de texto y cálculo FX

## 1. Objetivo
Implementar `ITextProtector` (cifrado del texto en reposo) y `FixedRateNormalizedAmountCalculator` (`INormalizedAmountCalculator` con tasa fija versionada).

## 2. Contexto funcional mínimo
`original_text_encrypted` se cifra en reposo; la clave no vive junto al dato (env var). El `NormalizedAmountCents` se calcula con la tasa fija versionada de configuración; la versión se registra en auditoría.

## 3. Decisiones vinculantes aplicables
- **BD-016** (cifrado en reposo), **BD-025** (tasa fija versionada); SEC-REQ-025 (clave no junto al dato).

## 4. Contratos aplicables
- `ITextProtector` (Application/Shared/Security): `Protect(plaintext) : byte[]`, `Unprotect(bytes) : string`.
- `AesTextProtector` (Infrastructure/Security): clave desde env var.
- `FixedRateNormalizedAmountCalculator` (Infrastructure/Fx): implementa `INormalizedAmountCalculator.ToUsdCents(amountCents, currency)` con `FxRateOptions` (`FX_COP_USD_RATE` + `FX_RATE_VERSION`).

## 5. Invariantes aplicables
- Clave de cifrado desde env var, no junto al dato ni hardcodeada.
- Versión de tasa disponible para auditoría.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Security/ITextProtector.cs`
- `backend/src/FinanceCore.Infrastructure/Security/AesTextProtector.cs`
- `backend/src/FinanceCore.Infrastructure/Fx/FixedRateNormalizedAmountCalculator.cs`
- Tests.

## 8. Archivos prohibidos
- Proveedor FX dinámico.
- Hardcodear la clave de cifrado.

## 9. Dependencias
- TASK-APP-11.

## 10. Implementación esperada
Cifrado/descifrado AES de `original_text`; cálculo de USD cents con tasa fija de configuración; versión de tasa registrable.

## 11. Pruebas exactas
- Round-trip de cifrado (Protect/Unprotect).
- FX con tasa fija de configuración produce el USD cents esperado.

## 12. Criterios de aceptación
- Clave no hardcodeada; versión de tasa disponible.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-12; clave desde env var.
- No proveedor FX dinámico.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-12).
- `decisions.md` (BD-016, BD-025); `06-security-and-privacy.md` (SEC-REQ-025); FND-05 (`FxRateOptions`).
