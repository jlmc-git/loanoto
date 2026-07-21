# TASK-INF-01 — `DateTimeOffsetUtcConverter`

## 1. Objetivo
Implementar el converter EF `DateTimeOffsetUtcConverter` exactamente como en `.cursorrules`.

## 2. Contexto funcional mínimo
Todos los timestamps se almacenan en UTC. El converter asegura la conversión a UTC en escritura y reconstrucción con offset cero en lectura. Aún NO se registra (eso es INF-02).

## 3. Decisiones vinculantes aplicables
- Invariante DINV-006: `OccurredAt` en UTC (offset cero).

## 4. Contratos aplicables
`DateTimeOffsetUtcConverter : ValueConverter<DateTimeOffset, DateTimeOffset>` con:
- a BD: `d => d.ToUniversalTime()`.
- de BD: `d => new DateTimeOffset(d.Ticks, TimeSpan.Zero)`.

## 5. Invariantes aplicables
- Round-trip conserva UTC (offset cero).

## 6. Errores aplicables
Ninguno.

## 7. Archivos permitidos
- `backend/src/FinanceCore.Infrastructure/Persistence/Converters/DateTimeOffsetUtcConverter.cs`
- Test unitario.

## 8. Archivos prohibidos
- Registrar el converter (INF-02).

## 9. Dependencias
- TASK-FND-02.

## 10. Implementación esperada
Converter canónico 1:1 con `.cursorrules`.

## 11. Pruebas exactas
- Round-trip conserva el valor UTC (offset cero al leer).

## 12. Criterios de aceptación
- Implementación 1:1 con `.cursorrules`.

## 13. Definition of Done
- build + test verdes.

## 14. Restricciones
- RG-4.
- No registrar aún.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §6 (INF-01).
- `.cursorrules` (DateTimeOffsetUtcConverter).
