# Theme Migration Reference: v3 to v4

Complete reference for migrating `tailwind.config.js` theme configuration to Tailwind v4's CSS-first `@theme` directive.

## Namespace Mapping Table

### Core Theme Variables

| v3 Config Key | v4 CSS Namespace | Example v3 | Example v4 |
|---------------|------------------|------------|------------|
| `colors` | `--color-*` | `colors: { brand: '#3b82f6' }` | `--color-brand: #3b82f6` |
| `fontFamily` | `--font-*` | `fontFamily: { display: ['Inter'] }` | `--font-display: 'Inter'` |
| `fontSize` | `--text-*` | `fontSize: { tiny: '0.625rem' }` | `--text-tiny: 0.625rem` |
| `fontWeight` | `--font-weight-*` | `fontWeight: { semibold: 600 }` | `--font-weight-semibold: 600` |
| `lineHeight` | `--leading-*` | `lineHeight: { relaxed: 1.625 }` | `--leading-relaxed: 1.625` |
| `letterSpacing` | `--tracking-*` | `letterSpacing: { tight: '-0.025em' }` | `--tracking-tight: -0.025em` |
| `spacing` | `--spacing-*` | `spacing: { '18': '4.5rem' }` | `--spacing-18: 4.5rem` |
| `screens` | `--breakpoint-*` | `screens: { '3xl': '1920px' }` | `--breakpoint-3xl: 1920px` |
| `borderRadius` | `--radius-*` | `borderRadius: { '4xl': '2rem' }` | `--radius-4xl: 2rem` |
| `boxShadow` | `--shadow-*` | `boxShadow: { soft: '0 2px 8px ...' }` | `--shadow-soft: 0 2px 8px ...` |

### Color-Specific Namespaces

In v3, you could define colors for specific utilities. In v4, use these specific namespaces:

| v3 Config Key | v4 CSS Namespace | Purpose |
|---------------|------------------|---------|
| `backgroundColor` | `--background-color-*` | Only `bg-*` utilities |
| `textColor` | `--text-color-*` | Only `text-*` utilities |
| `borderColor` | `--border-color-*` | Only `border-*` utilities |
| `divideColor` | `--divide-color-*` | Only `divide-*` utilities |
| `ringColor` | `--ring-color-*` | Only `ring-*` utilities |
| `outlineColor` | `--outline-color-*` | Only `outline-*` utilities |
| `caretColor` | `--caret-color-*` | Only `caret-*` utilities |
| `accentColor` | `--accent-color-*` | Only `accent-*` utilities |
| `fill` | `--fill-*` | SVG `fill-*` utilities |
| `stroke` | `--stroke-*` | SVG `stroke-*` utilities |

**Note:** Most projects should use the generic `--color-*` namespace, which applies to all color utilities.

### Effects & Filters

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `boxShadow` | `--shadow-*` | `shadow-{name}` |
| `boxShadowColor` | `--shadow-color-*` | `shadow-{color}` |
| `dropShadow` | `--drop-shadow-*` | `drop-shadow-{name}` |
| `blur` | `--blur-*` | `blur-{name}` |
| `brightness` | `--brightness-*` | `brightness-{value}` |
| `contrast` | `--contrast-*` | `contrast-{value}` |
| `grayscale` | `--grayscale-*` | `grayscale`, `grayscale-0` |
| `hueRotate` | `--hue-rotate-*` | `hue-rotate-{value}` |
| `invert` | `--invert-*` | `invert`, `invert-0` |
| `saturate` | `--saturate-*` | `saturate-{value}` |
| `sepia` | `--sepia-*` | `sepia`, `sepia-0` |
| `backdropBlur` | `--backdrop-blur-*` | `backdrop-blur-{name}` |
| `backdropBrightness` | `--backdrop-brightness-*` | `backdrop-brightness-{value}` |

### Layout & Sizing

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `width` | Uses `--spacing-*` or `--width-*` | `w-{value}` |
| `height` | Uses `--spacing-*` or `--height-*` | `h-{value}` |
| `maxWidth` | `--container-*` | `max-w-{name}` |
| `maxHeight` | `--max-height-*` | `max-h-{value}` |
| `minWidth` | `--min-width-*` | `min-w-{value}` |
| `minHeight` | `--min-height-*` | `min-h-{value}` |
| `aspectRatio` | `--aspect-*` | `aspect-{name}` |
| `columns` | `--columns-*` | `columns-{value}` |

### Borders & Outlines

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `borderRadius` | `--radius-*` | `rounded-{name}` |
| `borderWidth` | `--border-width-*` | `border-{width}` |
| `borderSpacing` | `--border-spacing-*` | `border-spacing-{value}` |
| `divideWidth` | `--divide-width-*` | `divide-x-{width}`, `divide-y-{width}` |
| `outlineWidth` | `--outline-width-*` | `outline-{width}` |
| `outlineOffset` | `--outline-offset-*` | `outline-offset-{value}` |
| `ringWidth` | `--ring-width-*` | `ring-{width}` |
| `ringOffsetWidth` | `--ring-offset-width-*` | `ring-offset-{width}` |

### Grid & Flexbox

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `gridTemplateColumns` | `--grid-cols-*` | `grid-cols-{value}` |
| `gridTemplateRows` | `--grid-rows-*` | `grid-rows-{value}` |
| `gridColumn` | `--col-*` | `col-span-{value}` |
| `gridRow` | `--row-*` | `row-span-{value}` |
| `gap` | Uses `--spacing-*` | `gap-{value}` |
| `flexBasis` | Uses `--spacing-*` | `basis-{value}` |

### Transforms

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `rotate` | `--rotate-*` | `rotate-{value}` |
| `scale` | `--scale-*` | `scale-{value}` |
| `skew` | `--skew-*` | `skew-x-{value}`, `skew-y-{value}` |
| `translate` | Uses `--spacing-*` | `translate-x-{value}` |
| `transformOrigin` | `--origin-*` | `origin-{position}` |
| `perspective` | `--perspective-*` | `perspective-{value}` (new in v4) |

### Transitions & Animations

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `animation` | `--animate-*` | `animate-{name}` |
| `transitionProperty` | `--transition-property-*` | `transition-{property}` |
| `transitionDuration` | `--duration-*` | `duration-{value}` |
| `transitionDelay` | `--delay-*` | `delay-{value}` |
| `transitionTimingFunction` | `--ease-*` | `ease-{name}` |

### Other Properties

| v3 Config Key | v4 CSS Namespace | Generated Utilities |
|---------------|------------------|---------------------|
| `zIndex` | `--z-*` | `z-{value}` |
| `opacity` | `--opacity-*` | `opacity-{value}` |
| `cursor` | `--cursor-*` | `cursor-{type}` |
| `listStyleType` | `--list-style-type-*` | `list-{type}` |
| `strokeWidth` | `--stroke-width-*` | `stroke-{width}` |

## Removed Namespaces in v4

These v3 config keys no longer have direct equivalents—their functionality is handled differently:

| v3 Config Key | v4 Approach |
|---------------|-------------|
| `backgroundOpacity` | Use color opacity modifier: `bg-blue-500/50` |
| `textOpacity` | Use color opacity modifier: `text-blue-500/75` |
| `borderOpacity` | Use color opacity modifier: `border-blue-500/50` |
| `divideOpacity` | Use color opacity modifier: `divide-blue-500/50` |
| `ringOpacity` | Use color opacity modifier: `ring-blue-500/50` |
| `placeholderOpacity` | Use color opacity modifier: `placeholder-gray-400/75` |

## Migration Examples

### Colors with Shades

**v3:**
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          light: '#93c5fd',
          DEFAULT: '#3b82f6',
          dark: '#1d4ed8',
        },
        accent: '#f97316',
      },
    },
  },
}
```

**v4:**
```css
@theme {
  --color-brand-light: #93c5fd;
  --color-brand: #3b82f6;       /* Note: no "DEFAULT" suffix */
  --color-brand-dark: #1d4ed8;
  --color-accent: #f97316;
}
```

**Usage:** `bg-brand`, `bg-brand-light`, `bg-brand-dark`, `text-accent`

### Font Family with Fallbacks

**v3:**
```javascript
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'ui-sans-serif', 'system-ui', 'sans-serif'],
        display: ['Satoshi', 'Inter', 'sans-serif'],
      },
    },
  },
}
```

**v4:**
```css
@theme {
  --font-sans: 'Inter', ui-sans-serif, system-ui, sans-serif;
  --font-display: 'Satoshi', 'Inter', sans-serif;
}
```

### Spacing Scale Extension

**v3:**
```javascript
module.exports = {
  theme: {
    extend: {
      spacing: {
        '18': '4.5rem',
        '112': '28rem',
        '128': '32rem',
        'page': '1200px',
        'gutter': '24px',
      },
    },
  },
}
```

**v4:**
```css
@theme {
  --spacing-18: 4.5rem;
  --spacing-112: 28rem;
  --spacing-128: 32rem;
  --spacing-page: 1200px;
  --spacing-gutter: 24px;
}
```

**Usage:** `p-18`, `w-128`, `max-w-page`, `gap-gutter`

### Custom Shadows

**v3:**
```javascript
module.exports = {
  theme: {
    extend: {
      boxShadow: {
        'soft': '0 2px 8px rgba(0, 0, 0, 0.08)',
        'hard': '4px 4px 0 0 rgba(0, 0, 0, 1)',
        'inner-lg': 'inset 0 4px 6px -1px rgba(0, 0, 0, 0.1)',
        'glow': '0 0 20px rgba(59, 130, 246, 0.5)',
      },
    },
  },
}
```

**v4:**
```css
@theme {
  --shadow-soft: 0 2px 8px rgba(0, 0, 0, 0.08);
  --shadow-hard: 4px 4px 0 0 rgba(0, 0, 0, 1);
  --shadow-inner-lg: inset 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  --shadow-glow: 0 0 20px rgba(59, 130, 246, 0.5);
}
```

### Custom Animations

**v3:**
```javascript
module.exports = {
  theme: {
    extend: {
      animation: {
        'fade-in': 'fadeIn 0.3s ease-out',
        'slide-up': 'slideUp 0.4s ease-out',
        'spin-slow': 'spin 3s linear infinite',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
}
```

**v4:**
```css
@theme {
  --animate-fade-in: fade-in 0.3s ease-out;
  --animate-slide-up: slide-up 0.4s ease-out;
  --animate-spin-slow: spin 3s linear infinite;
}

@keyframes fade-in {
  0% { opacity: 0; }
  100% { opacity: 1; }
}

@keyframes slide-up {
  0% { transform: translateY(10px); opacity: 0; }
  100% { transform: translateY(0); opacity: 1; }
}

/* Note: 'spin' keyframes are included by default */
```

### Custom Breakpoints

**v3:**
```javascript
module.exports = {
  theme: {
    screens: {
      'xs': '475px',
      'sm': '640px',
      'md': '768px',
      'lg': '1024px',
      'xl': '1280px',
      '2xl': '1536px',
      '3xl': '1920px',
    },
  },
}
```

**v4:**
```css
@theme {
  /* Override defaults by listing all */
  --breakpoint-xs: 475px;
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
  --breakpoint-2xl: 1536px;
  --breakpoint-3xl: 1920px;
}
```

### Overriding Entire Namespace

To replace all default colors with only your custom colors:

**v3:**
```javascript
module.exports = {
  theme: {
    colors: {  // Note: NOT extend.colors
      white: '#ffffff',
      black: '#000000',
      primary: '#3b82f6',
      secondary: '#10b981',
      danger: '#ef4444',
    },
  },
}
```

**v4:**
```css
@theme {
  --color-*: initial;  /* Removes ALL default colors */

  --color-white: #ffffff;
  --color-black: #000000;
  --color-primary: #3b82f6;
  --color-secondary: #10b981;
  --color-danger: #ef4444;
}
```

**Warning:** After this, `bg-red-500`, `text-blue-600`, etc. will not work—only your defined colors.

## Plugin Migration

### Official Plugins

**v3:**
```javascript
module.exports = {
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
    require('@tailwindcss/aspect-ratio'),
  ],
}
```

**v4:**
```css
@import 'tailwindcss';
@plugin "@tailwindcss/forms";
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/aspect-ratio";
```

### Third-Party Plugins

If a plugin isn't v4-compatible yet, use `@config` to reference a JS config:

```css
@import 'tailwindcss';
@config "./tailwind.config.js";
```

```javascript
// tailwind.config.js (kept for plugin compatibility)
module.exports = {
  plugins: [
    require('some-third-party-plugin'),
  ],
}
```

## Quick Reference Card

```
v3 JavaScript                    →  v4 CSS

theme.extend.colors.name         →  --color-name
theme.extend.fontFamily.name     →  --font-name
theme.extend.fontSize.name       →  --text-name
theme.extend.spacing.name        →  --spacing-name
theme.extend.screens.name        →  --breakpoint-name
theme.extend.borderRadius.name   →  --radius-name
theme.extend.boxShadow.name      →  --shadow-name
theme.extend.animation.name      →  --animate-name
theme.extend.transitionDuration  →  --duration-name
theme.extend.transitionTimingFunction  →  --ease-name
theme.extend.zIndex.name         →  --z-name
theme.extend.opacity.name        →  --opacity-name

plugins: [require('...')]        →  @plugin "...";
content: ['...']                 →  Automatic (or @source)
darkMode: 'class'                →  Use CSS :root.dark selector
```

## Common Pitfalls

1. **Forgetting to delete tailwind.config.js** - The file must be removed or renamed
2. **Using `DEFAULT` in variable names** - v4 doesn't use this; `--color-brand` is the default
3. **Expecting utilities without @theme** - Variables in `:root` don't generate utilities
4. **Opacity utilities removed** - Use `/50` modifier instead of `-opacity-50`
5. **Plugins in CSS** - Use `@plugin` directive, not `require()`
