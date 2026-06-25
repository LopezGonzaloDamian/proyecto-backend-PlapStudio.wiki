# Estructura del proyecto

La estructura actual del backend refleja modulos funcionales y soporte transversal para auth, chatbot y manejo de errores.

```text
src/
`- main/
   |- kotlin/plapstudio/agendify/
   |  |- AgendifyApplication.kt
   |  |- auth/                  # Contexto, token propio, interceptor, guards, Google login, password hashing
   |  |- bootstrap/             # Datos iniciales para desarrollo
   |  |- chatbot/               # Endpoint, servicio, prompts y cliente Gemini/Ollama historico
   |  |- controller/            # Endpoints REST
   |  |- domain/                # Entidades JPA, enums y embeddables
   |  |- dto/                   # Requests/responses y mapper a DTOs
   |  |- errors/                # Excepciones de negocio y handler HTTP
   |  |- repository/            # Repositorios Spring Data JPA
   |  `- service/               # Logica de negocio por modulo
   `- resources/
      |- application.yml
      `- static/

src/
`- test/
   |- kotlin/plapstudio/agendify/
   |  |- IntegrationTestSupport.kt
   |  |- AuthIntegrationTest.kt
   |  |- AgendaSecurityValidationIntegrationTest.kt
   |  |- TurnoAuthorizationIntegrationTest.kt
   |  `- ReservaFlowIntegrationTest.kt
   `- resources/
      `- application-test.yml
```

## Modulos principales

- `auth`: login tradicional, login con Google, seleccion/activacion de rol y autorizacion por token.
- `agendas`: configuracion horaria, excepciones y consulta de slots.
- `turnos`: reserva, actualizacion, cancelacion e historial.
- `asistentes`: asociacion profesional-asistente y gestion delegada.
- `favoritos`: guardado rapido de profesionales por cliente.
- `resenas`: reseñas posteriores al turno.
- `notificaciones`: avisos in-app.
- `chatbot`: respuestas guiadas sobre uso de Agendify y fallback conversacional.

## Reglas practicas

- Los controladores exponen HTTP y delegan validaciones de negocio a servicios.
- Los DTOs concentran validacion declarativa de payloads.
- `AuthGuard` define permisos finos por usuario, rol, agenda, turno y asignacion.
- Los tests de integracion usan `MockMvc` + H2 para validar seguridad y endpoints reales.
