## T4 - Captura de personas (POST y GET /api/personas)

Responsable: Yaniel Torres
Fecha: 6 de diciembre de 2026

### Pruebas automáticas
Comando: `python -m pytest -q -k "personas or json_malformado"`
Resultado: 2 passed, 21 deselected

Qué comprueban:
- Persona válida: devuelve 201 y guarda el correo en minúsculas.
- Correo repetido: devuelve 409.
- Correo inválido: devuelve 400.
- Cuerpo que no es JSON válido: devuelve 400.

### Pruebas manuales
Pendientes. Falta instalar la base de datos MariaDB en la computadora de quien hace la prueba. Se harán con el navegador (consola y pestaña Network) cuando esté lista.

## T5 - Disponibilidad (GET /api/disponibilidad)

Responsable: Yaniel Torres
Fecha: 6 de diciembre de 2026

### Pruebas automáticas
Comando: `python -m pytest -q -k "disponibilidad"`
Resultado: 2 passed

Qué comprueban:
- Devuelve exactamente 9 bloques (08:00 a 16:00).
- Una hora ya reservada aparece como Ocupado.
- Un bloque que ya comenzó aparece como Pasó.
- Un recurso que no existe devuelve 404.
- Prueba propia: fecha fuera de rango, recurso_id inválido y recurso_id ausente devuelven 400.

### Pruebas manuales
Pendientes hasta tener MariaDB instalada.