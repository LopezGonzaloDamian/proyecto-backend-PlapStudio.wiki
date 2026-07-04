<img width="104" height="52" alt="image" src="https://github.com/user-attachments/assets/e950d29d-f162-4a10-8e7a-835e824854bc" />

### n8n dockerizado

* Se creó un contenedor con n8n para levantar en local.
* n8n permite autenticación mediante usuario/contraseña o API Key configurable.
* Se puede integrar fácilmente con otros servicios dentro de la misma red Docker.

---

### n8n self-hosted

Si se levanta n8n localmente o en servidor propio:

* Gratis
* Sin límite de workflows
* Sin límite de ejecuciones
* Sin costo por requests/webhooks

El único costo asociado es el uso de recursos de infraestructura (CPU, memoria, red) donde se ejecute.

---

### Integración vía Webhooks

* n8n permite crear **webhooks HTTP** que reciben peticiones `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, etc.

* Esto permite que un backend (por ejemplo en Spring Boot) dispare workflows enviando requests HTTP.

* Si el backend y n8n están en la misma red Docker, la comunicación se puede hacer directamente por nombre de servicio (ej: `http://n8n:5678/webhook/...`).

<img width="1331" height="525" alt="Image" src="https://github.com/user-attachments/assets/ac5fe45d-c6f6-48ba-a801-ecb76cac73d1" />

---

### Respuesta del workflow

* n8n permite configurar el webhook para:

  * responder inmediatamente
  * o esperar a que el workflow termine y devolver un resultado

Esto permite devolver estados como:

* success: ejecución correcta
* error: fallo en el workflow

<img width="1331" height="525" alt="Image" src="https://github.com/user-attachments/assets/685414dc-c015-4932-b940-9c193311d7ef" />

---

### Conclusión arquitectónica

Es totalmente viable desacoplar workflows en n8n y mantener el backend más limpio, delegando:

* automatizaciones
* integraciones externas
* notificaciones

---

### Ejemplo de uso

Cuando un usuario reserva un turno:

* enviar mail de confirmación
* recomendar profesionales o productos
* ejecutar integraciones externas

---

### Flujo recomendado

* Frontend: usuario realiza acción (ej: reservar turno)
* Backend:

  * valida y **persiste la operación en base de datos**
  * envía un request a n8n (webhook)
* n8n:

  * ejecuta el workflow (emails, integraciones, etc.)
* Backend:

  * responde al frontend independientemente del resultado del workflow

---
### Ejemplo de Workflow
<img width="883" height="205" alt="image" src="https://github.com/user-attachments/assets/80a9ea37-62a6-445a-ad0b-b6f3d019a4e0" />

---

### Nota

El workflow en n8n debe considerarse como un proceso desacoplado (side-effect), no como parte crítica de la lógica de negocio principal.