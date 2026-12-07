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