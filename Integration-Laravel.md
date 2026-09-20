# Integration: Laravel

## Goal

Use TWANTS in a Laravel project.

## Steps

1. Install TWANTS via npm:

```bash
npm install twants
```

2. Import in your CSS:

```css
@import 'twants/styles';
```

3. Import in your JS:

```js
import 'twants';
```

4. Use component classes in Blade templates:

```html
<button class="twants-button twants-button-primary">Click me</button>
```

## Vite Config

Ensure Vite processes CSS with Tailwind:

```js
import tailwindcss from '@tailwindcss/vite';
export default {
  plugins: [tailwindcss()],
};
```
