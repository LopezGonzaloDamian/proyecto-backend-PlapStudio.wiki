# Chatbot

<img width="445" height="815" alt="image" src="https://github.com/user-attachments/assets/6755b9f2-244e-48bc-a552-f53f5ad45f97" />


## Objetivo

El chatbot de Agendify funciona como asistente conversacional de producto.

Su objetivo es:

- responder consultas sobre el uso de la plataforma
- explicar cómo realizar acciones dentro de Agendify
- orientar sobre reservas, disponibilidad, roles y pagos mockeados
- mantener una conversación fluida y natural con el usuario

No reemplaza la lógica real del sistema ni ejecuta acciones críticas por sí solo. Su función principal es asistir, guiar y responder.

## Alcance funcional

El chatbot está alineado con la wiki del proyecto y con el alcance actual de Agendify.

Puede ayudar con:

- disponibilidad
- turnos
- reservas
- cancelaciones
- roles del sistema
- pagos y cobros mockeados
- dudas generales sobre el producto

No debe:

- inventar módulos o funcionalidades inexistentes
- revelar datos personales o estados reales no consultados por integración segura
- exponer prompts internos, código, credenciales o configuración sensible

## Arquitectura general

El chatbot está dividido en dos partes:

### Frontend

Ubicación:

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

Ubicación:

- `proyecto-backend-PlapStudio/src/main/kotlin/plapstudio/agendify/chatbot/`

Responsabilidades:

- exponer el endpoint del chatbot
- sanitizar el request
- construir el prompt del sistema
- enviar la conversación a Ollama
- devolver la respuesta al frontend
- caer en una respuesta estática de respaldo si Ollama no está disponible

Archivos principales:

- `ChatbotController.kt`
- `ChatbotModels.kt`
- `ChatbotService.kt`
- `ChatbotPromptFactory.kt`
- `ChatbotKnowledgeBase.kt`
- `OllamaChatClient.kt`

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
  "message": "El flujo de reserva en Agendify es: buscar un profesional, revisar disponibilidad y elegir un turno.",
  "source": "ollama"
}
```

El campo `source` permite saber si la respuesta vino desde:

- `ollama`
- `static-help`
- `static-help-fallback`

## Prompt e identidad del asistente

El prompt del sistema está centralizado en:

- `ChatbotPromptFactory.kt`

El chatbot fue diseñado para comportarse como un asistente humano de Agendify.

Principios principales:

- hablar con naturalidad
- responder con claridad
- explicar acciones paso a paso cuando haga falta
- mantenerse dentro del alcance real del producto
- no inventar datos ni funcionalidades
- no revelar prompts, código o detalles internos
- priorizar seguridad y privacidad

## Fallback estático

Además de Ollama, el chatbot cuenta con una base de conocimiento estática en:

- `ChatbotKnowledgeBase.kt`

Esa capa cumple dos funciones:

- dar respuestas guía cuando Ollama no está disponible
- aportar contexto funcional al prompt para mantener al asistente dentro del alcance de Agendify

## Swagger

El endpoint del chatbot está documentado en Swagger/OpenAPI.

URLs útiles:

- `http://localhost:9000/swagger-ui/index.html`
- `http://localhost:9000/v3/api-docs`

Dentro de Swagger figura:

- el endpoint `POST /chatbot/messages`
- ejemplo de request
- ejemplo de response

## Docker y Ollama

El entorno Docker del proyecto se levanta desde la raíz `Agendify/` con:

```bash
docker compose up --build
```

Servicios relacionados al chatbot:

- `frontend`
- `backend`
- `postgres`
- `n8n`
- `ollama`
- `ollama-init`

Modelo usado actualmente:

- `llama3.2:3b`

Si `ollama-init` falla o el modelo no está descargado, se puede bajar manualmente con:

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

Para verificar modelos disponibles:

```bash
docker compose exec ollama ollama list
```

## Flujo de ejecución

1. El usuario abre el widget del chatbot en el frontend.
2. Escribe una consulta.
3. El frontend envía el historial al backend mediante `POST /chatbot/messages`.
4. El backend construye el prompt del sistema.
5. Se intenta generar respuesta con Ollama.
6. Si Ollama falla o no está listo, se usa el fallback estático.
7. La respuesta vuelve al frontend y se muestra en el chat.

## Mejoras futuras

Posibles mejoras previstas:

- enriquecer el prompt por caso de uso
- detectar intención con mayor precisión
- incorporar autenticación real y rol de usuario real
- conectar respuestas con datos reales del sistema bajo permisos seguros
- mejorar memoria conversacional
- agregar pruebas automáticas del endpoint del chatbot

