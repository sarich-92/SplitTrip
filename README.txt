# SplitTrip — versión instalable (PWA)

Esta carpeta contiene tu aplicación original SplitTrip preparada para instalarse como aplicación web en iPhone y Android.

## Publicarla gratis con GitHub Pages

1. Entra en https://github.com e inicia sesión.
2. Crea un repositorio nuevo llamado `splittrip` (puede ser público).
3. Descomprime el ZIP y sube **los cinco archivos** de esta carpeta a la raíz del repositorio:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
4. En el repositorio, abre **Settings → Pages**.
5. En “Build and deployment”, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
6. Espera a que GitHub Pages publique la dirección que termina en `github.io/splittrip/`.

## Instalar en iPhone

1. Abre esa dirección en **Safari** (no desde el navegador interno de WhatsApp).
2. Pulsa **Compartir** (cuadrado con flecha hacia arriba).
3. Selecciona **Añadir a pantalla de inicio**.
4. Deja activada la opción para abrir como aplicación web, si aparece, y pulsa **Añadir**.

## Importante

- La aplicación conserva los datos en el almacenamiento local del navegador/dispositivo. No sincroniza automáticamente los gastos entre los móviles de los viajeros.
- La primera carga necesita conexión a Internet porque la versión original utiliza Tailwind, Lucide y Google Fonts desde servicios externos.
- El service worker guarda la estructura principal de la aplicación para facilitar futuras aperturas, pero esta versión **no garantiza funcionamiento completo sin conexión** debido a esas dependencias externas.
- Si actualizas los archivos en GitHub, cierra y vuelve a abrir la aplicación para que recoja la nueva versión.
