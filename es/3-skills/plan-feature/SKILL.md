---
name: plan-feature
description: Analiza el código y redacta el plan de implementación de una funcionalidad nueva o de un cambio de comportamiento, a partir de su TASK.md, sin modificar código. Úsala cuando pidan planificar, diseñar o estimar una feature antes de implementarla.
argument-hint: "[ruta al TASK.md de la feature]"
---

# Plan de funcionalidad

**Modo: solo análisis y planificación.** No modifiques archivos del proyecto, salvo para crear o actualizar el `PLAN.md` de la tarea. No instales dependencias ni ejecutes comandos con efectos secundarios.

## Entrada
- El `TASK.md` indicado (`docs/tasks/<ID>-<slug>/TASK.md`). Si no hay ninguno, pide al usuario el objetivo, el alcance y los criterios de aceptación, o propón crear el `TASK.md` a partir de la plantilla de feature.

## Procedimiento
1. Lee el `TASK.md` completo y las instrucciones del repositorio.
2. Analiza el código indicado, sus dependencias y los flujos afectados. Si el repositorio registra deuda técnica (p. ej. `docs/TBR/`), revisa las entradas de las zonas afectadas.
3. Identifica los patrones, componentes y utilidades que se pueden reutilizar.
4. Detecta ambigüedades, requisitos implícitos y casos límite no especificados: errores, datos vacíos, estados de carga, concurrencia, permisos y accesibilidad.
5. Si hay alternativas de diseño relevantes, compara como máximo 2-3, con sus ventajas e inconvenientes, y recomienda una.
6. Si una ambigüedad bloquea el diseño, haz como máximo 3 preguntas concretas antes de cerrar el plan. Las dudas no bloqueantes van a «Preguntas abiertas» con el supuesto que has adoptado.
7. Escribe el plan en `PLAN.md`, en la misma carpeta que el `TASK.md`, y cambia el estado del `TASK.md` a «plan en revisión».
8. Termina pidiendo la revisión del plan. **No empieces a implementar.**

## Formato de PLAN.md
1. **Resumen**: 2-3 líneas.
2. **Hallazgos**: código existente relevante, con rutas, y cómo funciona hoy.
3. **Diseño propuesto**: solución elegida, alternativas descartadas y el motivo.
4. **Cambios por archivo**: `ruta` — qué cambia — por qué. Marca los archivos nuevos.
5. **Requisitos refinados** (RF-xx) y **criterios de aceptación** (CA-xx, formato «Dado / Cuando / Entonces»), partiendo de los del `TASK.md`.
6. **Casos límite y gestión de errores**.
7. **Estrategia de pruebas**: tests que añadir o actualizar, con su tipo, y verificación manual.
8. **Pasos de implementación**: ordenados y verificables uno a uno.
9. **Riesgos e impacto**: contratos públicos, migraciones, dependencias nuevas, rendimiento y seguridad. Todo ello requiere aprobación explícita.
10. **Preguntas abiertas y supuestos adoptados**.

No escribas la implementación completa. Incluye fragmentos de código solo cuando aclaren una decisión.
