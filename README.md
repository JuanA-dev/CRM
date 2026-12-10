# Mi CRM personal

CRM personal para organizar contactos, conversaciones, proyectos, negocios y tareas en un solo lugar: familia, amigos, estudios, clientes, networking y proveedores.

Es una app web de **un solo archivo** (`index.html`, con HTML, CSS y JavaScript) que no usa librerías ni necesita instalación.

## Funciones

- **Hoy**: agenda de los próximos 7 días con seguimientos y tareas (lo atrasado aparece resaltado), cifras clave, cumpleaños próximos, personas con las que no hablas hace tiempo y avance de los proyectos.
- **Contactos**: buscador y filtro por categoría. Cada contacto tiene una ficha con su historial de conversaciones y su próximo seguimiento, que se programa con un clic.
- **Proyectos**: tablero por estado (Idea, En curso, En pausa, Terminado) con el progreso de sus tareas.
- **Negocios**: tablero de ventas por etapas, de Prospecto a Ganado o Perdido, con totales en USD.
- **Tareas**: agrupadas por fecha, con prioridad y vínculo a un contacto o proyecto.
- **Copia de seguridad**: exporta e importa todos los datos como texto JSON.
- Botón para deshacer al eliminar, y datos de ejemplo para probar la app.

## Cómo usarlo

1. Descarga o clona el repositorio.
2. Abre `index.html` en el navegador.

También puedes publicarlo gratis con **GitHub Pages** (Settings → Pages → rama `main`).

## Dónde se guardan los datos

Los datos se guardan en el `localStorage` del navegador: quedan en ese navegador y en ese equipo, y se pierden si borras los datos del navegador. Usa **Copia de seguridad** con frecuencia y **Importar** para restaurarlos o pasarlos a otro equipo.

## Autor

Juan Pablo Aveiga Valencia
