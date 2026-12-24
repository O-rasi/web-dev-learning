# Flexbox Grid Layout

Creates a 3×3 grid of lettered tiles (`A`–`I`) inside a square container using Flexbox wrapping and spacing.

## How the HTML Works (`index.html`)
- `<div id="container">` holds nine `<div class="box">` elements labeled `A` through `I`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `#container { height: 400px; width: 400px; }` | Creates a fixed `400px × 400px` square frame. |
| `border: 2px solid lightseagreen; border-radius: 10px;` | Adds a rounded teal border around the container. |
| `display: flex; flex-wrap: wrap;` | Turns on Flexbox and allows `.box` items (`100px` wide each) to wrap onto the next line instead of shrinking past 3 per row (`3 × 100px = 300px` fits in `400px`, 4 would overflow). |
| `justify-content: space-evenly;` | Distributes equal horizontal space before, between, and after the boxes on each row. |
| `align-items: center;` | Vertically centers the boxes inside each flex line. |
| `.box { height: 100px; width: 100px; background-color: grey; border: 2px solid black; border-radius: 10px; }` | Styles each tile as a `100px × 100px` rounded gray square. |
| `font-size: 50px; text-align: center;` | Enlarges and horizontally centers each letter inside its tile. |
