SPLITTRIP — PWA CON VARIOS GRUPOS

CONTENIDO
- index.html: nueva versión con creación y gestión de varios grupos.
- manifest.json: configuración instalable.
- sw.js: caché de la aplicación (versión actualizada v2).
- icon-180.png: icono recomendado para Añadir a pantalla de inicio en iPhone.
- icon-192.png e icon-512.png: iconos de la PWA.

ACTUALIZAR GITHUB PAGES
1. Descomprime este ZIP en tu ordenador.
2. Abre https://github.com/sarich-92/SplitTrip
3. Entra en Code > Add file > Upload files.
4. Arrastra TODOS los archivos de esta carpeta a la raíz del repositorio.
5. Acepta reemplazar los archivos existentes (index.html, manifest.json y sw.js).
6. Pulsa Commit changes y espera a que GitHub Pages termine el despliegue.

IMPORTANTE: no borres el repositorio ni crees uno nuevo. No subas la carpeta contenedora; sube los archivos que hay dentro.

ACTUALIZAR EL ICONO EN IPHONE
Si ya habías añadido la versión anterior a la pantalla de inicio y conserva el icono viejo o no muestra ninguno:
1. Mantén pulsado el icono antiguo de SplitTrip y elimínalo de la pantalla de inicio.
2. Abre la URL https://sarich-92.github.io/SplitTrip/ en Safari.
3. Recarga la página. Si sigue apareciendo la versión anterior, cierra Safari y vuelve a abrir el enlace.
4. Pulsa Compartir > Añadir a pantalla de inicio.
5. Comprueba que aparece SplitTrip con el icono del avión antes de pulsar Añadir.

DATOS
La nueva versión de varios grupos utiliza localStorage con una clave nueva y migra los datos antiguos de SplitTrip (splittrip_data_v1) a un grupo llamado “Viaje Principal”, si esos datos antiguos siguen guardados en el mismo navegador/dispositivo. No borres los datos de Safari ni desinstales/borras datos del navegador antes de comprobar que la migración se ha realizado.

NOTA
Tailwind, Lucide y Google Fonts se cargan desde servicios externos, por lo que la primera carga necesita conexión a internet. Esta versión todavía guarda los datos localmente en cada dispositivo; no incluye aún sincronización entre móviles.
