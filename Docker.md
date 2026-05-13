# Entorno Docker - Agendify

El entorno Docker del proyecto se levanta desde la carpeta raiz del workspace, donde conviven los componentes principales:

```
Proyecto/
|-- docker-compose.yml
|-- proyecto-backend-PlapStudio/
`-- proyecto-frontend-PlapStudio/
```

Archivo principal:

- `docker-compose.yml`

## Objetivo

Este `docker-compose.yml` levanta el entorno de desarrollo completo de Agendify con los servicios necesarios para ejecutar:

- frontend
- backend
- base de datos
- n8n
- chatbot conectado a Gemini

## Requisito para Gemini

El chatbot usa Gemini por API. Antes de levantar el stack completo, hay que definir la variable de entorno `GEMINI_API_KEY`.

El backend tambien acepta `API_KEY_GEMINI` como nombre alternativo cuando la key viene de secretos del repo o integraciones de CI.

En PowerShell:

```powershell
$env:GEMINI_API_KEY="tu_api_key"
docker compose up --build
```

Alternativamente, se puede crear un archivo `.env` en `proyecto-backend-PlapStudio/` a partir de `.env.example`.

Si la API key no esta disponible, el backend igualmente levanta, pero el chatbot responde con fallback estatico.

Si Gemini responde con error de cuota o limite temporal, el backend tambien cae automaticamente al fallback estatico.

## Servicios

### `backend` - API Spring Boot

- Imagen: `gradle:8.8-jdk21`
- Monta el codigo desde `./proyecto-backend-PlapStudio`
- Ejecuta `gradle bootRun --args='--spring.profiles.active=docker'`
- Expone la API en `localhost:9000`
- Usa el perfil `docker`
- Depende de `postgres` y `n8n`
- Usa cache de Gradle en el volumen `gradle_cache`

Configuraciones relevantes:

- base de datos en `postgres:5432`
- webhook de n8n en `http://n8n:5678/webhook-test/turno-confirmado`
- Gemini en `https://generativelanguage.googleapis.com`
- modelo configurado: `gemini-2.0-flash`
- API key tomada desde `GEMINI_API_KEY`

### `frontend` - Cliente Vite

- Imagen: `node:20`
- Monta `./proyecto-frontend-PlapStudio` en `/app`
- Ejecuta `npm install` y luego `npm run dev -- --host 0.0.0.0`
- Expone la app en `localhost:5173`
- Depende del backend
- Usa el volumen `frontend_node_modules`

### `postgres` - Base de datos

- Imagen: `postgres:15`
- Base: `db_agendify`
- Usuario: `agendify`
- Password: `agendify`
- Expone Postgres en `localhost:5432`
- Usa el volumen `postgres_data`
- Tiene healthcheck con `pg_isready`

### `n8n` - Automatizaciones

- Imagen: `n8nio/n8n:latest`
- Expone la UI en `localhost:5678`
- Usa el volumen `n8n_data`
- Se mantiene disponible para flujos y automatizaciones externas al chatbot

## Relacion con el chatbot

El chatbot depende del stack Docker para frontend, backend y base de datos, y usa Gemini como proveedor de IA.

Flujo:

1. El usuario interactua con el widget del frontend.
2. El frontend llama al backend en `POST /chatbot/messages`.
3. El backend arma el prompt del sistema con el contexto de Agendify y el rol del usuario.
4. El backend consulta Gemini.
5. Si Gemini responde, el campo `source` sera `gemini`.
6. Si Gemini no esta disponible o falta `GEMINI_API_KEY`, el backend usa fallback estatico y `source` sera `static-help-fallback`.

## Volumenes

- `gradle_cache`
- `frontend_node_modules`
- `postgres_data`
- `n8n_data`

## Puertos resumidos

| Servicio   | URL / Puerto                                |
|------------|---------------------------------------------|
| Frontend   | http://localhost:5173                       |
| Backend    | http://localhost:9000                       |
| Swagger UI | http://localhost:9000/swagger-ui/index.html |
| OpenAPI    | http://localhost:9000/v3/api-docs           |
| n8n        | http://localhost:5678                       |
| Postgres   | localhost:5432                              |

## Uso util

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

## Archivo `.env`

El backend incluye un archivo de ejemplo:

- `proyecto-backend-PlapStudio/.env.example`

Contenido:

```env
GEMINI_API_KEY=
```

Si se prefiere manejar la API key por archivo local en vez de setearla en la terminal, se puede copiar esa plantilla a `.env` y completar el valor.

## Archivo `docker-compose.yml`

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
      - INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL=http://n8n:5678/webhook-test/turno-confirmado
      - AGENDIFY_CHATBOT_GEMINI_ENABLED=true
      - AGENDIFY_CHATBOT_GEMINI_BASE_URL=https://generativelanguage.googleapis.com
      - AGENDIFY_CHATBOT_GEMINI_MODEL=gemini-2.0-flash
      - GEMINI_API_KEY=${GEMINI_API_KEY:-}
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
