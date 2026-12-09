# ADR-0005: Agentes y skills tomados de la plantilla

- **Estado:** Aceptado
- **Fecha:** 2026-12-09
- **Issue / PR:** #93

## Contexto

BookShelf tenía sus propios agentes (`code-reviewer`, `test-writer`, `migration-helper`) y la skill
`test-back`, definidos en los ADR-0002 y ADR-0003. Mientras tanto, la plantilla
`andrelup/react-fastapi-template` evolucionó el conjunto: 13 agentes, las skills `add-feature`,
`commit` e `issue`, y una regla de reparto (quien implementa no escribe los tests). Los dos
proyectos acabarán fusionados, así que mantener dos juegos de agentes divergentes solo acumula deuda.

## Decisión

BookShelf toma sus agentes y skills de la plantilla (tras su #107). BookShelf pasa a ser la
plantilla más los extras de su dominio; hoy no hay ninguno.

- Quedan los 13 agentes de la plantilla en `.claude/agents/` y las skills `add-feature`, `commit` e
  `issue` en `.claude/skills/`. La sección «Agents» del `CLAUDE.md` raíz y `docs/adding-a-feature.md`
  describen el reparto.
- **Implementación y tests los hacen agentes distintos**: implementador → agente de tests →
  revisor → PR. Esta regla de la plantilla sustituye a la del ADR-0002.
- `code-reviewer` pasa a `backend-reviewer`, `test-writer` a `backend-tester` y `migration-helper` a
  `postgres-expert`; la skill `test-back` desaparece, porque su trabajo lo hace `backend-tester`.
  Esto **sustituye a los ADR-0002 y ADR-0003**.
- `modern-web-guidance` sigue siendo el plugin oficial: **el ADR-0004 sigue vigente**.
- Se conservan dos hechos propios de BookShelf sobre la base de la plantilla: `github-actions-expert`
  mantiene la sección de SonarQube (puerta de calidad de los PR) y la skill `issue` mantiene las
  etiquetas `semana-*` y `fase-*`.

## Alternativas consideradas

- **Conservar `migration-helper` como extra de BookShelf** — se descarta: solo se quedan los extras
  de dominio, y `postgres-expert` cubre las migraciones.
- **Copiar la skill `modern-web-guidance` de la plantilla** — se descarta: el contenido es el mismo
  y el plugin se actualiza solo.
- **Mantener los agentes propios** — se descarta: los proyectos se van a fusionar y habría que
  reconciliarlos después.

## Consecuencias

- **Positivas:** un único juego de agentes entre plantilla y BookShelf; el reparto implementador /
  tests / revisor queda explícito en los documentos.
- **Negativas / costes:** los ADR-0002 y ADR-0003 quedan solo como histórico; los agentes de la
  plantilla no conocen de antemano el dominio de BookShelf y lo leen del código.
- **Seguimiento:** probar el flujo implementar → tests → revisar → PR en la próxima issue de una
  funcionalidad (último punto de la #93, aún abierto).
