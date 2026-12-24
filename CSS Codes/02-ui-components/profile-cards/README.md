# Profile Cards

Builds side-by-side profile cards with rounded corners, drop shadows, and a smooth hover glow transition.

## How the HTML Works (`index.html`)
- Each `<div class="card">` holds a profile `<img>` (`man.png` / `woman.png`) and a `<div class="desc">` containing an `<h3>` name and `<p>` role.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `.card { height: 200px; width: 200px; border: 2px solid black; }` | Sets each card's dimensions and solid border. |
| `display: inline-block; margin: 10px;` | Places cards next to each other horizontally while still respecting `width`, `height`, and `margin`. |
| `border-radius: 5px; box-shadow: 0 4px 8px black;` | Softens the card corners and adds a `4px`-offset shadow underneath (`8px` blur). |
| `transition: 1s;` | Smoothly animates property changes (such as `box-shadow` on hover) over `1` second. |
| `.desc { padding: 0 2px 0 2px; }` | Adds `2px` horizontal inner spacing around the card text. |
| `img { width: 100%; border-radius: 5px 5px 0 0; }` | Fits the image to the card's full width and rounds only the **top two corners** so it sits flush inside the card border. |
| `.card:hover { box-shadow: 0 8px 16px goldenrod; }` | Expands the shadow (`8px` offset, `16px` blur) and turns it `goldenrod` when hovering over the card. |
