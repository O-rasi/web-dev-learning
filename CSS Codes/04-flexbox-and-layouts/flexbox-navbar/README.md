# Flexbox Navbar

Builds a simple horizontal navigation bar using Flexbox for item alignment and `line-height` for vertical text centering.

## How the HTML Works (`index.html`)
- `<div id="navbar">` wraps four `<div class="option">` links/labels: `logo`, `Home`, `About`, `Contact`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `#navbar { height: 50px; width: 900px; }` | Creates a `900px`-wide, `50px`-tall navigation bar. |
| `background-color: pink; border: 2px solid lightseagreen; border-radius: 10px;` | Gives the navbar a pink fill and rounded teal border. |
| `display: flex; justify-content: flex-start; align-content: center;` | Aligns the `.option` items in a horizontal row packed toward the start (left) edge. |
| `.option { height: 50px; width: 80px; border-radius: 10px; margin-left: 5px; }` | Sizes each nav item to `80px × 50px` with `5px` left spacing. |
| `font-size: 24px; line-height: 50px;` | Matches `line-height` (`50px`) to the element's `height` (`50px`), vertically centering single-line text. |
