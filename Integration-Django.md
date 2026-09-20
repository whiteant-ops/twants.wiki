# Integration: Django

## Goal

Use TWANTS in a Django project.

## Steps

1. Install TWANTS via npm:

```bash
npm install twants
```

2. Build CSS/JS with your bundler (Vite, Webpack).

3. Add to Django templates:

```html
<link rel="stylesheet" href="{% static 'styles/index.css' %}">
<script type="module" src="{% static 'js/main.js' %}"></script>
```

4. Use in templates:

```html
<button class="twants-button twants-button-primary">Click me</button>
```

## Alternative: CDN

Use TWANTS directly from CDN without a build step.
