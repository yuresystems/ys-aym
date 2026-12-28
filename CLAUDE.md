# CLAUDE.md

## Git y flujo dev + review

- `main` es producción. Los PR de ramas de trabajo apuntan a `main`.
- Push y `gh pr create` siempre piden confirmación humana (regla `ask` del usuario). El PR lleva `Closes #<n>` o `Refs #<n>` si viene de un issue.
- Cambios no triviales (feature, refactor, cambio de API o de datos), sin esperar prompts entre pasos salvo donde se indica:
  1. Spec en `specs/<slug>.md`: qué y por qué, criterios de aceptación numerados (AC1, AC2…), fuera de alcance. Esperar aprobación humana. Cambio pequeño: 3–5 líneas.
  2. Trabajar en un worktree aislado, nunca sobre `main`/`develop`.
  3. Implementar con tests, cada AC con al menos uno. Correr `bash scripts/check.sh` y pegar el resultado real.
  4. Correr el agente `code-reviewer-strict`. Con CAMBIOS REQUERIDOS, corregir y volver a correrlo. Tope 3 rondas; sin APROBADO a la tercera, detenerse y reportar al humano (llegar al tope no es aprobación).
  5. Con APROBADO: actualizar README/docs/CHANGELOG, push de la rama y `gh pr create` contra `main`.
- Si la spec cambia durante la implementación, actualizarla en el mismo PR.

## Checks

Before saying a change is done, run `bash scripts/check.sh` (lint, typecheck, tests and build for this stack) and fix what fails. In cloud sessions the Stop hook runs it for you and sends you back if it fails.
Review rules live in `REVIEW.md`. Use the `verify` skill to check a change end to end.
