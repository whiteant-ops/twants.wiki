# Recipe: Mica Background

## Goal

Add a subtle gradient background inspired by Windows Mica/Acrylic effects.

## Steps

1. Apply to `body` or a container:

```css
body {
  background:
    radial-gradient(1200px 600px at 10% -10%,
      color-mix(in srgb, var(--twants-primary) 10%, transparent),
      transparent 60%),
    radial-gradient(900px 500px at 100% 0%,
      color-mix(in srgb, var(--twants-info) 7%, transparent),
      transparent 55%);
  background-attachment: fixed;
}
```

2. Ensure `--twants-background` is set for the base color.

## Result

A soft, translucent gradient overlay that gives depth to the UI.
