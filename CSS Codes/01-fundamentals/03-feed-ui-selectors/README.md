# Feed UI Selectors Practice

Applies a wide range of CSS selectors, combinators, and cascade rules to a Q&A social feed layout.

## How the HTML Works (`index.html`)
- `<header>` contains the brand heading, `Log in` / `Sign up` buttons (`#login`, `#signup`), login `<input>` fields inside a `<div>`, and a `<nav><ul><li><a>` menu.
- `<main>` holds several question posts (`<p class="post">`, `<h3>`, `<button class="upvote">`, `<button>answer</button>`), a `<div id="myId"><p>`, and Yes/No radio inputs with `<label>` elements.

## How the CSS Works (`style.css`)

| Rule | What Happens |
| --- | --- |
| `* { font-family: "courier new"; }` | Sets Courier New as the default font on every element. |
| Two `h3` rules (`rgb(...)` then `#b92b27`) | Demonstrates the **cascade**: because both have equal specificity, the later rule (`#b92b27`) wins. |
| `#login` / `#signup` | **ID selectors** give each header button distinct background and text colors. |
| `.upvote` | **Class selector** styles all `+upvote` buttons with green background and `blanchedalmond` text. |
| `.post a` | **Descendant combinator** styles only `<a>` links inside `.post` paragraphs (`purple` on `yellow`). |
| `nav ul li a` | **Chained descendant selector** colors navigation links `hotpink`. |
| `p + h3` | **Adjacent sibling combinator (`+`)** underlines every `<h3>` that immediately follows a `<p>`. |
| `.upvote + Button` | Styles the `answer` button immediately following `.upvote` (CSS tag selectors are case-insensitive). |
| `div > input` | **Direct child combinator (`>`)** gives inputs inside `<div>` a `darksalmon` background. |
| `input[type="text"]` / `input[type="password"]` | **Attribute selectors** color typed text green for usernames and red for passwords. |
| `input[type]` | Targets any `<input>` that has a `type` attribute, setting `ghostwhite` background (later in the file, so it overrides `div > input`). |
| `#myId > p` | **ID + child combinator** turns the `<p>` directly inside `#myId` green. |
| `button:hover` / `h3:hover` | Interactive hover states: darkens buttons and removes the underline on `<h3>`. |
| `input[type="radio"]:checked + label` | Turns the label red and bold when its preceding radio button is selected. |
