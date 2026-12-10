# eva-css-fluid

> Revolutionary fluid design framework - Transform static Figma designs into truly responsive fluid systems

> [!WARNING]
> **The JSON config workflow is deprecated and will be removed in v3.0.**
>
> Going forward, the only supported configuration is the **direct SCSS workflow**:
>
> ```scss
> @use 'eva-css-fluid' with (
>   $sizes: (4, 8, 12, 16, 24, 32, 48, 64, 96, 128),
>   $font-sizes: (12, 14, 16, 18, 20, 24, 32, 48)
> );
> ```
>
> The generated CSS is identical to what the JSON workflow produces. Migration is mechanical: copy the values from `eva.config.cjs` into the `with (...)` block.
>
> Concretely deprecated in v2.x and removed in v3.0: `eva.config.cjs`, the CLI commands `init`/`setup`/`validate`/`generate`, and the custom `build-with-config.cjs` script. See the SCSS-only reference at [eva-css.xyz/framework/doc.html](https://eva-css.xyz/framework/doc.html).

**EVA CSS** replaces traditional breakpoint-based responsive design with **automatic fluid scaling**. Instead of defining arbitrary breakpoints for every screen size, EVA converts your static pixel values from Figma into intelligent `clamp()` functions that scale smoothly across all devices.

## 💡 The Revolutionary Concept

### Why Adaptive Responsive Design is Broken

Traditional responsive design with breakpoints is fundamentally flawed:
- ❌ **Arbitrary breakpoints** force designs into rigid device categories (mobile/tablet/desktop)
- ❌ **Maintenance nightmare** - dozens of media queries for every component
- ❌ **Breaks user zoom** - layouts break when users need to zoom for accessibility
- ❌ **Inconsistent scaling** - elements don't maintain proportional relationships
- ❌ **Design intent lost** - manual breakpoint adjustments compromise the original vision

### The EVA Solution: Proportion Over Size

EVA CSS introduces **proactive fluid responsiveness**:
- ✅ **Continuous scaling** - no breakpoints, smooth transitions across all screen sizes
- ✅ **Maintains proportions** - visual hierarchy and balance preserved automatically
- ✅ **Accessibility first** - works perfectly with browser zoom and user preferences
- ✅ **Design-to-code bridge** - Figma values become fluid automatically
- ✅ **One source of truth** - define sizes once, scale everywhere

```scss
// ❌ Traditional Responsive (Adaptive)
.title {
  font-size: 24px;
  @media (min-width: 768px) { font-size: 32px; }
  @media (min-width: 1024px) { font-size: 48px; }
  @media (min-width: 1440px) { font-size: 64px; }
}

// ✅ EVA Fluid (Continuous)
.title {
  font-size: var(--fs-64);
  // Automatically: clamp(2.22rem, 2.22vw + 2rem, 4.44rem)
  // Scales smoothly from mobile to desktop
}
```

## 🎯 Features

- **Automatic Fluid Conversion**: Transform static px values into intelligent clamp() functions
- **Figma-to-Code Workflow**: Extract sizes from your design, paste into config, done
- **OKLCH Colors**: Perceptually uniform color system with opacity/brightness modifiers
- **Modern Gradients**: Emmet-style syntax for ultra-compact gradient creation
- **Theme System**: Built-in dark/light mode with seamless switching
- **Two Modes**: Utility classes or CSS variables only
- **Zero JavaScript**: Pure CSS/SCSS solution
- **Accessibility Ready**: Perfect browser zoom support, respects user preferences

## 📦 Installation

```bash
npm install eva-css-fluid
# or
pnpm add eva-css-fluid
# or
yarn add eva-css-fluid
```

**Migrating from another framework?** See the [Migration Guide](./MIGRATION.md) for detailed instructions.

## 🚦 Which Configuration Method Should I Use?

EVA CSS can be configured in two ways. **Choose based on your project needs:**

### For Quick Start / Learning
👉 **Use SCSS Variables** - Everything in one file, works immediately

### For Production Projects
Choose based on your needs:

| You want... | Use... |
|-------------|--------|
| Simplicity, no build scripts | **SCSS Variables** (`@use ... with ()`) |
| Centralized config, multiple SCSS files | **JSON Config** (requires custom build script) |
| Watch mode without complexity | **SCSS Variables** |
| Config validation, better DX | **JSON Config** (requires custom build script) |

💡 **You can start with SCSS variables and migrate to JSON later - the generated CSS is identical!**

### Option Comparison

| Feature | SCSS Variables | JSON Config |
|---------|----------------|-------------|
| **Setup complexity** | ⭐ Simple | ⭐⭐⭐ Requires script |
| **Works with `npx sass`** | ✅ Yes, immediately | ⚠️ No, needs custom script |
| **Config location** | Inside SCSS file | Separate `eva.config.cjs` |
| **Multiple SCSS files** | ⚠️ Config duplicated | ✅ Shared config |
| **Validation** | ❌ No | ✅ `npx eva-css validate` |
| **Generated CSS** | ✅ Identical output | ✅ Identical output |

**See detailed workflows below** for implementation examples.

## 🚀 Quick Start

### New Project (Recommended)

Get started instantly with a fully configured project:

```bash
npm init eva-css my-project
cd my-project
npm install
npm run dev
```

This scaffolds a complete EVA CSS project with:
- ✅ Pre-configured `eva.config.cjs`
- ✅ Example HTML and SCSS files
- ✅ Build scripts with purge support
- ✅ Ready to customize with your design sizes

**Choose from 3 templates:**
- **Minimal** - Variables only, no utilities
- **Utility** - Full utility classes (recommended)
- **Full** - Everything + examples + theme switching

### Using Pre-built CSS

```html
<link rel="stylesheet" href="node_modules/eva-css-fluid/dist/eva.css">
```

### Using SCSS with Default Configuration

**Simple import:**

```scss
@use 'eva-css-fluid';
```

**Or with explicit path** (if needed):

```scss
@use 'eva-css-fluid/src' as *;
```

**Compilation** — Sass does not look in `node_modules` by default, so pass `--load-path`:

```bash
npx sass --load-path=node_modules styles/main.scss:styles/main.css
```

Without it, Sass stops with `Can't find stylesheet to import`.

### Using SCSS with Custom Configuration

**This is the main feature of EVA CSS!** Extract sizes from your design and configure EVA to generate only what you need.

#### Option 1: SCSS Variables (Recommended for Beginners)

**Direct configuration in your SCSS file** - Works immediately with `npx sass`:

```scss
// Example: Sizes extracted from Figma design
@use 'eva-css-fluid' with (
  $sizes: 4, 8, 16, 32, 64, 128,        // 👈 Change these to YOUR design sizes!
  $font-sizes: 14, 16, 20, 24, 32,      // 👈 Change these to YOUR font sizes!
  $build-class: true,
  $px-rem-suffix: false
);
```

**Compile immediately:**

```bash
npx sass --load-path=node_modules styles/main.scss:styles/main.css
```

✅ **Advantages:**
- Works immediately with standard Sass compilation
- No additional build scripts needed
- Perfect for watch mode: `npx sass --watch ...`
- Great for learning and simple projects

⚠️ **Note:** If you import EVA in multiple SCSS files, you'll need to duplicate the configuration.

#### Option 2: JSON Configuration [DEPRECATED] (Advanced - Requires Build Script)

> [!WARNING]
> This workflow is deprecated and will be removed in v3.0. Use **Option 1 (SCSS Variables)** instead. The generated CSS is identical.

**Centralized configuration file** - Better for complex projects with multiple SCSS files:

Create `eva.config.cjs` in your project root:

```javascript
// eva.config.cjs
module.exports = {
  sizes: [4, 8, 16, 32, 64, 128],        // 👈 Change these to YOUR design sizes!
  fontSizes: [14, 16, 20, 24, 32],       // 👈 Change these to YOUR font sizes!
  buildClass: true,
  pxRemSuffix: false
};
```

Then in your SCSS:

```scss
@use 'eva-css-fluid';
```

⚠️ **IMPORTANT:** JSON configuration requires a **custom build script** to work. SCSS cannot execute JavaScript directly.

**You have two choices:**

**A) Use the EVA package's build script** (for building EVA itself):
```bash
# This is only for building the EVA CSS package itself, NOT for your project
cd node_modules/eva-css-fluid
npm run build
```

**B) Create your own build script** (recommended for user projects):

1. Copy the build script template:
   ```bash
   # Create scripts directory if needed
   mkdir -p scripts

   # Copy the ready-to-use script from the monorepo examples
   cp node_modules/eva-css-fluid/../../examples/user-scripts/build-with-config.js scripts/build-eva.js

   # Or download directly from GitHub
   curl -o scripts/build-eva.js https://raw.githubusercontent.com/nkdeus/eva-framework/main/examples/user-scripts/build-with-config.js
   ```

2. Add npm script to your `package.json`:
   ```json
   {
     "scripts": {
       "build:css": "node scripts/build-eva.js styles/main.scss dist/main.css",
       "watch:css": "nodemon --watch eva.config.cjs --watch styles/ --exec 'npm run build:css'"
     }
   }
   ```

3. Build your CSS:
   ```bash
   npm run build:css
   ```

**What the script does:**
- Reads your `eva.config.cjs` configuration
- Converts JSON config → SCSS variables
- Compiles SCSS with the injected config
- Handles HEX → OKLCH color conversion automatically

📚 **See [examples/user-scripts/README.md](../../examples/user-scripts/README.md) for detailed documentation**

✅ **Advantages:**
- Single config file shared across multiple SCSS files
- Config validation with `npx eva-css validate`
- Cleaner SCSS files
- Better for large projects

⚠️ **Disadvantages:**
- Requires custom build script setup
- More complex workflow
- Not compatible with standard `npx sass` command

💡 **New to EVA CSS?** Start with **Option 1 (SCSS Variables)** and migrate to JSON config later if needed!

**Real example from a Figma project:**

```scss
// Extracted from Figma: gaps, paddings, widths, heights
@use 'eva-css-fluid' with (
  $sizes: 4, 8, 16, 32, 64, 120, 141,   // 4=content-gap, 8=color-gap, 16=padding,
                                         // 32=section-gap, 64=hero-gap,
                                         // 120=H1, 141=circles
  $font-sizes: 16, 120,                  // 16=body, 120=heading
  $build-class: true
);

// Now all these sizes are available as fluid variables!
// var(--4), var(--8), var(--16), var(--32), var(--64), var(--120), var(--141)
```

## ❓ FAQ - Configuration

### Q: Why doesn't `@use 'eva-css-fluid'` automatically load `eva.config.cjs`?

**A:** SCSS cannot execute JavaScript during compilation. The `eva.config.cjs` file must be read **before** SCSS compilation and transformed into SCSS variables.

**Solutions:**
- **Simple:** Use `@use ... with ()` directly in your SCSS (no script needed)
- **Advanced:** Create a build script that reads the config and injects it into SCSS (see Option 2 above)

### Q: What's the difference between "JSON config" and "SCSS variables"?

**A:** The generated CSS is **100% identical**. It's only a matter of workflow organization:

| Method | Configuration Location | Compilation Command |
|--------|----------------------|---------------------|
| SCSS Variables | Inside SCSS file with `@use ... with ()` | `npx sass styles.scss` |
| JSON Config | Separate `eva.config.cjs` file | Custom script required |

**Choose based on your workflow:**
- **Simple projects:** SCSS variables (quick and easy)
- **Complex projects with multiple SCSS files:** JSON config (shared configuration)

### Q: Can I use the `scripts/build-with-config.cjs` from the eva-css package?

**A:** That script is designed to **build EVA CSS itself** (the framework), not your project.

For your project, you need to:
1. Create your own build script (see template in `examples/user-scripts/`)
2. Or use SCSS variables with `@use ... with ()` instead

### Q: Which option should I use for my project?

**A:** Follow this decision tree:

```
Do you have multiple SCSS files that need the same EVA config?
├─ NO  → Use SCSS Variables (simpler)
└─ YES → Do you want config validation and centralized settings?
    ├─ YES → Use JSON Config (requires build script setup)
    └─ NO  → Use SCSS Variables (simpler, just duplicate config)
```

### Q: Can I migrate from SCSS variables to JSON config later?

**A:** Yes! Since both methods generate identical CSS, you can switch at any time:

1. Create `eva.config.cjs` with your settings
2. Set up a build script (see examples/)
3. Update your SCSS from `@use ... with ()` to `@use 'eva-css-fluid'`
4. Update your build command

No CSS changes needed!

## 🎨 Configuration Options

### JSON Configuration (eva.config.cjs or package.json) [DEPRECATED]

> Deprecated in v2.x, removed in v3.0. Migrate to the SCSS `@use ... with (...)` syntax above.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `sizes` | `number[]` | `[4, 8, 12, 16, ...]` | Available fluid size values (must include 16) |
| `fontSizes` | `number[]` | `[12, 14, 16, ...]` | Available font sizes |
| `buildClass` | `boolean` | `true` | Generate utility classes or variables only |
| `pxRemSuffix` | `boolean` | `false` | Add px/rem static values for debugging |
| `nameBySize` | `boolean` | `true` | Use size values in variable names |
| `customClass` | `boolean` | `false` | Enable custom class filtering |
| `classConfig` | `object` | `{}` | Map of properties to sizes for custom classes |
| `debug` | `boolean` | `false` | Show configuration summary during compilation |
| `goldenGrid` | `boolean` | `false` | Enable the golden-grid page grid (opt-in) |
| `goldenGridPrefix` | `string` | `''` | Prefix for golden-grid placement classes (set `'gg-'` if your project already uses `.main` / `.blocks` / `.wide`) |
| `goldenGridGutterPhi` | `number\|false` | `6` | Page margin = φ⁻ⁿ of the page; `false` falls back to the size scale |
| **`theme.name`** | `string` | `'eva'` | Theme name (CSS class: `.theme-{name}`) |
| **`theme.colors`** | `object` | See below | Theme colors (HEX or OKLCH) |
| **`theme.lightMode`** | `object` | `{lightness:96.4, darkness:6.4}` | Light mode configuration |
| **`theme.darkMode`** | `object` | `{lightness:5, darkness:95}` | Dark mode configuration |
| **`theme.autoSwitch`** | `boolean` | `false` | Auto-switch based on prefers-color-scheme |
| `purge.enabled` | `boolean` | `false` | Enable CSS purging/tree-shaking |
| `purge.content` | `string[]` | `['**/*.{html,js,...}']` | Files to scan for used classes |
| `purge.css` | `string` | `'dist/eva.css'` | Input CSS file to purge |
| `purge.output` | `string` | `'dist/eva-purged.css'` | Output path for purged CSS |
| `purge.safelist` | `string[]` | `['theme-', ...]` | Classes/patterns to always keep |

#### Theme Colors Configuration

Define your theme colors in HEX (auto-converted to OKLCH) or OKLCH format:

```javascript
// eva.config.cjs
module.exports = {
  theme: {
    name: 'myapp',
    colors: {
      // HEX format (from Figma, design tools, etc.)
      brand: '#ff5733',    // Automatically converted to OKLCH
      accent: '#7300ff',
      extra: '#ffe500',

      // Or OKLCH format (for precise control)
      dark: { lightness: 20, chroma: 0.05, hue: 200 },
      light: { lightness: 95, chroma: 0.01, hue: 200 }
    },
    lightMode: {
      lightness: 96.4,   // Light background
      darkness: 6.4      // Dark text
    },
    darkMode: {
      lightness: 5,      // Dark background
      darkness: 95       // Light text
    },
    autoSwitch: false    // Manual toggle with .toggle-theme class
  }
};
```

**Real-world example** (Tailwind colors to EVA theme):

```javascript
// Extract colors from your design system
module.exports = {
  theme: {
    name: 'myproject',
    colors: {
      brand: '#3b82f6',    // Tailwind blue-500
      accent: '#22c55e',   // Tailwind green-500
      extra: '#a855f7'     // Tailwind purple-500
    },
    lightMode: { lightness: 98, darkness: 10 },
    darkMode: { lightness: 8, darkness: 95 },
    autoSwitch: true  // Auto dark mode with prefers-color-scheme
  }
};
```

**These HEX colors are automatically converted to:**
- `#3b82f6` → `oklch(57.4% 0.213 263.8)` (perceptually uniform blue)
- `#22c55e` → `oklch(72.6% 0.200 147.6)` (perceptually uniform green)
- `#a855f7` → `oklch(60.8% 0.248 302.7)` (perceptually uniform purple)

**Available colors:** `brand`, `accent`, `extra`, `dark`, `light`

**Color formats:**
- **HEX**: `"#ff5733"` - Automatically converted via eva-colors
- **OKLCH**: `{ lightness: 68, chroma: 0.21, hue: 33.69 }`

**Usage in HTML:**

```html
<body class="current-theme theme-myapp">
  <h1 class="_c-brand">Hello World</h1>

  <button onclick="document.body.classList.toggle('toggle-theme')">
    Toggle Dark Mode
  </button>
</body>
```

**Configuration Priority:**
1. JSON config file (`eva.config.cjs` or `eva.config.js`)
2. package.json `"eva"` key
3. SCSS `@use ... with ()` variables

### SCSS Variables (when using @use with)

| Variable | Default | Description |
|----------|---------|-------------|
| `$sizes` | `4, 8, 12, 16, 24, 32, 48, 64, 96, 128` | Available fluid size values |
| `$font-sizes` | `12, 14, 16, 18, 20, 24, 32, 48` | Available font sizes |
| `$build-class` | `true` | Generate utility classes (`true`) or variables only (`false`) |
| `$px-rem-suffix` | `false` | Add px/rem static values for debugging |
| `$name-by-size` | `true` | Use size values in variable names |
| `$custom-class` | `false` | Enable custom class filtering |
| `$class-config` | `()` | Map of properties to sizes when `$custom-class: true` |
| `$debug` | `false` | Show class generation summary during compilation |
| `$golden-grid` | `false` | Enable the golden-grid page grid (opt-in) |
| `$golden-grid-prefix` | `''` | Prefix for golden-grid placement classes (set `'gg-'` if your project already uses `.main` / `.blocks` / `.wide`) |
| `$golden-grid-gutter-phi` | `6` | Page margin = φ⁻ⁿ of the page; `false` falls back to the size scale |

Golden grid has nine more `$golden-grid-*` options (max width, breakpoint,
gaps, rules, rail alignment). See [docs/GOLDEN-GRID.md](docs/GOLDEN-GRID.md).

### CLI Commands

```bash
# Validate your configuration
npx eva-css validate

# Generate SCSS variables from JSON config
npx eva-css generate

# Get help
npx eva-css help
```

## 💡 Usage Examples

### Utility Classes Mode (`$build-class: true`)

```html
<div class="w-64 h-64 p-16 _bg-brand _c-light">
  <h1 class="fs-32 _c-accent">Hello EVA</h1>
  <p class="fs-16 _c-light_">Fluid design framework</p>
</div>
```

### Variables Mode (`$build-class: false`)

```scss
.hero {
  width: var(--64);
  padding: var(--16);
  background: var(--brand);
  color: var(--light);

  h1 {
    font-size: var(--32);
    color: var(--accent);
  }
}
```

### Custom Class Mode (`$custom-class: true`)

Generate only specific classes to reduce CSS output size:

```scss
@use 'eva-css-fluid/src' as * with (
  $sizes: (24, 50, 100),
  $custom-class: true,
  $class-config: (
    w: (50, 100),      // Only .w-50 and .w-100
    px: (24,),         // Only .px-24 (note trailing comma)
    g: (24, 50)        // Only .g-24 and .g-50
  )
);
```

This generates only the specified classes, perfect for production builds or when you need fine control over output size.

### Pre-configured Entry Points

EVA CSS provides multiple entry points for different use cases:

```scss
// Full framework (default) - Everything included
@use 'eva-css-fluid';

// Variables only - Just CSS variables, no utility classes
@use 'eva-css-fluid/variables';

// Core framework - Variables + reset + typography, no utilities
@use 'eva-css-fluid/core';

// Colors only - Just the OKLCH color system
@use 'eva-css-fluid/colors';

// Golden grid only - The opt-in page grid, on top of any entry point above
@use 'eva-css-fluid/golden-grid';
```

**When to use each:**
- **Default** (`eva-css-fluid`): Full-featured projects with utility classes
- **Variables** (`eva-css-fluid/variables`): Building custom components
- **Core** (`eva-css-fluid/core`): Foundation + custom utilities
- **Colors** (`eva-css-fluid/colors`): Adding EVA colors to existing projects
- **Golden grid** (`eva-css-fluid/golden-grid`): Page grid in golden sections — see [Golden Grid](#-golden-grid-opt-in)

**How the sub-paths resolve:** `eva-css-fluid/variables`, `/core`, `/colors` and `/golden-grid` are package `exports`. `--load-path=node_modules` does not read `exports`, so with it use the file paths under `src/`:

| Entry point | With `--load-path=node_modules` |
|---|---|
| `eva-css-fluid` | `@use 'eva-css-fluid';` |
| `eva-css-fluid/variables` | `@use 'eva-css-fluid/src/variables';` |
| `eva-css-fluid/core` | `@use 'eva-css-fluid/src/core';` |
| `eva-css-fluid/colors` | `@use 'eva-css-fluid/src/colors-only';` |
| `eva-css-fluid/golden-grid` | `@use 'eva-css-fluid/src/golden-grid';` |

To use the short names, compile with Sass's Node package importer (Sass 1.71+) and prefix them with `pkg:`:

```bash
npx sass --pkg-importer=node styles/main.scss:styles/main.css
```

```scss
@use 'pkg:eva-css-fluid/variables';
```

### Debug Mode

Enable debug mode to see a summary of your configuration during compilation:

```scss
@use 'eva-css-fluid' with (
  $sizes: (16, 24, 50, 100),
  $debug: true  // ← Shows configuration summary
);
```

**Output example:**
```
╔══════════════════════════════════════════════════════════════
║ EVA CSS - Configuration Summary
╠══════════════════════════════════════════════════════════════
║ Sizes: 16, 24, 50, 100
║ Total sizes: 4
║ Font sizes: 16, 24
║ Total font sizes: 2
╠══════════════════════════════════════════════════════════════
║ Build Configuration:
║   - Build classes: true
║   - Custom class mode: false
║   - Px/Rem suffix: false
║   - Name by size: true
╠══════════════════════════════════════════════════════════════
║ Estimated Utility Classes:
║   - Size properties: ~256 classes
║   - Available properties: w, mw, h, p, px, pr, py, br, mb, mr, ml, mt, pt, pb, g, gap
╚══════════════════════════════════════════════════════════════
```

Perfect for understanding what's being generated and optimizing your configuration!

## 🎨 Fluid Scaling

EVA CSS uses modern CSS `clamp()` for fluid scaling:

```scss
// Size variables
var(--16)    // Standard fluid scaling
var(--16_)   // Reduced scaling
var(--16__)  // Extreme reduced
var(--16-)   // Extended scaling

// Font size variables
var(--24)    // Standard fluid font
var(--24_)   // Reduced scaling
var(--24__)  // Extreme reduced
```

## 🌈 OKLCH Color System

```scss
// Base colors
var(--brand)     // Base brand color
var(--accent)    // Accent color
var(--extra)     // Extra color
var(--light)     // Light color
var(--dark)      // Dark color

// Opacity modifiers
var(--brand_)    // 65% opacity
var(--brand__)   // 35% opacity
var(--brand___)  // 15% opacity

// Brightness modifiers
var(--brand-d)   // Darker
var(--brand-b)   // Brighter
var(--brand-d_)  // More darker
var(--brand-b_)  // More brighter
```

### Per-role brightness offsets

The four brightness steps read a global lightness offset by default:

```css
--darker:    -5%;   /* -d  */
--brighter:  10%;   /* -b  */
--darker_:  -15%;   /* -d_ */
--brighter_: 30%;   /* -b_ */
```

Those defaults are shared by all five bases, which rarely fits everyone: neutrals
usually want small steps, an accent wants large ones. Each base can override any
step on its own with `--<base>-<token>`, falling back to the global value when
unset:

```css
.current-theme {
  /* Neutral ink: tight steps, so --dark-d stays readable next to --dark */
  --dark-darker: -2%;
  --dark-brighter: 4%;

  /* Accent: wide steps for hover / pressed states */
  --accent-brighter_: 12%;
}
```

Only the step you name changes — `--dark-d` above moves, `--dark-b_` keeps using
`--brighter_`. Available tokens: `darker`, `brighter`, `darker_`, `brighter_`,
for each of `brand`, `accent`, `extra`, `dark`, `light`.

### Proportional steps (opt-in)

Lightness is clamped to `0%–100%`, so an absolute offset saturates once the base
sits near an edge. On the neutrals this always bites: in light mode `--light-b`
(+10%) and `--light-b_` (+30%) both land past 100% and resolve to the same white;
in dark mode `--dark-d` and `--dark-d_` collapse the same way. Two steps, one
colour.

Each step can instead take a share of the **remaining room** up to its bound, via
`--<base>-<token>-ratio` (a unitless fraction, `0` by default):

```css
lightness = base + absolute-offset + (bound − base) × ratio
```

Set the absolute part to `0` to go fully proportional:

```css
.current-theme {
  --light-brighter:   0%;  --light-brighter-ratio:  .35;
  --light-brighter_:  0%;  --light-brighter_-ratio: .7;
}
```

`--light-b` and `--light-b_` now resolve to distinct lightnesses that stay in
gamut in both theme modes, instead of two identical whites. Steps you don't opt
in stay exactly as they were — the ratio defaults to `0`, which cancels the term.

The two parts compose, so a small fixed nudge plus a proportional share is also
valid: `--dark-darker: -2%; --dark-darker-ratio: .3`.

**Bounds.** `--<token>-bound` is the edge a step heads toward. It ships flipped
per theme mode, mirroring the offsets — `--brighter-bound` is `100%` in light
mode and `0%` in dark mode, because `--brighter` itself flips from `10%` to
`-5%`. You rarely need to touch it; override it per role
(`--accent-brighter-bound`) only to aim a step at a different ceiling.

## 🎨 Gradient System

```html
<!-- Linear gradient -->
<div class="grad-linear from-brand to-accent d-r">Content</div>

<!-- Radial gradient -->
<div class="grad-radial from-extra to-transparent bg-size_">Content</div>

<!-- Gradient text -->
<h1 class="grad-linear-text from-brand to-accent d-br">Gradient Text</h1>

<!-- Animated gradient -->
<div class="grad-linear from-brand to-accent a-45 animated">Content</div>
```

## 🌓 Theme System

```html
<body class="current-theme theme-myproject">
  <!-- Content -->
  <button onclick="document.body.classList.toggle('toggle-theme')">
    Toggle Theme
  </button>
</body>
```

```scss
// Define your theme
.theme-myproject {
  --brand-lightness: 62.8%;
  --brand-chroma: 0.258;
  --brand-hue: 29.23;

  --accent-lightness: 51.7%;
  --accent-chroma: 0.293;
  --accent-hue: 289.66;

  --current-lightness: 96.4%;  // Light mode
  --current-darkness: 26.4%;   // Dark mode
}
```

## 📐 Golden Grid (opt-in)

A page grid built on the golden ratio: four tracks of unequal width, obtained by
recursively subdividing 1 by φ, whose fractions sum to exactly 1. Nothing is
centred — the page has three left edges instead of an axis, and an element never
declares a width, it declares the **role** it plays.

```
|-- margin --|- rail -|- shoulder -|---- text ----|- spill -|-- margin --|
     0.056      0.236      0.146        0.382       0.236       0.056
   of the page └──────────── of the composition ─────────┘   of the page
```

The margins are φ⁻⁶ of the page; the four tracks divide what's left. Two units,
deliberately: the "1" of the golden ratio is not the window, it's what the
margins and gaps leave.

Opt-in by design — a golden grid is a layout stance, not a sensible default. It
is loaded by neither `core.scss` nor `variables.scss`, and `index.scss` emits
nothing until you turn it on:

```scss
@use 'eva-css-fluid' with (
  $golden-grid: true,
  $golden-grid-prefix: 'gg-'   // only if your project already uses .main / .wide / .blocks
);
```

```html
<div class="gg-golden-grid">
  <div class="gg-blocks">
    <h2 class="gg-rail">Method</h2>     <!-- metadata track, right-aligned -->
    <p>Body copy lands on the reading measure by default.</p>
    <img class="gg-spill" src="…" alt=""> <!-- text edge to page edge -->
  </div>
</div>
```

Named grid lines (`rail-start`, `main-end`, `edge`…) are the public contract and
are never prefixed, so project placements survive a prefix change. Below
`$golden-grid-breakpoint` every line collapses onto a single track and **no
placement rule is rewritten** — adding a block never means writing its mobile
counterpart.

**Without Sass.** The component is absent from `dist/eva.css` by design, so a
prebuilt stylesheet ships alongside it — layer it after `eva.css`:

```html
<link rel="stylesheet" href="eva-css-fluid/dist/eva.css">
<link rel="stylesheet" href="eva-css-fluid/dist/golden-grid.css">  <!-- 2 kB -->
```

It carries the component's default configuration (1440px max, 54rem breakpoint,
φ⁻⁶ margin, unprefixed classes). Anything else is a Sass build.

Three runtime tokens — `--gg-column-gap`, `--gg-row-gap`,
`--gg-blocks-row-gap` — retune the grid without recompiling. The gap is taken
before the `fr` distribution, so the four fractions hold whatever you set it to;
only the composition tightens.

Full documentation, including the geometry, the `subgrid` editorial flow, the
background rules and the twelve configuration options:
**[docs/GOLDEN-GRID.md](docs/GOLDEN-GRID.md)**

## ❗ Troubleshooting

### Common Issues and Solutions

#### "The target selector was not found" with @extend

**Error:**
```
Error: The target selector was not found.
Use "@extend .w-64 !optional" to avoid this error.
```

**Cause:** You're using `@use` instead of `@forward` when trying to extend EVA classes.

**Solution:** Use `@forward` to expose EVA classes in your module:

```scss
// ❌ Wrong - @use doesn't expose classes for @extend
@use 'eva-css-fluid';

.my-class {
  @extend .w-64;  // Error!
}

// ✅ Correct - @forward exposes classes
@forward 'eva-css-fluid';

.my-class {
  @extend .w-64;  // Works!
}
```

#### Theme colors not appearing in compiled CSS

**Problem:** You defined colors in `eva.config.cjs` but they don't show up in the output CSS.

**Solutions:**

1. **Using JSON config?** Make sure you're using the build script:
   ```bash
   # Won't work - SCSS can't read .cjs files
   npx sass styles/main.scss dist/main.css

   # Use this instead
   node scripts/build-eva.js styles/main.scss dist/main.css
   ```

2. **Import colors module** if using SCSS variables:
   ```scss
   @use 'eva-css-fluid/src/colors' with (
     $theme-name: 'myapp',
     $theme-colors: (
       brand: (lightness: 62.8, chroma: 0.258, hue: 29.23),
       // ... more colors
     )
   );
   ```

3. **Apply theme class in HTML:**
   ```html
   <!-- Without this class, theme colors won't be active -->
   <body class="current-theme theme-myapp">
     <h1 class="_c-brand">Now this works!</h1>
   </body>
   ```

#### HEX colors not converting to OKLCH

**Problem:** You put HEX colors in `eva.config.cjs` but get an error or they don't work.

**Cause:** The build script needs `eva-colors` to convert HEX → OKLCH automatically.

**Solution:**

1. Install `eva-colors` as a dependency:
   ```bash
   npm install eva-colors
   ```

2. Or convert colors manually:
   ```bash
   npx eva-color convert "#ff5733"
   # Output: oklch(62.8% 0.258 29.23)
   ```

3. Then use OKLCH format in config:
   ```javascript
   // eva.config.cjs
   module.exports = {
     theme: {
       colors: {
         brand: { lightness: 62.8, chroma: 0.258, hue: 29.23 }
       }
     }
   };
   ```

#### Configuration not loading / "Invalid configuration" error

**Problem:** Your `eva.config.cjs` isn't being read or validation fails.

**Checklist:**

1. **File location:** Must be in project root (same level as `package.json`)
2. **File name:** Must be exactly `eva.config.cjs` or `eva.config.js`
3. **Syntax:** Must use `module.exports`, not ESM `export`
4. **Validate config:**
   ```bash
   npx eva-css validate
   ```

**Common mistakes:**

```javascript
// ❌ Wrong - ESM syntax
export default {
  sizes: [16, 24]
};

// ✅ Correct - CommonJS
module.exports = {
  sizes: [16, 24]
};
```

#### Dark mode toggle not working

**Problem:** Clicking toggle button doesn't switch themes.

**Required setup:**

1. **HTML structure:**
   ```html
   <body class="current-theme theme-myapp">
     <!-- Both classes required ^^ -->
     <button onclick="document.body.classList.toggle('toggle-theme')">
       Toggle Dark Mode
     </button>
   </body>
   ```

2. **Theme configuration:**
   ```javascript
   // eva.config.cjs
   module.exports = {
     theme: {
       name: 'myapp',  // Must match class: .theme-myapp
       lightMode: { lightness: 96.4, darkness: 6.4 },
       darkMode: { lightness: 5, darkness: 95 },
       autoSwitch: false  // Set true for auto prefers-color-scheme
     }
   };
   ```

3. **Toggle class:** The `.toggle-theme` class triggers dark mode when present.

#### CSS file size is huge (100KB+)

**Problem:** Generated CSS file is very large.

**Solutions:**

1. **Enable custom class mode** to generate only needed classes:
   ```scss
   @use 'eva-css-fluid' with (
     $sizes: (16, 24, 32, 64),
     $custom-class: true,
     $class-config: (
       w: (64,),      // Only .w-64
       p: (16, 24),   // Only .p-16 and .p-24
       fs: (16, 24)   // Only .fs-16 and .fs-24
     )
   );
   ```
   **Result:** Reduces output by ~85%

2. **Use CSS purging** to remove unused classes:
   ```bash
   npm install --save-dev eva-css-purge
   npx eva-purge --css dist/eva.css --content "src/**/*.html"
   ```
   **Result:** Typically 60-90% size reduction

3. **Use variables mode** instead of utility classes:
   ```scss
   @use 'eva-css-fluid' with (
     $build-class: false  // No utility classes, only variables
   );
   ```
   **Result:** Much smaller CSS (only variables, no classes)

#### Sass compilation error: "Cannot find module"

**Error:**
```
Error: Can't find stylesheet to import.
  ╷
1 │ @use 'eva-css-fluid';
  │ ^^^^^^^^^^^^^^^^^^^^^
```

**Solutions:**

1. **Add load-path** (Sass does not search `node_modules` on its own):
   ```bash
   npx sass --load-path=node_modules styles/main.scss dist/main.css
   ```

2. **Check package is installed:**
   ```bash
   npm ls eva-css-fluid
   # Should show: eva-css-fluid@x.x.x
   ```

3. **Try explicit path:**
   ```scss
   @use '../node_modules/eva-css-fluid/src';
   ```

#### Watch mode not detecting config changes

**Problem:** Changing `eva.config.cjs` doesn't trigger rebuild.

**Solution:** Use `nodemon` to watch config file:

```json
{
  "scripts": {
    "watch:css": "nodemon --watch eva.config.cjs --watch styles/ --exec 'node scripts/build-eva.js styles/main.scss dist/main.css'"
  }
}
```

Install nodemon:
```bash
npm install --save-dev nodemon
```

#### Need help?

- 📖 [Full Documentation](https://eva-css.xyz/)
- 💬 [GitHub Issues](https://github.com/nkdeus/eva/issues)
- 📦 [NPM Package](https://www.npmjs.com/package/eva-css-fluid)
- 🎯 [Working Examples](../../examples/)

## 📚 Documentation

- [Full Documentation](https://eva-css.xyz/)
- [GitHub Repository](https://github.com/nkdeus/eva)
- [Golden Grid](docs/GOLDEN-GRID.md) — the opt-in page grid in golden sections
- [Fluid Runtime](docs/FLUID-RUNTIME.md) — switching the fluid unit at runtime
- [Brightness Roles](docs/BRIGHTNESS-ROLES.md) — per-role lightness offsets

## 🎨 Examples & Demo

Live examples and framework documentation:
- [https://eva-css.xyz/](https://eva-css.xyz/)

## 🎯 Quick Workflow: Figma → EVA CSS

```bash
# 1. Analyze your Figma design and extract ALL sizes used
# Look for: gaps, paddings, margins, widths, heights, font-sizes

# 2. Create your project SCSS file
# my-project.scss
@use 'eva-css-fluid' with (
  $sizes: 4, 8, 16, 32, 64, 120, 141,   # ALL sizes from Figma
  $font-sizes: 16, 120,                  # ALL font sizes from Figma
  $build-class: true
);

# 3. Compile
npx sass my-project.scss:my-project.css

# 4. Use in HTML with generated utility classes
<div class="w-141 h-141 p-16 g-8">...</div>

# 5. Or use CSS variables in custom CSS
.my-component {
  width: var(--141);
  padding: var(--16);
  gap: var(--8);
}
```

**The magic:** All sizes scale fluidly across viewport sizes using `clamp()` - no media queries needed!

## 🗜️ Production Optimization (Tree-shaking)

EVA CSS includes automatic CSS purging to remove unused classes in production builds.

### Enable in Configuration

```javascript
// eva.config.cjs
module.exports = {
  sizes: [16, 24, 32, 64],
  fontSizes: [16, 24, 32],
  purge: {
    enabled: true,                          // Enable purging
    content: ['src/**/*.{html,js,jsx,tsx}'], // Files to scan
    css: 'dist/eva.css',                    // Input CSS
    output: 'dist/eva-purged.css',          // Output CSS
    safelist: ['theme-', 'current-']        // Classes to keep
  }
};
```

### Build with Purge

```bash
# Build with purge (if enabled in config)
npm run build

# Or force purge via CLI flag
npm run build:purge
```

**Results:** Typically reduces CSS file size by 60-90% depending on usage.

### Manual Purge with eva-purge

For more control, use the standalone `eva-purge` package:

```bash
# Install
npm install --save-dev eva-css-purge

# Run purge
npx eva-purge --css dist/eva.css --content "src/**/*.html"

# Or use eva.config.cjs
npx eva-purge --config eva.config.cjs
```

See [eva-purge documentation](https://www.npmjs.com/package/eva-css-purge) for more options.

## 🛠️ Build from Source

```bash
cd packages/eva-css
npm run build        # Build with config (includes purge if enabled)
npm run build:min    # Build minified CSS
npm run build:purge  # Build with purge (force)
npm run build:sass   # Build without config (pure SCSS)
npm run watch        # Watch mode for development
```

## 📄 License

MIT © [Michaël Tati](https://ulysse-2029.com/)

## 👨‍💻 Author

**Michaël Tati**
- Portfolio: [ulysse-2029.com](https://ulysse-2029.com/)
- LinkedIn: [linkedin.com/in/mtati](https://www.linkedin.com/in/mtati/)
- Website: [eva-css.xyz](https://eva-css.xyz/)

## 🔗 Related Packages

- [eva-colors](https://www.npmjs.com/package/eva-colors) - OKLCH color utilities
- [eva-css-purge](https://www.npmjs.com/package/eva-css-purge) - CSS optimization tool
