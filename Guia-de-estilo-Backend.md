# Guía de estilo de programación (Backend)

Para que el estilo del código no dependa del gusto de cada integrante, en el Back-end (NestJS + TypeScript) la revisión de estilo y calidad está automatizada con dos herramientas:

- **Prettier**: se encarga de la forma del código (comillas, comas, saltos de línea, indentación).
- **oxlint**: se encarga de la calidad (errores probables, malas prácticas y tipado).

Las dos ya están instaladas como dependencias de desarrollo en `backend/package.json`, así que basta con `npm install` dentro de `backend/`. Lo que el código hace y dónde va cada cosa está en las [Reglas de programación Backend](./Reglas-de-programacion-Backend).

***

## 1. Prettier (formateador)

Prettier reescribe los archivos para que todos tengan el mismo formato. No cambia la lógica ni el comportamiento de los endpoints.

**Configuración** (`backend/.prettierrc`):

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

En la práctica esto significa:

- Comillas simples en TypeScript: `import { Module } from '@nestjs/common';`
- Punto y coma al final de cada sentencia (es el valor por defecto de Prettier).
- Coma final en objetos, arreglos y parámetros que ocupan varias líneas.
- Indentación de 2 espacios y líneas de máximo 80 caracteres. Si una línea es más larga, Prettier la parte.

**Comando** (dentro de `backend/`):

```bash
npm run format
```

Formatea todos los archivos `.ts` de `src/`. Para revisar sin modificar nada se puede usar `npx prettier --check src`.

***

## 2. oxlint (linter)

oxlint analiza el código sin ejecutarlo para encontrar errores y malas prácticas antes de subir los cambios. Se corre en modo `--type-aware`, así que también usa la información de tipos de TypeScript.

**Configuración** (`backend/.oxlintrc.json`):

```json
{
  "rules": {
    "typescript/no-explicit-any": "error",
    "typescript/no-floating-promises": "error"
  },
  "env": {
    "node": true
  }
}
```

Además de las reglas recomendadas que oxlint trae por defecto (por ejemplo, variables o imports sin usar), el proyecto exige dos:

| Regla | Qué obliga | Ejemplo |
| -- | -- | -- |
| `no-explicit-any` | No se usa `any`. Todo se tipa con entidades, DTOs o interfaces. | `login(loginDto: LoginDto): Promise<AuthResponse>` en vez de `login(body: any)` |
| `no-floating-promises` | Toda promesa se espera con `await` o se devuelve. Ninguna queda "suelta". | `await this.usersRepository.delete(id);` |

Si una variable se tiene que declarar pero no se usa (por ejemplo, al sacar la contraseña de un objeto), se nombra con `_` al inicio para que oxlint no la marque:

```ts
const { password: _password, ...userWithoutPassword } = user;
```

**Comando** (dentro de `backend/`):

```bash
npm run lint
```

***

## 3. Orden obligatorio antes de cada commit

Mientras se programa cada integrante puede trabajar como quiera, pero antes de hacer `git commit` se sigue este orden dentro de `backend/`:

1. Guardar todos los archivos.
2. Formatear:
   ```bash
   npm run format
   ```
3. Revisar el linter y corregir lo que marque:
   ```bash
   npm run lint
   ```
4. Comprobar que compila:
   ```bash
   npm run build
   ```
5. Hacer el commit, pequeño y con un mensaje en español que diga qué cambia.

Un commit que no pasa estos pasos se considera incompleto.

***

## 4. Revisión automática en GitHub (CI)

El workflow `.github/workflows/ci.yml` tiene un job **Backend** que en cada push y pull request a `master` corre:

1. `npm ci`
2. `npm run lint`
3. `npm run build`

Si el lint o el build fallan, el job queda en rojo y el cambio no se une hasta corregirlo.
