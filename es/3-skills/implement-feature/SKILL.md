---
name: implement-feature
description: Implementa una funcionalidad siguiendo su PLAN.md aprobado (o su TASK.md si es pequeña y está bien definida), con tests y validaciones. Úsala cuando pidan implementar una feature o ejecutar un plan aprobado.
argument-hint: "[ruta al TASK.md o a la carpeta de la tarea] [pasos del plan, opcional]"
---

# Implementación de funcionalidad

## Entrada
- La carpeta de la tarea (`docs/tasks/<ID>-<slug>/`) con `TASK.md` y, normalmente, `PLAN.md`.
- La fuente de verdad es el `PLAN.md`, más la sección «Decisiones tras la revisión del plan» del `TASK.md`, que prevalece sobre el plan.
- Si no hay `PLAN.md`, implementa a partir del `TASK.md` solo si el alcance es pequeño y los criterios de aceptación están claros. Si no lo están, recomienda usar antes la skill `plan-feature`.
- Si el usuario indica qué pasos del plan implementar, limítate a esos.

## Procedimiento
1. Lee el `TASK.md` y el `PLAN.md` completos antes de tocar código. Cambia el estado del `TASK.md` a «en implementación».
2. Sigue el plan. Si descubres que es incorrecto o incompleto en algo relevante, **detente y explícalo** antes de desviarte. Las desviaciones menores y reversibles se aplican y se documentan.
3. Avanza por los pasos del plan y valida cada uno (tipos y tests afectados) antes del siguiente.
4. Añade o actualiza tests que cubran los criterios de aceptación, según las convenciones del repositorio.
5. Revisa el diff final: sin cambios ajenos a la tarea, código muerto, logs de depuración ni TODO pendientes.
6. Ejecuta todas las validaciones del repositorio (tipos, lint, tests y build) y corrige los errores que hayas introducido.
7. Si has resuelto deuda técnica registrada, elimina su entrada en el mismo cambio.

## Definición de terminado
- Todos los criterios de aceptación se cumplen y, cuando es viable, están cubiertos por tests.
- Las validaciones pasan, o los fallos que quedan están identificados como preexistentes.
- El comportamiento existente afectado sigue funcionando como antes.

## Respuesta final
La indicada en las instrucciones del repositorio, más:
- Estado de cada criterio de aceptación: cumplido / pendiente / no verificable.
- Desviaciones respecto al plan y su motivo.
- Pasos del plan pendientes, si los hay.
