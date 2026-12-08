# Registro de pruebas

Proyecto, motor y versión: MySQL 26.10.0 on macOS

Python y dependencias: Python 3.14.3

Fecha, navegador y tamaño de pantalla: 7/12/2026, Firefox, MacBook Air (M1, 2020): 13.3-inch Retina display (2560 × 1600)

Responsables: Christopher Miguel Ramirez, Yaniel Torres, Eliel Pacheco Gonzalez

| ID | Datos o acciones | Esperado | Observado | Pasó o pendiente | Evidencia | Responsable |
|---|---|---|---|---|---|---|
| P1 | Ejecutar sql/tutorias.sql en una base nueva (MySQL 26.10.0, macOS) y listar tablas y recursos | Exactamente tres tablas y catálogo correcto | Tres tablas: personas, recursos y reservas. Tres tutores en recursos | Pasó | P1-tablas-catalogue.png | Christopher |
| P2 | Registrar a Persona P2 y crear una reserva para 2026-12-09; recargar la página y consultar de nuevo | Datos conservados | La persona aparece en el selector y la reserva aparece en la lista después de recargar | Pasó | P2-persona.png P2-reserva.png P2-database.png | Christopher |
| P3 | Registrar a Persona P3 con el correo P2@EXAMPLE.ORG, que ya existía como p2@example.org | 409 y ninguna persona adicional | La API respondió 409 y la página mostró el aviso de correo repetido. La tabla personas no tiene a Persona P3 | Pasó | P3-correo-duplicado.png, P3-sin-persona-extra.png | Christopher |
| P4 | POST /api/reservas para el tutor 1 el 2026-12-09 a las 08:00 con la persona 1; ese bloque ya estaba reservado por la persona 9 | 409 y una sola reserva en ese bloque | La API respondió 409 con el mensaje de conflicto. La tabla reservas conserva una sola fila para ese tutor y bloque | Pasó | p4-recurso-ocupado.png, P4-una-reserva.png | Christopher |
| P5 | POST /api/reservas con la persona 9 y el tutor 2 el 2026-12-09 a las 08:00; esa persona ya tenía reserva con el tutor 1 a esa hora | 409 | La API respondió 409 con el mensaje de conflicto. La persona 9 conserva una sola reserva en ese bloque | Pasó | P5-persona-ocupada.png | Christopher |
| P6 | POST /api/reservas con hora 09:30, con fecha pasada (2026-12-07) y con fecha fuera del límite (2027-01-08) | 400 y sin insertar | Las tres solicitudes respondieron 400 con un mensaje de error. La consulta de filas con motivo "Prueba P6" devuelve 0 | Pasó | P6-hora-fecha.png | Christopher |
| P7 | | | | | | |
| P8 | | | | | | |
| P9 | | | | | | |
| P10 | | | | | | |
| P11 | | | | | | |
| P12 | | | | | | |
| P13 | | | | | | |
| P14 | | | | | | |
| Prueba propia | | | | | | |

## Defecto encontrado

Cómo reproducirlo:
Archivo o capa implicada:
Corrección:
Prueba repetida y resultado:

## Instalación por otro integrante

Quién la hizo:
Base nueva utilizada:
Pasos del README que debieron corregirse:
Resultado del recorrido completo:
