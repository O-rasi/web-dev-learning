# CSS Selectors & Pseudo-Classes

Practices combining basic selectors, combinators, pseudo-classes, and pseudo-elements on a short interactive form.

## How the HTML Works (`index.html`)
- `<h1 id="mainTopic">` gives the title a unique `id`.
- Three `<p class="para">` elements share a reusable class.
- A `<div>` wraps an `<h5>`, a checkbox (`<input type="checkbox" id="yes">`) paired with a `<label for="yes">`, and a `<button>`.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `#mainTopic { color: blue; }` | **ID selector (`#`)** targets the single element with `id="mainTopic"`. |
| `* { text-align: center; }` | **Universal selector (`*`)** centers text across every element on the page. |
| `h1 { font-family: georgia; }` | **Element selector** sets the serif font Georgia on `<h1>`. |
| `.para { color: white; background-color: cornflowerblue; }` | **Class selector (`.`)** styles all elements with `class="para"`. |
| `div > button { background-color: purple; color: azure; }` | **Child combinator (`>`)** targets `<button>` elements that are direct children of a `<div>`. |
| `button:hover { background-color: yellow; color: blue; }` | **`:hover` pseudo-class** changes button colors when the mouse cursor is over them. |
| `p:nth-of-type(2n+1) { color: yellow; }` | **Structural pseudo-class** selects every odd `<p>` (`1st`, `3rd`, …) and overrides text color to yellow. |
| `h1::first-letter { color: red; }` | **Pseudo-element (`::first-letter`)** colors only the first letter of `<h1>` red. |
| `input[type="checkbox"]:checked + label` | **Attribute + `:checked` + adjacent sibling (`+`)**: when the checkbox is ticked, the `<label>` right after it turns dark green and bold. |
