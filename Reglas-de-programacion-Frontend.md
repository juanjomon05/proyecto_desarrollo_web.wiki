# Reglas de programación del Frontend

Estas reglas definen cómo se programa dentro de la SPA de StudEasy (`frontend/src`). No son sugerencias: si un cambio no las cumple, se rechaza en la revisión señalando la sección de este documento. La forma del código (Prettier, ESLint) está en la [Guía de estilo Frontend](./Guia-de-estilo-Frontend).

Las reglas están organizadas por capa, siguiendo las carpetas de `src`.

## 1. Reglas generales

1.1. Se crean **interfaces, no modelos**. Las entidades del dominio (`User`, `Subject`, `Activity`, `DailyLog`) son interfaces en `src/interfaces/`, sin clases ni comportamiento.

1.2. **Nunca se mezclan** en un mismo archivo una clase con funciones sueltas o código suelto. Un archivo exporta una clase, o solo tipos.

1.3. Todo método declara el tipo de sus parámetros y de su retorno. Nada de `any`.

1.4. Cada archivo nuevo va en la carpeta que le corresponde (ver secciones siguientes). No se crea lógica "suelta" en `src` ni se mete lógica de negocio en un componente "porque es más rápido".

1.5. Cada archivo separa sus partes con comentarios (`// external imports`, `// internal imports`, `// props`, `// reactive variables`, `// handlers`...), como explica la guía de estilo.

1.6. No se deja código que nada use. Si algo deja de usarse, se borra.

## 2. Rutas (`src/router`)

2.1. Toda ruta de `router/index.ts` apunta a una vista de `src/views`, nunca a un componente.

2.2. El `name` de cada ruta va en kebab-case y describe lo que muestra (`subject-detail`, `admin-subject-edit`).

2.3. Las rutas que necesitan sesión declaran `meta: { requiresAuth: true }` y las de administrador además `requiresAdmin: true`. Esto se revisa **solo** en el guard global de `accessControl.ts`, que consulta `AuthService.isLoggedIn()` y `AuthService.isAdmin()`. Las vistas no repiten esa validación.

2.4. Crear y editar una misma entidad reutilizan una sola vista (`ActivityFormView` sirve para `/activities/new` y `/activities/:id/edit`).

## 3. Vistas (`src/views`)

3.1. Toda vista es un `.vue` con `<script setup lang="ts">` y su nombre termina en `View`.

3.2. Una vista obtiene y guarda datos **solo a través de los services**, con `await` dentro de `onMounted` o de un handler. **Nunca** importa un store, ni axios, ni usa `localStorage`.

3.3. El usuario logueado se obtiene con `AuthService.getCurrentUser()`, no se copia a una variable propia ni se lee del store.

3.4. Una vista no contiene reglas de negocio (proyección de notas, promedios, cálculos de rendimiento). Esas reglas van en `src/utils` y la vista solo decide qué mostrar.

## 4. Componentes (`src/components`)

4.1. Un componente va en `src/components` si se usa, o se podría usar, en más de una vista.

4.2. Todo componente define sus props con `defineProps` tipado y sus eventos con `defineEmits` tipado.

4.3. Los componentes de presentación (`DataTable`, `StatCard`, `StatusBadge`, `FilterSelect`, `ChartCard`, `BaseModal`) reciben todo por props y avisan con `emits`; no llaman a services. Solo los formularios (`ActivityForm`, `SubjectForm`) pueden llamar a un service para guardar, y luego avisan a la vista con un evento (`saved`).

4.4. Un componente **nunca** accede a un store.

4.5. Si el componente tiene estilos, van en `<style scoped>`.

## 5. Services (`src/services`)

5.1. Los services son **clases con métodos estáticos** (`SubjectService.getSubjectsByUser(userId)`), un archivo por entidad del dominio: `AuthService`, `SubjectService`, `ActivityService` y `DailyLogService`.

5.2. Un service contiene **solo el CRUD de su entidad** contra la API (consultar, crear, actualizar, eliminar). No guarda datos de prueba, no tiene lógica de inicialización y no define DTOs ni interfaces.

5.3. Toda llamada al backend se hace desde un service con axios, usando la URL de `import.meta.env.VITE_API_BASE_URL`:

```ts
export class SubjectService {
  private static readonly API_URL = `${import.meta.env.VITE_API_BASE_URL}/api/subjects`

  static async getSubjectsByUser(userId: number): Promise<SubjectInterface[]> {
    const { data } = await axios.get<SubjectInterface[]>(`${this.API_URL}/user/${userId}`)
    return data
  }
}
```

5.4. Los métodos que crean o actualizan reciben un DTO de `src/dtos` (`CreateSubjectDTO`, `UpdateSubjectDTO`), no objetos sin tipo.

5.5. **Los services son los únicos que usan el store.** `AuthService` guarda el usuario y el token en `AuthStore` y pone el header `Authorization: Bearer <token>` en axios. Si el backend responde 401 porque el token venció, cierra la sesión.

## 6. Interfaces y DTOs (`src/interfaces`, `src/dtos`)

6.1. Cada entidad tiene su interfaz en su propio archivo (`SubjectInterface.ts`). Los tipos de apoyo (`ActivityStatus`, `UserRole`) van en el mismo archivo de la interfaz, bajo `// types`.

6.2. Los DTOs se **derivan** de las interfaces con `Omit`, `Pick` o `Partial`, para que se mantengan sincronizados si la interfaz cambia:

```ts
export type CreateDailyLogDTO = Omit<DailyLogInterface, 'id'>
export type UpdateDailyLogDTO = Partial<DailyLogInterface>
```

6.3. Las interfaces reflejan lo que de verdad devuelve el backend. Por ejemplo, `UserInterface` no tiene `password` porque la API nunca lo devuelve.

## 7. Store (`src/stores`)

7.1. Hay **un solo store**, `AuthStore`, con la sesión (`currentUser` y `token`). Los datos del dominio no se guardan en el store: se piden al backend cada vez que una vista los necesita.

7.2. El store solo declara estado. No tiene lógica ni llama a la API; eso lo hace `AuthService`.

7.3. `PiniaConfig` (la configuración de Pinia del curso) guarda el estado en `localStorage` para que la sesión no se pierda al recargar. Cuando cambia la forma del estado guardado, se cambia la clave (`piniaState_v4`) para no cargar datos con el formato viejo.

## 8. Utils (`src/utils`)

8.1. Los cálculos reutilizables son clases con métodos estáticos: `GradeProjectionCalculator`, `PerformanceCalculator` y `DateUtils`.

8.2. Las utils son funciones de entrada y salida: reciben los datos (por ejemplo, las actividades de una materia) y devuelven un resultado. No llaman a services, no usan el store ni axios.

8.3. Las interfaces de lo que devuelven van en `src/interfaces` (`GradeProjectionInterface`), no dentro del archivo de la util.

## 9. Variables de entorno

9.1. La URL del backend se configura en `frontend/.env` con la variable `VITE_API_BASE_URL` (Vite exige el prefijo `VITE_`). Nunca se escribe la URL del API directamente en un service o en una vista.

9.2. Para desplegar, `VITE_API_BASE_URL` se cambia a la IP pública de la máquina virtual antes de hacer `npm run build`, porque Vite fija el valor en el momento de compilar.

9.3. Ningún secreto (contraseñas, llaves, el `JWT_SECRET`) va en el frontend: todo lo que está en el `.env` del frontend termina visible en el navegador.

## 10. Cumplimiento

Estas reglas, junto con la [Guía de estilo Frontend](./Guia-de-estilo-Frontend), son la referencia para revisar código. Si algo no las cumple, se pide el ajuste citando la sección. Si el equipo decide cambiar una regla, se actualiza esta página en el mismo cambio, no se deja como acuerdo verbal.
