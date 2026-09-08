# Reglas de Programación - StudEasy

## Contexto

Este proyecto es una SPA construida en Vue 3 con TypeScript, Vue Router y Pinia, usando LocalStorage como fuente de datos (no hay backend). Para que el proyecto sea mantenible entre varios integrantes del equipo, se definen a continuación las reglas esenciales de programación, organizadas por capa del proyecto (`src/router`, `src/services`, `src/stores`, `src/views`, `src/components`, `src/models`, `src/utils`).

## 1. Reglas para rutas (`src/router`)

1. Toda ruta declarada en el router debe estar asociada a una vista dentro de `src/views`. No se permite asociar una ruta directamente a un componente de `src/components`.
2. El nombre (`name`) de cada ruta debe ser único y escribirse en camelCase, describiendo la vista a la que apunta (ejemplo: `subjectDetail`, `activityEdit`).
3. Toda ruta que dependa de un identificador dinámico (como `/subjects/:id`) debe declarar el tipo esperado del parámetro y la vista correspondiente debe validar que el identificador exista antes de renderizar contenido, redirigiendo a una vista de error o a la lista si no existe.
4. Toda ruta que solo deba ser accesible para el rol administrador debe protegerse con un guard de navegación (`beforeEnter` o guard global) que valide el rol contra `useSessionStore`. Ninguna vista de administración puede confiar únicamente en ocultar el enlace en el menú.
5. Las rutas de autenticación (`/login`, `/register`) deben ser inaccesibles para un usuario que ya tiene sesión iniciada; el guard debe redirigir a `/` en ese caso.
6. No se definen rutas "sueltas" para probar funcionalidad. Toda ruta que quede en el router al momento de un pull request debe estar terminada y enlazada desde algún punto de la navegación.

## 2. Reglas para servicios (`src/services`)

1. Las vistas y componentes nunca acceden directamente a `localStorage`. Todo acceso a LocalStorage pasa obligatoriamente por un service.
2. Cada entidad del dominio (`User`, `Subject`, `Activity`, `DailyLog`) tiene su propio service. No se mezclan operaciones de distintas entidades dentro de un mismo service salvo que exista una relación explícita entre ellas (por ejemplo, un service de reportes que combine actividades y registros diarios).
3. Todo método de un service debe declarar explícitamente el tipo de sus parámetros y el tipo de su valor de retorno. No se aceptan retornos de tipo `any`.
4. Los services son responsables de la lógica de negocio (validaciones, cálculos, filtros) que no dependa directamente de la interfaz. Las vistas solo orquestan llamadas a los services y presentan el resultado.
5. Toda operación de escritura en LocalStorage (crear, actualizar, eliminar) debe devolver una confirmación o el objeto actualizado, de forma que quien llama al service pueda saber si la operación fue exitosa.
6. Los services no importan componentes de Vue ni acceden al router. Un service no debe saber nada sobre la interfaz.

## 3. Reglas para stores (`src/stores`)

1. Pinia se usa únicamente para estado que debe compartirse entre varias vistas o componentes (por ejemplo, la sesión del usuario). El estado que solo le interesa a una vista se mantiene local a esa vista con `ref` o `reactive`.
2. Todo store debe seguir la convención de nombre `useNombreStore` y debe declarar tipos explícitos para su estado, sus getters y sus acciones.
3. Los stores no acceden directamente a LocalStorage; delegan esa responsabilidad en los services correspondientes.
4. Las acciones de un store que impliquen una operación asíncrona o que pueda fallar deben manejar el error dentro de la acción y exponer un estado (por ejemplo, un booleano o un mensaje de error) que la vista pueda consultar, en lugar de dejar que la excepción se propague hasta el componente.

## 4. Reglas para vistas (`src/views`)

1. Toda vista debe definirse como un Single File Component (SFC), con la estructura `<template>`, `<script setup lang="ts">` y, si aplica, `<style>`.
2. Debe existir una relación de uno a uno entre vistas y rutas: cada archivo de `src/views` corresponde exactamente a una ruta del router.
3. Las vistas no contienen lógica de acceso a datos propia. Toda consulta o modificación de datos se hace a través de un service o de un store; la vista solo llama, recibe el resultado y lo muestra.
4. Toda vista que dependa de datos que pueden tardar en cargar (por ejemplo, leer varias materias y actividades de LocalStorage) debe manejar explícitamente los tres estados posibles: cargando, con datos y sin datos (vacío), mostrando algo distinto al usuario en cada caso.
5. Las vistas de formulario (creación o edición) deben validar los datos ingresados antes de llamar al service de guardado, y mostrar los errores de validación cerca del campo correspondiente.

## 5. Reglas para componentes (`src/components`)

1. Todo componente reutilizable debe definirse como un Single File Component (SFC) y no debe conocer la ruta actual ni el router directamente; si necesita navegar, debe emitir un evento y dejar que la vista que lo usa decida la navegación.
2. Un componente de `src/components` no debe importar servicios ni stores directamente si su única responsabilidad es de presentación (por ejemplo, una tarjeta o una tabla). Estos componentes reciben todo lo que necesitan mostrar a través de props y comunican las acciones del usuario a través de eventos (`defineEmits`).
3. Todo componente debe declarar sus props con `defineProps<T>()` usando una interfaz definida en el propio archivo o importada de `types.ts`, nunca con props sin tipar.
4. Los componentes de gráficas (Chart.js o ApexCharts) reciben los datos ya procesados como props; el cálculo o la transformación de los datos crudos en series para la gráfica se hace en la vista o en un util, no dentro del componente de gráfica.
5. No se duplica un componente para resolver una variación pequeña de estilo o comportamiento. Si dos componentes se parecen en más del 70% de su template, se debe evaluar unificarlos usando props o slots.

## 6. Reglas para modelos (`src/models`)

1. Cada entidad del dominio (`User`, `Subject`, `Activity`, `DailyLog`) se representa como una clase, no como un simple objeto o interfaz suelta.
2. Los atributos de cada modelo se tipan explícitamente y las propiedades que no deben modificarse desde afuera de la clase se marcan como privadas o de solo lectura (`readonly`).
3. Toda regla de negocio que dependa únicamente de los datos de una sola entidad (por ejemplo, si una actividad está atrasada según su fecha de entrega) se implementa como un método de esa clase, no como una función suelta en otro archivo.
4. Las interfaces auxiliares (formas de datos que no representan una entidad completa, como los filtros o los parámetros de un formulario) se definen en `types.ts`, no dentro de los archivos de las clases.

## 7. Reglas para utilidades (`src/utils`)

1. Toda función en `src/utils` debe ser una función pura: para los mismos parámetros de entrada, siempre debe devolver el mismo resultado, y no debe modificar variables externas a ella ni acceder a LocalStorage.
2. Todo método o función de este proyecto, sin excepción, debe declarar el tipo de sus parámetros y el tipo de su valor de retorno.
3. No se colocan en `src/utils` funciones que dependan de una entidad específica del dominio; esas van como método de la clase correspondiente en `src/models`.
4. Las funciones de formateo (fechas, números, textos) usadas en más de una vista o componente deben vivir en `src/utils`, no copiarse y pegarse entre archivos.

## 8. Reglas generales de configuración y variables de entorno

1. Toda variable de entorno o dato de configuración que pueda cambiar entre ambientes (por ejemplo, alguna llave o URL futura si el proyecto llegara a tener backend) se define en un archivo `.env`, nunca escrita directamente en el código fuente.
2. El archivo `.env` no se sube al repositorio; se documenta en el README qué variables se necesitan y se sube un `.env.example` como referencia.
3. La clave usada para guardar datos en LocalStorage se define una sola vez como constante (ver sección de nomenclatura de la Guía de Estilo) y se reutiliza desde ahí; no se escribe el nombre de la clave como texto literal en varios archivos distintos.

