# CSS Loading Spinner

Creates an infinite circular loading indicator using CSS borders and `@keyframes` rotation.

## How the HTML Works (`index.html`)
- Displays an `<h1>Loader</h1>` heading and an empty `<div class="loader"></div>` element that CSS turns into the animated ring.

## How the CSS Works (`style.css`)

| Rule / Property | Concept & Effect |
| --- | --- |
| `border: 16px solid #f3f3f3;` | Draws a thick `16px` light-gray border around all four sides of the box (forming the background track of the ring). |
| `border-top: 16px solid goldenrod;` | Overrides only the **top border** with `goldenrod`, creating the colored arc that visibly spins. |
| `border-radius: 50%;` | Turns the `120px × 120px` square into a perfect circle. |
| `width: 120px; height: 120px;` | Sets equal width and height so the circle stays symmetrical. |
| `animation: spin 2s linear infinite;` | Runs the `spin` keyframes over `2s` per full turn at a constant (`linear`) speed and repeats forever (`infinite`). |
| `@keyframes spin` (`0%` → `100%`) | Rotates the element smoothly from `transform: rotate(0deg)` at `0%` to `transform: rotate(360deg)` at `100%`. |
