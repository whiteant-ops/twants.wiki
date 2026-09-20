# JavaScript Layer

## Overview

The JavaScript layer provides optional interactive behavior for components. CSS alone handles static styling; JS adds interactivity.

## Components

| Component | Purpose |
|---|---|
| `theme-switcher` | Toggle light/dark mode |
| `dropdown` | Dropdown menus |
| `modal` | Dialog/toast management |
| `tabs` | Tab panel switching |
| `toast` | Toast notifications |
| `command-palette` | Command palette UI |

## Usage

```js
import { initThemeSwitcher } from 'twants/components/theme-switcher';
initThemeSwitcher();
```

## Philosophy

- **Small** — each component is a few KB
- **Optional** — CSS works without JS
- **Tree-shakeable** — import only what you use
- **Framework-agnostic** — works with vanilla JS or any framework
