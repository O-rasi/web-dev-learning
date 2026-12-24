# Smiley Face

Draws a smiley face using pure CSS shapes (`border-radius`) and `position: absolute` coordinates.

## How the HTML Works (`index.html`)
- `<div class="face">` is the circular yellow head.
- Inside it are `<div class="mouth">` and `<div class="eyes">` containing `.left-eye` and `.right-eye`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `.face { height: 400px; width: 400px; background-color: #ffa511; border-radius: 50%; }` | Creates a `400px × 400px` orange-yellow circle for the face. |
| `.mouth { height: 80px; width: 200px; background-color: rgb(206, 73, 95); }` | Builds a wide horizontal bar for the smile. |
| `border-radius: 0 0 50px 50px;` | Rounds only the **bottom-left and bottom-right** corners (`50px`), creating a U-shaped smile. |
| `position: absolute; top: 250px; left: 100px;` | Places the mouth at exact pixel coordinates (`250px` down, `100px` from the left). |
| `.left-eye, .right-eye { height: 50px; width: 50px; background-color: black; border-radius: 50%; }` | Shared rule styling both eyes as `50px × 50px` black circles. |
| `position: absolute; top: 100px; left: 100px;` | Positions both eyes `100px` from the top and `100px` from the left by default. |
| `.right-eye { left: 250px; }` | Overrides `left` on the right eye so it sits symmetrically at `250px` instead of `100px`. |
