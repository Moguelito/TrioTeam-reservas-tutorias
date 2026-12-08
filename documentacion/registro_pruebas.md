
# Registro de pruebas

Proyecto, motor y versión: MySQL 26.10.0 on macOS

Python y dependencias: Python 3.14.3

Fecha, navegador y tamaño de pantalla: 2026-12-06 al 2026-12-08, Firefox, MacBook Air (M1, 2020): 13.3-inch Retina display (2560 × 1600)

Responsables: Christopher Miguel Ramirez, Yaniel Torres, Eliel Pacheco Gonzalez

| ID | Datos o acciones | Esperado | Observado | Pasó o pendiente | Evidencia | Responsable |
|---|---|---|---|---|---|---|
| P1 | Ejecutar sql/tutorias.sql en una base nueva (MySQL 26.10.0, macOS) y listar tablas y recursos | Exactamente tres tablas y catálogo correcto | Tres tablas: personas, recursos y reservas. Al ejecutar la prueba había tres tutores; después se agregó un cuarto (Robin Vega, Física) y la página los lista a los cuatro | Pasó | [P1-tablas-catalogue.png](evidencias/P1-tablas-catalogue.png), [cuarto-tutor-pagina.png](evidencias/cuarto-tutor-pagina.png) | Christopher |
| P2 | Registrar a Persona P2 y crear una reserva para 2026-12-09; recargar la página y consultar de nuevo | Datos conservados | La persona aparece en el selector y la reserva aparece en la lista después de recargar | Pasó | [P2-persona.png](evidencias/P2-persona.png) [P2-reserva.png](evidencias/P2-reserva.png) [P2-database.png](evidencias/P2-database.png) | Christopher |
| P3 | Registrar a Persona P3 con el correo P2@EXAMPLE.ORG, que ya existía como p2@example.org | 409 y ninguna persona adicional | La API respondió 409 y la página mostró el aviso de correo repetido. La tabla personas no tiene a Persona P3 | Pasó | [P3-correo-duplicado.png](evidencias/P3-correo-duplicado.png), [P3-sin-persona-extra.png](evidencias/P3-sin-persona-extra.png) | Christopher |
| P4 | POST /api/reservas para el tutor 1 el 2026-12-09 a las 08:00 con la persona 1; ese bloque ya estaba reservado por la persona 9 | 409 y una sola reserva en ese bloque | La API respondió 409 con el mensaje de conflicto. La tabla reservas conserva una sola fila para ese tutor y bloque | Pasó | [P4-una-reserva.png](evidencias/P4-una-reserva.png) | Christopher |
| P5 | POST /api/reservas con la persona 9 y el tutor 2 el 2026-12-09 a las 08:00; esa persona ya tenía reserva con el tutor 1 a esa hora | 409 | La API respondió 409 con el mensaje de conflicto. La persona 9 conserva una sola reserva en ese bloque | Pasó | [P5-persona-ocupada.png](evidencias/P5-persona-ocupada.png) | Christopher |
| P6 | POST /api/reservas con hora 09:30, con fecha pasada (2026-12-07) y con fecha fuera del límite (2027-01-08) | 400 y sin insertar | Las tres solicitudes respondieron 400 con un mensaje de error. La consulta de filas con motivo "Prueba P6" devuelve 0 | Pasó | [P6-hora-fecha.png](evidencias/P6-hora-fecha.png) | Christopher |
| P7 | POST /api/reservas con motivo vacío, con persona_id 9999 y con un cuerpo JSON incompleto | 400 o 404 según el caso | Motivo vacío: 400. Persona inexistente: 404. JSON inválido: 400. El conteo de reservas no cambió (de 4 a 4) | Pasó | [P7-datos-invalidos.png](evidencias/P7-datos-invalidos.png) | Christopher |
| P8 | Crear una reserva futura (tutor 3, 2026-12-10, 12:00), cancelarla con DELETE y consultar de nuevo. También se canceló una desde el botón de la página | 204; bloque libre; conteo reducido | La cancelación respondió 204. El bloque de las 12:00 pasó de Ocupado a Disponible y el conteo volvió a 4. La página mostró el aviso de reserva cancelada | Pasó | [P8-created.png](evidencias/P8-created.png), [P8-cancel.png](evidencias/P8-cancel.png), [P8-deleted.png](evidencias/P8-deleted.png), [P8-after.png](evidencias/P8-after.png) | Christopher |
| P9 | Dos reservas el 2026-12-12 (tutores 1 y 2); cálculo a mano y consulta de /api/resumen; luego cancelar una y repetir | Conteos y porcentaje exactos | Con dos reservas: total 2, porcentaje 7.4 % de 27 bloques. Tras cancelar una: total 1, 3.7 %. El cálculo a mano coincide con la API. Con el cuarto tutor la capacidad pasó a 36 bloques: con 1 reserva el resumen muestra 2.8 % | Pasó | [P9-resumen-antes.png](evidencias/P9-resumen-antes.png), [P9-resumen-despues.png](evidencias/P9-resumen-despues.png), [resumen-36-bloques.png](evidencias/resumen-36-bloques.png) | Christopher |
| P10 | Recorrer la página con Tab y Enter, y revisarla con zoom del 200 % y ancho de 360 px en Firefox | Controles utilizables y foco visible | El foco se ve en cada control y se pudo crear una reserva solo con el teclado. Con zoom del 200 % y a 360 px no hay texto cortado ni desplazamiento horizontal | Pasó | [P10-teclado.png](evidencias/P10-teclado.png), [P10-zoom-200.png](evidencias/P10-zoom-200.png), [P10-360px.png](evidencias/P10-360px.png) | Christopher |
| P11 | Dos solicitudes POST /api/reservas enviadas a la vez con curl, para el tutor 3 el 2026-12-10 a las 15:00, con las personas 1 y 2 | Una 201 y otra 409; una sola fila | Una solicitud respondió 201 y la otra 409. La tabla reservas tiene una sola fila para ese bloque | Pasó | [P11-solicitudes-simultaneas.png](evidencias/P11-solicitudes-simultaneas.png) | Christopher |
| P12 | Rellenar el formulario de reserva, detener Flask con Ctrl+C y pulsar "Crear reserva" | Mensaje comprensible; datos del formulario conservados | La página mostró el aviso de que no hay conexión con Flask y los campos siguieron llenos. Al reiniciar Flask y repetir el envío, la reserva se creó una sola vez | Pasó | [P12-sin-conexion.png](evidencias/P12-sin-conexion.png) | Christopher |
| P13 | Crear una reserva con el motivo `<b>prueba</b>` para el 2026-12-15 y consultar la lista | Se ve literalmente; no se interpreta como HTML | La lista muestra el texto `<b>P13 prueba</b>` con las etiquetas visibles y sin negrita. La base de datos guarda el mismo texto | Pasó | [P13-texto-literal.png](evidencias/P13-texto-literal.png) | Christopher |
| P14 | Enviar una reserva en conflicto (409) y justo después una reserva válida, sin reiniciar Flask | 201; sesión utilizable tras rollback | La primera respondió 409 y la segunda 201. La tabla solo tiene la reserva válida | Pasó | [P14-recuperacion.png](evidencias/P14-recuperacion.png) | Christopher |
| Prueba propia | GET /api/disponibilidad con fecha fuera del límite de 30 días, con recurso_id=0 y sin recurso_id (test_disponibilidad_entradas_invalidas, escrita por el equipo en la T5) | Cada solicitud devuelve 400 | Las tres solicitudes devolvieron 400 y la prueba pasó (1 passed). La suite completa tiene 24 pruebas y todas pasan | Pasó | [prueba-propia.png](evidencias/prueba-propia.png) | Yaniel (autor), Christopher (ejecución) |

## Revisión cruzada

Ruta revisada: GET /api/disponibilidad, escrita por Yaniel (T5) y revisada por Christopher.
Cómo funciona: lee `fecha` y `recurso_id` de la URL. `entero` solo acepta dígitos desde el 1 y `fecha_valida` exige AAAA-MM-DD entre hoy y 30 días adelante. Un recurso inexistente devuelve 404.
Prueba propuesta para hacerla fallar: `recurso_id=1.5` y la fecha `2026-02-30`.
Esperado: 400 en las dos.
Observado: las dos solicitudes devolvieron 400.
Responsable: Christopher.
Corrección: ninguna.
Evidencia: [revision-cruzada.png](evidencias/revision-cruzada.png)

## Defecto encontrado

Ninguno encontrado

## Instalación por otro integrante

Quién la hizo: Eliel Pacheco Gonzalez (Windows, MariaDB con XAMPP). No participó en la configuración inicial hecha en macOS con MySQL por Christopher.

Base nueva utilizada: fullstack_tutorias, creada desde cero con sql/tutorias.sql en su computadora. No había una base anterior que borrar.

Pasos del README que debieron corregirse:
- Git no estaba instalado ("git is not recognized"). Hay que instalar Git y abrir una terminal nueva antes de clonar.
- El shell de XAMPP empieza en c:\xampp, así que `SOURCE sql/tutorias.sql` con ruta relativa falla. Hay que usar la ruta completa del archivo.
- `SHOW TABLES;` se escribió fuera del prompt de MariaDB. Hay que entrar primero con `mysql -u root` y luego usar `USE fullstack_tutorias;`.

Resultado del recorrido completo: instaló dependencias, creó las tres tablas, arrancó Flask en http://127.0.0.1:5000, registró una persona, creó la reserva #1, vio el conflicto y canceló. Evidencia: figuras 1 a 8 y 15 a 17 de su documento. Pendiente: repetirlo con el usuario limitado fullstack_app, porque usó root sin contraseña.
