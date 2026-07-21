# TASK-INT-03 — Mock `IClassificationProvider`

## 1. Objetivo
Implementar un `FakeClassificationProvider` configurable por caso que devuelve salidas OK/BAD y simula timeout, sin red real.

## 2. Contexto funcional mínimo
Las pruebas necesitan controlar la salida de la IA de forma determinista. El fake cubre los casos OK-1..6 y BAD-1..9 del dataset y puede simular timeout.

## 3. Decisiones vinculantes aplicables
- **BD-018** (adaptador IA); DoR-3.

## 4. Contratos aplicables
- Implementa `IClassificationProvider`.
- Devuelve el caso configurado (OK/BAD) o simula timeout.

## 5. Invariantes aplicables
- Cubre OK-1..6 y BAD-1..9; sin red real.

## 6. Errores aplicables
- Simula error transitorio/timeout para las pruebas de resiliencia.

## 7. Archivos permitidos
- `backend/tests/FinanceCore.IntegrationTests/Fakes/FakeClassificationProvider.cs`

## 8. Archivos prohibidos
- Llamar a red real.

## 9. Dependencias
- TASK-APP-05.

## 10. Implementación esperada
Fake que expone una forma de configurar la respuesta por caso y devuelve la salida cruda esperada o lanza timeout simulado.

## 11. Pruebas exactas
- Devuelve el caso configurado.

## 12. Criterios de aceptación
- Cubre OK-1..6 y BAD-1..9.

## 13. Definition of Done
- tests verdes.

## 14. Restricciones
- No llamar a red.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §10 (INT-03).
- `03-ai-contracts.md` §6/§19/§20; `decisions.md` (BD-018).
