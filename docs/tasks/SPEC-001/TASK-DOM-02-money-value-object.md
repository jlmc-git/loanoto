# TASK-DOM-02 — Value object `Money`

## 1. Objetivo
Implementar el value object `Money` inmutable con sus invariantes de construcción.

## 2. Contexto funcional mínimo
El dinero se representa siempre como `long` cents más código de moneda. `Money` valida en construcción. El `>0` estricto de gasto confirmado NO se valida aquí (lo exige la factoría de `Transaction`, DOM-08); aquí solo se prohíbe negativo.

## 3. Decisiones vinculantes aplicables
- **BD-025:** `NormalizedAmountCents` en USD calculado con tasa fija versionada; moneda del slice `COP`.
- Invariante DINV-005: `AmountCents > 0` y `Currency == "COP"` se validan en el gasto confirmado (DOM-08); `Money` prohíbe negativos.

## 4. Contratos aplicables
`Money` record (`.cursorrules`):
- Propiedades: `long AmountCents`, `long NormalizedAmountCents` (siempre USD), `string Currency`.
- Ctor `(long amountCents, string currency, long? normalizedAmountCents = null)`.
- Reglas: `amountCents >= 0`; `currency` no vacío; `currency.Length == 3`; `Currency` en mayúsculas; `NormalizedAmountCents = normalizedAmountCents ?? amountCents`.

## 5. Invariantes aplicables
- `AmountCents` nunca negativo.
- `Currency` es ISO 4217 de 3 letras, normalizado a mayúsculas.
- Inmutable.

## 6. Errores aplicables
- `DomainException` si `amountCents < 0`, moneda vacía o longitud ≠ 3.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Shared/ValueObjects/Money.cs`
- `backend/tests/FinanceCore.UnitTests/Domain/MoneyTests.cs`

## 8. Archivos prohibidos
- EF config (INF-05).
- Mapper (APP-04).

## 9. Dependencias
- TASK-DOM-01, TASK-FND-04.

## 10. Implementación esperada
Record inmutable con guard clauses que lanzan `DomainException`; `NormalizedAmountCents` por defecto igual a `AmountCents`; `Currency` a mayúsculas.

## 11. Pruebas exactas
- Monto negativo → `DomainException`.
- Moneda inválida (vacía / longitud ≠ 3) → `DomainException`.
- Caso válido construye correctamente.
- `NormalizedAmountCents` por defecto = `AmountCents` (parcial de TEST-DOM-002).

## 12. Criterios de aceptación
- Todas las invariantes de `Money` cubiertas por tests.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-3 (dinero como `long`); lanza `DomainException`.
- No validar `>0` aquí.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-02).
- `02-domain-model-and-states.md` §4.3; `decisions.md` (BD-025).
- `.cursorrules` (Money Value Object).
