# Reservas de tutorías

Aplicación web para registrar personas, consultar la disponibilidad de tutores y reservar bloques de una hora sin choques de horario. Proyecto final de Fullstack Development (COMP 2053), variante C: citas de tutoría. Todos los datos son ficticios y la aplicación corre solo de forma local.

Para instalarla paso a paso, sigan [../instrucciones/02-INSTALACION.md](../instrucciones/02-INSTALACION.md). Este archivo resume lo esencial.

## Integrantes

- Christopher Miguel Ramirez
- Yaniel Torres
- Eliel Pacheco Gonzalez

## Qué hace

- Registra personas con nombre y correo (el correo se limpia, se pasa a minúsculas y es único).
- Muestra los tutores y las horas disponibles de un tutor en una fecha.
- Crea reservas, rechaza los conflictos con el estado 409 y permite cancelar reservas futuras.
- Lista las reservas de un día, con un filtro por tutor, y muestra un resumen diario con el porcentaje de bloques usados.

Reglas: bloques de 60 minutos que comienzan entre las 08:00 y las 16:00 (hora de Puerto Rico), fechas desde hoy hasta 30 días adelante, y ningún tutor ni persona con dos reservas a la misma hora. Con cuatro tutores hay 36 bloques posibles por día.

## Requisitos

- Python 3.11 o superior (probado con 3.14.3).
- MySQL 8.4 o superior, o MariaDB 10.11 o superior (probado con MySQL 26.10.0 en macOS y MariaDB con XAMPP en Windows).
- Dependencias de `codigo/requirements.txt`: Flask 3.1.2, Flask-SQLAlchemy 3.1.1, SQLAlchemy 2.0.44, PyMySQL 1.1.2, python-dotenv 1.2.1, tzdata 2025.2 y pytest 8.4.2.

## Configuración y base de datos

1. Clonen el repositorio del equipo y entren a `codigo/`.
2. Creen el entorno e instalen las dependencias.

   macOS o Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```
   Windows (PowerShell):
   ```powershell
   py -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
3. Creen la base ejecutando solo `codigo/sql/tutorias.sql`. Entren primero al cliente (`mysql -u root -p`) y desde ese prompt ejecuten `SOURCE` con la ruta completa del archivo. Después comprueben con `USE fullstack_tutorias;` y `SHOW TABLES;`: deben aparecer exactamente tres tablas (personas, recursos y reservas). Los otros dos SQL (`salas.sql` y `equipos.sql`) son de las demás variantes y no se ejecutan.
4. Creen la cuenta de la aplicación con una copia local de `codigo/sql/usuario_app.sql`: cambien `fullstack_salas` por `fullstack_tutorias` en el GRANT y escriban su propia clave en la copia. No suban esa copia al repositorio.
5. Copien `.env.example` a `.env` y escriban `PROYECTO=tutorias`, `DB_NAME=fullstack_tutorias`, `DB_USER=fullstack_app` y su clave en `DB_PASSWORD`. El archivo `.env` está ignorado por Git y no debe subirse.

## Ejecución

Desde `codigo/`, con el entorno activo:

```bash
python -m flask --app app:create_app run
```

Abran http://127.0.0.1:5000. No usen `--host=0.0.0.0` ni el modo de depuración.

## Pruebas

```bash
python -m pytest -q
```

Deben pasar las 24 pruebas automáticas, que usan una base SQLite en memoria y no tocan los datos reales. Las pruebas manuales P1 a P14, con sus capturas, están en [registro_pruebas.md](registro_pruebas.md) y [evidencias/](evidencias/).

## Endpoints

| Método y ruta | Qué hace | Estados |
|---|---|---|
| GET `/` | Página principal | 200 |
| GET `/api/recursos` | Lista los tutores con su materia | 200 |
| GET `/api/personas` | Lista las personas | 200 |
| POST `/api/personas` | Registra una persona | 201, 400, 409 |
| GET `/api/disponibilidad?fecha=&recurso_id=` | Nueve bloques de un tutor en una fecha | 200, 400, 404 |
| GET `/api/reservas?fecha=&recurso_id=` | Reservas de un día, con filtro opcional por tutor | 200, 400 |
| POST `/api/reservas` | Crea una reserva | 201, 400, 404, 409 |
| DELETE `/api/reservas/<id>` | Cancela una reserva futura | 204, 404 |
| GET `/api/resumen?fecha=` | Reservas por tutor, capacidad y porcentaje | 200, 400 |

## Otros documentos

- [requisitos.md](requisitos.md): historia de usuario, flujo, reglas y boceto.
- [decision_ux.md](decision_ux.md): decisión de UX del equipo.
- [registro_pruebas.md](registro_pruebas.md): matriz de pruebas P1 a P14.
- Video y presentación: enlace pendiente de completar antes de entregar.

## Notas para quien instale

- **Git no reconocido (Windows):** instalen Git para Windows y abran una terminal nueva antes de clonar.
- **`SOURCE` con ruta relativa falla (XAMPP):** el shell empieza en `c:\xampp`. Usen la ruta completa de `tutorias.sql`.
- **Comandos SQL en la terminal normal:** `SHOW TABLES;` solo funciona dentro del prompt de MySQL o MariaDB.
- **`mysql` no se encuentra (macOS con el instalador de Oracle):** el programa está en `/usr/local/mysql/bin`. Agréguenlo al PATH.
- **Dos servidores a la vez (macOS):** si tienen MySQL de Oracle y MariaDB de Homebrew, solo uno puede usar el puerto 3306 y el socket. Dejen uno detenido.
- **Error de JavaScript tras actualizar el código:** recarguen la página sin caché (Cmd+Shift+R o Ctrl+Shift+R).

## Limitaciones

- Prototipo local: no tiene inicio de sesión, pagos ni notificaciones, y no maneja datos reales de estudiantes.
- Los bloques son de una hora exacta, sin duraciones variables.
- El mensaje del filtro sin resultados se comprueba solo de forma manual.
- Las pruebas automáticas usan SQLite en memoria, así que el SQL de instalación se comprobó a mano en MySQL y MariaDB.
