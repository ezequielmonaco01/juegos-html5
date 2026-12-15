# Puffy Bakery Tycoon: ficha para GameDistribution

## Antes de subirlo
1. Registrá el juego en developer.gamedistribution.com y copiá su Game ID (pestaña Upload).
2. Abrí index.html y pegalo en la línea `window.GD_GAME_ID = "PASTE_YOUR_GAME_ID_HERE";` (está arriba de todo). Es lo único que hay que cambiar.
3. Comprimí ese index.html solo (que quede en la raíz del zip) y subí ese zip en Upload.
4. Abrí el juego en el iframe del panel, tocá Jugar y mirá el anuncio entero: así GameDistribution confirma que el SDK funciona.
5. En el panel, activá Rewarded Ads para este juego: sin eso los botones de premio dicen que no hay anuncio.

## Title
Puffy Bakery Tycoon

## Description (English, 387 caracteres; piden 200 a 500)
Puffy Bakery Tycoon is a cute 3D idle tycoon. Walk your little chef onto the glowing pads to buy dough droppers, ovens, frosting machines and sprinkle makers, and watch pastries roll down the belts and turn into cash. Hatch eggs for pets that boost your earnings, climb the Candy Tower for a treasure chest, hunt hidden golden cookies, finish missions and rebirth with a permanent bonus.

## Instructions (English, 377 caracteres; piden 200 a 500)
Move with WASD or the arrow keys, or with the joystick on the left on mobile. Jump with Space or the jump button. Walk onto a glowing pad to buy what it shows when you have enough cash, and step on the green pad to collect your money. Drag the screen to look around and use the mouse wheel to zoom. Use the side buttons for upgrades, pets, missions, the daily gift and rebirth.

## Genres (máximo 2)
3D, Casual
Si el formulario no tiene alguno, elegí el más parecido de su lista.

## Tags (máximo 5, en orden de importancia)
Tycoon, Idle, Cooking, Pet, Cute

## Resto del formulario
- Age groups: Kids y Teens (y adultos si lo ofrece). Marcá "kids friendly" y "no blood".
- Mobile ready: sí (joystick y botones en pantalla).
- Orientación recomendada: Horizontal (landscape); también funciona en vertical.
- Idiomas: inglés por defecto, con botón EN/ES dentro del juego.
- Multijugador: no.
- Guarda el progreso en el navegador (localStorage), sin cuentas ni datos personales.
- Sin links hacia afuera, sin analytics y sin marcas de otros portales.

## Anuncios en el juego
- Anuncio al tocar Jugar; anuncio en pausas al cerrar un menú, al cobrar lo ganado mientras no estabas y al hacer rebirth (como mucho uno cada 2,5 minutos). Anuncios con premio en los botones que ya tenía el juego: boosts, huevo gratis, compra rápida, doble regalo diario y doble ganancia offline.
- Durante cada anuncio el juego se pausa y se silencia. Al volver aparece una pantalla de pausa y el juego sigue cuando el jugador toca.
- Si el SDK no carga (por ejemplo con un bloqueador), el juego se juega igual y los botones de premio avisan que no hay anuncio.

## Portadas (public/)
Hechas a partir de la portada A (chef saltando) de CrazyGames.
- thumb-512x512.png, thumb-512x384.png y thumb-200x120.png: obligatorias, sin título (GameDistribution pide el título solo en las de 1280 y nada de logo en la de 200x120).
- thumb-1280x720.png y thumb-1280x550.png: opcionales para banners, con título.
