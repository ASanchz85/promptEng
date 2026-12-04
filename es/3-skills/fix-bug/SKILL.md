---
name: fix-bug
description: Corrige un bug a partir de su diagnóstico aprobado (PLAN.md) o de su TASK.md si la causa es evidente, empezando por un test de regresión que falle. Úsala cuando pidan corregir o arreglar un error.
argument-hint: "[ruta al TASK.md o a la carpeta de la tarea]"
---

# Corrección de bug

## Entrada
- La carpeta de la tarea (`docs/tasks/<ID>-<slug>/`) con `TASK.md` y, normalmente, el diagnóstico en `PLAN.md`.
- La sección «Decisiones tras la revisión del diagnóstico» del `TASK.md` prevalece sobre el diagnóstico.
- Si no hay diagnóstico, corrige solo si la causa es evidente y acotada. Si no, recomienda usar antes la skill `diagnose-bug`.

## Procedimiento
1. Lee el `TASK.md` y el `PLAN.md` completos. Cambia el estado del `TASK.md` a «en corrección».
2. **Escribe primero un test que reproduzca el error** y confirma que falla por el motivo esperado. Si no es posible automatizarlo, explica por qué y describe la verificación manual.
   - Si no consigues un test que falle, la causa raíz probablemente no es la correcta: detente e informa en vez de corregir a ciegas.
3. Corrige la **causa raíz** con el cambio mínimo suficiente. No ocultes el síntoma con try/catch silenciosos, comprobaciones de null sin justificar, reintentos o timeouts.
4. Confirma que el test de regresión pasa.
5. Trata los otros puntos afectados por la misma causa según lo decidido en el `TASK.md`: corregirlos en esta tarea o solo enumerarlos.
6. No aproveches para refactorizar ni para corregir otros errores. Si los encuentras, enuméralos en la respuesta.
7. Ejecuta todas las validaciones del repositorio (tipos, lint, tests y build).
8. Si el error estaba registrado como deuda técnica, elimina su entrada en el mismo cambio.

## Definición de terminado
- El test de regresión falla sin el fix y pasa con él.
- El comportamiento esperado se cumple y no hay regresiones en los tests existentes.
- Las validaciones pasan, o los fallos que quedan están identificados como preexistentes.

## Respuesta final
La indicada en las instrucciones del repositorio, más:
- Causa raíz, en 1-2 frases.
- Test de regresión: ruta, nombre y resultado antes y después del fix.
- Otros puntos afectados por la misma causa: corregidos o pendientes.
- Datos ya corrompidos o estados inconsistentes que requieran una acción manual.
