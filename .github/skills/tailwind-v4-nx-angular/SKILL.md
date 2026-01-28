---
name: Tailwind CSS v4 Migration for Angular Nx Monorepos
description: Upgrade Tailwind CSS from v3 to v4 in Angular monorepos using Nx. Use when migrating existing Tailwind v3 projects, troubleshooting PostCSS plugin errors, configuring @source directives for monorepo optimization, resolving @apply errors in component styles, or setting up Tailwind v4 with SCSS workarounds. Covers common pitfalls specific to Nx workspace structure and Angular build configurations.
---

# Tailwind CSS v4 Migration for Angular Nx Monorepos

Comprehensive guide for upgrading Tailwind CSS from v3 to v4 in Angular applications within Nx monorepos. This migration is more complex than standalone Angular apps due to Nx's workspace structure and build processes.

## Prerequisites

- **Node.js 20+** (required for the upgrade tool)
- **Angular CLI 19.1.5+** (allows tailwindcss v4.x as peer dependency)
- **Nx 18+** recommended

## Quick Start: Fresh Tailwind v4 Setup

For new projects or manual migration:

### 1. Install Dependencies

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

### 2. Create PostCSS Configuration

Create `.postcssrc.json` in your **application root** (e.g., `apps/my-app/.postcssrc.json`):

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

### 3. Import Tailwind in Your Styles

Replace your old Tailwind directives in `styles.css`:

```css
/* OLD v3 way - REMOVE THIS */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* NEW v4 way */
@import 'tailwindcss';
```

### 4. Delete tailwind.config.js

Tailwind v4 uses CSS-first configuration. Your `tailwind.config.js` is no longer needed and **must be deleted** for builds to succeed.

## Migrating from v3 to v4

### Using the Upgrade Tool

The automated upgrade tool handles most migration tasks:

```bash
npx @tailwindcss/upgrade@next
```

**Important limitations:**
- Does not work with `.scss` files
- Requires Node.js 20+
- May report "Cannot find any CSS files" if your entry point is SCSS

### Manual Migration Steps

1. **Update dependencies:**
   ```bash
   npm uninstall tailwindcss autoprefixer
   npm install tailwindcss@latest @tailwindcss/postcss postcss
   ```

2. **Update PostCSS config** - See configuration section above

3. **Update CSS imports** - Replace `@tailwind` directives with `@import 'tailwindcss'`

4. **Delete `tailwind.config.js`** - Critical for v4 to work

5. **Migrate custom theme values** to CSS variables using `@theme`:
   ```css
   @import 'tailwindcss';

   @theme {
     --color-brand: #3b82f6;
     --font-display: 'Inter', sans-serif;
   }
   ```

## Nx Monorepo-Specific Configuration

### The Monorepo Scanning Problem

In Nx monorepos, `@tailwindcss/postcss` uses `process.cwd()` as its scanning base. When building an app, Tailwind scans your **entire workspace**, not just your application. This causes:

- Bloated CSS with unused classes from other apps/libs
- Slower builds
- Unpredictable output

### Solution: Use @source Directives

Restrict Tailwind's scanning to only relevant files:

```css
/* apps/my-app/src/styles.css */
@import 'tailwindcss' source('./app');

/* Explicitly include shared libraries */
@source "../../../libs/ui-components/src";
@source "../../../libs/shared-styles/src";
```

### Automated @source Management with Nx Sync Generators

For larger teams, use `@juristr/nx-tailwind-sync` to automatically manage `@source` directives:

```bash
npm install @juristr/nx-tailwind-sync
```

Add to your app's `project.json`:

```json
{
  "targets": {
    "build": {
      "syncGenerators": ["@juristr/nx-tailwind-sync:source-directives"]
    }
  }
}
```

This keeps `@source` directives synchronized with your project's dependency graph.

## Common Errors and Solutions

### Error: PostCSS Plugin Has Moved

```
Error: It looks like you're trying to use `tailwindcss` directly as a PostCSS plugin.
The PostCSS plugin has moved to a separate package, so to continue using Tailwind CSS
with PostCSS you'll need to install `@tailwindcss/postcss` and update your PostCSS configuration.
```

**Cause:** Your PostCSS configuration references `tailwindcss` instead of `@tailwindcss/postcss`.

**Solutions (try in order):**

1. **Ensure correct PostCSS config exists** at your app root (not just workspace root):
   ```json
   // apps/my-app/.postcssrc.json
   {
     "plugins": {
       "@tailwindcss/postcss": {}
     }
   }
   ```

2. **Delete old postcss.config.js** if it references `tailwindcss`:
   ```javascript
   // DELETE THIS FILE or update it:
   module.exports = {
     plugins: {
       tailwindcss: {}, // WRONG - this causes the error
       autoprefixer: {},
     },
   }
   ```

3. **Move dependencies from devDependencies to dependencies** in `package.json`:
   ```json
   {
     "dependencies": {
       "tailwindcss": "^4.x.x",
       "@tailwindcss/postcss": "^4.x.x",
       "postcss": "^8.x.x"
     }
   }
   ```

4. **Clear node_modules and reinstall:**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

5. **Check for conflicting PostCSS configs** - Search for all PostCSS configs in your workspace:
   ```bash
   find . -name "postcss.config.*" -o -name ".postcssrc*"
   ```

### Error: Cannot Apply Unknown Utility Class

```
Cannot apply unknown utility class: bg-white
```

**Cause:** In v4, component stylesheets processed separately from the main CSS file don't have access to Tailwind's utilities.

**Solution:** Add `@reference` directive to component CSS files that use `@apply`:

```css
/* my-component.component.css */
@reference "tailwindcss";

:host {
  @apply bg-white p-4 rounded-lg;
}
```

Or reference your main CSS file:

```css
/* my-component.component.css */
@reference "../../../styles.css";

.my-class {
  @apply flex items-center gap-2;
}
```

**Alternative:** Move `@apply` rules to your main `styles.css` file where possible.

### Build Executor Compatibility Issues

Some Nx/Angular build executors don't work well with Tailwind v4.

**If using `@nx/angular:webpack-browser`:**

Consider switching to `@nx/angular:browser-esbuild`:

```json
// project.json
{
  "targets": {
    "build": {
      "executor": "@nx/angular:browser-esbuild",
      "options": {
        // ...
      }
    }
  }
}
```

### SCSS Compatibility

**Tailwind v4 does not support SCSS preprocessing.** You cannot use Tailwind directives directly in `.scss` files.

**Workaround - Parallel CSS Files:**

1. Create a dedicated `tailwind.css` file:
   ```css
   /* src/tailwind.css */
   @import 'tailwindcss';
   ```

2. Include both files in your `angular.json` or `project.json`:
   ```json
   {
     "styles": [
       "apps/my-app/src/tailwind.css",
       "apps/my-app/src/styles.scss"
     ]
   }
   ```

3. Use SCSS for non-Tailwind styles, CSS for Tailwind.

**Alternative:** Consider migrating away from SCSS. Tailwind v4 with modern CSS supports many SCSS features natively (nesting, variables via CSS custom properties).

### Removed/Changed Utility Classes

Some v3 utilities were removed or changed in v4:

| v3 Syntax | v4 Replacement |
|-----------|----------------|
| `bg-opacity-50` | `bg-{color}/50` (e.g., `bg-blue-500/50`) |
| `text-opacity-75` | `text-{color}/75` |
| `border-opacity-*` | `border-{color}/{opacity}` |
| `ring-opacity-*` | `ring-{color}/{opacity}` |

### Default Border/Placeholder Color Changes

**In v3:** `border-*` used `gray-200` by default; placeholders used `gray-400`.

**In v4:** Borders default to `currentColor`; placeholders use `currentColor` at 50% opacity.

If your UI looks different after migration, explicitly set border colors:

```html
<!-- v3 (implicit gray border) -->
<div class="border">

<!-- v4 (explicit color needed for same appearance) -->
<div class="border border-gray-200">
```

## PostCSS Configuration Options

### Basic Configuration

```json
// .postcssrc.json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

### With Additional Plugins

```javascript
// postcss.config.mjs
export default {
  plugins: {
    '@tailwindcss/postcss': {},
    // Add other PostCSS plugins as needed
  },
};
```

### Configuration File Locations

PostCSS configs can live at:
- Workspace root: `/.postcssrc.json`
- App root: `/apps/my-app/.postcssrc.json` (recommended for Nx)
- Project root where `angular.json`/`project.json` exists

**In Nx monorepos, prefer app-level configs** to avoid conflicts between apps with different Tailwind setups.

## Theme Configuration with @theme

Tailwind v4 introduces CSS-first configuration using the `@theme` directive. This replaces `tailwind.config.js` for most use cases, defining design tokens directly in CSS.

### Basic @theme Syntax

```css
@import 'tailwindcss';

@theme {
  /* Variables defined here become utility classes */
  --color-brand: #3b82f6;
  --font-display: 'Satoshi', sans-serif;
  --breakpoint-3xl: 1920px;
}
```

Variables in `@theme` are **not regular CSS variables**—they instruct Tailwind to generate corresponding utility classes. For example, `--color-brand` creates `bg-brand`, `text-brand`, `border-brand`, etc.

### Theme Variable Namespaces

Each namespace generates specific utility classes:

| Namespace | Example Variable | Generated Utilities |
|-----------|------------------|---------------------|
| `--color-*` | `--color-brand-500: #3b82f6` | `bg-brand-500`, `text-brand-500`, `border-brand-500` |
| `--font-*` | `--font-display: 'Inter'` | `font-display` |
| `--text-*` | `--text-tiny: 0.625rem` | `text-tiny` |
| `--font-weight-*` | `--font-weight-semibold: 600` | `font-semibold` |
| `--leading-*` | `--leading-relaxed: 1.75` | `leading-relaxed` |
| `--tracking-*` | `--tracking-tight: -0.025em` | `tracking-tight` |
| `--spacing-*` | `--spacing-18: 4.5rem` | `p-18`, `m-18`, `gap-18`, `w-18`, `h-18` |
| `--radius-*` | `--radius-xl: 1rem` | `rounded-xl` |
| `--shadow-*` | `--shadow-soft: 0 2px 8px rgba(0,0,0,0.1)` | `shadow-soft` |
| `--breakpoint-*` | `--breakpoint-3xl: 1920px` | `3xl:` responsive prefix |
| `--animate-*` | `--animate-fade-in: fade-in 0.3s ease` | `animate-fade-in` |
| `--ease-*` | `--ease-bounce: cubic-bezier(0.68,-0.55,0.265,1.55)` | `ease-bounce` |
| `--blur-*` | `--blur-xs: 2px` | `blur-xs` |
| `--aspect-*` | `--aspect-portrait: 3/4` | `aspect-portrait` |
| `--container-*` | `--container-lg: 1024px` | `max-w-lg` |

### Defining Custom Colors

```css
@theme {
  /* Single color */
  --color-primary: #3b82f6;

  /* Color with shades (generates bg-brand-100, bg-brand-500, etc.) */
  --color-brand-50: #eff6ff;
  --color-brand-100: #dbeafe;
  --color-brand-200: #bfdbfe;
  --color-brand-300: #93c5fd;
  --color-brand-400: #60a5fa;
  --color-brand-500: #3b82f6;
  --color-brand-600: #2563eb;
  --color-brand-700: #1d4ed8;
  --color-brand-800: #1e40af;
  --color-brand-900: #1e3a8a;
  --color-brand-950: #172554;

  /* Using modern color formats */
  --color-accent: oklch(0.7 0.15 200);
  --color-surface: hsl(220 15% 97%);
}
```

### Defining Custom Fonts

```css
@theme {
  /* Override default sans-serif */
  --font-sans: 'Inter', ui-sans-serif, system-ui, sans-serif;

  /* Add custom font families */
  --font-display: 'Satoshi', 'Inter', sans-serif;
  --font-mono: 'Fira Code', 'JetBrains Mono', monospace;
  --font-serif: 'Merriweather', 'Georgia', serif;
}
```

Usage in templates:
```html
<h1 class="font-display text-4xl">Heading</h1>
<code class="font-mono">console.log('hello')</code>
```

### Defining Custom Spacing

```css
@theme {
  /* Named spacing values */
  --spacing-xs: 0.25rem;   /* 4px */
  --spacing-sm: 0.5rem;    /* 8px */
  --spacing-md: 1rem;      /* 16px */
  --spacing-lg: 1.5rem;    /* 24px */
  --spacing-xl: 2rem;      /* 32px */

  /* Numeric extensions */
  --spacing-18: 4.5rem;    /* 72px - fills gap between 16 and 20 */
  --spacing-128: 32rem;    /* 512px - for large layouts */

  /* Semantic spacing */
  --spacing-gutter: 1.5rem;
  --spacing-section: 4rem;
}
```

Usage:
```html
<div class="p-gutter mb-section gap-lg">...</div>
```

### Defining Breakpoints

```css
@theme {
  /* Add custom breakpoint */
  --breakpoint-3xl: 1920px;
  --breakpoint-4xl: 2560px;

  /* Override existing breakpoints */
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
  --breakpoint-2xl: 1536px;
}
```

### Defining Shadows

```css
@theme {
  /* Simple shadows */
  --shadow-soft: 0 2px 8px rgba(0, 0, 0, 0.08);
  --shadow-glow: 0 0 20px rgba(59, 130, 246, 0.5);

  /* Complex layered shadow */
  --shadow-elevated:
    0 1px 2px rgba(0, 0, 0, 0.05),
    0 4px 6px rgba(0, 0, 0, 0.05),
    0 12px 24px rgba(0, 0, 0, 0.1);
}
```

### Defining Animations

```css
@theme {
  --animate-fade-in: fade-in 0.3s ease-out;
  --animate-slide-up: slide-up 0.4s ease-out;
  --animate-bounce-in: bounce-in 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

/* Define the keyframes outside @theme */
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-up {
  from { transform: translateY(10px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

@keyframes bounce-in {
  0% { transform: scale(0.9); opacity: 0; }
  50% { transform: scale(1.02); }
  100% { transform: scale(1); opacity: 1; }
}
```

### Overriding Default Theme Values

To completely replace a namespace (remove all defaults):

```css
@theme {
  /* Remove ALL default colors, keep only these */
  --color-*: initial;

  --color-white: #ffffff;
  --color-black: #000000;
  --color-gray-50: #f9fafb;
  --color-gray-900: #111827;
  --color-primary: #3b82f6;
  --color-secondary: #10b981;
}
```

**Warning:** Using `--color-*: initial` removes `red-500`, `blue-500`, etc. Only do this if you want a minimal, custom-only palette.

### @theme inline Option

For CSS variables that should exist but NOT generate utility classes, use `@theme inline`:

```css
@theme inline {
  /* These become CSS variables but NOT utility classes */
  --color-surface: #ffffff;
  --color-surface-hover: #f9fafb;
  --radius-card: 0.75rem;
}
```

Access them via `var()`:
```css
.card {
  background: var(--color-surface);
  border-radius: var(--radius-card);
}
.card:hover {
  background: var(--color-surface-hover);
}
```

### Combining @theme with :root

Use `@theme` for design tokens that need utility classes. Use `:root` for CSS variables that don't:

```css
@import 'tailwindcss';

@theme {
  /* Generates utilities */
  --color-primary: var(--brand-color);
  --font-sans: var(--body-font);
}

:root {
  /* No utilities generated, just CSS variables */
  --brand-color: #3b82f6;
  --body-font: 'Inter', sans-serif;
  --header-height: 64px;
  --sidebar-width: 280px;
}
```

## Migrating Theme from v3 to v4

### Migration Overview

| v3 (tailwind.config.js) | v4 (@theme in CSS) |
|-------------------------|---------------------|
| `theme.extend.colors.brand` | `--color-brand` |
| `theme.extend.fontFamily.display` | `--font-display` |
| `theme.extend.spacing['18']` | `--spacing-18` |
| `theme.extend.screens['3xl']` | `--breakpoint-3xl` |
| `theme.extend.borderRadius.xl` | `--radius-xl` |
| `theme.extend.boxShadow.soft` | `--shadow-soft` |

### Complete Migration Example

**v3 tailwind.config.js:**
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          900: '#1e3a8a',
        },
        surface: '#ffffff',
        'surface-secondary': '#f9fafb',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        display: ['Satoshi', 'Inter', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
      },
      fontSize: {
        'tiny': '0.625rem',
        'huge': '5rem',
      },
      spacing: {
        '18': '4.5rem',
        '128': '32rem',
        'gutter': '1.5rem',
      },
      borderRadius: {
        '4xl': '2rem',
      },
      boxShadow: {
        'soft': '0 2px 8px rgba(0, 0, 0, 0.08)',
        'glow': '0 0 20px rgba(59, 130, 246, 0.5)',
      },
      screens: {
        '3xl': '1920px',
      },
      animation: {
        'fade-in': 'fade-in 0.3s ease-out',
      },
    },
  },
}
```

**v4 styles.css:**
```css
@import 'tailwindcss';

@theme {
  /* Colors */
  --color-brand-50: #eff6ff;
  --color-brand-100: #dbeafe;
  --color-brand-500: #3b82f6;
  --color-brand-600: #2563eb;
  --color-brand-900: #1e3a8a;
  --color-surface: #ffffff;
  --color-surface-secondary: #f9fafb;

  /* Fonts */
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-display: 'Satoshi', 'Inter', sans-serif;
  --font-mono: 'Fira Code', monospace;

  /* Font sizes */
  --text-tiny: 0.625rem;
  --text-huge: 5rem;

  /* Spacing */
  --spacing-18: 4.5rem;
  --spacing-128: 32rem;
  --spacing-gutter: 1.5rem;

  /* Border radius */
  --radius-4xl: 2rem;

  /* Shadows */
  --shadow-soft: 0 2px 8px rgba(0, 0, 0, 0.08);
  --shadow-glow: 0 0 20px rgba(59, 130, 246, 0.5);

  /* Breakpoints */
  --breakpoint-3xl: 1920px;

  /* Animations */
  --animate-fade-in: fade-in 0.3s ease-out;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

**Then delete `tailwind.config.js`.**

### v3 to v4 Namespace Reference

See [Theme Migration Reference](references/theme-migration.md) for complete namespace mapping.

### Handling Plugins in v4

For official Tailwind plugins:

```css
@import 'tailwindcss';
@plugin "@tailwindcss/forms";
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/aspect-ratio";
```

### Using @config for Complex Configurations

If you need JavaScript logic (e.g., programmatic color generation, third-party plugins not yet v4-compatible):

```css
@import 'tailwindcss';
@config "../tailwind.config.js";
```

**Note:** This is a compatibility bridge. Migrate to pure CSS when possible.

## Dark Mode and Multiple Themes

### Basic Dark Mode with @theme

```css
@import 'tailwindcss';

@theme {
  --color-background: #ffffff;
  --color-foreground: #111827;
  --color-muted: #6b7280;
}

/* Dark mode overrides */
@media (prefers-color-scheme: dark) {
  :root {
    --color-background: #111827;
    --color-foreground: #f9fafb;
    --color-muted: #9ca3af;
  }
}
```

### Class-Based Dark Mode

```css
@import 'tailwindcss';

@theme {
  --color-bg: var(--theme-bg);
  --color-text: var(--theme-text);
}

:root {
  --theme-bg: #ffffff;
  --theme-text: #111827;
}

:root.dark {
  --theme-bg: #111827;
  --theme-text: #f9fafb;
}
```

Toggle with JavaScript:
```typescript
document.documentElement.classList.toggle('dark');
```

### Multi-Theme System

```css
@import 'tailwindcss';

@theme {
  --color-primary: var(--theme-primary);
  --color-secondary: var(--theme-secondary);
  --color-background: var(--theme-background);
}

/* Default theme */
:root, [data-theme="default"] {
  --theme-primary: #3b82f6;
  --theme-secondary: #10b981;
  --theme-background: #ffffff;
}

[data-theme="sunset"] {
  --theme-primary: #f97316;
  --theme-secondary: #eab308;
  --theme-background: #fffbeb;
}

[data-theme="ocean"] {
  --theme-primary: #0ea5e9;
  --theme-secondary: #06b6d4;
  --theme-background: #f0f9ff;
}
```

Switch themes:
```html
<html data-theme="sunset">
```

## Performance Optimizations

### 1. Restrict Source Scanning

Always use `@source` directives in monorepos:

```css
@import 'tailwindcss' source('./app');
@source "../../../libs/ui/src";
```

### 2. Use Browser Targeting

Tailwind v4 requires modern browsers (Safari 16.4+, Chrome 111+, Firefox 128+). If you don't need legacy support, the output CSS is smaller and faster.

### 3. Enable Build Caching

In Nx, ensure build caching is configured for faster rebuilds:

```json
// nx.json
{
  "targetDefaults": {
    "build": {
      "cache": true
    }
  }
}
```

## Verification Checklist

After migration, verify:

- [ ] `npm run build` completes without errors
- [ ] No PostCSS plugin errors in console
- [ ] Tailwind classes render correctly in the browser
- [ ] Component-level `@apply` directives work (add `@reference` if needed)
- [ ] Custom theme values (colors, fonts) are applied
- [ ] Production build CSS is not bloated (check file size)
- [ ] Hot module replacement (HMR) works in development

## Troubleshooting Steps

If you're stuck:

1. **Verify correct packages are installed:**
   ```bash
   npm ls tailwindcss @tailwindcss/postcss postcss
   ```

2. **Check for multiple PostCSS configs:**
   ```bash
   find . -name "postcss*" -o -name ".postcssrc*" | grep -v node_modules
   ```

3. **Delete tailwind.config.js** - This is the #1 cause of migration failures

4. **Clear all caches:**
   ```bash
   rm -rf node_modules/.cache
   rm -rf dist
   rm -rf .angular/cache
   nx reset
   ```

5. **Check Angular CLI version:**
   ```bash
   ng version
   ```
   Ensure `@angular/cli` is 19.1.5+

## Working Example Structure

```
my-nx-workspace/
├── apps/
│   └── my-app/
│       ├── .postcssrc.json          # PostCSS config for this app
│       ├── src/
│       │   ├── styles.css           # @import 'tailwindcss'
│       │   └── app/
│       │       └── app.component.css # Uses @reference if needed
│       └── project.json
├── libs/
│   └── ui-components/
│       └── src/
│           └── lib/
│               └── button/
│                   └── button.component.css  # @reference "tailwindcss"
├── package.json                      # tailwindcss, @tailwindcss/postcss, postcss
└── nx.json
```

## See Also

- [Common Issues and Solutions](references/common-issues.md)
- [Theme Migration Reference (v3 to v4)](references/theme-migration.md)
- [Official Tailwind CSS Upgrade Guide](https://tailwindcss.com/docs/upgrade-guide)
- [Official Theme Variables Documentation](https://tailwindcss.com/docs/theme)
- [Nx Blog: Configure Tailwind v4 with Angular](https://nx.dev/blog/setup-tailwind-4-angular-nx-workspace)
