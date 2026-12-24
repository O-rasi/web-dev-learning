# Typography & Text Styling

Demonstrates core CSS typography and text-decoration properties on an article-style character bio page.

## How the HTML Works (`index.html`)
- `<link rel="stylesheet" href="style.css">` connects the external stylesheet.
- Uses `<h1>` for the main title, `<h2>` with `<b>` and `<a>` for character headings, `<p>` for multi-line descriptions, and `<hr>` for horizontal dividers.

## How the CSS Works (`style.css`)

| Selector / Property | What It Does |
| --- | --- |
| `h1 { text-align: center; }` | Centers the main heading horizontally inside the page. |
| `text-decoration: red double underline;` | Shorthand adding a red, double-lined underline beneath `h1`. |
| `letter-spacing: 50px;` | Adds `50px` of extra horizontal space between each character in `h1`. |
| `font-size: 50px; font-family: arial;` | Sets the heading size to `50px` and uses the Arial typeface. |
| `h2 { text-align: end; }` | Aligns `<h2>` headings to the right edge in left-to-right languages (`end`). |
| `p { text-align: justify; }` | Stretches lines in paragraphs so both left and right edges align neatly. |
| `text-decoration-style: solid;` | Sets the line style if a text-decoration is applied to paragraphs. |
| `line-height: 3;` | Sets vertical spacing between text lines to 3× the font size for airy readability. |
| `font-size: 20px; font-family: Comic;` | Sets paragraph text size to `20px` and requests the `Comic` font. |
| `b { text-decoration: green wavy underline; }` | Gives bold character titles a green wavy underline. |
| `a { text-decoration: none; }` | Removes the browser's default underline from the anchor link. |
