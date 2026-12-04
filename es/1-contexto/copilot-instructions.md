# Instrucciones del proyecto: React + TypeScript

## 0. Stack y comandos

- Versiones: React [19.x], TypeScript [5.x], Vite [x], TanStack Query [5.x], Vitest [x]
- Comprobación de tipos: `[npm run typecheck]`
- Lint (con autocorrección): `[npm run lint]` / `[npm run lint -- --fix]`
- Tests (todos / un archivo): `[npm test]` / `[npm test -- path/to/File.test.tsx]`
- Build: `[npm run build]`
- Ejecútalos antes de dar un cambio por terminado. Informa de los resultados reales, nunca de resultados supuestos.

## 1. Arquitectura modular (Screaming Architecture)

- Organiza el código por **features de dominio** (Screaming Architecture). La estructura de carpetas debe expresar capacidades de negocio, no roles técnicos. Nada de carpetas técnicas en la raíz como `/components`, `/services` o `/helpers`.
- **Infraestructura compartida pragmática:** lo técnico y transversal (cliente HTTP, configuración de librerías de terceros, hooks globales, sistema de diseño) vive en `src/shared/`. No crees capas de abstracción ni providers de inyección de dependencias alrededor de herramientas frontend estándar (Axios, TanStack Query).

### Estructura de directorios

```plaintext
src/
  app/               # Puntos de entrada, router global y providers de nivel superior
  features/          # Módulos de dominio (capacidades de negocio)
    <feature-name>/
      api/           # Llamadas a la API, queries y mutations de esta feature
      components/    # Componentes de UI ligados al dominio de esta feature
      hooks/         # Hooks de lógica de negocio y estado de esta feature
      routes/        # Puntos de entrada de pantallas/páginas de esta feature
      types/         # DTOs y tipos de dominio propios de la feature
      utils/         # Helpers específicos del dominio
      index.ts       # Barrel file: la única API pública de la feature
  shared/            # Reutilizables transversales, sin dominio
    api/             # Cliente HTTP base, interceptores, fetchers
    lib/             # SDKs de terceros configurados (p. ej. QueryClient)
    ui/              # Componentes puros del sistema de diseño (Button, Modal, Input)
    hooks/           # Hooks reutilizables de bajo nivel
    utils/           # Utilidades puras, independientes del framework
    types/           # Tipos primitivos compartidos y DTOs globales
```

### Reglas de arquitectura y aislamiento

- **Encapsulación de features:** una feature NO DEBE importar elementos internos de otra (p. ej. `@/features/billing/components/Foo`). Consume otras features solo a través de su `index.ts`. Lo fuerza eslint (`eslint-plugin-boundaries` / `import/no-restricted-paths`).
- **Flujo de dependencias:** los imports solo van hacia abajo: `app` → `features` → `shared`.
  - `shared/` NUNCA DEBE importar de `features/` ni de `app/`.
  - `features/` puede importar de `shared/` y de otras features a través de su `index.ts`.
- **Solo imports absolutos:** importa siempre con el alias `@/` (`@/shared/ui/Button/Button`, `@/features/billing`), también para archivos de la misma carpeta, re-exports (`export … from`), `import()` y rutas de `vi.mock()`. Los JSON de traducción de `public/locales` usan el alias `@locales/` (`@locales/en/common.json`). Nunca uses `./` ni `../`. Lo fuerzan `no-relative-import-paths` y `no-restricted-syntax` en `eslint.config.js`; `eslint --fix` reescribe los imports simples. No añadas supresiones para estas reglas.

## 2. Nomenclatura

- Carpetas: `kebab-case` (`features/user-profile/components`).
- `PascalCase.tsx`: solo para componentes React (`UserProfileCard.tsx`).
- `camelCase.ts`: hooks, utilidades, archivos de API y tipos (`useUserSession.ts`, `formatCurrency.ts`).
- Excepción: un hook que devuelve JSX usa `camelCase.tsx`. La extensión sigue al contenido.
- Usa exports con nombre para componentes, hooks y utilidades. Nada de exports por defecto.

## 3. Estilo de código

- Sin punto y coma al final de las sentencias, salvo cuando la sintaxis lo exija.
- Nunca `import React from 'react'` (transformación JSX moderna). Importa lo que uses: `import { useState } from 'react'`, `import type { ReactNode } from 'react'`.
- Prefiere métodos modernos (`flatMap`, `find`, `Object.hasOwn`, `replaceAll`) y `for...of` o cadenas de métodos de array frente a `for...in` y `forEach` (`eslint-plugin-unicorn`).
- Usa retornos tempranos y cláusulas de guarda en vez de `if` anidados.

## 4. TypeScript

- Nunca uses `any`. Evita las aserciones de tipo (`as`): estrecha los tipos con type guards, `satisfies` o validación con esquemas en las fronteras. `as const` está permitido.
- `interface` para formas de objetos (props, DTOs, modelos de dominio); construye contratos grandes extendiendo interfaces pequeñas. `type` para lo que una interfaz no puede expresar: uniones, uniones discriminadas, tuplas, alias de primitivos, tipos mapeados y condicionales.
- Nada de `namespace` de TypeScript (`@typescript-eslint/no-namespace`). Coloca las interfaces relacionadas como interfaces normales con sufijo en el mismo archivo.
- Nunca uses `React.FC` / `React.FunctionComponent`. Declara una interfaz de props y marca el objeto de props completo como `Readonly<…>` en la firma (no cada campo):

```tsx
interface UserProfileIdentifier {
  userId: string
}

interface UserProfileCardProps extends UserProfileIdentifier {
  onProfileUpdate: () => void
}

export function UserProfileCard({
  userId,
  onProfileUpdate
}: Readonly<UserProfileCardProps>) {
  // Implementation
}
```

## 5. React

- Mantén los componentes presentacionales. Lleva la orquestación del estado y los efectos secundarios a hooks propios (`use*.ts`).
- Nunca mutes el estado. Usa actualizaciones funcionales puras.
- Prefiere la composición y las props explícitas frente a un React Context prematuro.
- **Estado remoto:** usa TanStack Query, no fetch ad hoc con `useEffect` + `useState`. Los hooks de queries y mutations viven en la carpeta `api/` de cada feature.
- No uses `useEffect` para estado derivado ni para reaccionar a eventos del usuario. Calcula durante el render o gestiónalo en el manejador del evento.
- [React 19+] Pasa `ref` como una prop normal; no uses `forwardRef`.
- [Si React Compiler está activado] No añadas `useMemo`/`useCallback`/`memo` por defecto; solo con un motivo medido.
- **Accesibilidad:** primero HTML semántico, ARIA solo cuando haga falta (`eslint-plugin-jsx-a11y`).
- **Límites de tamaño y complejidad (errores de ESLint):** por función, como máximo 50 líneas (100 en componentes `.tsx`; sin contar líneas en blanco ni comentarios), 20 sentencias, 4 parámetros, complejidad ciclomática 10, complejidad cognitiva 15, profundidad de bloques 3 y anidación de callbacks 3. Divide en funciones, hooks o componentes más pequeños. Los archivos de test están exentos.
- **Code smells (`sonarjs/recommended`, errores):** sin ternarios anidados, props siempre `Readonly<…>`, sin APIs obsoletas, sin `===` entre decimales, sin template literals anidados, sin comentarios `TODO`/`FIXME` nuevos.
- **Cero supresiones:** el proyecto no tiene infracciones ni supresiones. Nunca añadas `eslint-disable` y nunca ejecutes `--suppress-all` / `--suppress-rule`. Corrige el código.

## 6. Testing

- Vitest (`vitest`, `vi`) para el runner, los mocks y las aserciones.
- **Componentes con estado, efectos o interacción, y hooks propios:** tests de integración con `@testing-library/react` y `@testing-library/user-event` (`renderHook` para hooks). Prueba el comportamiento del usuario y los flujos completos (cambios de estado, API simulada con MSW o espías de `vi`, interacciones con el DOM), no los detalles de implementación.
- Busca elementos por rol accesible, etiqueta o texto (`getByRole`, `getByLabelText`) antes que con `getByTestId`.
- **Componentes puramente presentacionales:** basta con un test de render ligero que compruebe el contenido clave. Evita snapshots grandes.
- **Utilidades y helpers:** tests unitarios puros que cubran casos límite, valores vacíos, entradas inválidas y valores frontera.
- Las relajaciones propias de los tests (p. ej. mocks tipados con `as`) solo se permiten en archivos `*.test.ts(x)`.

## 7. Deuda técnica

- La deuda conocida vive en `docs/TBR/` (`urgent.md`, `warnings.md`, `improvements.md`, `roadmap.md`). Antes de tocar una zona, lee sus entradas. Cuando resuelvas una, bórrala en el mismo cambio.
- Clasificación, plantilla de entrada, prioridades y reglas para agentes: `docs/technical-debt.md`. No crees archivos nuevos de pendientes.
