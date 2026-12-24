# Traffic Light

Draws a vertical traffic signal using nested `<div>` elements, shared class styling, and `border-radius: 50%`.

## How the HTML Works (`index.html`)
- `<div id="outer">` acts as the rectangular housing.
- Inside it are three `<div class="inner">` circles with unique IDs: `#red`, `#yellow`, and `#green`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `#outer { height: 200px; width: 70px; border: 2px solid black; }` | Creates the tall vertical frame (`70px × 200px`) with a `2px` black outline. |
| `.inner { height: 50px; width: 50px; border: 2px solid black; margin: 10px; }` | Gives all three lights the same `50px × 50px` square size, border, and `10px` spacing. |
| `border-radius: 50%;` | Rounds all four corners of a square by `50%`, turning each `.inner` box into a circle. |
| `#red`, `#yellow`, `#green` | Applies each signal's individual `background-color` via its unique ID. |
