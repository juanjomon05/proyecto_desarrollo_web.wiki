# Guía de estilo de codificación

## Por qué este documento

El proyecto no tiene configurado ningún linter (no hay ESLint ni Prettier en el `package.json`). Se evaluó agregarlos, pero como el proyecto ya está bastante avanzado y varias personas del equipo no tienen mucha experiencia configurando estas herramientas, se decidió no meter esa complejidad extra a mitad de camino. En su lugar, este documento cumple ese rol: es la guía de estilo manual que todos en el equipo deben seguir al escribir código para StudEasy.

Si en algún push se encuentra código que no respeta lo que está escrito acá, se debe pedir que se corrija antes de aprobar el merge, señalando la sección específica de esta guía.

## Formato general

- Indentación de **2 espacios**, nunca tabs. Todo el proyecto (Vue, TypeScript, CSS) ya sigue esto y hay que mantenerlo.
- Sin punto y coma al final de las líneas, salvo que sea necesario para evitar ambigüedad (por ejemplo, cuando una línea empieza con `(` o `[`). Así está escrito el resto del código actual.
- Comillas simples (`'texto'`) en TypeScript y en el `<script>` de los componentes. En el `template` de los `.vue` se usan comillas dobles para los atributos HTML (`class="..."`), que es lo normal en HTML.
- Máximo aproximado de 100-110 caracteres por línea. Si una línea se pasa mucho de eso (por ejemplo, una definición de ruta con varias propiedades), se parte en varias líneas.
- Una línea en blanco entre bloques lógicos dentro de una función. No dejar dos o más líneas en blanco seguidas.
- Todo archivo termina con una línea en blanco al final (la mayoría de editores lo hacen solos).

## Nombres de archivos y carpetas

- Componentes y vistas (`.vue`): **PascalCase**. Ejemplo: `StatCard.vue`, `SubjectDetailView.vue`, `ActivityForm.vue`.
- Toda vista debe terminar en el sufijo `View` (`HomeView.vue`, `TrackingView.vue`) para diferenciarla a simple vista de un componente reutilizable.
- Archivos de TypeScript que no son componentes (services, stores, utils, models): **camelCase**. Ejemplo: `subjectService.ts`, `gradeProjection.ts`, `userStore.ts`.
- Las clases de dominio en `src/models` sí van en PascalCase porque el archivo exporta una clase (`Subject.ts`, `Activity.ts`), pero un archivo que solo exporta funciones o tipos va en camelCase (`types.ts`, `dtos.ts`).
- Carpetas siempre en minúscula y en plural cuando agrupan varias cosas del mismo tipo: `models`, `services`, `stores`, `utils`, `views`, `components`.

## Nombres de variables, funciones y clases

- Variables y funciones: **camelCase** (`userId`, `getSubjectById`, `isLoggedIn`).
- Clases: **PascalCase** (`Subject`, `Activity`, `DailyLog`).
- Constantes que representan configuración fija (claves de LocalStorage, por ejemplo) van en `UPPER_SNAKE_CASE` si están a nivel de módulo y no cambian nunca. Si es una clave de storage puntual se puede dejar en camelCase si así ya está definida en `storageKeys.ts`, pero hay que ser consistentes dentro del mismo archivo.
- Nombres descriptivos y en español o en inglés, pero sin mezclar los dos en la misma palabra (evitar cosas como `getUsuarioById`). Como la base del proyecto ya está en inglés (`getAllSubjects`, `createSubject`), lo nuevo que se agregue debe seguir en inglés para no dejar el código a medias en dos idiomas.
- Los booleanos empiezan con `is`, `has` o `requires` (`isLoggedIn`, `isAdmin`, `requiresAuth`), tal como ya se usa en `userStore.ts` y en `router/index.ts`.
- Evitar abreviaturas raras. `subject` en vez de `subj`, `activity` en vez de `act`.

## TypeScript

- El proyecto usa `strict: true` en `tsconfig.json`, así que no se debe usar `any` para "resolver rápido" un error de tipos. Si de verdad no se puede tipar algo, se dice en el PR por qué y se usa `unknown` en vez de `any`.
- Todo parámetro de función y todo valor de retorno debe estar tipado explícitamente en `services`, `stores`, `utils` y `models`. No depender solo de la inferencia de TypeScript en funciones exportadas. Ver la sección de reglas de programación para el detalle de esto.
- Preferir `interface` para las formas de datos (DTOs, modelos) y `type` para uniones o alias (`'primary' | 'accent' | 'success'`), siguiendo lo que ya hay en `models/types.ts` y en `dtos.ts`.
- Usar el alias `@/` para importar desde `src` en vez de rutas relativas largas (`../../../services/subjectService`). Ya está configurado en `vite.config.ts` y en `tsconfig.json`, así que hay que aprovecharlo.

## Componentes Vue (`<script setup>`)

- Todos los componentes se escriben con `<script setup lang="ts">`, que es el estilo que ya se usa en todo `src/components` y `src/views`. No mezclar con la Options API ni con `<script>` sin `setup`.
- Orden dentro del archivo `.vue`: primero `<script setup>`, luego `<template>`, luego `<style scoped>`. Así están todos los componentes actuales.
- `defineProps` con su interfaz de tipos en línea (como en `StatCard.vue`), y `withDefaults` cuando haya props opcionales con valor por defecto.
- El estilo de un componente siempre va con el atributo `scoped` para que no se filtre a otros componentes.
- Las clases CSS siguen la convención tipo BEM que ya se usa en el proyecto: bloque, `bloque__elemento`, `bloque--modificador`. Ejemplo real en `StatCard.vue`: `.stat-card`, `.stat-card__icon`, `.stat-card--primary`.
- Los colores, radios y espaciados que ya existen como variable CSS (`var(--color-primary-light)`, `var(--radius-sm)`) se deben reutilizar en vez de escribir el valor a mano, para no terminar con veinte tonos de azul distintos regados por el proyecto.

## Comentarios

- El código debe explicarse solo con buenos nombres. Un comentario solo se justifica cuando hay una decisión que no es obvia con solo leer el código (por ejemplo, el comentario en `subjectService.ts` que aclara que las vistas nunca deben llamar directamente a `storage.ts`).
- No dejar comentarios que describan lo obvio (`// crea el subject`) ni comentarios de código muerto. Si una función ya no se usa, se borra, no se comenta.
- Nada de comentarios estilo bitácora personal (`// arreglado esto el martes`, `// TODO revisar después`, dejado ahí indefinidamente). Si algo queda pendiente de verdad, se abre un issue.

## Imports

- Orden de imports en cada archivo: primero librerías externas (`vue`, `vue-router`, `pinia`), después imports internos con `@/` (modelos, servicios, stores, vistas), y de último los imports de tipos si se separan con `import type`.
- No dejar imports sin usar. Antes de hacer commit, revisar que no quede nada importado "por si acaso".

## Consistencia por encima de preferencia personal

Si alguien no está de acuerdo con alguna de estas reglas, se discute en equipo y se actualiza este documento, pero mientras la regla esté escrita acá, se sigue tal cual, aunque el estilo personal de cada quien sea distinto. La idea es que cualquiera pueda abrir cualquier archivo del proyecto y sienta que lo escribió la misma persona.

Para las reglas específicas de arquitectura (qué va en cada carpeta, cómo se conectan rutas, vistas, servicios y componentes), ver [reglas-programacion.md](./reglas-programacion.md).
