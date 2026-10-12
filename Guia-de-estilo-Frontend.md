# Guía de estilo de programación (Frontend)

El Front-end (Vue 3 + TypeScript) usa tres herramientas para que el estilo no dependa de cada integrante:

- **Prettier**: le da el mismo formato a todos los archivos.
- **ESLint**: revisa la calidad del código Vue y TypeScript.
- **vue-tsc**: revisa los tipos en los `.ts` y `.vue`.

Todas están en `frontend/package.json`, así que basta con `npm install` dentro de `frontend/`. Lo que va en cada carpeta está en las [Reglas de programación Frontend](./Reglas-de-programacion-Frontend).

***

## 1. Herramientas

### Prettier

Configuración en `frontend/.prettierrc.json`:

```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100
}
```

- Sin punto y coma al final de las líneas.
- Comillas simples en TypeScript y en el `<script>` de los componentes. En el `<template>` los atributos usan comillas dobles, como en HTML.
- Máximo 100 caracteres por línea. Si una línea se pasa, se parte en varias.

```bash
npm run format
```

### ESLint

Configuración en `frontend/eslint.config.ts`:
- Reglas esenciales de Vue (`eslint-plugin-vue`, `flat/essential`).
- Reglas recomendadas de TypeScript para Vue (`@vue/eslint-config-typescript`).
- `eslint-config-prettier`, para que ESLint no choque con el formato de Prettier.

Ignora `dist/` y `coverage/`. Entre otras cosas marca variables e imports sin usar, el uso de `any` y los componentes con nombre de una sola palabra (por eso el modal se llama `BaseModal` y no `Modal`).

```bash
npm run lint
```

### Revisión de tipos y pruebas

```bash
npx vue-tsc --noEmit   # revisa los tipos de todo el proyecto
npm run test           # pruebas unitarias de los services con Vitest
```

***

## 2. Orden obligatorio antes de cada commit

Dentro de `frontend/`:

1. `npm run format`
2. `npm run lint`
3. `npx vue-tsc --noEmit`
4. `npm run test`
5. Commit pequeño, con un mensaje en español que diga qué cambia.

El workflow `.github/workflows/ci.yml` tiene un job **Frontend** que corre el lint, la revisión de tipos y las pruebas en cada push y pull request a `master`.

***

## 3. Nombres de archivos y carpetas

| Qué | Formato | Ejemplo |
| -- | -- | -- |
| Componentes (`.vue`) | PascalCase, al menos dos palabras | `StatCard.vue`, `ActivityForm.vue`, `BaseModal.vue` |
| Vistas (`.vue`) | PascalCase terminado en `View` | `HomeView.vue`, `SubjectDetailView.vue` |
| Services, stores, utils | PascalCase con el tipo como sufijo | `SubjectService.ts`, `AuthStore.ts`, `DateUtils.ts` |
| Interfaces | PascalCase terminado en `Interface` | `SubjectInterface.ts` |
| DTOs | PascalCase terminado en `DTO` | `CreateSubjectDTO.ts` |
| Carpetas | minúscula y en plural | `services`, `stores`, `views`, `components` |

## 4. Nombres en el código

- Variables y funciones en **camelCase** (`userId`, `getSubjectById`); clases en **PascalCase** (`SubjectService`).
- Los booleanos empiezan con `is`, `has` o `requires` (`isLoggedIn`, `isAdmin`, `requiresAuth`).
- El código va en inglés, sin mezclar idiomas en un mismo nombre (nada de `getUsuarioById`). Los textos que ve el usuario van en español.
- Sin abreviaturas raras: `subject`, no `subj`.

## 5. TypeScript

- El proyecto usa `strict: true`. No se usa `any`; si de verdad no se puede tipar algo, se usa `unknown` y se valida antes de usarlo.
- Todo método de services, utils y stores declara el tipo de sus parámetros y de su retorno (`static async getSubjectsByUser(userId: number): Promise<SubjectInterface[]>`).
- `interface` para las formas de datos del dominio y `type` para uniones y tipos derivados (`type ActivityStatus = 'pendiente' | 'en progreso' | 'completada'`).
- Se importa desde `src` con el alias `@/` (`@/services/SubjectService`), no con rutas relativas largas.

## 6. Componentes Vue

- Todos los `.vue` usan `<script setup lang="ts">`. No se mezcla con la Options API.
- Orden del archivo: `<script setup>`, luego `<template>`, luego `<style scoped>`.
- `defineProps` y `defineEmits` siempre tipados, y `withDefaults` cuando hay valores por defecto.
- Si el componente tiene estilos, el bloque `<style>` va con `scoped`.
- Las clases CSS siguen BEM: `bloque`, `bloque__elemento`, `bloque--modificador` (`.stat-card`, `.stat-card__icon`, `.stat-card--primary`).
- Los colores, radios y espacios se toman de las variables CSS de `assets/main.css` (`var(--color-primary-light)`, `var(--radius-sm)`) en vez de escribir el valor a mano.

## 7. Organización interna de cada archivo

Cada archivo separa sus partes con comentarios. Solo se ponen las secciones que existen, en este orden:

```ts
// external imports
import { ref, onMounted } from 'vue'

// internal imports
import { SubjectService } from '@/services/SubjectService'

// props
// emits
// variables
// reactive variables
// computed variables
// lifecycle
// functions
// handlers
```

En las interfaces se usan `// types` y `// main interface`.

## 8. Comentarios

- El código se explica con buenos nombres. Un comentario solo se justifica para una decisión que no es obvia (por ejemplo, por qué `handleLogout` navega a `/login` antes de cerrar la sesión).
- No se deja código comentado ni comentarios tipo bitácora (`// arreglado el martes`). Lo que ya no se usa se borra.

## 9. Consistencia por encima de la preferencia personal

Si alguien no está de acuerdo con una regla, se discute en equipo y se actualiza esta página. Mientras esté escrita, se sigue tal cual. La idea es que cualquier archivo del proyecto parezca escrito por la misma persona.
