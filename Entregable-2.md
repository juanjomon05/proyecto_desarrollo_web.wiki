# Entregable 2

En esta página se desarrollan los puntos 1 y 2 de la "Entrega 1 Parte 2 – Proyecto FullStack": el diagrama de clases del dominio y los tres diagramas de arquitectura, que ahora incluyen el Front-end (SPA en Vue) y el Back-end (API REST en NestJS) ya implementados. Las normas del Back-end están en las [Reglas de programación Backend](./Reglas-de-programacion-Backend) y en la [Guía de estilo Backend](./Guia-de-estilo-Backend).

***

# 1. Diagrama de clases

El dominio tiene cuatro clases. En el Back-end cada una es una entidad de TypeORM (`*.entity.ts`) y una tabla en SQLite. En el Front-end cada una tiene su interfaz en `src/interfaces/`.

- Un **User** puede tener muchas **Subject**. Una materia puede no tener dueño (`userId` en `null`) cuando la crea el administrador.
- Una **Subject** tiene muchas **Activity**. Si se borra la materia, se borran sus actividades (`onDelete: 'CASCADE'`).
- Un **User** tiene muchos **DailyLog** (registros diarios de horas de estudio y de sueño).

<img width="900" alt="Diagrama de clases de StudEasy" src="images/diagrama-clases.png" />

# 2. Diagrama de arquitectura general

El cliente abre la aplicación desde el navegador. En la máquina virtual de GCP corren dos contenedores con Docker Compose:

- **Frontend (nginx, puerto 80):** entrega la SPA de Vue.
- **Backend (NestJS, puerto 3000):** expone la API REST en `/api`.

La SPA consume la API con axios, en JSON, y envía el token JWT en el header `Authorization: Bearer`. El Backend guarda los datos en SQLite por medio de TypeORM.

<img width="1100" alt="Arquitectura general de StudEasy" src="images/arquitectura-general.png" />

# 3. Diagrama de arquitectura Frontend

Capas de la SPA (`frontend/src`):

| Capa | Responsabilidad |
| -- | -- |
| `router/` | Rutas y guard (`accessControl.ts`) que revisa `requiresAuth` y `requiresAdmin` usando `AuthService`. |
| `views/` | Una vista por ruta. Pide los datos a los services y usa componentes. |
| `components/` | Componentes reutilizables que reciben props y emiten eventos. |
| `services/` | Clases con métodos estáticos que hacen el CRUD contra la API con axios. Son las únicas que usan el store. |
| `stores/` | `AuthStore` con el usuario y el token. `PiniaConfig` lo guarda en localStorage para no perder la sesión al recargar. |
| `interfaces/` y `dtos/` | Tipos del dominio y de los datos que se envían al backend. |
| `utils/` | Clases con cálculos (proyección de nota, rendimiento, fechas). |

<img width="1100" alt="Arquitectura del Frontend de StudEasy" src="images/arquitectura-frontend.png" />

# 4. Diagrama de arquitectura Backend

Capas de la API REST (`backend/src`):

| Capa | Responsabilidad |
| -- | -- |
| `main.ts` / `app.module.ts` | Prefijo `/api`, CORS, `ValidationPipe` global y registro de los módulos. |
| Guards (`auth/guards`) | `AuthGuard` exige un JWT válido en todas las rutas salvo las marcadas con `@Public()`. `RolesGuard` revisa `@Roles('admin')`. Los dos son globales (`APP_GUARD`). |
| Controllers | Reciben la petición (DTO validado, `ParseIntPipe`) y delegan en el service. |
| Services | Lógica y acceso a datos con los repositorios de TypeORM. |
| Entities | Tablas y relaciones de SQLite. |
| `seeders/` | Datos iniciales que se cargan con `npm run seed`. |

<img width="1100" alt="Arquitectura del Backend de StudEasy" src="images/arquitectura-backend.png" />
