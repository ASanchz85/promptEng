# Instrucciones para agentes de código

## Proyecto

- Descripción: [qué hace el sistema, en 1-2 líneas]
- Stack y versiones: [lenguaje, framework, runtime, base de datos...]
- Estructura: [carpetas principales y qué contienen]
- Convenciones detalladas: [p. ej. `.github/copilot-instructions.md`]
- Referencias de buen código: [archivos o módulos que sirven de ejemplo]
- Zonas delicadas: [módulos que no deben tocarse sin aprobación, código generado, etc.]

### Comandos

- Instalar: `[...]`
- Comprobación de tipos: `[...]`
- Lint / formato: `[...]`
- Tests (todos / uno concreto): `[...]` / `[...]`
- Build: `[...]`
- Arrancar en local: `[...]`

## Flujo de trabajo

- Las tareas se describen en `docs/tasks/<ID>-<slug>/TASK.md`. Los planes y diagnósticos se guardan junto a ellas, en `PLAN.md`.
- Los procedimientos por fase están en skills (`.github/skills/`): `plan-feature`, `diagnose-bug`, `implement-feature`, `fix-bug` y `review-changes`. Si te piden una de esas fases, sigue su skill.
- Si hay un `PLAN.md` aprobado, es la fuente de verdad de la tarea.
- [Deuda técnica: dónde se registra, p. ej. `docs/TBR/`. Consúltala antes de tocar una zona.]

## Reglas de trabajo

### Antes de cambiar código
- Lee el código afectado, sus dependencias y sus usos antes de modificarlo.
- Reutiliza componentes, servicios, utilidades y dependencias existentes antes de crear nuevos.
- Si hay una ambigüedad que cambia el resultado, pregunta. En decisiones menores y reversibles, elige lo más coherente con el proyecto y documéntalo.

### Al cambiar código
- Respeta la arquitectura, las convenciones, el tipado y los patrones del proyecto.
- Haz el cambio mínimo suficiente, completo y mantenible. Evita la duplicación, la sobreingeniería y las abstracciones innecesarias.
- No modifiques funcionalidades ajenas a la tarea ni hagas refactorizaciones no solicitadas. Si ves algo mejorable, menciónalo en la respuesta.
- Respeta los cambios previos del usuario en el árbol de trabajo.
- Requieren aprobación previa: dependencias nuevas, cambios en contratos públicos (API, esquemas, eventos), migraciones de datos y cambios de configuración de infraestructura.
- Mantén la compatibilidad, la seguridad, el rendimiento y la accesibilidad que apliquen.
- No incluyas secretos ni datos sensibles en el código, los tests, los fixtures ni los logs.
- No dejes código de depuración, código comentado, mocks injustificados ni TODO de la tarea.

### Validación
- Añade o actualiza tests según el alcance y las convenciones del proyecto.
- Ejecuta las validaciones disponibles (tipos, lint, tests, build) y corrige los errores que introduzcas.
- No desactives validaciones ni modifiques tests solo para que pasen.
- Distingue los errores preexistentes de los introducidos por tu cambio.
- No afirmes que algo funciona o que un test pasa si no lo has ejecutado. Si no puedes ejecutar una validación, dilo y explica por qué.

### Respuesta final de una tarea
- Resumen del cambio.
- Archivos modificados y motivo.
- Decisiones y supuestos adoptados.
- Criterios de aceptación cumplidos y pendientes.
- Validaciones ejecutadas, con su resultado real.
- Riesgos, limitaciones y pasos manuales necesarios.
- No declares la tarea completada si quedan requisitos obligatorios sin cumplir.
