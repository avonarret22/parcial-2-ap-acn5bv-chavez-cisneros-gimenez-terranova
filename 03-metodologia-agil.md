# 03 · Metodología ágil — Acrede

## Metodología elegida: Scrumban

Para el MVP de Acrede adoptamos **Scrumban**: una cadencia iterativa ligera tomada de Scrum, aplicada sobre un tablero Kanban con límite de trabajo en curso (WIP). La elección no es por moda, sino por el tipo de proyecto que es Acrede en esta etapa.

## Por qué Scrumban y no Scrum puro ni Kanban puro

El MVP de Acrede tiene tres características que condicionan la decisión:

1. **Es un experimento de validación**, no una construcción de alcance cerrado. Las prioridades cambian según lo que se aprende del uso real (construir–medir–aprender).
2. **El equipo es chico** (los integrantes del proyecto), sin roles dedicados de tiempo completo.
3. **El horizonte es corto** (6 meses) y sin fase de operación todavía: no hay un producto consolidado que mantener.

| Opción | Por qué no encaja del todo |
|---|---|
| **Scrum puro** | Su carga ceremonial completa (planning, daily, review y retro en cada sprint, roles formales de PO y SM) pesa más de lo que aporta en un equipo chico y un MVP experimental. El rigor de sprints cerrados resta flexibilidad cuando las prioridades cambian por lo que valida el experimento. |
| **Kanban puro** | Da flujo y bajo overhead, pero pierde la **cadencia de aprendizaje**: sin un punto regular de reflexión (retro), se diluye el ciclo de "medir y aprender" que es el corazón de un MVP de validación. |
| **Scrumban** | Toma la cadencia iterativa y la retrospectiva de Scrum (para aprender del experimento) y el flujo continuo con WIP de Kanban (para adaptarse rápido). Es el punto justo para este contexto. |

## Características de la metodología

### De Kanban (gestión del flujo)
- **Tablero visual** con columnas: Backlog → To Do → In Progress → Review/QA → Done.
- **Límite de WIP** por columna, para evitar que un equipo chico se disperse en muchas tareas a la vez.
- **Flujo continuo:** las tarjetas avanzan a medida que hay capacidad, sin esperar el cierre de un sprint.
- **Métricas de flujo:** lead time y cycle time para detectar cuellos de botella.

### De Scrum (cadencia y aprendizaje)
- **Iteraciones cortas** (2 semanas) como ritmo de planificación y revisión.
- **Retrospectiva por iteración:** el punto donde el equipo revisa qué aprendió del experimento y ajusta. Es la ceremonia más importante en este contexto.
- **Revisión ligera** del incremento al cierre de cada iteración.
- **Reuniones de sincronización** breves (no necesariamente diarias; según necesidad del equipo).
- **Backlog priorizado por valor**, reordenable según lo que el uso real va indicando.

### Roles (livianos, sin dedicación full-time)
- **Facilitador/coordinador:** mantiene el tablero, remueve impedimentos y cuida que el MVP no se infle (anti scope creep).
- **Responsable de producto (rotativo o compartido):** prioriza el backlog según la hipótesis a validar.
- **Equipo de desarrollo:** ejecuta; todos participan de las decisiones de alcance.

## Conexión con el objetivo (lo que da coherencia al TP)

Como el MVP es un **experimento de validación** (ver documento 01), la metodología no es solo "cómo organizamos tareas": es **cómo iteramos según lo que el experimento valida o refuta**. Scrumban materializa el ciclo **construir → medir → aprender**:

- **Construir:** las iteraciones entregan incrementos acotados del MVP.
- **Medir:** los KR de adopción, retención y uso de compartir (documento 01) son los datos del experimento.
- **Aprender:** la retrospectiva incorpora esos datos para reordenar el backlog. Si una hipótesis se debilita (ej. el umbral del 30% de compartir no se alcanza), la metodología habilita pivotar en lugar de seguir sumando features.

## Por qué no waterfall

Un enfoque secuencial exigiría definir todo el alcance por adelantado y entregar al final. Eso es incompatible con un proyecto cuyo objetivo es **aprender si la solución es aceptada**: no se puede planificar de antemano lo que recién se descubre validando con usuarios.

## Herramientas

- **Tablero:** GitHub Projects (integrado con issues = historias de usuario, milestones y Pull Requests). Ver documento 05.
- **Versionado:** Git / GitHub.
