# Responsive 12×12 Grid Layout

Extends the 12×12 CSS Grid layout with a `@media (max-width: 720px)` breakpoint that rearranges regions for narrower screens.

## How the HTML Works (`index.html`)
- `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` enables responsive media-query evaluation.
- `<div class="container">` holds the same six grid items: `.header`, `.sidebar`, `.navigation`, `.ads`, `.main`, and `.footer`.

## How the CSS Works (`style.css`)

### Desktop Layout (above `720px`)
- Uses `grid-template-columns: repeat(12, 1fr)`, `grid-template-rows: repeat(12, 1fr)`, and `gap: 10px`.
- `.header` spans `1 × 12`, `.sidebar` and `.ads` flank `.navigation` (`1 × 6`) and `.main` (`9 × 6`) across `10` rows, and `.footer` spans `1 × 12` at row `12`.

### Mobile / Narrow Layout (`@media (max-width: 720px)`)
When the viewport width drops to `720px` or below, the grid item placements are reassigned inside the same 12×12 grid:

| Region | Grid Placement (`<= 720px`) | Dimensions |
| --- | --- | --- |
| `.header` | `grid-column: 1 / span 12; grid-row: 1;` | `1 row × 12 columns` |
| `.navigation` | `grid-column: 1 / span 12; grid-row: 2;` | `1 row × 12 columns` (now full width below header) |
| `.sidebar` | `grid-column: 1 / span 3; grid-row: 3 / span 9;` | `9 rows × 3 columns` |
| `.main` | `grid-column: 4 / span 9; grid-row: 3 / span 9;` | `9 rows × 9 columns` (expands into the space freed by `.ads`) |
| `.ads` | `grid-column: 1 / span 3; grid-row: 12;` | `1 row × 3 columns` (moves to the bottom-left) |
| `.footer` | `grid-column: 4 / span 9; grid-row: 12;` | `1 row × 9 columns` (shares the bottom row beside `.ads`) |
