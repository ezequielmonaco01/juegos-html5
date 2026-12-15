# Sneaky Critters: ficha para GameDistribution

## Antes de subirlo
1. Registrá el juego en developer.gamedistribution.com y copiá su Game ID (pestaña Upload).
2. Abrí index.html y pegalo en la línea `window.GD_GAME_ID = "PASTE_YOUR_GAME_ID_HERE";` (está arriba de todo). Es lo único que hay que cambiar.
3. Comprimí ese index.html solo (que quede en la raíz del zip) y subí ese zip en Upload.
4. Abrí el juego en el iframe del panel, tocá Jugar y mirá el anuncio entero: así GameDistribution confirma que el SDK funciona.

## Title
Sneaky Critters

## Description (English, 410 caracteres; piden 200 a 500)
Sneaky Critters is a cute stealth and idle game. Sneak onto guarded islands, steal glowing eggs and carry them back to your base, where each egg hatches into a critter that earns coins for you. Stay out of the guards' vision cones, hide in bushes and dash away when they spot you. Unlock 5 islands, upgrade your speed and bag, collect 25 critters from Common to Mythic and Rebirth for a permanent income boost.

## Instructions (English, 366 caracteres; piden 200 a 500)
Move with WASD or the arrow keys, or with the joystick on mobile. Walk to a nest and hold E or Enter, or the action button, to steal an egg, then bring it home to your base to hatch it. Hold the same button to unlock islands and sell critters. Press Space or Shift, or the dash button, to run away from guards. Open the shop at the stand and press Esc or P to pause.

## Genres (máximo 2)
Adventure, Casual
Si el formulario no tiene alguno, elegí el más parecido de su lista.

## Tags (máximo 5, en orden de importancia)
Stealth, Idle, Cute, Collect, Animal

## Resto del formulario
- Age groups: Kids y Teens (y adultos si lo ofrece). Marcá "kids friendly" y "no blood".
- Mobile ready: sí (joystick y botones en pantalla).
- Orientación recomendada: Horizontal (landscape); también funciona en vertical.
- Idiomas: inglés por defecto, con botón EN/ES dentro del juego.
- Multijugador: no.
- Guarda el progreso en el navegador (localStorage), sin cuentas ni datos personales.
- Sin links hacia afuera, sin analytics y sin marcas de otros portales.

## Anuncios en el juego
- Anuncio al tocar Jugar; anuncio en pausas al cerrar el menú o la colección, al cobrar lo ganado mientras no estabas y al hacer Rebirth (como mucho uno cada 2,5 minutos).
- Durante cada anuncio el juego se pausa y se silencia. Al volver aparece una pantalla de pausa y el juego sigue cuando el jugador toca.
- Si el SDK no carga (por ejemplo con un bloqueador), el juego se juega igual.

## Portadas (public/)
Hechas a partir de la portada A (zorro robando) de CrazyGames.
- thumb-512x512.png, thumb-512x384.png y thumb-200x120.png: obligatorias, sin título (GameDistribution pide el título solo en las de 1280 y nada de logo en la de 200x120).
- thumb-1280x720.png y thumb-1280x550.png: opcionales para banners, con título.
