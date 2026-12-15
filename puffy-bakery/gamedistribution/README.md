# Puffy Bakery Tycoon (GameDistribution)

![Puffy Bakery Tycoon](public/thumb-1280x720.png)

Versión de Puffy Bakery Tycoon con el SDK de GameDistribution: anuncio al tocar Jugar, anuncios en pausas naturales, anuncios con premio, y el juego se pausa y se silencia durante cada anuncio.

Antes de subirlo hay que pegar el Game ID en `index.html` (línea `window.GD_GAME_ID`). Los pasos y la ficha están en [listing.md](listing.md).

## Archivos
- `index.html`: el juego (un solo archivo; el único pedido externo es el SDK de GameDistribution).
- `listing.md`: título, descripción, instrucciones, géneros, tags y respuestas del formulario.
- `public/`: portadas 512x512, 512x384, 200x120, 1280x720 y 1280x550.
