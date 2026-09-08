# Reglas de programación del proyecto

Este documento define las reglas que consideramos esenciales para programar dentro de StudEasy. No son sugerencias, son reglas: si un push no las cumple, se rechaza en la revisión y se remite a este documento en vez de discutirlo caso por caso en cada PR.

Están organizadas por capa, siguiendo la misma estructura de carpetas que ya tiene `src`: rutas, vistas, componentes, servicios, modelos, store y variables de entorno.

## 1. Reglas generales

1.1. Todo método o función exportado debe declarar explícitamente el tipo de sus parámetros y el tipo de su valor de retorno. No se vale dejar que TypeScript lo infiera solo en funciones públicas de `services`, `stores`, `utils` o `models`.

Correcto:
```ts
export function getSubjectById(id: string): Subject | null {
  return Subject.getById(id)
}
```

Incorrecto (sin tipo de retorno explícito):
```ts
export function getSubjectById(id) {
  return Subject.getById(id)
}
```

1.2. Nada de `any`. Si un valor realmente no se puede tipar todavía, se usa `unknown` y se valida antes de usarlo.

1.3. Toda función o componente nuevo debe ir en la carpeta que le corresponde según lo que hace (ver secciones siguientes). No se crean archivos "sueltos" directamente en `src` ni lógica de negocio metida dentro de un componente porque "es más rápido".

## 2. Reglas para rutas (`src/router`)

2.1. Toda ruta declarada en `router/index.ts` debe estar asociada a una vista de `src/views`, nunca a un componente de `src/components` ni a lógica en línea. Una ruta sin vista propia no se agrega.

2.2. El `name` de cada ruta va en kebab-case y debe describir qué se muestra (`subject-detail`, `admin-subject-edit`), tal como ya está definido. Nunca se navega por `path` a mano en el código, siempre por `name`, para que si el path cambia no se rompan los links.

2.3. Toda ruta que requiera sesión iniciada debe declarar `meta: { requiresAuth: true }`, y toda ruta exclusiva de administrador debe declarar además `requiresAdmin: true`. La verificación de estos meta se hace únicamente en el guard global (`router.beforeEach`), nunca repitiendo la validación de sesión dentro de cada vista.

2.4. Las rutas que son variaciones de un mismo flujo (crear/editar) reutilizan la misma vista, como ya pasa con `ActivityFormView` en `/activities/new` y `/activities/:id/edit`. No se duplica una vista casi idéntica solo para diferenciar creación de edición.

## 3. Reglas para vistas (`src/views`)

3.1. Toda vista debe definirse como un Single File Component (`.vue`) con `<script setup lang="ts">`. No se crean vistas en archivos `.ts` puros ni usando `render functions`.

3.2. El nombre del archivo de toda vista debe terminar en `View` (`SubjectsView.vue`, `AdminDashboardView.vue`).

3.3. Una vista puede llamar a `services` y a `stores`, pero **nunca** puede acceder directamente a `LocalStorage` ni importar `storage.ts`. Todo acceso a datos pasa por la capa de servicios.

3.4. Una vista no debe contener reglas de negocio (cálculos, validaciones complejas, proyección de notas, etc.). Esas reglas van en `services` o en `utils`; la vista solo las invoca y decide qué mostrar con el resultado.

3.5. Toda vista que muestre datos que dependen del usuario logueado debe leer ese usuario desde el store (`useUserStore`), nunca duplicando esa información en una variable local de la vista.

## 4. Reglas para componentes (`src/components`)

4.1. Un archivo va en `src/components` si se usa (o razonablemente se podría usar) en más de una vista. Si algo es exclusivo de una sola vista y no tiene sentido reutilizarlo, puede quedarse dentro de esa vista en vez de forzarlo a ser un componente aparte.

4.2. Todo componente reutilizable debe definir sus props con `defineProps` tipado (interfaz en línea o importada), y usar `withDefaults` cuando haya valores por defecto. No se aceptan props sin tipo.

4.3. Un componente de `src/components` no debe importar servicios ni acceder a stores para traer sus propios datos: recibe todo lo que necesita por props y comunica hacia afuera con `emits`. Esto es lo que permite reutilizarlo en distintas vistas sin que arrastre lógica de una sola pantalla.

4.4. Todo componente debe tener su `<style>` con el atributo `scoped`. No se escriben estilos globales nuevos fuera de `src/assets/main.css`.

## 5. Reglas para servicios (`src/services`)

5.1. Toda operación de lectura o escritura sobre los datos (Subject, Activity, DailyLog, User) debe pasar por un service. Ninguna vista, componente ni store llama directamente a `storage.ts` ni a `localStorage.getItem/setItem`.

5.2. Cada entidad del dominio tiene su propio archivo de service (`subjectService.ts`, `activityService.ts`, `userService.ts`, `dailyLogService.ts`). No se mezclan operaciones de entidades distintas en un mismo service salvo que sea un service explícitamente de cruce, como `performanceService.ts`.

5.3. Los services no conocen a Vue: no reciben `ref`, no devuelven nada reactivo, no importan componentes ni el router. Son funciones puras de entrada/salida que trabajan con los modelos y DTOs. Esto es lo que permite probarlos sin necesidad de montar la aplicación.

5.4. Toda función de un service que crea o actualiza una entidad recibe un DTO definido en `dtos.ts` (`CreateSubjectDTO`, `UpdateSubjectDTO`), no un objeto genérico ni parámetros sueltos sin tipo.

## 6. Reglas para modelos (`src/models`)

6.1. Cada entidad del dominio (`User`, `Subject`, `Activity`, `DailyLog`) es una clase en su propio archivo, en PascalCase, con los métodos estáticos de acceso a datos (`getAll`, `getById`, `create`, `update`, `delete`).

6.2. Las interfaces y tipos compartidos que no son una entidad con comportamiento propio (formas de datos simples, uniones de valores) van en `types.ts`, no repartidos en cada modelo.

6.3. La generación de datos de prueba vive únicamente en `seedData.ts` y se ejecuta desde `init.ts`. No se agregan datos ficticios manualmente en un modelo o en un componente para "probar algo rápido".

## 7. Reglas para el store (`src/stores`)

7.1. El store con Pinia se usa solo para estado que necesitan varias vistas o componentes a la vez (la sesión del usuario actual). No se mete en el store información que solo usa una vista puntual; eso se queda como estado local del componente con `ref`/`reactive`.

7.2. El store no accede directamente a `LocalStorage`; para persistir o recuperar el usuario usa `userService`.

7.3. Los getters que exponen booleanos derivados del usuario (`isLoggedIn`, `isAdmin`) se calculan en el store una sola vez y se reutilizan desde ahí (por ejemplo en el guard del router), en vez de que cada componente repita su propia lógica para saber si hay sesión o si el usuario es administrador.

## 8. Variables de entorno

8.1. Actualmente StudEasy no tiene backend ni llaves de servicios externos, por lo que no hay un archivo `.env` en el proyecto. Esta regla queda definida para el momento en que se necesite (por ejemplo, si se conecta una API real o una llave de un servicio de gráficas).

8.2. Cuando se agregue cualquier valor de configuración sensible o dependiente del entorno (URLs de API, llaves, tokens), ese valor se define en un archivo `.env` en la raíz del proyecto y se lee con `import.meta.env`, siguiendo el mecanismo propio de Vite. Nunca se escribe una llave o URL sensible directamente en un archivo `.ts` o `.vue`.

8.3. El archivo `.env` con valores reales no se sube al repositorio. Se agrega a `.gitignore` en el momento en que se cree, y en su lugar se sube un `.env.example` con los nombres de las variables sin los valores reales, para que cualquiera que clone el proyecto sepa qué necesita configurar.

## 9. Sobre el cumplimiento de estas reglas

Estas reglas, junto con la [guía de estilo de codificación](./guia-estilo-codigo.md), son la referencia oficial para revisar código dentro del equipo. Si en un push se encuentra algo que no las cumple, la corrección no se explica desde cero en el comentario del PR: se remite a la sección correspondiente de estos dos documentos y se pide ajustar el código para que quede acorde.

Si el equipo decide que alguna regla ya no tiene sentido o hace falta una nueva, se actualiza este archivo en el mismo PR donde se discuta el cambio, no se deja como acuerdo verbal.
