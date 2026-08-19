# La Casa Violeta — Web V3 + Pages CMS

Versión simplificada de la web: portada fotográfica responsive + páginas interiores claras y minimalistas. El menú conserva la lógica del sitio de referencia: Habitación editorial, Habitación creativa, Muro y Timbre.

## Arquitectura
- HTML/CSS/JS estático.
- GitHub: repositorio y contenido.
- Pages CMS: edición de contenido.
- Cloudflare: publicación.

## Contenido editable desde Pages CMS
- Muro: entradas, fechas, categorías, bajadas, imágenes, contenido y estado publicado/borrador.
- Habitación creativa: tarjetas y servicios.
- Habitación editorial: tarjetas y servicios.
- Datos de la casa: correo, WhatsApp, Instagram, reseñas de Google e introducciones.

## Portada
- `assets/portada-desktop.jpeg`: versión horizontal.
- `assets/portada-mobile.jpeg`: versión vertical.
- `index.html` usa `<picture>` para servir automáticamente la imagen adecuada según el ancho de pantalla.

## Importante
Los enlaces de WhatsApp y Google Reviews quedan vacíos hasta incorporar sus URLs definitivas. Instagram queda preparado y editable desde el CMS.
