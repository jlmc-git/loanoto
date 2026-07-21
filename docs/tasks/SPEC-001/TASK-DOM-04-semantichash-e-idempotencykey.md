# TASK-DOM-04 — VOs `SemanticHash` e `IdempotencyKey`

## 1. Objetivo
Implementar dos value objects de string validados: `SemanticHash` (SHA-256 hex) e `IdempotencyKey` (16–128 chars).

## 2. Contexto funcional mínimo
`SemanticHash` encapsula la huella determinista de duplicados; `IdempotencyKey` gobierna el replay de writes. La **fórmula** del hash NO se calcula aquí (eso es APP-08); estos VOs solo validan y encapsulan el valor.

## 3. Decisiones vinculantes aplicables
- **BD-011:** `semantic_hash` es SHA-256 determinista para detección de duplicados.
- **BD-010:** `Idempotency-Key` de 16–128 chars, obligatoria en writes.

## 4. Contratos aplicables
- `SemanticHash { string Value }` — `Value` es hexadecimal (formato SHA-256).
- `IdempotencyKey { string Value }` — longitud entre 16 y 128 caracteres inclusive.

## 5. Invariantes aplicables
- `SemanticHash.Value` con formato hex válido.
- `IdempotencyKey.Value` con longitud en [16, 128].
- Inmutables.

## 6. Errores aplicables
- `DomainException` ante formato inválido (hex no válido, longitud fuera de rango).

## 7. Archivos permitidos
- `backend/src/FinanceCore.Domain/TransactionDrafts/SemanticHash.cs`
- `backend/src/FinanceCore.Domain/TransactionDrafts/IdempotencyKey.cs`
- Tests unitarios de ambos.

## 8. Archivos prohibidos
- Cálculo del hash o consulta a repos (APP-08).
- Otros archivos no listados.

## 9. Dependencias
- TASK-DOM-01.

## 10. Implementación esperada
Dos records/VOs inmutables con guard clauses que validan formato/longitud y lanzan `DomainException`.

## 11. Pruebas exactas
- `IdempotencyKey`: longitud 15 → error; 16 y 128 → válidos; 129 → error.
- `SemanticHash`: valor no-hex → error; hex válido → construye.

## 12. Criterios de aceptación
- Validaciones de formato/longitud cubiertas por tests.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-2; `DomainException` en formato inválido.
- No calcular el hash ni consultar repos.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §4 (DOM-04).
- `02-domain-model-and-states.md` §3.4; `decisions.md` (BD-010, BD-011).
