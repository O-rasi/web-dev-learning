# Team Profile Cards

A multi-part card layout where the image and description box have separate borders and coordinate their hover glow using sibling combinators.

## How the HTML Works (`index.html`)
- Renders three `.card` containers (`sangram.png`, `bharat.png`, `gurpreet.png`), each pairing an `<img>` with a `.desc` block (`<h3>` + `<p>`).

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `.card { height: 200px; width: 200px; display: inline-block; margin: 20px; }` | Arranges cards horizontally with `20px` outer spacing. |
| `font-size: 0px;` on `.card` | Removes the tiny inline whitespace gap that browsers normally render between adjacent `inline-block` children (`<img>` and `.desc`). |
| `transition: box-shadow 0.3s ease-in-out;` | Smoothly animates shadow changes over `0.3s` with an `ease-in-out` curve. |
| `.card img` | Gives the image top/side borders (`border-bottom: none`), top rounded corners (`5px 5px 0 0`), and a right-shifted shadow (`4px 0px 8px black`). |
| `img { height: 100%; width: 100%; }` | Makes each portrait fill its `200px × 200px` card frame. |
| `.desc` | Restores `font-size: 16px`, adds bottom/side borders (`border-top: none`), bottom rounded corners (`0 0 5px 5px`), and matches the card shadow. |
| `.desc h3, .desc p { text-indent: 2px; }` | Indents the heading and role text slightly from the left border. |
| `.card:hover, .desc:hover` & `.card img:hover + .desc` | Intensifies the shadow to `8px 0 16px goldenrod` across both parts of the card when hovered. |
