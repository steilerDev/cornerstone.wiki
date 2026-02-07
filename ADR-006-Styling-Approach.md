# ADR-006: Styling Approach

## Status

Accepted

## Context

Cornerstone needs a CSS approach that supports:

- Responsive design (desktop, tablet, mobile-friendly)
- Consistent design system (colors, spacing, typography)
- Interactive components (Gantt chart, drag-and-drop, modals, forms)
- Touch-friendly interfaces for mobile/tablet
- Fast development iteration
- Small production bundle size

### Alternatives Considered

**CSS Modules**
- Scoped CSS per component; no class name collisions
- Standard CSS syntax with module import
- No design system out of the box; everything custom
- Verbose for responsive styles (media queries in each module)
- No utility classes; requires writing more CSS for common patterns

**styled-components / Emotion (CSS-in-JS)**
- Dynamic styles based on props
- Runtime CSS injection -- adds JavaScript overhead
- Larger bundle size due to runtime
- SSR hydration complexity (not needed here, but a general concern)
- Good component encapsulation but slower development for layout work

**Tailwind CSS v4**
- Utility-first CSS framework with zero runtime
- Excellent responsive design utilities (`sm:`, `md:`, `lg:` prefixes)
- Design system built in (spacing, colors, typography scales)
- v4 uses CSS-native `@import` and `@layer` -- no PostCSS config or `tailwind.config.js` needed
- First-class Vite plugin (`@tailwindcss/vite`) for optimal build integration
- Purges unused styles automatically in production (tiny CSS bundles)
- Can be extended with custom design tokens via CSS custom properties
- Works well with component libraries like shadcn/ui (Radix UI primitives + Tailwind)

## Decision

Use **Tailwind CSS v4** for styling, integrated via the `@tailwindcss/vite` plugin.

### Component Library Strategy

For common UI components (buttons, inputs, dialogs, dropdowns, etc.), use **shadcn/ui** patterns:
- Based on Radix UI primitives (accessible, unstyled headless components)
- Styled with Tailwind CSS utility classes
- Components are copied into the project (not installed as a dependency) -- full ownership and customization

This will be set up when the UI shell is implemented in EPIC-02.

### CSS Entry Point

```css
/* client/src/styles/index.css */
@import 'tailwindcss';
```

Tailwind CSS v4 does not require a `tailwind.config.js` or `postcss.config.js`. Configuration is done via CSS custom properties and `@theme` directives directly in CSS files.

## Consequences

### Positive
- Rapid UI development with utility classes -- no context switching to CSS files
- Built-in responsive design system reduces custom media query work
- Tiny production CSS bundles (only used utilities are included)
- No runtime overhead (pure CSS output)
- Tailwind v4's CSS-native approach eliminates configuration files
- shadcn/ui provides accessible, well-tested component primitives

### Negative
- Long class strings in JSX can reduce readability (mitigated by extracting components)
- Team must learn Tailwind's utility class names (good documentation and IDE plugins help)
- Custom Gantt chart components will need a mix of Tailwind utilities and custom CSS
- Tailwind v4 is relatively new; some community resources still reference v3 patterns
