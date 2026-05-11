# Entorno Docker — Agendify

El entorno Docker del proyecto se levanta desde la carpeta raíz del workspace, donde conviven los tres componentes:

```
Proyecto/
├── docker-compose.yml
├── proyecto-backend-PlapStudio/
└── proyecto-frontend-PlapStudio/
```

Archivo principal:

- `docker-compose.yml`

Comando de arranque:

```bash
docker compose up --build
```

Comando para detener:

```bash
docker compose down
```

## Objetivo

Este `docker-compose.yml` levanta el entorno de desarrollo completo de Agendify con los servicios necesarios para ejecutar:

- frontend
- backend
- base de datos
- pgAdmin

## Servicios

### `backend` — API Spring Boot

- Imagen: `eclipse-temurin:21-jdk`
- Monta el código desde `./proyecto-backend-PlapStudio` en `/app`
- Ejecuta `./gradlew bootRun --args='--server.port=8080' --no-daemon`
- Expone la API en `localhost:9000` (mapeo `9000:8080`)
- Usa el perfil `docker` vía `SPRING_PROFILES_ACTIVE`
- Carga variables sensibles desde `./proyecto-backend-PlapStudio/.env` (ver sección de `.env` más abajo)
- Depende de `postgres`
- Usa cache de Gradle en el volumen `gradle_cache`

Configuraciones relevantes:

- Base de datos en `postgres:5432` (red interna `app_net`)
- Chatbot integrado con Google Gemini vía API key

### `frontend` — Cliente Vite

- Imagen: `node:20`
- Monta `./proyecto-frontend-PlapStudio` en `/app`
- Ejecuta `npm install` y luego `npm run dev -- --host 0.0.0.0`
- Expone la app en `localhost:5173`
- `CHOKIDAR_USEPOLLING=true` para hot reload estable en Docker
- Depende del backend
- Usa el volumen `frontend_node_modules`

### `postgres` — Base de datos

- Imagen: `postgres:16`
- Base: `db_agendify`
- Usuario: `agendify`
- Password: `agendify`
- Expone Postgres en `localhost:5432`
- Usa el volumen `postgres_data`
- Reinicio automático (`restart: unless-stopped`)

### `pgadmin` — UI de administración de Postgres

- Imagen: `dpage/pgadmin4:latest`
- Expone la UI en `localhost:5050`
- Credenciales por defecto: `admin@agendify.com` / `admin`
- Depende de `postgres`
- Usa el volumen `pgadmin_data`

Para conectar pgAdmin a la base, registrar un nuevo server apuntando al host `postgres`, puerto `5432`, usuario `agendify`, password `agendify`.

## Archivo `.env`

El backend lee variables sensibles desde `./proyecto-backend-PlapStudio/.env`. Este archivo **no está versionado** (`.gitignore`) y debe crearse localmente antes de levantar el entorno.

Pasos:

1. Copiar la plantilla:
   ```bash
   cp proyecto-backend-PlapStudio/.env.example proyecto-backend-PlapStudio/.env
   ```
2. Completar los valores con los datos que se comparten por canal privado del equipo.

Sin el `.env` correctamente completado, el chatbot cae automáticamente al modo fallback estático y no usa IA real.

## Relación con el chatbot

Flujo:

1. El usuario interactúa con el widget del frontend.
2. El frontend llama al backend en `POST /chatbot/messages`.
3. El backend arma el prompt del sistema con el contexto de Agendify y el rol del usuario.
4. El backend consulta al proveedor de IA configurado en el `.env`.
5. Si el proveedor responde, el campo `source` de la respuesta será el del proveedor (`gemini`).
6. Si el proveedor no está disponible o falta la API key, el backend usa fallback estático y `source` será `static-help-fallback`.

## Volúmenes

- `gradle_cache`
- `frontend_node_modules`
- `postgres_data`
- `pgadmin_data`

## Red

- `app_net` (driver `bridge`) — interconecta backend, frontend, postgres y pgadmin.

## Puertos resumidos

| Servicio    | URL / Puerto                                  |
|-------------|-----------------------------------------------|
| Frontend    | http://localhost:5173                         |
| Backend     | http://localhost:9000                         |
| Swagger UI  | http://localhost:9000/swagger-ui/index.html   |
| OpenAPI     | http://localhost:9000/v3/api-docs             |
| pgAdmin     | http://localhost:5050                         |
| Postgres    | localhost:5432                                |

## Uso útil

Levantar todo:

```bash
docker compose up --build
```

Levantar en segundo plano:

```bash
docker compose up -d
```

Detener:

```bash
docker compose down
```

Detener y borrar volúmenes (resetea la base):

```bash
docker compose down -v
```

Ver logs del backend:

```bash
docker compose logs -f backend
```

Ver logs del frontend:

```bash
docker compose logs -f frontend
```

Ver logs de Postgres:

```bash
docker compose logs -f postgres
```

Reconstruir solo un servicio:

```bash
docker compose up --build backend
```

Entrar al contenedor del backend:

```bash
docker compose exec backend bash
```

Conectarse a la base desde la consola:

```bash
docker compose exec postgres psql -U agendify -d db_agendify
```

## Archivo `docker-compose.yml`

```yaml
services:
  backend:
    image: eclipse-temurin:21-jdk
    container_name: agendify-backend
    working_dir: /app
    volumes:
      - ./proyecto-backend-PlapStudio:/app
      - gradle_cache:/root/.gradle
    ports:
      - "9000:8080"
    command: >
      bash -c "
        chmod +x ./gradlew &&
        ./gradlew bootRun --args='--server.port=8080' --no-daemon
      "
    env_file:
      - ./proyecto-backend-PlapStudio/.env
    environment:
      SPRING_PROFILES_ACTIVE: docker
    depends_on:
      - postgres
    networks:
      - app_net

  frontend:
    image: node:20
    container_name: agendify-frontend
    working_dir: /app
    volumes:
      - ./proyecto-frontend-PlapStudio:/app
      - frontend_node_modules:/app/node_modules
    ports:
      - "5173:5173"
    command: >
      bash -c "
        npm install &&
        npm run dev -- --host 0.0.0.0
      "
    environment:
      CHOKIDAR_USEPOLLING: "true"
    depends_on:
      - backend
    networks:
      - app_net

  postgres:
    image: postgres:16
    container_name: agendify-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: db_agendify
      POSTGRES_USER: agendify
      POSTGRES_PASSWORD: agendify
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app_net

  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: agendify-pgadmin
    restart: unless-stopped
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@agendify.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "5050:80"
    depends_on:
      - postgres
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    networks:
      - app_net

volumes:
  gradle_cache:
  frontend_node_modules:
  postgres_data:
  pgadmin_data:

networks:
  app_net:
    driver: bridge
```
