<!--
Plantilla de tarea: BUG. Copiar a docs/tasks/<ID>-<slug>/TASK.md
- La calidad del diagnóstico depende de las evidencias: pega el stack trace y los
  logs completos (sin datos sensibles) en vez de resumirlos.
- Indica lo que ya has descartado para que el agente no repita trabajo.
- Borra este comentario al rellenarla.
-->

# [ID] [Título corto del error]

- Tipo: bug
- Ticket: [enlace]
- Severidad: [bloqueante / alta / media / baja]
- Estado: borrador | diagnóstico en revisión | diagnóstico aprobado | en corrección | hecho

## Descripción
- Síntoma: [qué ocurre]
- Comportamiento esperado: [qué debería ocurrir]
- Pasos para reproducir:
  1. [...]
  2. [...]
- Frecuencia: [siempre / intermitente / solo cuando...]
- Entorno: [producción / staging / local, versión, navegador, SO]
- Desde cuándo: [versión, despliegue o commit, si se conoce]

## Evidencias
- Error / stack trace:
  ```
  [...]
  ```
- Logs relevantes: [...]
- Datos de ejemplo, IDs de petición, capturas: [anonimizados]

## Contexto
- Áreas sospechosas: [rutas]
- Hipótesis y lo que ya se ha descartado: [...]
- Cambios recientes relacionados: [PR, commit]

## Restricciones de la corrección
- [p. ej. hotfix: cambio mínimo; mantener compatibilidad con datos existentes]

## Decisiones tras la revisión del diagnóstico
<!-- Se rellena al revisar PLAN.md: corrección elegida y qué hacer con otros puntos afectados. -->
- Corrección elegida: [fix mínimo / fix estructural]
- Otros puntos afectados por la misma causa: [corregir en esta tarea / tarea aparte]
