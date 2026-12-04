# Tarea rápida (prompt directo, sin TASK.md)

> **Cuándo usarla:** cambios pequeños y sin ambigüedad: 1-3 archivos, sin decisiones de diseño y con causa o solución evidente (renombrar, ajustar un texto, añadir un campo, corregir un bug trivial, escribir un test concreto).
>
> **Si dudas** de si es una tarea rápida, no lo es: crea un `TASK.md` y usa la skill de plan.
>
> Las reglas generales ya están en el contexto del repositorio. Escribe el prompt directamente en el chat, solo con lo específico:

```markdown
[Qué hay que hacer, en 1-2 frases.]

- Contexto: [#archivo(s) relevantes, por qué se hace]
- Hecho cuando: [criterio verificable]
- Restricciones: [lo que no debe cambiar]
- Valida con: `[comando]`
```

## Ejemplos

```markdown
Añade el campo opcional `telefono` al formulario de alta de clientes.

- Contexto: #file:src/features/customers/components/CreateCustomerForm.tsx. Sigue el patrón del campo `email`, incluida la validación.
- Hecho cuando: el campo se muestra, valida el formato E.164 y se envía en el payload; si está vacío, no se envía.
- Restricciones: no cambies el contrato de la API (el backend ya acepta `telefono`).
- Valida con: `npm run typecheck && npm test -- CreateCustomerForm`
```

```markdown
Corrige el cálculo del total en #file:src/features/cart/utils/calculateTotals.ts: con descuentos superiores al subtotal devuelve un número negativo.

- Hecho cuando: el total mínimo es 0. Añade un test con descuento > subtotal que falle antes del cambio.
- Restricciones: no cambies el redondeo actual.
- Valida con: `npm test -- calculateTotals`
```
