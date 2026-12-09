# ADR-0003: Plugin `modern-web-guidance` para el trabajo de UI web

- **Estado:** Aceptado
- **Fecha:** 2026-11-19
- **Issue / PR:** —

## Contexto

Buena parte del frontend (React 18, TypeScript estricto, Tailwind) la escriben agentes: la sesión
principal y el subagente `react-expert`. Lo que saben de la plataforma web se congela en su fecha de
corte de entrenamiento, así que tienden a reproducir patrones que hoy el navegador ya resuelve de
forma nativa, o a añadir dependencias para cosas que ya no las necesitan.

Las guías de `docs/frontend-*.md` cubren nuestras convenciones (tokens, primitivas, capas), no el
estado de la plataforma web, que cambia más rápido que esas guías.

Google Chrome publica en el marketplace oficial de Claude Code el plugin `modern-web-guidance`: una
skill que busca y recupera guías de buenas prácticas actualizadas (`npx modern-web-guidance search`
/ `retrieve`), con los datos de compatibilidad (Baseline) de cada característica que recomienda.

Un subagente puede usar una skill de dos maneras: precargándola con el campo `skills:` de su
frontmatter (se inyecta entera al arrancar) o invocándola con la herramienta `Skill`, si la tiene en
`tools`. `react-expert` declara una lista de `tools` explícita sin `Skill`, así que no podía usarla.

## Decisión

- Activamos el plugin con alcance de proyecto (`enabledPlugins` en `.claude/settings.json`), de modo
  que cualquiera que clone el repositorio lo recibe.
- Antes de escribir o cambiar HTML, CSS o comportamiento de cliente (pantallas, componentes, layout,
  formularios, diálogos, animación, rendimiento web) se invoca la skill
  `modern-web-guidance:modern-web-guidance`. No se usa para backend, CI, Docker ni tooling.
- Las guías se aplican **a través** de las convenciones del proyecto, nunca al revés: solo clases de
  Tailwind y tokens, primitivas de `components/ui`, sin dependencias ni polyfills nuevos sin
  decidirlo antes. Si una guía choca con `frontend/CLAUDE.md` o `docs/frontend-*.md`, mandan los
  documentos del proyecto.
- `react-expert` recibe la herramienta `Skill` y la instrucción de invocar la skill en las tareas de
  UI.
- Mientras no haya una política de compatibilidad de navegadores propia, se aplica la de las guías:
  las características Baseline *Widely available* sin fallback; las más nuevas, solo con el fallback
  que indique la guía.

Las reglas de uso están en `frontend/CLAUDE.md`; `CLAUDE.md`, `docs/frontend-ui-components.md`,
`docs/frontend-architecture.md` y `docs/README.md` remiten a ellas.

## Alternativas consideradas

- **No instalar nada y confiar en el modelo y en `docs/`** — los documentos no describen la
  plataforma web, y el conocimiento del modelo envejece con cada versión de los navegadores.
- **Precargar la skill en `react-expert` con `skills:`** — inyecta la skill completa en cada
  ejecución, aunque la tarea no toque la UI (un hook, un módulo de API), y la documentación de
  Claude Code no confirma que ese campo admita skills de plugin con espacio de nombres. Con la
  herramienta `Skill`, el agente la carga solo cuando la necesita.
- **Instalarlo con alcance `local` (`settings.local.json`)** — solo lo tendría quien lo instalase,
  y los documentos exigirían una skill que el resto del equipo no tiene.

## Consecuencias

- **Positivas:** el código de UI sigue la plataforma web actual y no la de la fecha de corte del
  modelo; menos dependencias, porque el navegador ya resuelve diálogos, popovers o validación de
  formularios; el criterio de compatibilidad de cada característica queda explícito en su guía.
- **Negativas / costes:** cada tarea de UI ejecuta `npx` y necesita red (sin ella la skill no
  aporta nada); más tokens por tarea; la skill pide cerrar la respuesta con una sección
  «Modern Web Guidance»; dependemos de un plugin de terceros cuya versión fija el marketplace.
- **Seguimiento:**
  - Definir en `frontend/CLAUDE.md` una política de compatibilidad de navegadores si el proyecto
    necesita apartarse del valor por defecto de las guías.
  - Valorar añadir `npx -y modern-web-guidance@latest *` (y su variante `npx.cmd` en Windows) a los
    permisos de `.claude/settings.json`, para que los subagentes no se queden esperando aprobación.
  - El ADR-0002 dice que un subagente solo puede usar una skill si la precarga con `skills:`; como
    se explica en el contexto, también puede invocarla con la herramienta `Skill`. La decisión de
    ese ADR no cambia, pero conviene tenerlo en cuenta.
