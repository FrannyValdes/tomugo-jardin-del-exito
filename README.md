# TOMUGO: Jardín del Éxito

Juego de Ámbar con 4 minijuegos (Salto al Cielo, Salto del Jardín, Lluvia de Tréboles y Memoria Pastel), armario de accesorios, colección de llaveros y estudio de stickers.

Es una app web instalable (PWA): ábrela en el teléfono y elige "Agregar a pantalla de inicio" (iPhone: botón Compartir; Android: menú ⋮ o el aviso "Instalar app"). Funciona sin conexión después de la primera visita, y el progreso se guarda en el propio dispositivo.

## Archivos
- `index.html`: el juego completo.
- `css/tailwind.css`: estilos compilados (antes venían del CDN de Tailwind).
- `manifest.webmanifest`, `sw.js`, `icons/`: lo que permite instalarla como app y usarla offline.

## Cómo actualizar el juego
1. Edita `index.html`.
2. Si usas clases de Tailwind nuevas, recompila: `npx tailwindcss@3 -i tailwind.input.css -o css/tailwind.css --minify`.
3. Sube el número de `VERSION` en `sw.js` (por ejemplo `tomugo-v2`) para que los teléfonos instalados reciban el cambio.
