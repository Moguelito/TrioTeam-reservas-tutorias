# Requisitos y boceto (T1)

Proyecto: reservas de tutorías. Equipo: Christopher Miguel Ramirez, Yaniel Torres y Eliel Pacheco Gonzalez.

Es un prototipo educativo local con datos ficticios.

## Boceto

![Boceto a mano de la página con tres secciones: registrar persona, crear reserva y consultar o cancelar](boceto.jpg)

La página tiene tres secciones:

1. **Registrar persona:** campos de nombre y correo electrónico, un botón para registrar y un espacio para el mensaje de éxito o de error.
2. **Crear reserva:** selección de persona, tutor, fecha futura, hora y motivo, un botón para reservar y un espacio para la confirmación o el conflicto.
3. **Consultar y cancelar:** un filtro por tutor con la opción "Todos", la lista de reservas con un botón para cancelar cada una, el resumen del día y un mensaje cuando el filtro no encuentra reservas.

## Historia de usuario

Como persona operadora, quiero reservar un tutor para un estudiante en una hora disponible, para evitar asignaciones duplicadas.

**Criterios de aceptación**

- Se guarda una fila nueva en la tabla de reservas.
- La aplicación muestra una confirmación.
- La hora reservada queda bloqueada para ese tutor.

## Flujo de una reserva

1. La persona completa el formulario en el navegador.
2. JavaScript envía los datos con `fetch` en formato JSON.
3. Una ruta de Flask recibe la solicitud.
4. Flask valida los datos.
5. SQLAlchemy abre una transacción.
6. Se hace un INSERT en la base de datos.
7. La API responde con el estado 201.
8. El navegador actualiza la lista y el resumen del día.

Si hay un error, la respuesta interrumpe el guardado y explica qué se debe corregir. Si la hora ya está ocupada, la respuesta es 409.

## Reglas del negocio

- Los bloques duran 60 minutos y comienzan entre las 08:00 y las 16:00, hora de Puerto Rico.
- Se puede reservar desde hoy hasta 30 días hacia adelante.
- Un tutor no puede tener dos reservas a la misma hora.
- Una persona no puede tener dos reservas a la misma hora.
- El correo se limpia de espacios, se pasa a minúsculas y es único.
- Cada reserva lleva un motivo ficticio.

## Estados de la API

| Estado | Significado |
|---|---|
| 201 | Se creó el registro |
| 204 | Se canceló la reserva |
| 400 | Datos inválidos |
| 404 | No se encontró el recurso |
| 409 | Conflicto, como una hora ocupada o un correo repetido |

## Responsabilidad de cada capa

| Capa | Responsabilidad |
|---|---|
| HTML y CSS | Presentan la información y los formularios |
| JavaScript | Responde a las acciones de la persona y envía solicitudes |
| Flask | Expone las rutas y valida los datos |
| SQLAlchemy | Conecta las clases de Python con las tablas |
| MySQL | Guarda los datos y bloquea duplicados con restricciones |

## Fuera del alcance

Inicio de sesión, pagos, notificaciones y datos reales de estudiantes.
