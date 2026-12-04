---
name: diagnose-bug
description: Reproduce un error, identifica su causa raíz con evidencias y propone una corrección y un test de regresión, sin modificar código de producción. Úsala cuando pidan investigar o diagnosticar un bug, sobre todo si la causa no es evidente o el error es intermitente.
argument-hint: "[ruta al TASK.md del bug]"
---

# Diagnóstico de bug

**Modo: solo diagnóstico.** No modifiques código de producción. Puedes leer, buscar, ejecutar tests y comandos de solo lectura, y crear tests o scripts temporales para reproducir el error. Si los creas, enuméralos en el diagnóstico.

## Entrada
- El `TASK.md` indicado (`docs/tasks/<ID>-<slug>/TASK.md`). Si no hay ninguno, pide al usuario el síntoma, el comportamiento esperado, los pasos para reproducir y las evidencias (error, stack trace, logs).

## Procedimiento
1. Lee el `TASK.md` completo, incluido lo que ya se ha descartado.
2. Reproduce el error con un test, un script o unos pasos concretos. Si no lo consigues, dilo, explica qué has intentado y qué información falta. No continúes con un diagnóstico especulativo sin avisar.
3. Sigue el flujo desde el punto de entrada hasta el fallo.
4. Identifica la **causa raíz**, no solo el síntoma, y apóyala en evidencias. Separa lo verificado de lo supuesto.
5. Busca otros puntos del código afectados por la misma causa. Comprueba si el error ya está registrado como deuda técnica (p. ej. `docs/TBR/`).
6. Propón una corrección. **No la apliques.**
7. Escribe el diagnóstico en `PLAN.md`, en la misma carpeta que el `TASK.md`, cambia el estado del `TASK.md` a «diagnóstico en revisión» y pide la revisión.

## Formato de PLAN.md
1. **Resumen**: 2-3 líneas.
2. **Reproducción**: comando, test o pasos, y resultado obtenido.
3. **Causa raíz**: explicación, ubicación (`archivo:línea`), evidencias y nivel de confianza (alto / medio / bajo).
4. **Impacto**: funcionalidades, datos o usuarios afectados. Indica si hay datos que reparar.
5. **Corrección propuesta**: cambios por archivo y motivo. Si aplica, compara un fix mínimo con un fix estructural.
6. **Test de regresión**: qué test debe fallar antes del fix y pasar después.
7. **Riesgos y efectos secundarios** de la corrección.
8. **Preguntas abiertas** y archivos temporales creados.
