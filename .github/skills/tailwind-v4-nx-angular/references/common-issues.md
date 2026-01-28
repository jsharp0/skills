# Common Issues: Tailwind v4 Migration in Angular Nx Monorepos

Detailed troubleshooting guide for specific errors encountered during Tailwind CSS v3 to v4 migration.

## PostCSS Plugin Errors

### "PostCSS plugin has moved to a separate package"

**Full error:**
```
Error: It looks like you're trying to use `tailwindcss` directly as a PostCSS plugin.
The PostCSS plugin has moved to a separate package, so to continue using Tailwind CSS
with PostCSS you'll need to install `@tailwindcss/postcss` and update your PostCSS configuration.
    at Object.lt [as default] (/path/to/node_modules/tailwindcss/dist/lib.js:38:1643)
    at StylesheetPluginFactory.initPostcss
```

**Root Cause:**
In Tailwind v4, the PostCSS plugin was extracted to a separate `@tailwindcss/postcss` package. The main `tailwindcss` package no longer exports a PostCSS plugin.

**This error occurs even if `@tailwindcss/postcss` is installed** when:
- PostCSS config still references `tailwindcss` instead of `@tailwindcss/postcss`
- Multiple conflicting PostCSS configs exist in the workspace
- The wrong PostCSS config is being picked up by the build process
- Old cached builds are being used

**Resolution Steps:**

1. **Find all PostCSS configs:**
   ```bash
   find . -name "postcss.config.*" -o -name ".postcssrc*" 2>/dev/null | grep -v node_modules
   ```

2. **Check each config file for incorrect references:**
   ```javascript
   // WRONG - causes the error
   module.exports = {
     plugins: {
       tailwindcss: {},  // This triggers the error
       autoprefixer: {},
     },
   }
   ```

3. **Correct configuration:**
   ```json
   // .postcssrc.json (recommended for Angular)
   {
     "plugins": {
       "@tailwindcss/postcss": {}
     }
   }
   ```

4. **Remove autoprefixer** - Tailwind v4 handles vendor prefixing internally via Lightning CSS:
   ```bash
   npm uninstall autoprefixer
   ```

5. **Clear caches and rebuild:**
   ```bash
   rm -rf node_modules/.cache dist .angular/cache
   nx reset  # If using Nx
   npm run build
   ```

### PostCSS Config Not Being Found

**Symptom:** Tailwind styles not applied, no errors shown.

**Check config locations (in order of precedence for Angular):**
1. `apps/your-app/.postcssrc.json` (app-level, recommended for Nx)
2. `.postcssrc.json` (workspace root)
3. `postcss.config.js` or `postcss.config.mjs` (workspace root)

**For Nx monorepos:** Create the config at the **app level**, not workspace root:
```
apps/
└── my-app/
    ├── .postcssrc.json  ← Create here
    └── src/
        └── styles.css
```

## Build Configuration Errors

### Build Fails with Webpack Executor

**Symptom:** Build crashes or hangs with `@nx/angular:webpack-browser` executor.

**Solution:** Switch to esbuild executor:

```json
// apps/my-app/project.json
{
  "targets": {
    "build": {
      "executor": "@nx/angular:browser-esbuild",
      "options": {
        "outputPath": "dist/apps/my-app",
        "index": "apps/my-app/src/index.html",
        "main": "apps/my-app/src/main.ts",
        "styles": ["apps/my-app/src/styles.css"],
        "tsConfig": "apps/my-app/tsconfig.app.json"
      }
    }
  }
}
```

### "Cannot find any CSS files that reference Tailwind CSS"

**Symptom:** Upgrade tool reports no CSS files found.

**Cause:** Entry point is an SCSS file, which the upgrade tool ignores.

**Solution for SCSS projects:**

1. Temporarily create a CSS file with Tailwind imports:
   ```css
   /* temp-tailwind.css */
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

2. Run upgrade tool targeting that file

3. Apply the generated changes to your project

4. Create a permanent `tailwind.css` file (see SCSS workaround below)

## @apply Directive Errors

### "Cannot apply unknown utility class: [class-name]"

**Symptom:** Build fails when using `@apply` in component CSS files.

**Cause:** Tailwind v4 processes each CSS file independently. Component styles don't have access to Tailwind utilities unless explicitly referenced.

**Solution 1 - Add @reference directive:**

```css
/* component.component.css */
@reference "tailwindcss";

:host {
  @apply bg-gray-100 p-4;
}

.button {
  @apply px-4 py-2 rounded;
}
```

**Solution 2 - Reference main styles file:**

```css
/* component.component.css */
@reference "../../../styles.css";

.card {
  @apply shadow-lg rounded-xl;
}
```

**Solution 3 - Consolidate @apply usage:**

Move all `@apply` rules to your main `styles.css` file and use regular class names in components:

```css
/* styles.css */
@import 'tailwindcss';

.btn-primary {
  @apply bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600;
}
```

```html
<!-- component.html -->
<button class="btn-primary">Click me</button>
```

### @apply with Custom Theme Values

**Symptom:** `@apply` fails for custom colors defined in `@theme`.

**Solution:** Ensure `@theme` is defined before `@apply` usage, and use `@reference` in component files:

```css
/* styles.css */
@import 'tailwindcss';

@theme {
  --color-brand: #3b82f6;
}
```

```css
/* component.css */
@reference "../../styles.css";  /* Must reference file with @theme */

.brand-button {
  @apply bg-brand text-white;
}
```

## SCSS Compatibility Issues

### Tailwind Directives Don't Work in SCSS

**Symptom:** `@import 'tailwindcss'` in SCSS files causes errors or is ignored.

**Cause:** Tailwind v4 does not support SCSS preprocessing.

**Solution - Separate CSS File:**

1. Create `src/tailwind.css`:
   ```css
   @import 'tailwindcss';

   @theme {
     /* Your custom theme */
   }
   ```

2. Update build configuration to include both files:
   ```json
   // project.json
   {
     "targets": {
       "build": {
         "options": {
           "styles": [
             "apps/my-app/src/tailwind.css",
             "apps/my-app/src/styles.scss"
           ]
         }
       }
     }
   }
   ```

3. Use Tailwind classes in templates, SCSS for other styling needs.

### HMR Not Working with SCSS + Tailwind

**Symptom:** Hot module replacement breaks when using SCSS files alongside Tailwind.

**Workaround:**
- Keep Tailwind in a separate CSS file
- Avoid importing Tailwind from SCSS files
- Consider migrating fully to CSS (Tailwind v4 supports CSS nesting natively)

## Monorepo-Specific Issues

### CSS Contains Classes from Unrelated Libraries

**Symptom:** Production CSS is much larger than expected, contains classes from apps/libs you don't depend on.

**Cause:** Tailwind scans from `process.cwd()` (workspace root), finding all files.

**Solution - Restrict scanning with @source:**

```css
/* apps/my-app/src/styles.css */
@import 'tailwindcss' source('./app');

/* Only include libraries this app actually uses */
@source "../../../libs/ui-components/src";
@source "../../../libs/shared/utils/src";
```

### @source Paths Are Incorrect After Restructuring

**Symptom:** Tailwind classes stop working after moving files/libraries.

**Solution - Use Nx Sync Generator:**

```bash
npm install @juristr/nx-tailwind-sync
```

```json
// project.json
{
  "targets": {
    "build": {
      "syncGenerators": ["@juristr/nx-tailwind-sync:source-directives"]
    }
  }
}
```

The generator automatically updates `@source` directives based on your dependency graph.

### Different Apps Need Different Tailwind Configs

**Solution:** Each app should have its own:
- `.postcssrc.json` in app directory
- `styles.css` with its own `@theme` configuration
- `@source` directives for its specific dependencies

## Theme Migration Issues

### Custom Colors Not Working

**v3 config:**
```javascript
// tailwind.config.js (DELETE THIS FILE)
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#3b82f6',
        secondary: '#10b981',
      }
    }
  }
}
```

**v4 CSS:**
```css
@import 'tailwindcss';

@theme {
  --color-primary: #3b82f6;
  --color-secondary: #10b981;
}
```

**Usage remains the same:**
```html
<div class="bg-primary text-secondary">...</div>
```

### Opacity Modifiers Changed

**v3 (no longer works):**
```html
<div class="bg-blue-500 bg-opacity-50">
```

**v4:**
```html
<div class="bg-blue-500/50">
```

**Find and replace pattern:**
```
bg-opacity-(\d+) → (add /\1 to the preceding bg-* class)
text-opacity-(\d+) → (add /\1 to the preceding text-* class)
```

### Border Colors Changed

**Symptom:** Borders look different (darker/different color).

**Cause:** v3 defaulted to `gray-200`; v4 defaults to `currentColor`.

**Fix:** Explicitly set border colors:
```html
<!-- Before (v3 implicit gray) -->
<div class="border">

<!-- After (v4 explicit) -->
<div class="border border-gray-200">
```

## Plugin Compatibility

### Third-Party Tailwind Plugins Don't Work

**Symptom:** Plugins from v3 cause errors or have no effect.

**Check plugin v4 compatibility:**
- Official plugins (`@tailwindcss/forms`, `@tailwindcss/typography`) have v4 versions
- Community plugins may not be updated yet

**For compatible plugins, use @plugin:**
```css
@import 'tailwindcss';
@plugin "@tailwindcss/forms";
@plugin "@tailwindcss/typography";
```

**For incompatible plugins:**
- Check for v4 updates on npm/GitHub
- Find alternative approaches using native CSS or Tailwind utilities
- Consider implementing the needed styles manually

## Development Environment Issues

### IDE Shows Errors for Tailwind v4 Syntax

**Solution:** Update Tailwind CSS IntelliSense extension:
- VS Code: Update "Tailwind CSS IntelliSense" to latest version
- Ensure workspace uses local `tailwindcss` package, not global

### Styles Not Updating in Browser

**Checklist:**
1. Clear browser cache (hard refresh: Cmd+Shift+R / Ctrl+Shift+R)
2. Clear build caches: `rm -rf dist .angular/cache node_modules/.cache`
3. Restart dev server: `nx serve my-app`
4. Verify PostCSS config is being picked up (check build output)
5. Ensure no `tailwind.config.js` exists (delete it)

## Quick Diagnostic Commands

```bash
# Check installed versions
npm ls tailwindcss @tailwindcss/postcss postcss

# Find all PostCSS configs
find . -name "postcss*" -o -name ".postcssrc*" | grep -v node_modules

# Find all Tailwind configs (should be empty after migration)
find . -name "tailwind.config.*" | grep -v node_modules

# Check for old Tailwind directives in CSS
grep -r "@tailwind" --include="*.css" --include="*.scss" .

# Verify CSS entry point has correct import
grep -l "@import.*tailwindcss" apps/*/src/*.css libs/*/src/*.css 2>/dev/null
```
