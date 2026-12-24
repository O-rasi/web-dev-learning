# Box Model & Borders

Demonstrates the CSS box model (`width`, `height`, `padding`, `border`, `margin`) and rounded corners (`border-radius`).

## How the HTML Works (`index.html`)
- Displays an `<h1>` heading, two `<div>` text blocks, and a `<button>`.

## How the CSS Works (`style.css`)

| Selector & Properties | Concept & Effect |
| --- | --- |
| `div { height: 500px; width: 500px; }` | Creates fixed `500px × 500px` content boxes for each `<div>`. |
| `background-color: aqua;` | Fills the content and padding area of the `<div>` with `aqua`. |
| `border: 5px solid black;` | **Shorthand** setting border width (`5px`), style (`solid`), and color (`black`) around all four sides (replacing the commented-out individual `border-*` properties). |
| `border-radius: 10px;` | Rounds the corners of each box by `10px`. |
| `padding-top: 15px;` | Adds `15px` of inner space between the top border and the paragraph text. |
| `margin-bottom: 25px;` | Adds `25px` of outer space below each `<div>` so they don't touch each other or the button. |
| `h1 { border-width: 2px; border-style: dashed; }` | Draws a `2px` dashed border around the heading. |
| `button { border: 2px solid black; border-radius: 15px; background-color: Yellow; }` | Creates a pill-shaped yellow button with a dark border. |
| `padding-left: 50px; padding-right: 50px;` | Adds horizontal inner breathing room inside the button without changing its vertical padding. |
