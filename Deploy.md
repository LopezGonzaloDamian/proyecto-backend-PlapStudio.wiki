# Deploy en Render — Agendify

Documentación del despliegue del proyecto en [Render](https://render.com). Cubre backend, frontend, base de datos y la integración de notificaciones por email vía n8n + Brevo.

> **Nota sobre secretos:** ninguna API key, contraseña ni token va en este documento ni en el repo. Todos se cargan como *Environment Variables* en el panel de Render (o dentro de n8n). Acá se listan solo los **nombres** de las variables.

---

## Arquitectura de servicios

```
┌─────────────┐        ┌──────────────┐        ┌─────────────┐
│  Frontend   │  HTTPS │   Backend    │  JDBC  │  Postgres   │
│ Static Site │ ─────▶ │ Web Service  │ ─────▶ │  (Render)   │
│  (Vite)     │        │ (Docker/JVM) │        └─────────────┘
└─────────────┘        └──────┬───────┘
                              │ POST webhook (HTTPS)
                              ▼
                       ┌──────────────┐   HTTPS API   ┌──────────┐
                       │     n8n      │ ────────────▶ │  Brevo   │ ─▶ inbox
                       │ Web Service  │               │ (email)  │
                       │  (Docker)    │               └──────────┘
                       └──────────────┘
```

Cada componente (backend, frontend) vive en **su propio repositorio** de GitHub, y Render redeploya automáticamente en cada push a la rama configurada.

---

## 1. Backend (Web Service — Docker)

### Cambios en el código
- **`Dockerfile`** (nuevo): build multi-stage — compila con `gradle:8.7-jdk21` (`gradle bootJar`) y corre sobre `eclipse-temurin:21-jre`.
- **`.dockerignore`** (nuevo): excluye `build/`, `.gradle/`, `.git/`, `.env`, etc. del contexto de build.
- **`application.yml`**: se agregó el perfil **`prod`**, que toma la datasource desde variables de entorno y bindea al puerto que inyecta Render:
  ```yaml
  spring:
    config:
      activate:
        on-profile: prod
    datasource:
      url: ${DB_URL}
      username: ${DB_USERNAME}
      password: ${DB_PASSWORD}
    jpa:
      hibernate:
        ddl-auto: update
  server:
    port: ${PORT:9000}
  ```
  El resto de la config (auth, Gemini, Google, n8n) se hereda del documento por defecto, que ya lee desde el entorno.
- **`.env.example`**: actualizado con todas las variables del deploy.

### Fixes de CI (GitHub Actions)
- **`ChatbotKnowledgeBaseTest`**: aserciones desactualizadas ajustadas al copy real (tildes en labels y mensaje de `secureReply`).
- **`.github/workflows/build.yml`**: el commit del badge de coverage (`EndBug/add-and-commit`) ahora corre **solo en `push`**, no en `pull_request` (evitaba el fallo de *detached HEAD*).

### Configuración en Render
| Campo | Valor |
|---|---|
| Tipo | Web Service |
| Runtime | Docker (autodetecta el `Dockerfile`) |
| Region | Misma que la base de datos |
| Puerto | Automático (`PORT`, leído por el perfil `prod`) |

---

## 2. Base de datos (Postgres — Render)

Instancia de PostgreSQL administrada por Render. Se crea **antes** que el backend.

- El backend se conecta usando el **hostname interno** (`dpg-...-a`), no el externo, por estar en la misma región (conexión privada, más rápida).
- Render entrega la URL como `postgresql://usuario:pass@host/db`; se reescribe al formato JDBC y se separa en tres variables:
  ```
  DB_URL=jdbc:postgresql://<hostname-interno>:5432/<database>
  DB_USERNAME=<username>
  DB_PASSWORD=<password>
  ```

---

## 3. Frontend (Static Site — Vite)

### Cambios en el código
- **`src/config/api.ts`**: la URL del backend estaba hardcodeada (`http://localhost:9000`). Ahora se parametriza:
  ```ts
  export const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:9000'
  ```
  En local usa el default; en Render toma `VITE_API_URL` en tiempo de build.
- **`.env.example`**: se agregó `VITE_API_URL`.

### CORS
No requirió cambios: los controllers del backend ya exponen `@CrossOrigin("*")`, por lo que aceptan llamadas desde el dominio del frontend.

### Configuración en Render
| Campo | Valor |
|---|---|
| Tipo | Static Site |
| Build Command | `npm ci && npm run build` |
| Publish Directory | `dist` |

### Rewrite para el routing del SPA
Como react-router hace routing del lado del cliente, se agrega una regla en **Redirects/Rewrites**:

| Source | Destination | Action |
|---|---|---|
| `/*` | `/index.html` | **Rewrite** |

Sin esto, entrar/refrescar en una ruta profunda (ej. `/turnos`) devuelve 404. Render sirve primero los archivos reales (JS/CSS/assets) y solo aplica el rewrite como fallback, así que no rompe los estáticos.

> **Importante:** las variables `VITE_*` se "hornean" en el build. Si se cambia `VITE_API_URL` o `VITE_GOOGLE_CLIENT_ID`, hay que **redeployar** el static site.

---

## 4. Notificaciones por email (n8n + Brevo)

### Contexto
En desarrollo local se usaba **Mailpit** (interceptor de mails de dev) levantado por `docker-compose`. En el deploy hay que enviar mails reales.

### Por qué NO se usó SMTP directo (Gmail)
Se intentó Gmail SMTP dentro de n8n y falló con `connect ENETUNREACH ...:465` (IPv6 inalcanzable) y timeouts. **Render no provee salida por IPv6 y filtra puertos SMTP salientes.** Conclusión: **SMTP no es viable desde Render**.

### Solución: Brevo por API HTTP
Se envían los mails mediante la API HTTP de **Brevo** (`POST https://api.brevo.com/v3/smtp/email`), que va por **HTTPS (443)** y no toca puertos SMTP. Free tier: 300 mails/día. Requiere verificar el *sender* en Brevo.

### Cambio en el workflow (`turno-confirmado.json`)
El workflow es: **Webhook → Edit Fields → (envío de mail) → Respond to Webhook**.
Se reemplazó el nodo **Send an Email (SMTP)** por un nodo **HTTP Request** que llama a Brevo:
- Method `POST`, URL `https://api.brevo.com/v3/smtp/email`
- Header `api-key: <BREVO_API_KEY>`
- Body JSON con `sender` (email verificado en Brevo), `to` (del payload del webhook), `subject` y `textContent` (el `mensaje` armado por el nodo Edit Fields).

### Payload que envía el backend al webhook
```json
{ "nombre", "mail", "profesional", "especialidad", "fecha_turno", "hora_turno" }
```

### Configuración en Render (n8n)
| Campo | Valor |
|---|---|
| Tipo | Web Service |
| Runtime | Docker — imagen `docker.io/n8nio/n8n:latest` |
| Instance | Free (sin persistencia) |

Variables de entorno de n8n:
```
N8N_HOST=<n8n>.onrender.com
N8N_PROTOCOL=https
N8N_PORT=10000
WEBHOOK_URL=https://<n8n>.onrender.com/
N8N_EDITOR_BASE_URL=https://<n8n>.onrender.com/
GENERIC_TIMEZONE=America/Argentina/Buenos_Aires
```

### Conexión backend → n8n
En el backend se setea la URL del webhook **de producción**:
```
INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL=https://<n8n>.onrender.com/webhook/turno-confirmado
```

---

## 5. Variables de entorno por servicio

### Backend (Web Service)
| Variable | Descripción |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `DB_URL` | JDBC de Postgres (`jdbc:postgresql://host:5432/db`) |
| `DB_USERNAME` | Usuario de la DB |
| `DB_PASSWORD` | Password de la DB *(secreto)* |
| `GEMINI_API_KEY` | API key de Google Gemini (chatbot) *(secreto)* |
| `GOOGLE_CLIENT_ID` | Client ID de Google OAuth (login) |
| `AGENDIFY_AUTH_SECRET` | Secreto para firmar los tokens *(secreto)* |
| `AGENDIFY_BOOTSTRAP_ENABLED` | `true`/`false` — seed de datos al arrancar |
| `INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL` | URL del webhook de n8n |

### Frontend (Static Site)
| Variable | Descripción |
|---|---|
| `VITE_API_URL` | URL pública del backend (sin barra final) |
| `VITE_GOOGLE_CLIENT_ID` | Client ID de Google OAuth (mismo que el backend) |

### n8n (Web Service)
Ver tabla en la sección 4.

---

## 6. Limitaciones conocidas

- **n8n sin persistencia (free tier):** el disco es efímero. Ante cualquier reinicio/deploy se pierden la cuenta owner, el workflow, la credencial de Brevo y el estado *Active*. **Antes de cada demo** hay que: despertar el servicio, importar `turno-confirmado.json`, cargar la API key de Brevo y **activar** el workflow.
- **Cold start:** los servicios free se duermen tras inactividad. La primera llamada tras el sueño puede tardar 30-60s. El backend llama al webhook en modo *fire-and-forget* (`runCatching`), así que si n8n está dormido, esa confirmación puede no enviar el mail **pero no rompe la app**. Recomendado pre-calentar n8n antes de demostrar.
- **URL `.onrender.com`:** se asigna al crear el servicio y **no cambia** al renombrarlo. Para otra URL hay que recrear el servicio o usar un dominio propio.