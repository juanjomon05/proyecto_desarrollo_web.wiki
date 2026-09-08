# Guía de Estilo de Codificación - StudEasy

## Contexto

Este proyecto no tiene configurado un linter (ESLint, Prettier o similar) en el `package.json`. Por esa razón, en lugar de documentar el uso de una herramienta externa, se define a continuación una guía de estilo manual que todos los integrantes del equipo deben seguir al escribir código dentro de este repositorio. El objetivo es que, sin importar quién escriba el código, el proyecto se vea como si lo hubiera escrito una sola persona.

Esta guía aplica a todo el código TypeScript y Vue del proyecto (`src/models`, `src/services`, `src/stores`, `src/utils`, `src/components`, `src/views`, `src/router`).

## 1. Nomenclatura

- **Archivos de componentes y vistas (`.vue`)**: PascalCase. Ejemplo: `SubjectCard.vue`, `ActivityFormView.vue`.
- **Archivos que no son componentes** (services, stores, utils, models): camelCase. Ejemplo: `subjectService.ts`, `activityStore.ts`, `gradeProjection.ts`.
- **Clases** (en `src/models`): PascalCase y en singular. Ejemplo: `User`, `Subject`, `Activity`, `DailyLog`.
- **Interfaces y tipos** (en `types.ts`): PascalCase, sin prefijo `I`. Ejemplo: `SubjectFilter`, no `ISubjectFilter`.
- **Variables y funciones**: camelCase. Ejemplo: `calcularPromedio`, `activeUser`.
- **Constantes globales o de configuración**: mayúsculas separadas por guion bajo. Ejemplo: `LOCAL_STORAGE_KEY`, `MAX_ACTIVITIES_PER_SUBJECT`.
- **Nombres de stores de Pinia**: siempre con el prefijo `use` y el sufijo `Store`. Ejemplo: `useSessionStore`, `useSubjectStore`.
- Los nombres deben describir qué hace o qué contiene la variable o función. No se aceptan nombres como `data`, `temp`, `aux`, `x`, salvo en índices de ciclos cortos (`i`, `j`).

## 2. Idioma

- El código (nombres de variables, funciones, clases, componentes, rutas) se escribe en **inglés**, siguiendo la convención más común en el ecosistema de JavaScript/TypeScript.
- Los comentarios, mensajes que ve el usuario final (textos en los templates, mensajes de validación, mensajes de error mostrados en pantalla) y la documentación del proyecto (README, wiki) se escriben en **español**, porque el proyecto está dirigido a estudiantes hispanohablantes.
- No se mezcla inglés y español dentro de un mismo nombre de variable o función.

## 3. Formato del código

- Indentación de **2 espacios**. No se usan tabulaciones.
- Punto y coma al final de cada instrucción.
- Comillas simples (`'texto'`) para strings en TypeScript. En el template de los componentes se usan comillas dobles para los atributos HTML, siguiendo la convención estándar de Vue.
- Longitud máxima recomendada por línea: 100 caracteres. Si una línea se pasa de ese límite, se debe partir (por ejemplo, en los parámetros de una función o en una expresión condicional larga).
- Llaves de apertura en la misma línea de la declaración (estilo "one true brace style"):

```ts
function calcularPromedio(notas: number[]): number {
  return notas.reduce((acumulado, nota) => acumulado + nota, 0) / notas.length;
}
```

- Una línea en blanco entre bloques lógicos distintos dentro de una función o de un archivo. No se dejan más de una línea en blanco seguida.
- Los archivos `.vue` siguen siempre el orden `<template>`, luego `<script setup lang="ts">`, luego `<style>` (si el componente necesita estilos propios).

## 4. TypeScript

- Está prohibido usar el tipo `any`. Si el tipo de un dato realmente no se puede determinar en un momento dado, se usa `unknown` y se valida antes de operar sobre el valor.
- Todo dato que venga de una fuente externa a la aplicación (en este caso, LocalStorage) debe validarse o convertirse a través de los métodos de los services antes de tratarse como una instancia de un modelo del dominio.
- Se prefieren los tipos explícitos sobre la inferencia cuando se trata de parámetros de funciones, valores de retorno y props de componentes. La inferencia de TypeScript se acepta únicamente para variables locales cuyo tipo es evidente por el valor asignado (por ejemplo, `const total = 0`).

## 5. Composition API y estilo de componentes

- Todos los componentes y vistas se escriben con `<script setup lang="ts">`. No se usa la Options API en ningún archivo nuevo.
- El estado reactivo se declara con `ref` para valores primitivos y `reactive` para objetos que agrupan varios campos relacionados (por ejemplo, el estado de un formulario).
- Los valores derivados de otro estado se calculan con `computed`, nunca se recalculan manualmente dentro del template ni se duplican en una variable aparte que haya que sincronizar a mano.
- Las props se tipan siempre con `defineProps<T>()` usando una interfaz, y los eventos con `defineEmits<T>()`. No se usa la sintaxis de props sin tipar.

## 6. Comentarios

- El código debe ser lo más autoexplicativo posible a través de buenos nombres. Los comentarios se reservan para explicar el *por qué* de una decisión que no es obvia (por ejemplo, una regla de negocio particular de la proyección de notas), no para repetir en palabras lo que el código ya dice.
- No se dejan comentarios de código muerto (código comentado en lugar de eliminado). Si un bloque ya no se usa, se borra; para eso está el control de versiones.
- Toda función que implemente una regla de negocio no trivial (por ejemplo, el cálculo de la proyección de nota o la clasificación de una actividad como atrasada) debe llevar un comentario corto encima explicando la regla.

## 7. Manejo de errores

- Los services son responsables de capturar los errores relacionados con el acceso a LocalStorage (por ejemplo, que una clave no exista o que el JSON esté corrupto) y de transformarlos en errores o respuestas entendibles para las vistas.
- Las vistas y componentes nunca deben mostrar al usuario un error técnico crudo (mensajes de excepción, stack traces). Siempre se traduce a un mensaje entendible en español.

## 8. Organización de imports

- Orden de los imports en cada archivo:
  1. Librerías externas (`vue`, `vue-router`, `pinia`, `chart.js`, `apexcharts`).
  2. Módulos internos del proyecto, usando rutas relativas (models, services, stores, utils, components).
  3. Estilos, si aplica.
- No se dejan imports sin usar. Antes de hacer commit, cada integrante debe revisar que no queden imports muertos en los archivos que modificó.

## 9. Commits y ramas

- Los mensajes de commit se escriben en español, en modo imperativo y describiendo el cambio de forma concreta. Ejemplo: `Agregar validación de fecha de entrega en formulario de actividades`, no `cambios` ni `fix`.
- Cada rama de trabajo se nombra con el patrón `tipo/descripcion-corta`, por ejemplo `feature/tracking-sueno-notas`, `fix/proyeccion-nota-materia`.
- No se hace commit directo a `master`. Todo cambio pasa por una rama y un pull request.

## Nota final

Si un compañero envía un push que no siga las reglas definidas en esta página o en la página de Reglas de Programación, se le debe remitir a esta documentación antes de aprobar el pull request.
