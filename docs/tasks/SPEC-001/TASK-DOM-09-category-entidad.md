# TASK-DOM-09 — Entidad `Category`

## 1. Objetivo
Implementar la entidad de referencia `Category` y una constante con los 10 códigos del catálogo colombiano más `OTHER`.

## 2. Contexto funcional mínimo
`Category` provee un código de clasificación estable y activo del catálogo cerrado de Colombia. `OTHER` siempre está disponible. No existe entidad `Merchant` (BD-023).

## 3. Decisiones vinculantes aplicables
- **SUP-002:** catálogo cerrado de categorías de Colombia.
- **BD-023:** no hay entidad ni tabla `Merchant`.

## 4. Contratos aplicables
- `Category { Id, Code, DisplayName, CountryCode, IsActive, Version }`.
- Códigos (10): `FOOD_GROCERIES`, `FOOD_OUT`, `TRANSPORT`, `UTILITIES`, `FAMILY`, `MERCHANDISE`, `HEALTH`, `EDUCATION`, `HOUSING`, `OTHER`.

## 5. Invariantes aplicables
- El catálogo contiene exactamente los 10 códigos, incluido `OTHER`.

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/Categories/Category.cs` (con la constante de códigos).
- Test unitario mínimo.

## 8. Archivos prohibidos
- Entidad `Merchant` (BD-023).

## 9. Dependencias
- TASK-DOM-01.

## 10. Implementación esperada
Entidad `Category` con las propiedades listadas y una constante (p. ej. array/lista de solo lectura) con los 10 códigos.

## 11. Pruebas exactas
- Unit: el catálogo contiene los 10 códigos y `OTHER`.

## 12. Criterios de aceptación
- Códigos 1:1 con `03-ai-contracts.md` §6 y `05-persistence.md` §2.3.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2.
- No crear entidad Merchant.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-09).
- `02-domain-model-and-states.md` §3.3; `05-persistence.md` §2.3; `decisions.md` (BD-023).
