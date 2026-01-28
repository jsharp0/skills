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

## CSS-First Configuration (@theme)

Tailwind v4 replaces `tailwind.config.js` with CSS-based configuration:

```css
@import 'tailwindcss';

@theme {
  /* Custom colors */
  --color-brand-primary: #3b82f6;
  --color-brand-secondary: #10b981;

  /* Custom fonts */
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-mono: 'Fira Code', monospace;

  /* Custom spacing */
  --spacing-18: 4.5rem;

  /* Custom breakpoints */
  --breakpoint-3xl: 1920px;
}
```

### Migrating Theme Configuration

**v3 tailwind.config.js:**
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: '#3b82f6',
      },
      fontFamily: {
        display: ['Inter', 'sans-serif'],
      },
    },
  },
}
```

**v4 styles.css:**
```css
@import 'tailwindcss';

@theme {
  --color-brand: #3b82f6;
  --font-display: 'Inter', sans-serif;
}
```

## Using @config for Legacy Config Files

If you must keep a JavaScript config (e.g., for plugins), use `@config`:

```css
@import 'tailwindcss';
@config "../tailwind.config.js";
```

**Note:** This is a compatibility feature. Prefer migrating to CSS-first configuration.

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
- [Official Tailwind CSS Upgrade Guide](https://tailwindcss.com/docs/upgrade-guide)
- [Nx Blog: Configure Tailwind v4 with Angular](https://nx.dev/blog/setup-tailwind-4-angular-nx-workspace)
