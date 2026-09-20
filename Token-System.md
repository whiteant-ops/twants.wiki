# Token System

## Overview

TWANTS uses CSS custom properties as design tokens. Tokens are organized in three tiers:

1. **Primitive tokens** — raw values (colors, sizes, spacing)
2. **Semantic tokens** — purpose-driven aliases (foreground, background, border)
3. **Component tokens** — component-specific overrides

## File

```css
src/styles/tokens.css
```

## Example

```css
:root {
  --twants-primary: #0078d4;
  --twants-background: #ffffff;
  --twants-foreground: #1a1a1a;
  --twants-radius: 0.5rem;
  --twants-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
```

## Usage

Tokens can be used directly in CSS:

```css
.my-component {
  color: var(--twants-foreground);
  background: var(--twants-surface);
  border-radius: var(--twants-radius);
}
```

Or via Tailwind utilities:

```html
<div class="bg-twants-surface text-twants-foreground rounded-twants">
```
