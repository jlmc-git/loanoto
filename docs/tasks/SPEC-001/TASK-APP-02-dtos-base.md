# TASK-APP-02 — DTOs base

## 1. Objetivo
Definir los DTOs base compartidos: `MoneyDto`, `PaginationMeta`, `PagedResultDto<T>`.

## 2. Contexto funcional mínimo
El dinero viaja en el contrato como cents (`Value`), sin `/100` fuera de la presentación. Las consultas de lista devuelven `data` + `meta` tipada.

## 3. Decisiones vinculantes aplicables
- RG-3: dinero como `long` cents; `/100` jamás fuera de presentación.
- Contrato de paginación de `.cursorrules` (default pageSize 20, máx 100).

## 4. Contratos aplicables
- `MoneyDto { long Value; long NormalizedValue; string Currency }` (Value = AmountCents; NormalizedValue = NormalizedAmountCents en USD).
- `PaginationMeta { int Page; int PageSize; int TotalItems; int TotalPages }`.
- `PagedResultDto<T> { IReadOnlyList<T> Data; PaginationMeta Meta }`.
Wire JSON (`04 §6.3`): `{ "data": [...], "meta": { "page":1, "pageSize":20, "totalItems":42, "totalPages":3 } }`.

## 5. Invariantes aplicables
- `MoneyDto.Value` está en centavos.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Application/Shared/Dtos/MoneyDto.cs`
- `backend/src/FinanceCore.Application/Shared/Dtos/PaginationMeta.cs`
- `backend/src/FinanceCore.Application/Shared/Dtos/PagedResultDto.cs`

## 8. Archivos prohibidos
- Mappers (APP-04).

## 9. Dependencias
- TASK-APP-01.

## 10. Implementación esperada
Tres DTOs (records) con los campos exactos de la sección 4.

## 11. Pruebas exactas
- `dotnet build` en verde; (opcional) snapshot trivial de serialización.

## 12. Criterios de aceptación
- Campos 1:1 con `04 §6` y con la sección MoneyDto de `.cursorrules`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-3; `Value` en cents.
- No mapear (APP-04).

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §5 (APP-02).
- `04-api-and-events.md` §6.3; `.cursorrules` (Money DTO, Pagination Contract).
