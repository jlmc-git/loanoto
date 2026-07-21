# TASK-VER-05 — CI `backend.yml`

## 1. Objetivo
Definir el workflow de CI de backend que compila, testea y publica el artefacto `swagger.json`, corriendo solo desde `/backend`.

## 2. Contexto funcional mínimo
La CI de backend es independiente de la de frontend. Publica `swagger.json` como artefacto para que el job de frontend ejecute `orval --check`. Es la ÚNICA tarea que toca `.github/`.

## 3. Decisiones vinculantes aplicables
- NFR-OBS-033; `.cursorrules` (CI Path Rules).

## 4. Contratos aplicables
- Workflow corre desde `/backend`; jobs build + test.
- Publica `swagger.json` como artefacto.
- No toca `/frontend`.

## 5. Invariantes aplicables
- CI de backend no toca `/frontend`; artefacto swagger disponible para el job de frontend.

## 6. Errores aplicables
Ninguno directamente.

## 7. Archivos permitidos
- `.github/workflows/backend.yml` (única tarea que toca `.github/`).

## 8. Archivos prohibidos
- Incluir pasos de frontend.

## 9. Dependencias
- TASK-VER-01.

## 10. Implementación esperada
Workflow con jobs de build y test desde `/backend` y paso de publicación del artefacto `swagger.json`.

## 11. Pruebas exactas
- El workflow valida (dry run) en PR.

## 12. Criterios de aceptación
- Artefacto swagger disponible para el job de frontend (orval `--check`).

## 13. Definition of Done
- workflow verde.

## 14. Restricciones
- No toca `/frontend`.
- No incluir pasos de frontend.

## 15. Referencias a documentos fuente
- `10-implementation-backlog.md` §11 (VER-05).
- `.cursorrules` (CI Path Rules); `07-observability-and-nfr.md` (NFR-OBS-033).
