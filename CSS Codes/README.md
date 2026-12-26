[← Back to Repository Home](../README.md)

# CSS Practice & UI Experiments

A structured collection of CSS practice exercises, UI components, and layout experiments built while learning modern CSS from scratch.

Open any project's `index.html` in a browser (or with the VS Code **Live Server** extension) to preview it. Every topic and project folder includes its own `README.md` explaining the HTML structure and CSS rules.

## Modules Overview

| Module | Topic | Exercises |
| --- | --- | :---: |
| [01-fundamentals/](01-fundamentals/README.md) | Typography, selectors, box model, and cascade | 6 |
| [02-ui-components/](02-ui-components/README.md) | Small UI components and CSS shapes | 4 |
| [03-transitions-and-transforms/](03-transitions-and-transforms/README.md) | Hover transitions, transforms, and shadows | 1 |
| [04-flexbox-and-layouts/](04-flexbox-and-layouts/README.md) | Flexbox alignment, navbars, grids, and cards | 4 |
| [05-css-grid-and-responsive/](05-css-grid-and-responsive/README.md) | 2D CSS Grid layouts and media queries | 2 |
| [06-animations/](06-animations/README.md) | Keyframe animations | 1 |
| [assets/](assets/README.md) | Extra reusable practice images | — |
| [CSS Mini Project/](CSS%20Mini%20Project/README.md) | Upcoming mini-project *(starter files / in progress)* | — |

## Folder Structure

```text
CSS Codes/
├── 01-fundamentals/               # Typography, selectors, box model, and cascade
├── 02-ui-components/              # Small UI components and CSS shapes
├── 03-transitions-and-transforms/ # Hover transitions, transforms, and shadows
├── 04-flexbox-and-layouts/        # Flexbox alignment, navbars, grids, and cards
├── 05-css-grid-and-responsive/    # 2D CSS Grid layouts and media queries
├── 06-animations/                 # Keyframe animations
├── assets/                        # Extra practice images
├── CSS Mini Project/              # Upcoming mini-project (in progress)
└── README.md                      # This index
```

## Projects Index

### 1. Fundamentals ([01-fundamentals/](01-fundamentals/README.md))
- [Typography & Text Styling](01-fundamentals/01-typography-and-text/index.html) ([guide](01-fundamentals/01-typography-and-text/README.md)) — text alignment, line height, letter spacing, and text decoration
- [CSS Selectors & Pseudo-Classes](01-fundamentals/02-selectors-and-pseudo-classes/index.html) ([guide](01-fundamentals/02-selectors-and-pseudo-classes/README.md)) — ID, class, child, `:hover`, `:checked`, `:nth-of-type`, and `::first-letter`
- [Feed UI Selectors Practice](01-fundamentals/03-feed-ui-selectors/index.html) ([guide](01-fundamentals/03-feed-ui-selectors/README.md)) — Q&A feed styling with descendant, sibling, and attribute selectors
- [Header & Search Bar Styling](01-fundamentals/04-search-header-styling/index.html) ([guide](01-fundamentals/04-search-header-styling/README.md)) — clean header buttons and search input styling
- [Box Model & Borders](01-fundamentals/05-box-model-and-borders/index.html) ([guide](01-fundamentals/05-box-model-and-borders/README.md)) — borders, `border-radius`, padding, margins, and sizing
- [Cascade & Inheritance](01-fundamentals/06-cascade-and-inheritance/index.html) ([guide](01-fundamentals/06-cascade-and-inheritance/README.md)) — using the `inherit` keyword across nested form controls

### 2. UI Components ([02-ui-components/](02-ui-components/README.md))
- [Traffic Light](02-ui-components/traffic-light/index.html) ([guide](02-ui-components/traffic-light/README.md)) — CSS shapes and `border-radius` styling
- [Smiley Face](02-ui-components/smiley-face/index.html) ([guide](02-ui-components/smiley-face/README.md)) — CSS positioning and layered shapes
- [Profile Cards](02-ui-components/profile-cards/index.html) ([guide](02-ui-components/profile-cards/README.md)) — image cards with smooth hover shadow transitions
- [Team Profile Cards](02-ui-components/team-cards/index.html) ([guide](02-ui-components/team-cards/README.md)) — multi-part hover cards with adjacent sibling effects

### 3. Transitions & Transforms ([03-transitions-and-transforms/](03-transitions-and-transforms/README.md))
- [Box Effects Lab](03-transitions-and-transforms/box-effects/index.html) ([guide](03-transitions-and-transforms/box-effects/README.md)) — width transitions, `translate`, `rotate`, `skew`, `box-shadow`, and opacity

### 4. Flexbox & Layouts ([04-flexbox-and-layouts/](04-flexbox-and-layouts/README.md))
- [Flexbox Playground](04-flexbox-and-layouts/flexbox-playground/index.html) ([guide](04-flexbox-and-layouts/flexbox-playground/README.md)) — flex container and color block alignment
- [Flexbox Grid Layout](04-flexbox-and-layouts/flexbox-grid/index.html) ([guide](04-flexbox-and-layouts/flexbox-grid/README.md)) — wrapping 3×3 flex card grid with even spacing
- [Flexbox Navbar](04-flexbox-and-layouts/flexbox-navbar/index.html) ([guide](04-flexbox-and-layouts/flexbox-navbar/README.md)) — horizontal navigation bar built with Flexbox
- [Pet Adoption Page](04-flexbox-and-layouts/pet-adoption-page/index.html) ([guide](04-flexbox-and-layouts/pet-adoption-page/README.md)) — responsive multi-card Flexbox page with media queries

### 5. CSS Grid & Responsive Design ([05-css-grid-and-responsive/](05-css-grid-and-responsive/README.md))
- [12×12 Page Grid Layout](05-css-grid-and-responsive/page-grid-layout/index.html) ([guide](05-css-grid-and-responsive/page-grid-layout/README.md)) — 12-column × 12-row layout using `repeat()`, `1fr`, `gap`, and `span`
- [Responsive 12×12 Grid Layout](05-css-grid-and-responsive/responsive-grid-layout/index.html) ([guide](05-css-grid-and-responsive/responsive-grid-layout/README.md)) — adapts the 12×12 grid layout below `720px` via `@media` queries

### 6. CSS Animations ([06-animations/](06-animations/README.md))
- [CSS Loading Spinner](06-animations/loading-spinner/index.html) ([guide](06-animations/loading-spinner/README.md)) — continuous 360° spinning ring using `@keyframes` and `border-radius`

### Work in Progress
- [CSS Mini Project](CSS%20Mini%20Project/README.md) — starter workspace with empty `index.html` and `style.css` placeholders alongside `photo.jpg`

## Adding New Practice Work

When adding a new topic or mini-project:
1. Place it under the matching topic folder (or create a new one such as `07-mini-projects/`).
2. Use lowercase `kebab-case` folder names (no spaces).
3. Name the entry files `index.html`, `style.css`, and `README.md` inside each mini-project folder.
