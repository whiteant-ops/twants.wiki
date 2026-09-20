# Recipe: Desktop Title Bar

## Goal

Style the native title bar in Tauri or Wails desktop apps to match TWANTS.

## Steps

1. In your Tauri/Wails config, enable transparent title bar.
2. Apply TWANTS tokens to the title bar area:

```css
.titlebar {
  height: 2rem;
  background: var(--twants-surface);
  border-bottom: 1px solid var(--twants-border);
}
```

3. Style window controls to match TWANTS theme.

## Result

A seamless desktop app experience with consistent theming.
