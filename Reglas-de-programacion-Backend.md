# Reglas de programación del Backend

Estas reglas son **obligatorias** para todo el código del Back-end que se cree, modifique o refactorice. **Stack:** NestJS + TypeScript + TypeORM + SQLite.

La [Guía de estilo Backend](./Guia-de-estilo-Backend) define la *forma* del código (Prettier y oxlint). Este documento define el *fondo*: qué hace cada parte del código y dónde va. Si un cambio no cumple estas reglas, se rechaza en la revisión señalando la sección correspondiente; no se discute caso por caso.

***

## 1. Estructura y módulos

- Cada entidad del dominio tiene su propio módulo en `src/`: `users`, `subjects`, `activities` y `daily-logs`. Además existen `auth` (login), `home` (ruta raíz), `common` (utilidades compartidas) y `seeders` (datos de prueba).
- Todo módulo de entidad tiene la misma estructura, sin excepciones:

```text
subjects/
├── dto/
│   ├── create-subject.dto.ts
│   └── update-subject.dto.ts
├── entities/
│   └── subject.entity.ts
├── subjects.controller.ts
├── subjects.module.ts
└── subjects.service.ts
```

- `app.module.ts` **solo** configura TypeORM y registra los módulos. No tiene lógica de negocio.
- Un módulo que necesita un service de otro módulo lo importa y ese otro módulo lo exporta (`UsersModule` exporta `UsersService` para que `AuthModule` lo use). No se crean instancias de services a mano.

## 2. Nombres

| Qué | Formato | Ejemplo |
| -- | -- | -- |
| Archivos | kebab-case con el tipo como sufijo | `daily-logs.service.ts`, `create-subject.dto.ts`, `auth.guard.ts` |
| Clases | PascalCase con el tipo como sufijo | `SubjectsService`, `SubjectsController`, `CreateSubjectDto`, `RolesGuard` |
| Entidades | PascalCase en singular | `User`, `Subject`, `Activity`, `DailyLog` |
| Tablas | plural en minúscula | `@Entity('subjects')`, `@Entity('daily_logs')` |
| Rutas | plural, en minúscula y con guion | `@Controller('daily-logs')` |
| Métodos | camelCase con verbo | `findAll`, `findByUserId`, `create`, `update`, `delete` |

## 3. Arquitectura en capas

```text
Petición HTTP → Guards → Controller → Service → Repositorio TypeORM → SQLite
```

- **Controller:** recibe la petición, lee parámetros y body, llama al service y devuelve su resultado. **No** usa repositorios ni tiene lógica de negocio.
- **Service:** tiene la lógica y es el **único** que usa los repositorios de TypeORM (`@InjectRepository`). Lleva `@Injectable()` y se registra en `providers` de su módulo.
- **Entity:** solo columnas, llave primaria, llaves foráneas y relaciones. Sin métodos.
- Las dependencias siempre se inyectan por el constructor.

Ejemplo real (`subjects.controller.ts`), donde el controller solo recibe y delega:

```ts
@Controller('subjects')
export class SubjectsController {
  constructor(private readonly subjectsService: SubjectsService) {}

  @Get('user/:userId')
  findByUserId(
    @Param('userId', ParseIntPipe) userId: number,
  ): Promise<Subject[]> {
    return this.subjectsService.findByUserId(userId);
  }

  @Post()
  create(@Body() createSubjectDto: CreateSubjectDto): Promise<Subject> {
    return this.subjectsService.create(createSubjectDto);
  }
}
```

## 4. Rutas y métodos HTTP

- Las rutas representan **recursos, no acciones** (nunca `/getSubjects` ni `/createActivity`). Todas cuelgan del prefijo global `/api` definido en `main.ts`.
- Se usa el método HTTP que corresponde:

| Método | Ruta | Propósito |
| -- | -- | -- |
| GET | `/api/subjects` | Listar |
| GET | `/api/subjects/:id` | Obtener uno |
| GET | `/api/subjects/user/:userId` | Listar los de un usuario |
| POST | `/api/subjects` | Crear |
| PATCH | `/api/subjects/:id` | Actualizar parcialmente |
| DELETE | `/api/subjects/:id` | Eliminar |

- Las consultas por relación usan la forma `recurso/relación/:id` (`/activities/subject/:subjectId`, `/daily-logs/user/:userId`).
- Todo `:id` de la URL se recibe con `ParseIntPipe` y no se convierte a mano con `Number(id)`. Si llega algo que no es un número, Nest responde 400 antes de entrar al método.

## 5. DTOs y validación

- Todo dato que llega en el body entra por un **DTO** dentro de `dto/` de su módulo: `CreateXDto` para POST y `UpdateXDto` para PATCH. En `UpdateXDto` todos los campos son opcionales.
- **Nunca** se usa una entidad como DTO. El DTO de creación no incluye `id`, `createdAt` ni `updatedAt`.
- Cada campo del DTO se valida con decoradores de `class-validator` (`@IsString()`, `@IsInt()`, `@Min()`, `@MaxLength()`, `@IsEmail()`, `@IsOptional()`...).
- El `ValidationPipe` global (`main.ts`) tiene `whitelist: true`, así que los campos que no están declarados en el DTO se descartan.

```ts
export class CreateSubjectDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsInt()
  @Min(1)
  @Max(20)
  credits: number;

  @IsOptional()
  @IsInt()
  userId?: number;
}
```

## 6. Entidades y relaciones

- Toda entidad tiene `@PrimaryGeneratedColumn() id`, `@CreateDateColumn() createdAt` y `@UpdateDateColumn() updatedAt`.
- Las columnas opcionales llevan `nullable: true`, el tipo explícito y `| null` en TypeScript: `@Column({ type: 'real', nullable: true }) grade: number | null;`
- Una relación se declara con la columna de la llave foránea **y** el `@ManyToOne`, con `onDelete: 'CASCADE'` cuando los hijos no tienen sentido sin el padre (al borrar una materia se borran sus actividades):

```ts
@Column({ type: 'integer', nullable: true })
userId: number | null;

@ManyToOne(() => User, { onDelete: 'CASCADE' })
user: User;
```

- Los datos sensibles no salen de la base de datos por defecto: la contraseña tiene `select: false` y solo se pide de forma explícita en el login (`findOneByEmailWithPassword`).

## 7. Autenticación y autorización

- El login sigue la [guía oficial de NestJS](https://docs.nestjs.com/security/authentication): `POST /api/auth/login` y `POST /api/auth/register` devuelven `{ accessToken, user }`, y el token es un JWT firmado con `JWT_SECRET` que vence en 1 hora.
- La protección se hace **solo con guards y decoradores**. Los controllers no revisan el token ni el rol a mano.
  - `AuthGuard` es global (`APP_GUARD`) y exige un `Authorization: Bearer <token>` válido en todas las rutas.
  - Las rutas que no necesitan sesión se marcan con `@Public()` (login, registro y `GET /api`).
  - Las rutas exclusivas del administrador se marcan con `@Roles('admin')`. `RolesGuard` responde 403 si el rol no coincide.
- Las contraseñas se guardan siempre con hash (`hashPassword` de `common/password.ts`, con bcryptjs) y se comparan con `verifyPassword`. Nunca se guardan ni se devuelven en texto plano.

## 8. Asincronía y tipado

- Toda operación con la base de datos es asíncrona y se tipa con `Promise<T>`: `Promise<Subject[]>`, `Promise<Subject | null>`, `Promise<void>`.
- Toda promesa se espera con `await` o se devuelve. No se dejan promesas sueltas (lo revisa `no-floating-promises`).
- Se tipan los parámetros y el retorno de todo método de controllers y services. No se usa `any` (lo revisa `no-explicit-any`).
- Los métodos que buscan un registro (`findOne`, `update`) devuelven `null` cuando no existe, y el tipo lo dice: `Promise<Subject | null>`.

## 9. Manejo de errores

- Los errores se lanzan con las excepciones HTTP de Nest, que responden con el código correcto:
  - `UnauthorizedException` (401): credenciales incorrectas o token inválido.
  - `ForbiddenException` (403): el rol no tiene permiso.
  - `ConflictException` (409): el correo ya está registrado.
- Los mensajes de error van en español y le dicen al usuario qué pasó: `'Correo o contraseña incorrectos.'`.

## 10. Organización interna de cada archivo

- Los imports se separan con los comentarios `// external imports` (paquetes de npm) y `// internal imports` (archivos del proyecto), en ese orden.
- Los imports internos llevan la extensión `.js` (`'./subjects.service.js'`), porque el proyecto compila como módulo ES (`"type": "module"`).
- No se dejan imports ni variables sin usar.
- Nunca se mezclan en un mismo archivo una clase con funciones sueltas.

## 11. Configuración y variables de entorno

- Todo valor que cambia según el entorno se lee de variables de entorno, nunca se escribe fijo en el código:

| Variable | Uso | Valor por defecto (solo local) |
| -- | -- | -- |
| `PORT` | Puerto de la API | `3000` |
| `SQLITE_PATH` | Archivo de la base de datos | `database.sqlite` |
| `CORS_ORIGIN` | Orígenes permitidos, separados por coma | `http://localhost:5173`, ... |
| `JWT_SECRET` | Secreto para firmar los tokens | secreto de desarrollo |

- CORS se configura una sola vez en `main.ts` con `CORS_ORIGIN`.
- En el despliegue, `docker-compose.yml` define estas variables para el contenedor del backend. El `JWT_SECRET` de producción no se sube al repositorio.

## 12. Datos de prueba (seeders)

- Los datos iniciales viven **solo** en `src/seeders/`: un archivo por entidad (`users.seeder.ts`, `subjects.seeder.ts`...) y `seed.ts`, que los ejecuta en orden.
- Los seeders crean los datos llamando a los **services** (por ejemplo `usersService.create`), no insertando directo en la base de datos, para que pasen por las mismas reglas: hash de contraseñas, valores por defecto.
- Se cargan con `npm run seed`, que primero vacía las tablas.

## 13. Código generado con IA

Se pueden usar herramientas de IA como apoyo, pero:

- Quien sube el código tiene que entenderlo y poder explicarlo.
- El código generado se adapta a estas reglas y a la guía de estilo antes del commit.
- No se acepta código que funcione pero rompa la arquitectura o los patrones del equipo.

***

## Checklist antes de hacer commit

- [ ] Pasó `npm run format`, `npm run lint` y `npm run build`.
- [ ] El código nuevo está en el módulo y la carpeta que le corresponde.
- [ ] El controller no tiene lógica ni repositorios.
- [ ] Los datos del body entran por un DTO validado con `class-validator`.
- [ ] Los `:id` usan `ParseIntPipe`.
- [ ] Las rutas nuevas son recursos en plural, con el método HTTP correcto.
- [ ] Las rutas públicas tienen `@Public()` y las de administrador `@Roles('admin')`.
- [ ] No se devuelven contraseñas ni se escriben secretos en el código.
- [ ] Los imports están separados en `external` e `internal`.
