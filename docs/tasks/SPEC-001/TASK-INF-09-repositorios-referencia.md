# TASK-INF-09 — Repositorios de referencia

## 1. Objetivo
Implementar `ICategoryRepository`, `IUserRepository` e `IFinancialAccountRepository` sobre EF Core.

## 2. Contexto funcional mínimo
Estos repos leen el catálogo activo, el consentimiento/país del usuario y la cuenta por defecto. Solo lectura (no se escriben usuarios en este slice).

## 3. Decisiones vinculantes aplicables
- **BD-017** (consentimiento), **SUP-001** (cuenta por defecto), **SUP-002** (catálogo).

## 4. Contratos aplicables
- `CategoryRepository`: lectura del catálogo activo (por país/versión).
- `UserRepository`: consentimiento (`ai_consent_granted_at`/`ai_consent_version`) y país del usuario.
- `FinancialAccountRepository`: cuenta por defecto activa del usuario.

## 5. Invariantes aplicables
- Consultas filtradas por `user_id` donde aplica.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Categories/CategoryRepository.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/Users/UserRepository.cs`
- `backend/src/FinanceCore.Infrastructure/Persistence/FinancialAccounts/FinancialAccountRepository.cs`

## 8. Archivos prohibidos
- Escritura de usuarios (fuera de alcance).

## 9. Dependencias
- TASK-DOM-11, TASK-INF-03.

## 10. Implementación esperada
Implementar las tres interfaces (solo lectura) con EF Core `AsNoTracking`.

## 11. Pruebas exactas
- `dotnet build` verde (validación funcional en INT).

## 12. Criterios de aceptación
- Métodos usables por APP-11 (consentimiento/FX) y APP-14 (cuenta por defecto).

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-10.
- No escritura de usuarios.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-09).
- `05-persistence.md` §2.1/§2.2/§2.3; `decisions.md` (BD-017).
