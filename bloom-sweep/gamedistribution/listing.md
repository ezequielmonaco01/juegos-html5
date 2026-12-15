# Bloom Sweep: ficha para GameDistribution

## Antes de subirlo
1. Registrá el juego en developer.gamedistribution.com y copiá su Game ID (pestaña Upload).
2. Abrí index.html y pegalo en la línea `window.GD_GAME_ID = "PASTE_YOUR_GAME_ID_HERE";` (está arriba de todo). Es lo único que hay que cambiar.
3. Comprimí ese index.html solo (que quede en la raíz del zip) y subí ese zip en Upload.
4. Abrí el juego en el iframe del panel, tocá Jugar y mirá el anuncio entero: así GameDistribution confirma que el SDK funciona.

## Title
Bloom Sweep

## Description (English, 406 caracteres; piden 200 a 500)
Bloom Sweep is a relaxing idle mowing game. Drag your little mower through dry grass, fallen leaves, sand, snow and candy fluff, and every patch you clear bursts into a green lawn full of flowers. Cute critters sleeping under the weeds wake up and earn coins for you, even while you are away. Buy a wider blade, faster wheels and bunny helpers, clear each yard to 100% and travel through 5 colorful worlds.

## Instructions (English, 354 caracteres; piden 200 a 500)
Drag with the mouse or your finger anywhere on the screen to steer the mower, or use WASD or the arrow keys. Mow every patch of the yard to fill the bar to 100% and move on to the next yard. Pick up coin bags and turbo clovers on the way. Open the shop to buy upgrades and the friends book to see your critters. Press Esc or P to open the menu and pause.

## Genres (máximo 2)
Casual, Clicker
Si el formulario no tiene alguno, elegí el más parecido de su lista.

## Tags (máximo 5, en orden de importancia)
Idle, Relaxing, Cute, Upgrade, Animal

## Resto del formulario
- Age groups: Kids y Teens (y adultos si lo ofrece). Marcá "kids friendly" y "no blood".
- Mobile ready: sí (se juega con el dedo).
- Orientación recomendada: Vertical (portrait); también se ve bien en horizontal.
- Idiomas: inglés por defecto, con botón EN/ES dentro del juego.
- Multijugador: no.
- Guarda el progreso en el navegador (localStorage), sin cuentas ni datos personales.
- Sin links hacia afuera, sin analytics y sin marcas de otros portales.

## Anuncios en el juego
- Anuncio al tocar Jugar; anuncio entre patios al tocar Siguiente, al cerrar la tienda o el menú y al cobrar lo ganado mientras no estabas (como mucho uno cada 2,5 minutos).
- Durante cada anuncio el juego se pausa y se silencia. Al volver aparece una pantalla de pausa y el juego sigue cuando el jugador toca.
- Si el SDK no carga (por ejemplo con un bloqueador), el juego se juega igual.

## Portadas (public/)
Hechas a partir de la portada B (parque otoñal) de CrazyGames.
- thumb-512x512.png, thumb-512x384.png y thumb-200x120.png: obligatorias, sin título (GameDistribution pide el título solo en las de 1280 y nada de logo en la de 200x120).
- thumb-1280x720.png y thumb-1280x550.png: opcionales para banners, con título.
