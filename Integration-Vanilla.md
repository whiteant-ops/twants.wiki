# Integration: Vanilla HTML/CSS/JS

## Goal

Use TWANTS without any framework.

## Steps

1. Add TWANTS via CDN or npm.

### CDN

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/twants/styles/index.css">
<script type="module" src="https://cdn.jsdelivr.net/npm/twants"></script>
```

### npm

```bash
npm install twants
```

```js
import 'twants/styles';
import 'twants';
```

2. Use component classes:

```html
<button class="twants-button twants-button-primary">Click me</button>

<div class="twants-card">
  <div class="twants-card-header">
    <div class="twants-card-title">Title</div>
  </div>
  <div class="twants-card-body">Content</div>
</div>
```

## Result

TWANTS components work in any HTML page.
