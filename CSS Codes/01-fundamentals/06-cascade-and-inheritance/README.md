# Cascade & Inheritance

Shows how CSS inheritance works—and how form controls like `<input>` and `<button>` behave unless explicitly told to inherit parent styles.

## How the HTML Works (`index.html`)
- Contains an `<h1>` and two `<div>` sections: the first holds a `<form>` with labels, inputs, and a `Login` button; the second holds a `<p>` paragraph.

## How the CSS Works (`style.css`)

| Rule | Concept & Effect |
| --- | --- |
| `div { background-color: yellow; }` | Gives both `<div>` blocks a yellow background. Note that `background-color` is **not inherited** by default—child elements simply appear yellow when their own background is `transparent`. |
| `input { background-color: inherit; }` | Form inputs normally get a white/system background from the browser's user-agent stylesheet. Setting `inherit` forces `<input>` to adopt its parent's computed `background-color`. |
| `button { background-color: inherit; }` | Similarly overrides the browser's default gray button background so the `<button>` inherits its parent's background color. |
