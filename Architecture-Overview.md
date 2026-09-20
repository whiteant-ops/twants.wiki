# Architecture Overview

## Philosophy

TWANTS is a design-system-first, framework-agnostic UI toolkit. It provides:

1. **CSS tokens** — semantic design tokens via CSS custom properties
2. **Tailwind plugin** — maps tokens to Tailwind utilities
3. **JS modules** — small, optional interactive components

## Layers

| Layer | Purpose |
|---|---|
| [Token System](Token-System) | Design tokens as CSS custom properties |
| [CSS Layer](CSS-Layer) | Component styles built on tokens |
| [JavaScript Layer](JavaScript-Layer) | Optional interactive behavior |

## File Structure

```
src/
  styles/
    tokens.css      # Design tokens
    theme.css       # Light/dark theme variables
    components.css  # Component styles
    index.css       # Entry point
  components/
    theme-switcher/ # Theme toggle
    dropdown/       # Dropdown menu
    modal/          # Dialog
    tabs/           # Tab panel
    toast/          # Toast notification
    command-palette/ # Command palette
  utilities/
    cn.ts           # clsx utility
  icons/            # SVG icon components
```
