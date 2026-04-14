# Entorno Docker — Agendify

Este `docker-compose.yml` levanta el entorno de desarrollo completo del proyecto con cuatro servicios conectados mediante la red interna `app_net`.

## Servicios

### `backend` — API Spring Boot
- Imagen: `eclipse-temurin:21-jdk`
- Monta el código desde `./proyecto-backend-PlapStudio` y lo ejecuta con `./gradlew bootRun`.
- Expuesto en **`localhost:9000`** (mapeado al 8080 interno).
- Usa el perfil `docker` de Spring y depende de `postgres`.
- Cachea dependencias de Gradle en el volumen `gradle_cache`.

### `frontend` — Cliente Vite
- Imagen: `node:20`
- Monta `./proyecto-frontend-PlapStudio`, instala dependencias y corre `npm run dev` con host `0.0.0.0`.
- Expuesto en **`localhost:5173`**.
- Usa `CHOKIDAR_USEPOLLING` para que el hot-reload funcione dentro del contenedor.
- Depende del `backend`.

### `postgres` — Base de datos
- Imagen: `postgres:16`
- Base: `db_agendify` / usuario: `agendify` / password: `agendify`.
- Expuesto en **`localhost:5432`**.
- Los datos persisten en el volumen `postgres_data`.

### `pgadmin` — Administrador web de la DB
- Imagen: `dpage/pgadmin4:latest`
- Accesible en **`localhost:5050`**.
- Credenciales: `admin@agendify.com` / `admin`.
- Para conectarse a la DB desde pgAdmin, usar el host `postgres` (nombre del servicio en la red interna).

## Volúmenes
- `gradle_cache`, `frontend_node_modules`, `postgres_data`, `pgadmin_data` — persisten dependencias y datos entre reinicios.

## Uso

```bash
docker compose up        # Levantar el entorno
docker compose up -d     # En segundo plano
docker compose down      # Detener
docker compose logs -f backend   # Ver logs de un servicio
```

## Puertos resumidos

| Servicio  | URL                     |
|-----------|-------------------------|
| Frontend  | http://localhost:5173   |
| Backend   | http://localhost:9000   |
| pgAdmin   | http://localhost:5050   |
| Postgres  | localhost:5432          |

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