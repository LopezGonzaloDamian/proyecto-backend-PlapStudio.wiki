# Docker

El entorno Docker del proyecto se levanta desde la raiz del workspace:

```text
Agendify/
|- docker-compose.yml
|- proyecto-backend-PlapStudio/
|- proyecto-frontend-PlapStudio/
`- proyecto-backend-PlapStudio.wiki/
```

## Objetivo

El archivo `docker-compose.yml` arma el stack de desarrollo completo de Agendify con:

- frontend React/Vite
- backend Spring Boot
- PostgreSQL
- n8n
- chatbot integrado contra Gemini

## Requisito para Gemini

El chatbot usa Gemini por API. Antes de levantar el stack, hay que definir una de estas variables:

- `GEMINI_API_KEY`
- `API_KEY_GEMINI`

En PowerShell:

```powershell
$env:GEMINI_API_KEY="tu_api_key"
docker compose up --build
```

Tambien se puede usar un `.env` local si se prefiere no exportar la variable a mano.

Si la key no existe o Gemini devuelve cuota agotada, el backend sigue levantando y el chatbot responde con fallback estatico.

## Servicios reales del compose

### `backend`

- Imagen: `gradle:8.8-jdk21`
- Puerto: `9000`
- Perfil activo: `docker`
- Monta `./proyecto-backend-PlapStudio` en `/app`
- Usa cache de Gradle en el volumen `gradle_cache`
- Variables relevantes:
  - `GOOGLE_CLIENT_ID`
  - `INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL=http://n8n:5678/webhook-test/turno-confirmado`
  - `AGENDIFY_CHATBOT_GEMINI_ENABLED=true`
  - `AGENDIFY_CHATBOT_GEMINI_BASE_URL=https://generativelanguage.googleapis.com`
  - `AGENDIFY_CHATBOT_GEMINI_MODEL=gemini-2.0-flash`
  - `GEMINI_API_KEY`
  - `API_KEY_GEMINI`
- Depende de:
  - `postgres` saludable
  - `n8n` iniciado

### `frontend`

- Imagen: `node:20`
- Puerto: `5173`
- Monta `./proyecto-frontend-PlapStudio` en `/app`
- Ejecuta `npm install` y luego `npm run dev -- --host 0.0.0.0`
- Usa el volumen `frontend_node_modules`
- Variable relevante:
  - `VITE_GOOGLE_CLIENT_ID`

### `postgres`

- Imagen: `postgres:15`
- Puerto: `5432`
- Base: `db_agendify`
- Usuario: `agendify`
- Password: `agendify`
- Volumen: `postgres_data`
- Healthcheck con `pg_isready`

### `n8n`

- Imagen: `n8nio/n8n:latest`
- Puerto: `5678`
- Volumen: `n8n_data`
- Queda disponible para automatizaciones y webhooks del proyecto

## Flujo del chatbot en Docker

1. El usuario interactua con el widget del frontend.
2. El frontend llama a `POST /chatbot/messages`.
3. El backend arma el contexto de Agendify segun el rol y la consulta.
4. El backend intenta responder con Gemini.
5. Si Gemini no esta disponible, responde con fallback estatico.

## Puertos resumidos

| Servicio   | URL / Puerto                                |
|------------|---------------------------------------------|
| Frontend   | http://localhost:5173                       |
| Backend    | http://localhost:9000                       |
| Swagger UI | http://localhost:9000/swagger-ui/index.html |
| OpenAPI    | http://localhost:9000/v3/api-docs           |
| n8n        | http://localhost:5678                       |
| Postgres   | localhost:5432                              |

## Comandos utiles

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

Detener y borrar volumenes:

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

Ver logs de n8n:

```bash
docker compose logs -f n8n
```

## Compose actual documentado

```yaml
services:
  backend:
    image: gradle:8.8-jdk21
    container_name: agendify-backend
    working_dir: /app
    ports:
      - "9000:9000"
    volumes:
      - ./proyecto-backend-PlapStudio:/app
      - gradle_cache:/home/gradle/.gradle
    command: >
      gradle bootRun --args='--spring.profiles.active=docker'
    environment:
      - TZ=America/Argentina/Buenos_Aires
      - SPRING_PROFILES_ACTIVE=docker
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID:-}
      - INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL=http://n8n:5678/webhook-test/turno-confirmado
      - AGENDIFY_CHATBOT_GEMINI_ENABLED=true
      - AGENDIFY_CHATBOT_GEMINI_BASE_URL=https://generativelanguage.googleapis.com
      - AGENDIFY_CHATBOT_GEMINI_MODEL=gemini-2.0-flash
      - GEMINI_API_KEY=${GEMINI_API_KEY:-}
      - API_KEY_GEMINI=${API_KEY_GEMINI:-}
    depends_on:
      postgres:
        condition: service_healthy
      n8n:
        condition: service_started
    restart: unless-stopped

  frontend:
    image: node:20
    container_name: agendify-frontend
    working_dir: /app
    ports:
      - "5173:5173"
    volumes:
      - ./proyecto-frontend-PlapStudio:/app
      - frontend_node_modules:/app/node_modules
    command: >
      sh -c "
        npm install &&
        npm run dev -- --host 0.0.0.0
      "
    environment:
      - TZ=America/Argentina/Buenos_Aires
      - VITE_GOOGLE_CLIENT_ID=${VITE_GOOGLE_CLIENT_ID:-}
    depends_on:
      - backend
    restart: unless-stopped

  postgres:
    image: postgres:15
    container_name: agendify-postgres
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=db_agendify
      - POSTGRES_USER=agendify
      - POSTGRES_PASSWORD=agendify
      - TZ=America/Argentina/Buenos_Aires
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U agendify -d db_agendify"]
      interval: 5s
      timeout: 5s
      retries: 10
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  n8n:
    image: n8nio/n8n:latest
    container_name: agendify-n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=0.0.0.0
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - TZ=America/Argentina/Buenos_Aires
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

volumes:
  gradle_cache:
  frontend_node_modules:
  postgres_data:
  n8n_data:
```
