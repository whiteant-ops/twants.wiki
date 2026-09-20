# CSS Layer

## Overview

The CSS layer provides component styles built on top of the token system.

## Files

| File | Purpose |
|---|---|
| `src/styles/tokens.css` | Design tokens |
| `src/styles/theme.css` | Light/dark theme variables |
| `src/styles/components.css` | Component styles |
| `src/styles/index.css` | Entry point (imports all) |

## Component Styles

TWANTS provides pre-built styles for:

- Buttons (primary, secondary, ghost, danger)
- Cards
- Alerts (info, success, warning, danger)
- Tables
- Forms (inputs, selects, checkboxes)
- Navigation
- Modals / Dialogs
- Toasts
- Tabs

## Customization

Override tokens to customize the entire system:

```css
:root {
  --twants-primary: #10b981; /* Change accent color */
  --twants-radius: 0.25rem;  /* Sharper corners */
}
```
