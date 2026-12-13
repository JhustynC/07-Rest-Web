# API REST de tareas

Servicio en TypeScript para crear, consultar, actualizar y eliminar tareas. Cada tarea guarda un título, su estado y, cuando corresponde, la fecha en la que se completó.

**Express · Prisma · PostgreSQL · Jest · Supertest**

## Pruébala en local

Necesitas Node.js, npm, Docker y Docker Compose.

1. Instala con `npm ci`.
2. Copia [`.env.template`](.env.template) a `.env`. Ajusta los valores para tu entorno de desarrollo. La base, el usuario, la contraseña y el puerto de `POSTGRES_URL` deben coincidir con los que uses para el servicio PostgreSQL.
3. Desde la raíz del repositorio, ejecuta:

   ```bash
   docker compose up -d
   npx prisma generate
   npx prisma migrate deploy
   npm run dev
   ```

Si configuraste `PORT=3000`, puedes crear una tarea y después consultar la lista:

```bash
curl -X POST http://localhost:3000/api/v1/todos \
  -H 'Content-Type: application/json' \
  -d '{"title":"Revisar el portafolio"}'

curl http://localhost:3000/api/v1/todos
```

## Rutas

Todas usan la base `/api/v1/todos`.

| Método | Ruta | Acción |
| --- | --- | --- |
| GET | `/` | Listar tareas |
| GET | `/:id` | Consultar una tarea |
| POST | `/` | Crear una tarea |
| PUT | `/:id` | Actualizar una tarea |
| DELETE | `/:id` | Eliminar una tarea |

## Dónde revisar el código

- [Rutas y controlador](src/presentation/todos) para seguir la entrada de una solicitud.
- [Casos de uso](src/domain/use-cases/todo) y [acceso a datos](src/infrastructure/datasources) para ver cómo se separan la lógica y la persistencia.
- [Esquema y migraciones](prisma) para revisar el modelo de datos y su evolución.
- [Pruebas de rutas](test/presentation/todos/routes.test.ts) con Jest y Supertest.

Para ejecutar `npm test`, crea `.env.test` con los valores del entorno de prueba y una `POSTGRES_URL` que apunte a una base PostgreSQL exclusiva para pruebas. El script aplica las migraciones a esa base y luego inicia Jest.
