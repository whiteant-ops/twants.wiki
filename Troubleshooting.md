# Troubleshooting

## CSS not loading

- Ensure `twants/styles` or `twants/tokens` is imported in your CSS entry point.
- Check that Tailwind CSS v4 is configured correctly.

## JavaScript components not working

- Ensure `twants` is imported as an ES module.
- Check browser console for errors.

## Build errors

- Run `npm run typecheck` to check TypeScript types.
- Run `npm run build` to verify the build completes.

## Theme not switching

- Ensure the `theme-switcher` component is loaded.
- Check that CSS custom properties for light/dark mode are defined.

## Still stuck?

Open a [Q&A discussion](https://github.com/whiteant-ops/twants/discussions/categories/q-a) with details about your setup.
