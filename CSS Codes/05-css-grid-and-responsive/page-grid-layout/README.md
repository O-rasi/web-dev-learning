# 12×12 Page Grid Layout

Builds a full-page wireframe divided into 12 equal columns and 12 equal rows using CSS Grid.

## How the HTML Works (`index.html`)
- `<div class="container">` serves as the grid parent holding six semantic region boxes: `.header`, `.sidebar`, `.navigation`, `.ads`, `.main`, and `.footer`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `* { box-sizing: border-box; }` | Ensures padding stays inside each grid cell's bounds. |
| `body { margin: 0; padding: 10px; }` | Removes default margin and leaves a `10px` outer frame around the layout. |
| `.container { height: calc(100vh - 20px); display: grid; }` | Makes the grid fill the full viewport height (`100vh` minus top/bottom body padding). |
| `grid-template-columns: repeat(12, 1fr);` | Divides the width into **12 equal flexible columns** (`1fr` each). |
| `grid-template-rows: repeat(12, 1fr);` | Divides the height into **12 equal flexible rows** (`1fr` each). |
| `gap: 10px;` | Adds a `10px` gutter between every row and column. |
| `.header { grid-column: 1 / span 12; }` | Spans all `12` columns across row `1` (`1 row × 12 columns`). |
| `.sidebar { grid-column: 1 / span 3; grid-row: 2 / span 10; }` | Occupies the left `3` columns starting at row `2` for `10` rows. |
| `.navigation { grid-column: 4 / span 6; grid-row: 2; }` | Occupies the middle `6` columns (`4`–`9`) on row `2`. |
| `.ads { grid-column: 10 / span 3; grid-row: 2 / span 10; }` | Occupies the right `3` columns (`10`–`12`) from row `2` for `10` rows. |
| `.main { grid-column: 4 / span 6; grid-row: 3 / span 9; }` | Occupies the middle `6` columns beneath `.navigation`, spanning `9` rows (`3`–`11`). |
| `.footer { grid-column: 1 / span 12; grid-row: 12; }` | Spans all `12` columns along the bottom row (`12`). |
