# Entorno Docker — Agendify

El entorno Docker del proyecto se levanta desde la carpeta raíz:

- `C:\Users\lopez\OneDrive\Desktop\Agendify`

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

Este `docker-compose.yml` levanta el entorno de desarrollo completo de Agendify con todos los servicios necesarios para ejecutar:

- frontend
- backend
- base de datos
- n8n
- Ollama
- inicialización del modelo de IA

## Servicios

### `backend` — API Spring Boot

- Imagen: `gradle:8.8-jdk21`
- Monta el código desde `./proyecto-backend-PlapStudio`
- Ejecuta `gradle bootRun --args='--spring.profiles.active=docker'`
- Expone la API en `localhost:9000`
- Usa el perfil `docker`
- Depende de `postgres`, `n8n` y `ollama`
- Usa cache de Gradle en el volumen `gradle_cache`

Configuraciones relevantes:

- base de datos en `postgres:5432`
- webhook de n8n en `http://n8n:5678/webhook-test/turno-confirmado`
- Ollama en `http://ollama:11434`
- modelo configurado: `llama3.2:3b`

### `frontend` — Cliente Vite

- Imagen: `node:20`
- Monta `./proyecto-frontend-PlapStudio`
- Ejecuta `npm install` y luego `npm run dev -- --host 0.0.0.0`
- Expone la app en `localhost:5173`
- Depende del backend
- Usa el volumen `frontend_node_modules`

### `postgres` — Base de datos

- Imagen: `postgres:15`
- Base: `db_agendify`
- Usuario: `agendify`
- Password: `agendify`
- Expone Postgres en `localhost:5432`
- Usa el volumen `postgres_data`
- Tiene healthcheck con `pg_isready`

### `n8n` — Automatizaciones

- Imagen: `n8nio/n8n:latest`
- Expone la UI en `localhost:5678`
- Usa el volumen `n8n_data`
- Se mantiene disponible para flujos y automatizaciones externas al chatbot

### `ollama` — Motor local de IA

- Imagen: `ollama/ollama:latest`
- Expone el servicio en `localhost:11434`
- Usa el volumen `ollama_data`
- Es el servicio que genera respuestas del chatbot cuando el backend consulta IA real

### `ollama-init` — Descarga del modelo

- Imagen: `ollama/ollama:latest`
- Se ejecuta una sola vez
- Espera unos segundos y luego descarga el modelo:
  - `llama3.2:3b`

Si la descarga automática falla, se puede ejecutar manualmente:

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

Para verificar modelos disponibles:

```bash
docker compose exec ollama ollama list
```

Importante:

- el chatbot no usa IA real hasta que el modelo `llama3.2:3b` esté disponible en Ollama
- si `ollama-init` falla, el paso manual anterior pasa a ser obligatorio
- mientras el modelo no esté descargado, el backend responde con fallback estático

## Relación con el chatbot

El chatbot depende del stack Docker completo para funcionar en modo IA.

Flujo:

1. El usuario interactúa con el widget del frontend.
2. El frontend llama al backend en `POST /chatbot/messages`.
3. El backend arma el prompt del sistema.
4. El backend consulta a Ollama.
5. Si Ollama responde, el origen será `ollama`.
6. Si Ollama no está disponible o el modelo no está listo, el backend usa fallback estático.

## Volúmenes

- `gradle_cache`
- `frontend_node_modules`
- `postgres_data`
- `n8n_data`
- `ollama_data`

## Puertos resumidos

| Servicio    | URL / Puerto              |
|-------------|---------------------------|
| Frontend    | http://localhost:5173     |
| Backend     | http://localhost:9000     |
| Swagger UI  | http://localhost:9000/swagger-ui/index.html |
| OpenAPI     | http://localhost:9000/v3/api-docs |
| n8n         | http://localhost:5678     |
| Ollama      | http://localhost:11434    |
| Postgres    | localhost:5432            |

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

Ver logs del backend:

```bash
docker compose logs -f backend
```

Ver logs de Ollama:

```bash
docker compose logs -f ollama
```

Ver logs de inicialización del modelo:

```bash
docker compose logs ollama-init
```

Inicializar manualmente el modelo si hace falta:

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

Verificar modelos disponibles:

```bash
docker compose exec ollama ollama list
```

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
      - AGENDIFY_CHATBOT_OLLAMA_ENABLED=true
      - AGENDIFY_CHATBOT_OLLAMA_BASE_URL=http://ollama:11434
      - AGENDIFY_CHATBOT_OLLAMA_MODEL=llama3.2:3b
    depends_on:
      postgres:
        condition: service_healthy
      n8n:
        condition: service_started
      ollama:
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

  ollama:
    image: ollama/ollama:latest
    container_name: agendify-ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    restart: unless-stopped

  ollama-init:
    image: ollama/ollama:latest
    container_name: agendify-ollama-init
    entrypoint:
      - /bin/sh
      - -lc
    command: >
      sleep 8 &&
      export OLLAMA_HOST=http://ollama:11434 &&
      ollama pull llama3.2:3b
    depends_on:
      - ollama
    restart: "no"

volumes:
  gradle_cache:
  frontend_node_modules:
  postgres_data:
  n8n_data:
  ollama_data:
```
