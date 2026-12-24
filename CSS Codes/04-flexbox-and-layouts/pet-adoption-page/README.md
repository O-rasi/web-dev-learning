# Pet Adoption Page

A responsive multi-card showcase page built with Flexbox, fluid widths, and a `@media` query for mobile screens.

## How the HTML Works (`index.html`)
- `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` enables responsive scaling on mobile devices.
- Header titles (`<h2>` and `<h1>` with a `<span>`) introduce the page.
- `<div id="pets">` wraps two `.card` elements (`dog.jpg` and `cat.jpg`), each with an `<h3>` title and `<p>` bio, followed by an `<h4>` footer tagline.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `* { box-sizing: border-box; }` | Includes `padding` and `border` inside each element's declared width so cards never overflow horizontally. |
| `body { margin: 0; padding: 20px; }` | Removes default browser margin and adds consistent outer page padding. |
| `.card { width: 100%; max-width: 400px; border: 2px solid black; border-radius: 25px; padding: 10px; margin: 10px; }` | **Fluid sizing**: cards stay capped at `400px` on desktop, but smoothly shrink to `100%` on narrow screens. |
| `img { width: 100%; height: auto; display: block; border-radius: 25px; }` | Scales pet photos proportionally inside the card with rounded corners and no inline gap. |
| `h2`, `span`, `h4` | Applies the warm accent palette (`#d56f3e`, `#9d6f24`, `#3c787e`) and right-aligns `h4` on desktop. |
| `#pets { display: flex; flex-wrap: wrap; justify-content: space-evenly; gap: 16px; }` | Displays cards side-by-side on wide screens and lets them wrap onto new rows when space runs out. |
| `@media (max-width: 600px) { ... }` | **Mobile breakpoint**: reduces body padding, scales `h1` down to `1.6rem`, stacks `#pets` in a centered column, removes extra card margin, and centers `h4`. |
