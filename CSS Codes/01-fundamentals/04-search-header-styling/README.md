# Header & Search Bar Styling

A compact exercise practicing universal, element, class, and ID selectors on a social-network-style header and friend search bar.

## How the HTML Works (`index.html`)
- `<h1>Facebook</h1>` acts as the brand heading.
- Two buttons share `class="userbtn"` (`Log in`, `Register`).
- `<label for="search">` links to `<input id="search">` so clicking the label focuses the input, followed by `<button id="searchbtn">`.

## How the CSS Works (`style.css`)

| Rule | What Happens |
| --- | --- |
| `* { font-family: 'Courier New'; }` | Applies the monospace `'Courier New'` font across all elements. |
| `h1 { color: #1b74e4; }` | Colors the main heading using a hex color (`#1b74e4` blue). |
| `#searchbtn { background-color: black; color: white; }` | Targets the single button with `id="searchbtn"` to give it high-contrast black/white styling. |
| `.userbtn { background-color: aqua; }` | Targets both `Log in` and `Register` buttons at once via their shared `.userbtn` class. |
