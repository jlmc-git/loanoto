# TASK-APP-05 — Puerto `IClassificationProvider` y contratos

## 1. Objetivo
Definir el puerto `IClassificationProvider`, el `ClassificationRequest` (minimizado), el `ClassificationRawResult` y el enum `intent` (`ExpenseIntent`) en Application.

## 2. Contexto funcional mínimo
La IA se consume detrás de un puerto de aplicación (arquitectura hexagonal). El puerto recibe un request mínimo y devuelve la salida cruda del proveedor, que Application validará contra el JSON Schema (APP-06). El puerto no expone repos, `DbContext`, `UserId` de negocio ni saldos. La implementación concreta es INF-14.

## 3. Decisiones vinculantes aplicables
- **BD-007:** el LLM solo interpreta; salida validada y falla cerrada.
- **BD-016:** minimización del payload (solo mensaje actual, nunca historial ni `UserId`).
- **BD-018:** proveedor de IA tras `IClassificationProvider`, con `CancellationToken`.

## 4. Contratos aplicables
- `IClassificationProvider.ExtractExpenseAsync(ClassificationRequest request, CancellationToken ct) : Task<ClassificationRawResult>`.
- `ClassificationRequest` con solo: `schemaVersion`, `locale` (`es-CO`), `countryCode` (`CO`), `allowedCategories` (catálogo), `referenceDate` (fecha `America/Bogota`), `userText` (1–500 chars).
- `ExpenseIntent` enum: `register_expense`, `register_income`, `transfer`, `query`, `out_of_domain`, `unknown`.
- `ClassificationRawResult`: representación cruda de la salida (JSON string / DTO crudo) que valida APP-06.

## 5. Invariantes aplicables
- DINV-004: el puerto no expone repos/DbContext/UserId/saldos.
- Toda firma propaga `CancellationToken`.
- El request NO incluye `UserId`/token.

## 6. Errores aplicables
Ninguno directamente (la validación y `ai_output_invalid` son APP-06).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Classifications/IClassificationProvider.cs`
- `backend/src/FinanceCore.Application/Classifications/ClassificationRequest.cs`
- `backend/src/FinanceCore.Application/Classifications/ClassificationRawResult.cs`
- `backend/src/FinanceCore.Application/Classifications/ExpenseIntent.cs`

## 8. Archivos prohibidos
- Implementación concreta del proveedor (INF-14).
- Incluir `UserId`/token en el request.

## 9. Dependencias
- TASK-DOM-05.

## 10. Implementación esperada
Puerto y contratos de la sección 4; request minimizado 1:1 con `03 §4`.

## 11. Pruebas exactas
- `dotnet build` en verde. (El test de arquitectura que verifica aislamiento IA es VER-02.)

## 12. Criterios de aceptación
- El `ClassificationRequest` está minimizado 1:1 con `03 §4` (6 campos, sin identidad).

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-5; el puerto no expone repos/DbContext/UserId/saldos.
- No incluir `UserId`/token en el request.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-05).
- `03-ai-contracts.md` §3/§4/§7; `decisions.md` (BD-007, BD-016, BD-018).
