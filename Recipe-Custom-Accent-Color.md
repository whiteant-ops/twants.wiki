# Recipe: Custom Accent Color

## Goal

Change the primary/accent color of TWANTS to match your brand.

## Steps

1. Open or create your CSS entry point.
2. Override the primary token:

```css
:root {
  --twants-primary: #10b981; /* Your brand color */
}
```

3. Optionally override hover/active states:

```css
:root {
  --twants-primary-hover: #059669;
  --twants-primary-active: #047857;
}
```

## Result

All components using `--twants-primary` will automatically use your brand color.
