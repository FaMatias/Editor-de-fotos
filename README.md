# Editor de fotos local

Armé este editor para retocar una foto sin subirla a ningún servidor. Abrís la imagen, la editás en el navegador y descargás el resultado. No pide cuenta ni clave.

**Demo:** https://famatias.github.io/Editor-de-fotos/

## Qué hace

- Ajustes de brillo, contraste, saturación, niveles y otros controles básicos.
- Filtros con intensidad regulable y efectos como duotono, glitch RGB, pixelado, blanco y negro dramático, cálido, frío, desvanecido y viñeta.
- Recorte libre o por proporción (1:1, 4:5, 16:9 y 9:16), giro, volteo y enderezado fino.
- Redimensionado por píxeles o porcentaje, con opción de mantener la proporción.
- Fondo desenfocado para formatos tipo historia y quita de fondo por color, sin IA, con tolerancia y suavizado de borde.
- Texto con fuente, tamaño, color, contorno y sombra; dibujo y formas sobre la foto.
- Marcos, formatos sociales rápidos y exportación en PNG, JPG o WebP.
- Animación corta tipo Ken Burns, paneos, zoom con giro y barridos, usando `MediaRecorder` del navegador.
- Deshacer/rehacer, zoom, vista antes/después e histograma.

## Cómo usarlo

En la demo, abrí una imagen con el botón, arrastrala a la ventana o pegala con `Ctrl + V`. Si solo querés probar, hay una imagen de ejemplo generada en la propia página.

Para correrlo en tu equipo alcanza con abrir `index.html` en el navegador. No hay nada que instalar ni compilar.

Atajos: `Ctrl + Z` deshacer, `Ctrl + Y` rehacer, `R` rotar 90°, `H` voltear horizontal, `+`/`-` zoom y `0` ajustar a pantalla.

## Tecnologías y decisiones

Todo está en un solo `index.html`: HTML, CSS y JavaScript sin frameworks. El trabajo sobre la imagen se hace con Canvas en el equipo de quien lo usa.

Lo dejé así a propósito: un solo archivo es fácil de publicar en GitHub Pages y de guardar o compartir, y la foto nunca sale del navegador. Al cerrar la pestaña se descarta todo; no guardo la imagen en ningún lado.

## Estado

Funciona como herramienta completa para edición rápida. La quita de fondo es por color y tolerancia, no segmentación con IA, así que rinde mejor con fondos parejos que con escenas complejas.
