<h1 align="center">🎮 Juegos HTML5</h1>

<p align="center">Colección de juegos para navegador, hechos en un solo archivo HTML y listos para jugar en compu, celular y tablet.</p>

<table>
  <tr>
    <td align="center" width="33%">
      <a href="magic-nest/"><img src="magic-nest/public/cover-square-800x800.png" alt="Magic Nest" width="260"></a>
      <h3><a href="magic-nest/">Magic Nest</a></h3>
      <b>Fusionar criaturas</b><br>
      Soltá criaturas en el nido y juntá dos iguales para que evolucionen hasta el dragón Astral.
    </td>
    <td align="center" width="33%">
      <a href="wobbly-delivery/"><img src="wobbly-delivery/public/cover-option-2-night-1080.png" alt="Wobbly Delivery" width="260"></a>
      <h3><a href="wobbly-delivery/">Wobbly Delivery</a></h3>
      <b>Camioneta con cajas, física</b><br>
      Manejá la camioneta por lomas y rampas sin que se caiga la pila de cajas.
    </td>
    <td align="center" width="33%">
      <a href="pocket-planet/"><img src="pocket-planet/public/cover-A-square-800x800.png" alt="Pocket Planet" width="260"></a>
      <h3><a href="pocket-planet/">Pocket Planet</a></h3>
      <b>Idle / clicker</b><br>
      Tocá tu planetita para juntar polvo de estrellas y llenarlo de árboles, bichitos y lunas.
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="sneaky-critters/"><img src="sneaky-critters/public/cover-A-square-800x800.png" alt="Sneaky Critters" width="260"></a>
      <h3><a href="sneaky-critters/">Sneaky Critters</a></h3>
      <b>Idle / sigilo</b><br>
      Robá huevos de islas vigiladas sin que te vean los guardias y llenalos de criaturas que dan monedas.
    </td>
    <td align="center" width="33%">
      <a href="bloom-sweep/"><img src="bloom-sweep/public/cover-B-square-800x800.png" alt="Bloom Sweep" width="260"></a>
      <h3><a href="bloom-sweep/">Bloom Sweep</a></h3>
      <b>Idle / cortar el pasto</b><br>
      Cortá patios abandonados para llenarlos de flores y despertar a los bichitos que dormían debajo.
    </td>
    <td align="center" width="33%">
      <a href="puffy-bakery/"><img src="puffy-bakery/public/cover-A-square-800x800.png" alt="Puffy Bakery Tycoon" width="260"></a>
      <h3><a href="puffy-bakery/">Puffy Bakery Tycoon</a></h3>
      <b>Tycoon 3D / panadería</b><br>
      Armá tu panadería en 3D caminando sobre los carteles, juntá mascotas y agrandá las líneas de producción.
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="slippy-paws/"><img src="slippy-paws/public/cover-A-square-800x800.png" alt="Slippy Paws" width="260"></a>
      <h3><a href="slippy-paws/">Slippy Paws</a></h3>
      <b>Puzzle / deslizarse sobre hielo</b><br>
      Guiá al pingüino que patina sin frenar hasta el iglú, juntando pescados en 100 niveles y un puzzle diario.
    </td>
  </tr>
</table>

## Estructura de cada juego

Todas las carpetas siguen la misma forma:

- `index.html`: el juego completo, en un solo archivo.
- `listing.md`: ficha para el portal (título, descripción, tags, categoría, controles y respuestas del formulario).
- `public/`: portadas y videos de presentación.
- `README.md`: la portada y un resumen del juego, para verlo al entrar a la carpeta.

## Versiones para GameDistribution

Magic Nest, Pocket Planet, Sneaky Critters, Bloom Sweep y Puffy Bakery Tycoon tienen además una carpeta `gamedistribution/` con la misma forma (`index.html`, `listing.md`, `public/`, `README.md`). Esa versión trae el SDK de GameDistribution y espera su Game ID arriba de todo en `index.html`. Wobbly Delivery no la tiene porque está en exclusiva con Poki.
