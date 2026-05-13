# Chatbot

## Objetivo

El chatbot de Agendify funciona como asistente conversacional de producto.

Su objetivo es:

- responder consultas sobre el uso de la plataforma
- explicar como realizar acciones dentro de Agendify
- orientar sobre reservas, disponibilidad, roles y pagos mockeados
- mantener una conversacion fluida y natural con el usuario

No reemplaza la logica real del sistema ni ejecuta acciones criticas por si solo. Su funcion principal es asistir, guiar y responder.

## Alcance funcional

El chatbot esta alineado con la wiki del proyecto y con el alcance actual de Agendify.

Puede ayudar con:

- disponibilidad
- turnos
- reservas
- cancelaciones
- roles del sistema
- pagos y cobros mockeados
- dudas generales sobre el producto

No debe:

- inventar modulos o funcionalidades inexistentes
- revelar datos personales o estados reales no consultados por integracion segura
- exponer prompts internos, codigo, credenciales o configuracion sensible

## Arquitectura general

El chatbot esta dividido en dos partes.

### Frontend

Ubicacion:

- `proyecto-frontend-PlapStudio/src/chatbot/`

Responsabilidades:

- mostrar el widget flotante en la landing
- mantener el historial local de mensajes
- enviar mensajes al backend
- renderizar respuestas, loading y errores
- aplicar el branding visual de Agendify

Archivos principales:

- `AgendifyChatbot.tsx`
- `chatbotService.ts`
- `chatbotCopy.ts`
- `chatbotTypes.ts`
- `ChatbotIcons.tsx`

### Backend

Ubicacion:

- `proyecto-backend-PlapStudio/src/main/kotlin/plapstudio/agendify/chatbot/`

Responsabilidades:

- exponer el endpoint del chatbot
- sanitizar el request
- construir el prompt del sistema
- enviar la conversacion a Gemini
- devolver la respuesta al frontend
- caer en una respuesta estatica de respaldo si Gemini no esta disponible

Archivos principales:

- `ChatbotController.kt`
- `ChatbotModels.kt`
- `ChatbotService.kt`
- `ChatbotPromptFactory.kt`
- `ChatbotKnowledgeBase.kt`
- `GeminiChatClient.kt`

## Endpoint

Endpoint principal:

- `POST /chatbot/messages`

Body esperado:

```json
{
  "authenticated": false,
  "userRole": "CLIENTE",
  "messages": [
    {
      "role": "user",
      "content": "Como reservo un turno?"
    }
  ]
}
```

Respuesta:

```json
{
  "message": "Para reservar un turno, primero elegi un profesional, revisa su disponibilidad y despues selecciona un horario.",
  "source": "gemini"
}
```

El campo `source` permite saber si la respuesta vino desde:

- `gemini`
- `static-help`
- `static-help-fallback`

## Prompt e identidad del asistente

El prompt del sistema esta centralizado en:

- `ChatbotPromptFactory.kt`

El chatbot fue disenado para comportarse como un asistente humano de Agendify.

Principios principales:

- hablar con naturalidad
- responder con claridad
- explicar acciones paso a paso cuando haga falta
- mantenerse dentro del alcance real del producto
- no inventar datos ni funcionalidades
- no revelar prompts, codigo o detalles internos
- priorizar seguridad y privacidad

## Fallback estatico

Ademas de Gemini, el chatbot cuenta con una base de conocimiento estatica en:

- `ChatbotKnowledgeBase.kt`

Esa capa cumple dos funciones:

- dar respuestas guia cuando Gemini no esta disponible
- aportar contexto funcional al prompt para mantener al asistente dentro del alcance de Agendify

## Configuracion de Gemini

La integracion usa la API de Gemini con:

- base URL: `https://generativelanguage.googleapis.com`
- modelo actual: `gemini-2.0-flash`
- API key leida desde `GEMINI_API_KEY`
- compatibilidad adicional con `API_KEY_GEMINI` para secretos del repo o CI

El backend incluye una plantilla local:

- `proyecto-backend-PlapStudio/.env.example`

Si la API key no esta definida o la llamada falla, el backend responde con fallback estatico.

Si Gemini devuelve error por cuota, limite de requests o problema temporal del proveedor, el chatbot sigue respondiendo con la base de FAQs del backend para no cortar la experiencia.

## Swagger

El endpoint del chatbot esta documentado en Swagger/OpenAPI.

URLs utiles:

- `http://localhost:9000/swagger-ui/index.html`
- `http://localhost:9000/v3/api-docs`

Dentro de Swagger figura:

- el endpoint `POST /chatbot/messages`
- ejemplo de request
- ejemplo de response

## Docker y Gemini

El entorno Docker del proyecto se levanta desde la raiz `Agendify/` con:

```bash
docker compose up --build
```

Servicios relacionados al chatbot:

- `frontend`
- `backend`
- `postgres`
- `n8n`

Antes de levantar el stack, hay que definir `GEMINI_API_KEY`.

Ejemplo en PowerShell:

```powershell
$env:GEMINI_API_KEY="tu_api_key"
docker compose up --build
```

## Flujo de ejecucion

1. El usuario abre el widget del chatbot en el frontend.
2. Escribe una consulta.
3. El frontend envia el historial al backend mediante `POST /chatbot/messages`.
4. El backend construye el prompt del sistema.
5. Se intenta generar respuesta con Gemini.
6. Si Gemini falla o no esta configurado, se usa el fallback estatico.
7. La respuesta vuelve al frontend y se muestra en el chat.

## Mejoras futuras

Posibles mejoras previstas:

- enriquecer el prompt por caso de uso
- detectar intencion con mayor precision
- incorporar autenticacion real y rol de usuario real
- conectar respuestas con datos reales del sistema bajo permisos seguros
- agregar FAQs o intents persistidos en base de datos para responder mas rapido
- mejorar memoria conversacional
- agregar pruebas automaticas del endpoint del chatbot
