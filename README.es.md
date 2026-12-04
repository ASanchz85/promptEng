[English](README.md) | **Español**

# Kit de prompts para agentes de código

Kit para unificar cómo el equipo trabaja con agentes de código. Está orientado a **VS Code + GitHub Copilot** y a proyectos **React + TypeScript**, pero las capas 1-3 son formatos abiertos que también entienden Claude Code y Codex.

## Idiomas

El kit está disponible en dos idiomas con la misma estructura:

| Carpeta | Idioma |
|---|---|
| [`en/`](en/) | Inglés |
| [`es/`](es/) | Español |

**Instala un solo idioma por repositorio.** Los nombres de las skills y del agente son los mismos en los dos idiomas, así que mezclarlos produce duplicados. El inglés suele dar resultados un poco más consistentes con los modelos y es más fácil de compartir con equipos internacionales. El español es más cómodo si todo el equipo trabaja en español. El agente entiende ambos, independientemente del idioma en que se le escriba.

## Las tres capas (más una)

Cada cosa que le decimos al agente pertenece a una de estas capas. Si se mezclan, los prompts crecen, se contradicen y cada persona del equipo los escribe de una forma distinta.

| Capa | Archivo | Responde a… | ¿Quién lo escribe? | ¿Cuándo se carga? |
|---|---|---|---|---|
| **1. Contexto** | `AGENTS.md`, `copilot-instructions.md`, `*.instructions.md` | ¿Cómo es este proyecto y qué reglas aplican siempre? | Equipo, una vez por repositorio | Siempre, automáticamente |
| **2. Tarea** | `TASK.md` | ¿**Qué** hay que hacer en esta tarea concreta? | Quien coge la tarea | Cuando se referencia |
| **3. Procedimiento** | `SKILL.md` | ¿**Cómo** se hace este tipo de trabajo (planificar, diagnosticar, implementar, corregir, revisar)? | Equipo, una vez | Bajo demanda (`/skill` o cuando el agente la considera relevante) |
| 4. Modo | `*.agent.md` | ¿Con qué herramientas y qué rol trabaja el agente? | Equipo, una vez | Al seleccionar el agente en el chat |

Regla práctica para decidir dónde va algo:

- Si aplica a **todas** las tareas → contexto.
- Si cambia **en cada tarea** → `TASK.md`.
- Si es una **forma de trabajar** que se repite en un tipo de tarea → skill.
- Si hay que **restringir herramientas** (p. ej. que no pueda editar código) → agente.

## Contenido del kit y dónde instalarlo

| Kit (`es/`) | Destino | Ámbito |
|---|---|---|
| `1-contexto/AGENTS.md` | `AGENTS.md` (raíz del repo) | Repo · cualquier herramienta |
| `1-contexto/copilot-instructions.md` | `.github/copilot-instructions.md` | Repo · Copilot · convenciones React |
| `1-contexto/usuario/global.instructions.md` | `~/.copilot/instructions/global.instructions.md` | Personal · todos los workspaces |
| `2-tareas/feature.TASK.md`, `bug.TASK.md` | `docs/tasks/_templates/` | Repo · se copian por tarea |
| `2-tareas/tarea-rapida.md` | — (guía para escribir el prompt en el chat) | — |
| `3-skills/<nombre>/SKILL.md` | `.github/skills/<nombre>/SKILL.md` | Repo · Copilot (y Codex) |
| `4-agentes/planner.agent.md` | `.github/agents/planner.agent.md` | Repo · Copilot |

Instalación desde la raíz del proyecto destino (ajusta `KIT` a la ruta de la carpeta `es/` de este repositorio):

```bash
KIT=/ruta/a/promptEng/es
cp "$KIT/1-contexto/AGENTS.md" .
mkdir -p .github docs/tasks/_templates
cp "$KIT/1-contexto/copilot-instructions.md" .github/
cp -r "$KIT/3-skills" .github/skills
cp -r "$KIT/4-agentes" .github/agents
cp "$KIT"/2-tareas/*.TASK.md docs/tasks/_templates/
# Personal (opcional):
mkdir -p ~/.copilot/instructions && cp "$KIT/1-contexto/usuario/global.instructions.md" ~/.copilot/instructions/
```

Después, **rellena los `[...]` de `AGENTS.md` y la sección 0 de `copilot-instructions.md`** (versiones y comandos reales). Sin comandos de validación concretos, el agente no puede comprobar su trabajo.

> Para Claude Code: crea un `CLAUDE.md` con la línea `@AGENTS.md` y copia las skills también a `.claude/skills/`.

## Flujo de trabajo

```
                  ┌─────────────── revisión humana ───────────────┐
Feature:  TASK.md ─► /plan-feature ─► PLAN.md ─► /implement-feature ─► /review-changes ─► PR
Bug:      TASK.md ─► /diagnose-bug ─► PLAN.md ─► /fix-bug ───────────► /review-changes ─► PR
Pequeño:  prompt directo (2-tareas/tarea-rapida.md) ─────────────────► revisión del diff ─► PR
```

1. **Crea la tarea:** copia la plantilla a `docs/tasks/<ID>-<slug>/TASK.md` y rellena lo que sepas.
2. **Planifica:** en el chat de Copilot, selecciona el agente `planner` (o el agente por defecto) y escribe:
   `/plan-feature docs/tasks/ABC-123-alta-clientes/TASK.md`
   El agente guarda `PLAN.md` en la misma carpeta y se detiene.
3. **Revisa el plan.** Es el punto más barato para corregir el rumbo. Anota las respuestas a las preguntas abiertas en la sección «Decisiones tras la revisión» del `TASK.md`, que prevalece sobre el plan.
4. **Implementa en una sesión nueva**, con el agente por defecto:
   `/implement-feature docs/tasks/ABC-123-alta-clientes/` (o `/fix-bug …`).
   Una sesión nueva evita arrastrar el contexto de la exploración. El `PLAN.md` es la fuente de verdad.
5. **Revisa** en otra sesión nueva (o con otro modelo): `/review-changes rama feature/ABC-123 docs/tasks/ABC-123-alta-clientes/`.
6. Abre el PR. La carpeta de la tarea puede ir en el PR o borrarse al cerrarlo, según lo que acuerde el equipo.

### ¿Cuándo hacer la fase de plan?

Haz plan si se cumple **alguna** de estas condiciones:

- No sabes exactamente qué archivos hay que tocar.
- Hay más de una forma razonable de resolverlo.
- Afecta a contratos públicos (API, esquemas, eventos), datos o migraciones.
- En un bug: no conoces la causa raíz o no sabes reproducirlo.

Si ninguna se cumple, ve directamente a `/implement-feature` o `/fix-bug` con el `TASK.md`, o usa una tarea rápida.

### Agente `planner` o agente por defecto

- `planner` solo tiene herramientas de lectura, búsqueda y web, más `edit` para escribir `PLAN.md`. No puede ejecutar comandos. Es la opción recomendada para `/plan-feature`.
- La herramienta `edit` también permitiría tocar código. La restricción a `PLAN.md` es una instrucción, no una garantía. Si queréis la garantía completa, quitad `edit` de `tools` y guardad el plan a mano desde el chat.
- `/diagnose-bug` suele necesitar ejecutar tests para reproducir el error. Úsala con el agente por defecto. La skill ya prohíbe tocar código de producción.

## Cómo rellenar un TASK.md

- `[entre corchetes]` = dato a rellenar. Sustitúyelo o borra la línea. Borra las secciones que no apliquen.
- Referencia archivos concretos (rutas) en vez de describirlos.
- Los criterios de aceptación tienen que ser **verificables**: «Dado X, cuando Y, entonces Z», no «que funcione bien».
- Una tarea por archivo. Si la descripción tiene «y además…», probablemente son dos tareas.
- Nunca pongas secretos, credenciales ni datos personales reales (tampoco en logs o trazas).

## Verificar que el contexto se aplica

- En la respuesta del chat, despliega **References** para ver qué archivos de instrucciones se han incluido. Ojo: que un archivo esté incluido no garantiza que se cumpla.
- **Chat: Open Customizations** (paleta de comandos) lista las instrucciones, skills y agentes detectados.
- Si algo no se aplica, revisa los registros de depuración del agente (menú `…` del chat).
- Una skill con un `name` que no coincide con el nombre de su carpeta no se carga y no da error.

## Mantenimiento

- Si un error del agente se repite (no ejecuta el lint, inventa dependencias…), añade la regla a la capa de contexto, no a cada tarea.
- Si una forma de trabajar cambia (p. ej. exigir el test de regresión también en features), cámbiala en la skill.
- No dupliques en las instrucciones lo que ya fuerzan el linter o el formateador, salvo que guíe el diseño (p. ej. los límites de complejidad).
- **Todo cambio se aplica en los dos idiomas en el mismo PR** (`en/` y `es/`, `README.md` y `README.es.md`), para que no se desincronicen.
- Los cambios en el kit pasan por PR. Revisadlo periódicamente con ejemplos reales de tareas que salieron bien y mal.

## Notas de compatibilidad (diciembre de 2026)

- Los **prompt files** (`.prompt.md`) solo funcionan en las sesiones *Local* de VS Code, que se retiran en febrero de 2027. Por eso el antiguo `plan.prompt.md` se ha sustituido por las skills y el agente `planner`.
- Los **handoffs** entre agentes (botón «Implementar plan») también son solo de *Local*. No se usan en el kit.
- El campo `skills` de `planner.agent.md` solo lo entiende el harness de Copilot. En otros entornos el agente sigue funcionando, porque nombra las skills en su cuerpo.
- Los `.chatmode.md` están obsoletos. Su sustituto son los `.agent.md`.
