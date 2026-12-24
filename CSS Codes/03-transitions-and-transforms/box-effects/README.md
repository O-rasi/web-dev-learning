# Box Effects Lab

Demonstrates five individual CSS visual effects: hover width transitions, 2D transforms (`translate`, `rotate`, `skew`), `box-shadow`, and background-image opacity.

## How the HTML Works (`index.html`)
- Five `<div>` elements (`#box1`, `#box2`, `#box3`, `#box4`, `#myPic`), each demonstrating a different CSS effect.

## How the CSS Works (`style.css`)

| Element | Rule & Explanation |
| --- | --- |
| `#box1` | `transition: 2s ease-in 0.2s;` — animates width changes over `2s` using an `ease-in` speed curve after a `0.2s` delay. |
| `#box1:hover` | `width: 600px;` — expands the `100px` green box to `600px` on hover, triggering the transition. |
| `#box2` | `transform: translate(200px, 200px) rotate(90deg);` — moves the box `200px` right and `200px` down, then rotates it `90deg`. *(Transform order matters: rotating before translating changes the translation direction.)* |
| `#box3` | `transform: skew(20deg);` — slants the box `20deg` along the horizontal X-axis. |
| `#box4` | `box-shadow: 2px 2px 5px green;` — casts a green shadow offset `2px` right, `2px` down, with a `5px` blur radius. |
| `#myPic` | `background-image: url(portrait.jpg); background-size: cover;` — fills the `200px × 200px` box with `portrait.jpg` scaled to cover the whole area without distortion. |
| `#myPic` (`opacity`) | `opacity: 50%;` — makes the entire `#myPic` element (background and text) semi-transparent (`50%`). |
