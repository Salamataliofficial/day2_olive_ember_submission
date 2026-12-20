# The Olive Ember — Day 2

## Day 2 design system
The Day 1 semantic HTML structure is retained. This update adds a small, reusable design system and fully styles the header/navigation and hero. Menu cards are intentionally left for Day 3.

### Colour choices
- **Primary — `#263B2F` (deep olive):** gives the restaurant a calm, natural identity and provides strong contrast for light text.
- **Accent — `#C56A45` (warm terracotta):** adds warmth and draws attention to the main call-to-action.
- **Neutral — `#F7F3EA` (warm cream):** keeps the page background soft while remaining readable.

### Typography
- One system font stack: Arial, Helvetica, sans-serif.
- Body text: 16px (`1rem`).
- Main heading: responsive 32–44px.
- Hero heading: responsive 32–52px.
- Line-height and letter spacing create a clear heading hierarchy.

### Spacing
Spacing tokens are defined once in `:root` and reused. Header and hero use consistent responsive horizontal padding; navigation links and hero content use the same spacing scale.

### Accessibility and responsiveness
- High-contrast dark/light combinations are used for navigation and hero text.
- Keyboard focus styles are visible.
- Navigation wraps and the header/hero adapt on narrow screens.

## Project structure
- `index.html` — semantic homepage.
- `css/style.css` — Day 2 design tokens and styling.
- `images/` — reserved for later tasks.
