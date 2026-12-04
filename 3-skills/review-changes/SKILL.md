---
name: review-changes
description: Revisa los cambios de una rama, PR o del árbol de trabajo frente a su TASK.md/PLAN.md y devuelve hallazgos concretos ordenados por gravedad, sin modificar archivos. Úsala antes de abrir o aprobar un PR.
argument-hint: "[rama, PR o 'cambios locales'] [carpeta de la tarea, opcional]"
---

# Revisión de cambios

**Modo: solo revisión.** No modifiques archivos.

> Para una revisión menos sesgada, ejecútala en una sesión nueva o con otro modelo distinto del que implementó el cambio.

## Entrada
- Los cambios que hay que revisar: rama frente a la principal, PR, commits o diff del árbol de trabajo.
- La carpeta de la tarea (`TASK.md` y `PLAN.md`), si existe. Sin ella, pide al usuario el objetivo y los criterios de aceptación.

## Qué comprobar
1. **Corrección**: ¿el cambio hace lo que piden la tarea y el plan? ¿Se cubren los casos límite y los errores?
2. **Alcance**: ¿hay cambios ajenos a la tarea, refactorizaciones no pedidas o archivos que sobran?
3. **Tests**: ¿cubren los criterios de aceptación? ¿Fallarían sin el cambio? ¿Se ha debilitado o desactivado algún test?
4. **Coherencia con el proyecto**: convenciones y arquitectura del repositorio, reutilización de código existente, duplicación.
5. **Riesgos**: seguridad, datos sensibles, rendimiento, accesibilidad, compatibilidad, contratos públicos y migraciones.
6. **Restos**: código de depuración, código comentado, TODO, mocks injustificados y supresiones de lint.

## Formato de salida
Hallazgos ordenados por gravedad. Para cada uno:
- Gravedad: bloqueante / importante / menor.
- Ubicación: `archivo:línea`.
- Problema y escenario concreto en el que falla.
- Corrección sugerida.

Termina con el estado de cada criterio de aceptación y un veredicto: listo para PR / requiere cambios.
Si no encuentras problemas relevantes, dilo. No rellenes la lista con sugerencias de estilo que ya controla el linter.
