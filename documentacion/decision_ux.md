# Decisión de UX: mensaje específico cuando el filtro no encuentra reservas

Responsable: Christopher Miguel Ramirez

## Qué decidimos

Cuando se filtra la lista por un tutor que no tiene reservas en la fecha elegida, la página muestra: "Este tutor no tiene reservas para esta fecha. Elige "Todos" para ver las de los demás." Si el filtro está en "Todos" y el día no tiene reservas, sigue mostrando "No hay reservas para esta fecha."

También actualizamos la explicación de la sección 3: el resumen cuenta a todos los tutores y la lista puede mostrar solo uno.

## Por qué

Antes, una lista vacía mostraba siempre el mismo texto. Una persona podía pensar que el día no tenía reservas o que la página estaba rota, cuando en realidad había filtrado por un tutor sin reservas. El mensaje nuevo dice cuál es la causa y qué hacer para continuar, sin que la persona tenga que adivinar.

## Cómo lo comprobamos

- Con dos reservas de tutores distintos, al elegir un tercer tutor sin reservas aparece el mensaje nuevo.
- Al elegir un tutor con reservas, queda una fila y el resumen sigue contando todas.
- Al volver a "Todos", reaparecen todas las reservas.
- La explicación de la sección 3 se actualizó y el resumen no cambia al filtrar.
- Evidencia: capturas en el PR de la rama `tarea/filtro-mensajes`.

## Limitación

El mensaje se decide en el navegador con el valor del filtro. No hay una prueba automática que lo verifique, solo la comprobación manual.
