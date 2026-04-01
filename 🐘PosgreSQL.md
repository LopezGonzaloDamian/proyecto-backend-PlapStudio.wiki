
<img width="537" height="555" alt="image" src="https://github.com/user-attachments/assets/402103b3-05a0-4764-9760-11ff67b41af4" />

# Integración de PostgreSQL en el proyecto

## Introducción

En el sistema de gestión de turnos, PostgreSQL se utilizará como base de datos principal para almacenar toda la información relevante del sistema.

El objetivo es contar con un almacenamiento persistente que permita guardar y consultar datos de forma confiable, manteniendo la consistencia entre clientes y especialista.

---

## Rol de PostgreSQL en el sistema

PostgreSQL será el componente encargado de persistir la información del sistema.

Cada vez que un usuario:

* se registra
* consulta turnos disponibles
* realiza una reserva
* paga una seña
* cancela un turno

el backend interactuará con PostgreSQL para guardar o recuperar datos.

De esta forma, el sistema no depende de datos en memoria, sino de una base de datos centralizada.

---

## Estructura de integración

La integración con PostgreSQL se plantea en cuatro niveles:

### 1. Base de datos

PostgreSQL almacena las tablas del sistema, como:

* clientes
* especialista
* servicios
* turnos
* reservas
* pagos

Permite modelar relaciones entre entidades (por ejemplo, un cliente puede tener múltiples reservas).

---

### 2. Backend (Kotlin)

El backend será responsable de conectarse a PostgreSQL.

Su función es:

* recibir solicitudes del frontend
* consultar la base de datos
* procesar la lógica del sistema
* devolver respuestas

---

### 3. Repositorios

Los repositorios son la capa que interactúa directamente con la base de datos.

Se encargan de:

* guardar información
* buscar registros
* actualizar datos
* eliminar datos

Actúan como intermediarios entre la base de datos y la lógica del sistema.

---

### 4. Servicios

Los servicios contienen la lógica de negocio del sistema.

Por ejemplo:

* verificar si un turno está disponible
* crear una reserva
* cambiar el estado de una reserva
* validar reglas del sistema

Los servicios utilizan los repositorios para acceder a los datos.

---

## Entidades principales en PostgreSQL

Las principales entidades que se almacenarán en la base de datos son:

* **Cliente**
* **Especialista**
* **Servicio**
* **Turno**
* **Reserva**
* **Pago**

Estas entidades permiten representar la información necesaria del sistema y sus relaciones.

Ejemplo:

* un especialista tiene muchos turnos
* un cliente puede tener varias reservas
* una reserva puede tener un pago asociado

---

## Caso de uso: Reserva de turno con seña

### Nombre

Reserva de turno con confirmación mediante seña

---

### Objetivo

Permitir que un cliente reserve un turno disponible y que la reserva quede registrada en la base de datos.

---

### Actores

* Cliente
* Sistema
* Especialista

---

### Flujo principal

1. El cliente accede al perfil del especialista.
2. El sistema consulta en PostgreSQL los turnos disponibles.
3. El cliente selecciona un turno.
4. El sistema verifica que el turno siga disponible.
5. Se crea una reserva en la base de datos.
6. La reserva queda en estado **pendiente de pago**.
7. El cliente realiza el pago de la seña.
8. El sistema actualiza la reserva a estado **confirmada**.
9. El especialista visualiza el turno en su agenda.

---

### Información almacenada en PostgreSQL

Durante este proceso, se registran:

* datos del cliente
* turno seleccionado
* reserva creada
* estado de la reserva
* pago asociado

Esto permite mantener un registro completo y consistente del sistema.

---

## Explicación general de funcionamiento

El flujo completo del sistema se basa en la interacción entre:

* el frontend (interfaz del usuario)
* el backend (lógica del sistema)
* PostgreSQL (almacenamiento de datos)

Cada acción del usuario genera una operación en la base de datos, garantizando que:

* los turnos no se dupliquen
* las reservas tengan un estado claro
* los pagos estén registrados
* la información sea consistente

---

## Conclusión

La integración de PostgreSQL permite:

* almacenar la información de forma persistente
* mantener consistencia en los datos
* estructurar correctamente las relaciones del sistema
* soportar el crecimiento del proyecto

Es una solución adecuada para este tipo de sistema, donde existen múltiples relaciones entre entidades y operaciones que requieren integridad de datos.

---

# Descarga oficial

#### PostgreSQL puede descargarse desde su sitio oficial:  [👉PosgreSQL](https://www.postgresql.org/download/)

#### Desde allí se puede seleccionar el sistema operativo (Windows, Linux o macOS) y acceder al instalador correspondiente.
#### Al finalizar, se instala también **pgAdmin**, una herramienta visual para gestionar la base de datos.