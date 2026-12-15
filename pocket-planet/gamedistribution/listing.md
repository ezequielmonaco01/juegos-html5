# Pocket Planet: ficha para GameDistribution

## Antes de subirlo
1. Registrá el juego en developer.gamedistribution.com y copiá su Game ID (pestaña Upload).
2. Abrí index.html y pegalo en la línea `window.GD_GAME_ID = "PASTE_YOUR_GAME_ID_HERE";` (está arriba de todo). Es lo único que hay que cambiar.
3. Comprimí ese index.html solo (que quede en la raíz del zip) y subí ese zip en Upload.
4. Abrí el juego en el iframe del panel, tocá Jugar y mirá el anuncio entero: así GameDistribution confirma que el SDK funciona.

## Title
Pocket Planet

## Description (English, 393 caracteres; piden 200 a 500)
Pocket Planet is a cozy idle clicker in space. Tap your tiny planet to collect stardust and watch it come to life: grow moss and trees, welcome cute critters, fill lakes and build huts, towers, moons and shiny rings. Chain quick taps for combos, catch lucky comets and pop bubbles for bonuses. Your planet keeps earning while you are away, and you can turn it into a Star for permanent boosts.

## Instructions (English, 349 caracteres; piden 200 a 500)
Tap or click the planet to collect stardust. Tap the items in the list to buy them and make your planet earn more on its own. Drag the planet to spin it, and scroll the list with the mouse wheel or by dragging. Complete the goal at the top for rewards, open the daily gift and, when the Star button is ready, reset your planet for a permanent boost.

## Genres (máximo 2)
Clicker, Casual
Si el formulario no tiene alguno, elegí el más parecido de su lista.

## Tags (máximo 5, en orden de importancia)
Idle, Clicker, Space, Cute, Upgrade

## Resto del formulario
- Age groups: Kids y Teens (y adultos si lo ofrece). Marcá "kids friendly" y "no blood".
- Mobile ready: sí (se juega con el dedo).
- Orientación recomendada: Vertical (portrait); también se ve bien en horizontal.
- Idiomas: inglés por defecto, con botón EN/ES dentro del juego.
- Multijugador: no.
- Guarda el progreso en el navegador (localStorage), sin cuentas ni datos personales.
- Sin links hacia afuera, sin analytics y sin marcas de otros portales.

## Anuncios en el juego
- Anuncio al tocar Jugar; anuncio en pausas al cobrar una meta, el regalo diario, lo ganado mientras no estabas o al convertir el planeta en estrella (como mucho uno cada 2,5 minutos).
- Durante cada anuncio el juego se pausa y se silencia. Al volver aparece una pantalla de pausa y el juego sigue cuando el jugador toca.
- Si el SDK no carga (por ejemplo con un bloqueador), el juego se juega igual.

## Portadas (public/)
Hechas a partir de la portada A (planeta con la manito) de CrazyGames.
- thumb-512x512.png, thumb-512x384.png y thumb-200x120.png: obligatorias, sin título (GameDistribution pide el título solo en las de 1280 y nada de logo en la de 200x120).
- thumb-1280x720.png y thumb-1280x550.png: opcionales para banners, con título.
