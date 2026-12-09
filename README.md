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
4. El progreso se guarda siempre en la clave `tomugo_exito_state` (ya no cambia con cada versión). Si una versión nueva del juego trae otra clave (`..._v12_state`), agrégala a `LEGACY_STATE_KEYS` para que se migre sola.

## Novedades (v12)
- Regalo diario con racha de 7 días (el día 7 regala una semilla de Trébol Dorado).
- 3 misiones del día con bonus por completarlas todas.
- Jardín: siembra con tréboles, las plantas crecen en tiempo real y se cosechan.
- "Tu próximo desbloqueo" en el inicio, botón de pausa, vibración, estadísticas y opción de menos movimiento.
- Respaldo del progreso con un código para copiar y restaurar (en ⚙️ Ajustes).
