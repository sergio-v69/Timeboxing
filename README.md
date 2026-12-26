# Timeboxing

App web para organizar el día con dos capas:

- **Franjas (time blocking):** se reserva un tramo de la agenda para un tema o proyecto amplio y se protege el foco.
- **Cajas (timeboxing):** dentro de cada franja, una tarea con un objetivo acotado y un tope estricto. Al llegar al tope se evalúa el avance en lugar de extender, y lo que falta se reprograma en una caja nueva.

La pantalla sigue el formato de una planilla Time Box: prioridades del día, descarga mental en hoja cuadriculada y la sección Tareas del día, siempre de 8 a 19 h por media hora, con columnas Hora, Tema, Detalles y Más detalles. En las dos columnas de detalles se suman ítems dentro de la misma hora con el botón +. Cada fila se puede pintar de un color (tocando o deslizando).

Las cajas que no se empezaron en días anteriores pasan solas al día de hoy, con su objetivo.

La pestaña Historial muestra la semana o el mes: lo planificado contra lo realizado, día por día y por área, y la lista de cajas cerradas. Desde ahí se baja una planilla CSV (una fila por caja, se abre en Excel o Google Sheets) y un respaldo en archivo que se vuelve a cargar en otro equipo. En GitHub Pages los datos viven solo en el navegador, así que conviene bajar un respaldo cada tanto.

Incluye temporizador con aviso, copia de franjas de un día a otro y resumen de lo reservado, lo planeado y lo logrado.

Los datos se guardan en el navegador del dispositivo (localStorage).

Abrir: https://sergio-v69.github.io/Timeboxing/

## Menú de actividades pendientes

El botón **☰ Pendientes** abre un menú con las actividades de tu planilla de Google, una pestaña por cada hoja (agenda, prioridades, temas, compras, pedidos, etc.), más una pestaña **Mías** para anotar lo que no está en la planilla.

Cada actividad se puede pasar a **Tareas del día** (eligiendo hora y columna), convertir en una **caja**, o marcar como hecha.

- En la copia de Claude, la app lee la planilla con tu conexión de Google Sheets (solo lectura).
- En GitHub Pages no hay conexión con Google: bajá la planilla como Excel (Archivo › Descargar › Microsoft Excel) y cargala con el botón del menú. Queda guardada solo en ese navegador. Este repositorio no guarda ningún dato de la planilla.
