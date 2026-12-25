# Timeboxing

App web para organizar el día con dos capas:

- **Franjas (time blocking):** se reserva un tramo de la agenda para un tema o proyecto amplio y se protege el foco.
- **Cajas (timeboxing):** dentro de cada franja, una tarea con un objetivo acotado y un tope estricto. Al llegar al tope se evalúa el avance en lugar de extender, y lo que falta se reprograma en una caja nueva.

La pantalla sigue el formato de una planilla Time Box: prioridades del día, descarga mental en hoja cuadriculada y grilla horaria de 5 a 23 h por media hora. Cada celda se puede pintar de un color (tocando o deslizando) y anotar.

Las cajas que no se empezaron en días anteriores pasan solas al día de hoy, con su objetivo.

La pestaña Historial muestra la semana o el mes: lo planificado contra lo realizado, día por día y por área, y la lista de cajas cerradas. Desde ahí se baja una planilla CSV (una fila por caja, se abre en Excel o Google Sheets) y un respaldo en archivo que se vuelve a cargar en otro equipo. En GitHub Pages los datos viven solo en el navegador, así que conviene bajar un respaldo cada tanto.

Incluye temporizador con aviso, copia de franjas de un día a otro y resumen de lo reservado, lo planeado y lo logrado.

Los datos se guardan en el navegador del dispositivo (localStorage).

Abrir: https://sergio-v69.github.io/Timeboxing/
