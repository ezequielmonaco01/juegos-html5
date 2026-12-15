# Magic Nest: ficha para GameDistribution

## Antes de subirlo
1. Registrá el juego en developer.gamedistribution.com y copiá su Game ID (pestaña Upload).
2. Abrí index.html y pegalo en la línea `window.GD_GAME_ID = "PASTE_YOUR_GAME_ID_HERE";` (está arriba de todo). Es lo único que hay que cambiar.
3. Comprimí ese index.html solo (que quede en la raíz del zip) y subí ese zip en Upload.
4. Abrí el juego en el iframe del panel, tocá Jugar y mirá el anuncio entero: así GameDistribution confirma que el SDK funciona.

## Title
Magic Nest

## Description (English, 398 caracteres; piden 200 a 500)
Magic Nest is a cute merge puzzle with soft physics. Drop little creatures into the nest and match two of the same kind to make them evolve, from a tiny egg through Peep, Blub, Fuzzle, Wingo, Sparky and the baby dragons, all the way to the legendary Astral. Every creature bounces and squishes, so plan where it lands. Keep the nest below the line, chain merges for combos and beat your best score.

## Instructions (English, 338 caracteres; piden 200 a 500)
Move the mouse or drag your finger to aim, then click or release to drop the creature. On a keyboard, aim with the arrow keys or A and D and drop with Space. When two identical creatures touch, they merge into the next creature. Do not let the pile reach the line at the top, or the game ends. Use the restart button to start a new round.

## Genres (máximo 2)
Puzzle, Casual
Si el formulario no tiene alguno, elegí el más parecido de su lista.

## Tags (máximo 5, en orden de importancia)
Merge, Physics, Cute, Relaxing, Monster

## Resto del formulario
- Age groups: Kids y Teens (y adultos si lo ofrece). Marcá "kids friendly" y "no blood".
- Mobile ready: sí (se juega con el dedo).
- Orientación recomendada: Vertical (portrait); también se ve bien en horizontal.
- Idiomas: inglés por defecto, con botón EN/ES dentro del juego.
- Multijugador: no.
- Guarda el progreso en el navegador (localStorage), sin cuentas ni datos personales.
- Sin links hacia afuera, sin analytics y sin marcas de otros portales.

## Anuncios en el juego
- Anuncio al tocar Jugar; anuncio entre partidas al tocar Play again o al confirmar reiniciar (como mucho uno cada 2,5 minutos).
- Durante cada anuncio el juego se pausa y se silencia. Al volver aparece una pantalla de pausa y el juego sigue cuando el jugador toca.
- Si el SDK no carga (por ejemplo con un bloqueador), el juego se juega igual.

## Portadas (public/)
Hechas a partir de la portada única de CrazyGames.
- thumb-512x512.png, thumb-512x384.png y thumb-200x120.png: obligatorias, sin título (GameDistribution pide el título solo en las de 1280 y nada de logo en la de 200x120).
- thumb-1280x720.png y thumb-1280x550.png: opcionales para banners, con título.
