# TASK-INF-03 — Configs EF de tablas de referencia

## 1. Objetivo
Configurar en EF las tablas de referencia `users`, `financial_accounts` y `categories` (columnas, tipos, checks e índices).

## 2. Contexto funcional mínimo
Estas tablas soportan consentimiento IA, cuenta por defecto y catálogo de categorías. `snake_case` en tablas/columnas; sin anotaciones en el dominio.

## 3. Decisiones vinculantes aplicables
- **BD-017** (consentimiento), **BD-025** (COP), **SUP-001** (cuenta por defecto), **SUP-002** (catálogo).

## 4. Contratos aplicables
- `users` (`05 §2.1`): `id`, `country_code (char2, CO)`, `locale`, `default_currency (char3, COP)`, `status`, `ai_consent_granted_at (null)`, `ai_consent_version (null)`, `created_at`, `row_version`; checks `status IN ('active','disabled')`, `default_currency = 'COP'`.
- `financial_accounts` (`05 §2.2`): columnas; unique parcial `UNIQUE (user_id) WHERE is_default AND is_active`; índice `(user_id)`.
- `categories` (`05 §2.3`): unique `(code, country_code, version)`; check `code IN (10 códigos)`.

## 5. Invariantes aplicables
- `snake_case`; sin anotaciones en dominio.
- Unique parcial de cuenta por defecto activa por usuario.

## 6. Errores aplicables
Ninguno (configuración).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Users/UserConfiguration.cs`
- `.../Persistence/FinancialAccounts/FinancialAccountConfiguration.cs`
- `.../Persistence/Categories/CategoryConfiguration.cs`

## 8. Archivos prohibidos
- Entidad/tabla Merchant.
- Migración (INF-16).

## 9. Dependencias
- TASK-INF-02.

## 10. Implementación esperada
`IEntityTypeConfiguration<T>` por entidad con columnas/tipos/checks/índices de `05 §2.1/§2.2/§2.3`.

## 11. Pruebas exactas
- `dotnet build`; validación del modelo EF (sin errores de configuración).

## 12. Criterios de aceptación
- Columnas/índices 1:1 con `05-persistence.md`.

## 13. Definition of Done
- build verde.

## 14. Restricciones
- RG-4; snake_case; sin anotaciones en dominio.
- No entidad Merchant.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-03).
- `05-persistence.md` §2.1/§2.2/§2.3; `decisions.md` (BD-017, BD-025).
