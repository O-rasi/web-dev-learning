# Flexbox Playground

An introductory Flexbox container holding seven rainbow-colored blocks to experiment with flex direction and alignment.

## How the HTML Works (`index.html`)
- Displays an `<h1>` title and `<div id="container">` containing seven `<div>` color swatches (`Voilet` through `Red`).

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `#container { height: 300px; width: 80%; }` | Sets the container to `80%` of the viewport width and `300px` tall. |
| `background-color: azure; border: 2px solid black;` | Styles the flex container box so its boundaries are clearly visible. |
| `margin: 10px auto;` | Centers the container horizontally (`auto` left/right margins) with `10px` top/bottom spacing. |
| `display: flex;` | Enables **Flexbox**, placing all direct child `<div>` boxes side-by-side along the horizontal main axis (`flex-direction: row` by default). |
| `h1 { text-align: center; }` | Centers the page heading. |
| `#container div { height: 100px; width: 100px; color: white; text-align: center; font-size: 1.5em; }` | Gives each color swatch a starting `100px × 100px` size and centered white label text. |
