# Bitácora del equipo

Proyecto elegido: C - Citas de tutoría (tutorías)
Integrantes y letras A B C: A = Christopher Miguel Ramirez, B = Yaniel Torres, C = Eliel Pacheco Gonzalez
Acuerdos de comunicación y revisión: Grupo de WhatsApp y Discord. Christopher revisa a Yaniel, Yaniel revisa a Eliel y Eliel revisa a Christopher. 

| Tarea | Responsable | Revisor | Esfuerzo previsto | Evidencia o archivo | Estado |
|---|---|---|---|---|---|
| T1 Requisitos y boceto | Christopher R. | Yaniel T. | 3 | documentacion/boceto.jpg (integrado) y documentacion/requisitos.md (PR #10 integrado) | Terminado |
| T2 Modelo y SQL | Yaniel T. | Christopher R. | 3 | codigo/sql/tutorias.sql con tres tablas y semillas. El cuarto tutor lo agregó Christopher en el PR #9 (integrado) | Terminado |
| T3 Configuración y conexión | Christopher R. | Yaniel T. | 3 | codigo/.env.example (PROYECTO=tutorias, DB_NAME=fullstack_tutorias), PR #1 integrado, la aplicación arranca y las pruebas pasan | Terminado |
| T4 Captura de personas | Yaniel T. | Christopher R. | 3 | PR #2 integrado, pruebas de personas y de JSON malformado en documentacion/pruebas.md | Terminado |
| T5 Disponibilidad | Yaniel T. | Christopher R. | 3 | PR #3 integrado, prueba propia test_disponibilidad_entradas_invalidas en codigo/tests/test_app.py | Terminado |
| T6 Crear reservas | Eliel P. | Yaniel T. | 3 | Evidencia de conflictos en documentacion/evidencia_eliel_t6-t9.docx | Terminado |
| T7 Formulario y accesibilidad | Eliel P. | Yaniel T. | 3 | Pruebas de teclado y zoom en documentacion/evidencia_eliel_t6-t9.docx | Terminado |
| T8 Integración AJAX | Eliel P. | Yaniel T. | 3 | codigo/static/app.js, documentacion/evidencia_eliel_t6-t9.docx | Terminado |
| T9 Listado y cancelación | Eliel P. | Yaniel T. | 3 | PR #5 integrado (filtro por tutor en index.html y app.js); mensajes del filtro en PR #6 integrado | Terminado |
| T10 Resumen y pruebas | Christopher R. | Yaniel T. | 3 | documentacion/registro_pruebas.md con P1 a P14 y evidencias (PR #7 y #15 integrados; #15 aprobado por Eliel) | Terminado |
| T11 Instalación y PowerPoint | Yaniel T. | Eliel P. | 3 | documentacion/README.md (PR #11 integrado) y presentacion/resumen.pdf | Terminado |
| T12 Guion y edición de video | Christopher R. | Yaniel T. | 3 | Guion escrito; video en YouTube (https://youtu.be/EwJDBPVyYnQ) y presentacion/transcripcion.txt | Terminado |

## Cierre de cada encuentro

Fecha: 2026-12-06
Terminado y comprobación que pasó: Se creó el repositorio del equipo y se clonó. Se instaló MySQL 26.10.0 en macOS, se ejecutó sql/tutorias.sql y SHOW TABLES mostró exactamente tres tablas (personas, recursos y reservas). La aplicación Flask arrancó en http://127.0.0.1:5000. Script SQL elegido: codigo/sql/tutorias.sql.
Bloqueo y mensaje observado: ERROR 1045 (28000) Access denied for user 'root'@'localhost'. Había un MySQL de Oracle ya instalado con una contraseña desconocida. Se resolvió restableciendo la contraseña de root.
Cambio acordado en la distribución: Ninguno.
Archivo y siguiente acción para retomar: codigo/.env.example y la prueba de /api/recursos.

Fecha: 2026-12-08
Terminado y comprobación que pasó: Pruebas manuales P1 a P14 con evidencia (registro_pruebas.md), 24 pruebas automáticas aprobadas, mensaje específico del filtro sin resultados, cuarto tutor, requisitos, decisión de UX y README, todo en pull requests.
Bloqueo y mensaje observado: Varios pull requests quedaron apuntando al repositorio del profesor en lugar del del equipo. Se cerró el PR del repositorio equivocado y se rehicieron con "compare across forks".
Cambio acordado en la distribución: Eliel asumió T6 a T9 y el filtro por tutor. Christopher asumió T10 a T12, el cuarto tutor y el README, para repartir el trabajo pendiente antes de la fecha de entrega. Yaniel mantuvo T4 y T5 y revisó los pull requests.
Archivo y siguiente acción para retomar: grabar el video, completar el PowerPoint, subir la evidencia de Eliel y etiquetar v1.0-entrega.

## Evidencia individual

Nombre: Christopher Miguel Ramirez
Código que implementé y decisión que tomé: Ajusté .env.example para el proyecto de tutorías (T3). Agregué el mensaje específico del filtro sin resultados y actualicé la explicación de la sección 3 (app.js e index.html). Agregué el cuarto tutor a tutorias.sql. Decisión: distinguir el caso de un tutor sin reservas del de un día sin reservas, para que la persona sepa qué hacer a continuación.
Contribución que revisé y observación realizada: Revisé y aprobé los pull requests #2 y #3 de Yaniel (T4 y T5). Corrí pytest en su rama antes de aprobar y los tests pasaron.
Conexión que puedo explicar entre dos capas: La clase Reserva de models.py se conecta con la tabla reservas, y sus dos restricciones únicas (recurso e inicio, persona e inicio) hacen que MySQL rechace los duplicados aunque dos solicitudes lleguen a la vez. La página envía un POST a /api/reservas con fetch, Flask valida y SQLAlchemy hace el INSERT; un conflicto devuelve 409.
Prueba que diseñé o ejecuté y resultado: Ejecuté las pruebas manuales P1 a P14 (incluida P11 con dos solicitudes simultáneas: una 201 y una 409, con una sola fila) y la prueba propia del equipo, test_disponibilidad_entradas_invalidas (1 passed, 24 en total). Propuse como revisión cruzada recurso_id=1.5 y la fecha 2026-02-30 contra la ruta de Yaniel; ambas devolvieron 400.

Nombre: Yaniel Torres
Código que implementé y decisión que tomé:** Implementé el modelo y la estructura de la base de datos (T2), incluyendo las tablas personas, recursos y reservas, junto con sus datos iniciales en codigo/sql/tutorias.sql. También trabajé en las rutas de captura de personas (T4) y consulta de disponibilidad (T5). Para T11, trabajé en la preparación de la instalación del proyecto en Windows utilizando VS Code, Python, XAMPP y MariaDB. Decisión: utilizar variables de entorno para configurar la conexión a la base de datos sin colocar las credenciales directamente en el código.
Contribución que revisé y observación realizada: Revisé el trabajo de Eliel relacionado con el filtro por tutor (T9), implementado en codigo/templates/index.html y codigo/static/app.js. Verifiqué que el selector permitiera mostrar las reservas de un tutor específico y que la opción "Todos" mostrara las reservas del día completo.
Conexión que puedo explicar entre dos capas: Cuando el usuario consulta la disponibilidad desde la página web, JavaScript envía una solicitud a Flask. Flask recibe los parámetros, valida la información y utiliza SQLAlchemy para consultar las tablas de recursos y reservas en MySQL. Finalmente, devuelve los resultados en formato JSON para que JavaScript pueda mostrar los horarios disponibles sin recargar la página.
rueba que diseñé o ejecuté y resultado: Diseñé y ejecuté la prueba test_disponibilidad_entradas_invalidas en codigo/tests/test_app.py para comprobar que la API rechazara entradas incorrectas. También participé en las pruebas de captura de personas y JSON malformado. Las pruebas automáticas del proyecto finalizaron con 24 pruebas aprobadas. Además, preparé el entorno local en Windows con XAMPP y las dependencias de Python para ejecutar el proyecto.

Nombre: Eliel Pacheco Gonzalez
Código que implementé y decisión que tomé: Implementé el filtro por tutor de la sección 3 (T9) en codigo/templates/index.html y codigo/static/app.js, integrado en el PR #5 y revisado por Yaniel. El selector envía recurso_id a la API para listar solo las reservas del tutor elegido, con la opción “Todos” para ver el día completo. Decisión: filtrar en el servidor con el parámetro recurso_id en vez de ocultar filas en el navegador, para que la lista siempre refleje los datos guardados.
Contribución que revisé y observación realizada: Revisé y aprobé el PR #15 de Christopher, que actualiza P1, P8 y P9 en registro_pruebas.md tras agregar el cuarto tutor (capacidad de 36 bloques, 1 reserva = 2.8 %) y corrige los enlaces de evidencia de P8. Verifiqué que los cambios coincidían con lo pedido.
Conexión que puedo explicar entre dos capas: Al elegir un tutor, JavaScript hace fetch a GET /api/reservas?fecha=…&recurso_id=…; Flask valida los parámetros y SQLAlchemy consulta la tabla reservas unida a personas y recursos. La respuesta JSON actualiza la lista sin recargar la página, mientras el resumen sigue contando todos los tutores.
Prueba que diseñé o ejecuté y resultado: Probé el flujo completo de T6 a T9: crear una reserva, provocar un conflicto de horario (la interfaz lo avisa y curl devolvió 409), cancelar una reserva y filtrar la lista por tutor; todo funcionó. Además instalé el proyecto desde cero en Windows con MariaDB (XAMPP) siguiendo el README, como consta en documentacion/registro_pruebas.md.
