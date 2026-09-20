# Contributing Deep Dive

## Getting Started

1. Fork the repository
2. Clone your fork
3. Install dependencies: `npm install`
4. Run dev server: `npm run dev`

## Development Workflow

1. Create a feature branch
2. Make your changes
3. Run `npm run typecheck` and `npm run build`
4. Submit a pull request

## Code Standards

- TypeScript for all JS/TS files
- CSS custom properties for all visual values
- Follow existing patterns
- Write accessible HTML

## Component Guidelines

- Keep components small and focused
- CSS handles styling, JS handles interactivity
- Follow WAI-ARIA patterns
- Support keyboard navigation

## Testing

- Run `npm run typecheck` before submitting
- Ensure build passes
- Test in multiple browsers
- Test with screen readers

## Documentation

- Update docs for new components
- Add examples
- Follow existing doc patterns
