---
name: uab-joomla-websites
description: Build and style UAB (University of Alabama at Birmingham) web content for Joomla CMS, using design tokens synchronized with uab-tailwind.css. Use when creating HTML components, page layouts, or styling for UAB websites. Includes UAB brand colors (uab-green, dragons-lair-green, campus-green, loyal-yellow, blaze-gold, smoke-gray), typography (Aktiv Grotesk via tw-font-sans, Kulturista via tw-font-serif), utility classes with the tw- prefix, semantic helpers (uab-badge-*, uab-callout-*, uab-grid-*, uab-float-*, uab-icon-*), and Font Awesome 5 Pro icons. Outputs semantic HTML with UAB-specific CSS classes compatible with Joomla's content structure.
version: beta-css-sync
sourceFiles:
  - uab-tailwind.css
prefix: tw-
breakpoints:
  sm: 640px
  md: 768px
  lg: 1024px
  xl: 1340px
container:
  class: tw-container
  base:
    width: 100%
    marginLeft: auto
    marginRight: auto
    paddingLeft: 1rem
    paddingRight: 1rem
  sm:
    maxWidth: 640px
  md:
    maxWidth: 768px
  lg:
    maxWidth: 1024px
  xl:
    maxWidth: 1340px
    paddingLeft: 0
    paddingRight: 0
colors:
  white: "#FFFFFF"
  black: "#000000"
  uab-green:
    DEFAULT: "#1A5632"
    "15": "#DDE6E0"
    "33": "#b5cec6"
    "50": "#8CAA98"
  dragons-lair-green:
    DEFAULT: "#033319"
    "15": "#dce4e1"
    "33": "#b1c3bd"
    "50": "#89a49b"
  campus-green:
    DEFAULT: "#90D408"
    "15": "#EEF9DA"
    "33": "#d5e9ab"
    "50": "#bfdd7f"
  loyal-yellow:
    DEFAULT: "#FDB913"
    "15": "#fff9d9"
    "33": "#fff1ab"
    "45": "#ffea83"
    "50": "#FEDC89"
  blaze-gold:
    DEFAULT: "#aa9767"
    "15": "#f2f0e8"
    "33": "#e3ddcd"
    "50": "#d4cbb3"
  smoke-gray:
    DEFAULT: "#808285"
    "7": "#f5f5f5"
    "10": "#f4f4f5"
    "15": "#F5F5F5"
    "33": "#E5E5E5"
    "50": "#D0D0D0"
typography:
  fontFamilies:
    sans:
      class: tw-font-sans
      value: '"aktiv-grotesk", -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", Arial, sans-serif'
    serif:
      class: tw-font-serif
      value: '"kulturista-web", "ui-serif", Georgia, Cambria, "Times New Roman", Times, serif'
    mono:
      class: tw-font-mono
      value: 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, Courier New, monospace'
    condensed:
      class: tw-font-condensed
      value: '"aktiv-grotesk", -apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", Arial, sans-serif'
  textScale:
    xs: { class: tw-text-xs, rem: 0.75rem, px: 12px }
    sm: { class: tw-text-sm, rem: 0.875rem, px: 14px }
    base: { class: tw-text-base, rem: 1rem, px: 16px }
    lg: { class: tw-text-lg, rem: 1.05rem, px: 16.8px }
    xl: { class: tw-text-xl, rem: 1.19rem, px: 19.04px }
    2xl: { class: tw-text-2xl, rem: 1.44rem, px: 23.04px }
    3xl: { class: tw-text-3xl, rem: 1.89rem, px: 30.24px }
    4xl: { class: tw-text-4xl, rem: 2.11rem, px: 33.76px }
    5xl: { class: tw-text-5xl, rem: 3rem, px: 48px }
    6xl: { class: tw-text-6xl, rem: 4rem, px: 64px }
    7xl: { class: tw-text-7xl, rem: 5rem, px: 80px }
  fontWeights:
    thin: 100
    extralight: 200
    light: 300
    normal: 400
    medium: 500
    semibold: 600
    bold: 700
    extrabold: 800
    black: 900
  lineHeights:
    none: 1
    tight: 1.25
    snug: 1.375
    normal: 1.5
    relaxed: 1.625
    loose: 2
rounded:
  none: 0
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  2xl: 1rem
  3xl: 1.5rem
  full: 9999px
spacing:
  px: 1px
  "0": 0
  "0.5": 0.125rem
  "1": 0.25rem
  "1.5": 0.375rem
  "2": 0.5rem
  "2.5": 0.625rem
  "3": 0.75rem
  "3.5": 0.875rem
  "4": 1rem
  "5": 1.25rem
  "6": 1.5rem
  "8": 2rem
  "10": 2.5rem
  "12": 3rem
  "16": 4rem
  "20": 5rem
  "24": 6rem
  "32": 8rem
  "40": 10rem
  "48": 12rem
  "56": 14rem
  "64": 16rem
  "80": 20rem
  "96": 24rem
components:
  button-primary:
    classes: tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green
  button-secondary:
    classes: tw-inline-flex tw-items-center tw-bg-white tw-text-uab-green tw-font-bold tw-px-4 tw-py-3 tw-rounded tw-border tw-border-uab-green hover:tw-bg-uab-green-15
  card:
    classes: tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green
  stats-box:
    classes: tw-bg-campus-green-15 tw-p-8 tw-rounded-lg tw-border-l-4 tw-border-campus-green
  section-light:
    classes: tw-bg-white tw-py-12
  section-tinted:
    classes: tw-bg-smoke-gray-7 tw-py-12
---

# UAB Joomla Websites Skill

Build web content for UAB Joomla websites. All sites include Font Awesome 5 Pro and the `uab-tailwind.css` utility layer (`tw-` prefix). Design tokens above are synchronized with `uab-tailwind.css`; treat them as the canon.

The main body of this file is the canonical rule set: design tokens, hard constraints, and what classes exist. The Appendix at the end captures *how those tokens get assembled in practice* — recurring component compositions, accessibility recipes, cascade recovery patterns, and the revisions that tend to come up on review. Read the main body first to ground yourself in what's permitted; consult the Appendix for how production pages actually compose those rules. When they conflict, the main body wins on tokens and rules; the Appendix is observed practice with workarounds.

## Delivery format

When building UAB web content, provide a structured implementation guide:

1. **Ask for image folder path** (e.g., `images/2024/project/`)
2. **Menu Item**: title, alias, page class if needed (`layout-wide` for full-width)
3. **Article Content**: copy-paste-ready HTML code snippets
4. **Modules**: position, title, and content for any required modules
5. **WidgetKit**: widget type, settings, and content items needed
6. **Custom CSS**: minimal `<style>` block only when no utility composition fits

### Key principles

- Prefer `tw-` utility classes over custom CSS.
- Prefer semantic UAB helpers (`uab-grid-*`, `uab-callout-*`, `uab-badge-*`, `uab-icon-*`, `uab-float-*`) where they fit before assembling from utilities.
- Keep custom CSS minimal and scope it with unique class names to avoid conflicts.
- Image paths follow `images/[folder]/[image].jpg`.
- Full-width pages: Menu Item → Page Display → Page Class → `layout-wide` (no sidebar).

## CSS architecture

`uab-tailwind.css` is centrally maintained and read-only from a content author's perspective. Joomla page authors cannot edit it, add classes to it, or push fixes back into it. All page-level work happens in article HTML, module content, or scoped `<style>` blocks attached to a specific page. When a `tw-` utility behaves unexpectedly because of a cascade conflict, the fix lives in the page, not the source CSS.

The uploaded `uab-tailwind.css` defines:

- **Prefix:** Utility classes use `tw-`, for example `tw-bg-uab-green`, `tw-p-6`, `tw-max-w-7xl`.
- **Responsive variants:** `sm:`, `md:`, `lg:`, and `xl:` are available. `xl` is `1340px`, not Tailwind's default `1280px`.
- **State variants:** `hover:`, `focus:`, `focus-within:`, and `group-hover:` variants work for many color, border, text, shadow, and ring utilities.
- **Semantic helpers:** `uab-badge-*`, `uab-callout-*`, `uab-grid-*`, `uab-float-*`, `uab-icon-*`, and `list-group-item-icon-*` classes.
- **Not in this CSS:** `tw-transition-*` utilities are absent, so hover changes can be specified but smooth transitions require another asset or custom CSS.

### Classes that look UAB-ish but are not in this CSS

The following appeared in earlier guidance and may exist in other site stylesheets (`main.css`, template assets) but are not backed by `uab-tailwind.css`. Avoid relying on them; CSS-backed alternatives are listed.

| Legacy class | CSS-backed replacement |
| --- | --- |
| `font-kulturista` | `tw-font-serif` |
| `btn--green btn--md` | Utility composition (see Buttons below) |
| `btn btn-link tw-px-0` | `tw-text-uab-green tw-font-bold tw-px-0 uab-icon-arrow` |
| `tw-transition-shadow` | Omit; hover states change without smooth transition |
| `tw-text-gray-900` | `tw-text-black`, `tw-text-uab-green`, or `tw-text-smoke-gray` |
| `tw-opacity-50` (on icons) | Use a tint color utility like `tw-text-loyal-yellow-50` |

## Overview

The UAB web identity is institutional, trustworthy, and energetic. The CSS supports that tone through a deep green primary palette, bright accent colors, generous spacing, light tinted sections, and a restrained set of semantic components. For Joomla content authors, the practical pattern is copy-paste HTML composed from `tw-` utilities and UAB semantic helpers.

Use semantic UAB helpers when they exist. Use utilities for layout refinements and one-off combinations. Avoid writing new custom CSS for routine page composition unless the needed behavior is not available in the utility layer.

## Colors

Brand colors are available as `tw-bg-*`, `tw-text-*`, `tw-border-*`, `tw-divide-*`, and state variants such as `hover:tw-bg-uab-green`. The tint system is not uniform across every color family; use only the suffixes listed here.

| Family | Base | 7 | 10 | 15 | 33 | 45 | 50 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UAB Green | `#1A5632` | — | — | `#DDE6E0` | `#b5cec6` | — | `#8CAA98` |
| Dragon's Lair Green | `#033319` | — | — | `#dce4e1` | `#b1c3bd` | — | `#89a49b` |
| Campus Green | `#90D408` | — | — | `#EEF9DA` | `#d5e9ab` | — | `#bfdd7f` |
| Loyal Yellow | `#FDB913` | — | — | `#fff9d9` | `#fff1ab` | `#ffea83` | `#FEDC89` |
| Blaze Gold | `#aa9767` | — | — | `#f2f0e8` | `#e3ddcd` | — | `#d4cbb3` |
| Smoke Gray | `#808285` | `#f5f5f5` | `#f4f4f5` | `#F5F5F5` | `#E5E5E5` | — | `#D0D0D0` |

### Color usage

- Use `tw-text-uab-green` for headings, strong labels, and institutional emphasis.
- Use `tw-bg-uab-green tw-text-white` for primary actions and high-emphasis surfaces.
- Use `tw-bg-smoke-gray-7` for the standard tinted section background.
- Use `tw-bg-campus-green-15` for soft stats panels and green-highlight callouts.
- Use Campus Green, Loyal Yellow, and UAB Green as left-border accents through `tw-border-campus-green`, `tw-border-loyal-yellow`, and `tw-border-uab-green`.
- Avoid Campus Green and Loyal Yellow for long-form body text. They work better as fills, borders, icons, and decorative accents.

### Focus rings

The CSS includes `tw-ring-*` and `focus:tw-ring-*` utilities. The ring RGB values differ slightly from some surface color hex values, so use the ring utility as defined rather than manually matching a surface token. A safe focus pattern:

```html
<a class="tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded focus:tw-ring-2 focus:tw-ring-uab-green" href="#">
  Apply now
</a>
```

## Typography

The CSS defines four font-family utilities:

| Class | Family |
| --- | --- |
| `tw-font-sans` | `aktiv-grotesk`, system sans stack |
| `tw-font-serif` | `kulturista-web`, Georgia/Cambria serif fallback stack |
| `tw-font-mono` | system monospace stack |
| `tw-font-condensed` | same Aktiv Grotesk stack as `tw-font-sans` |

Use **Aktiv Grotesk** (`tw-font-sans`) for body copy, navigation, labels, buttons, cards, and most interface text. Use **Kulturista** through `tw-font-serif` for display headings and editorial section titles.

### Type scale

The CSS scale differs from Tailwind's default at several sizes. Use these values when documenting or designing components.

| Token | Class | Size |
| --- | --- | --- |
| xs | `tw-text-xs` | `0.75rem` / 12px |
| sm | `tw-text-sm` | `0.875rem` / 14px |
| base | `tw-text-base` | `1rem` / 16px |
| lg | `tw-text-lg` | `1.05rem` / 16.8px |
| xl | `tw-text-xl` | `1.19rem` / 19.04px |
| 2xl | `tw-text-2xl` | `1.44rem` / 23.04px |
| 3xl | `tw-text-3xl` | `1.89rem` / 30.24px |
| 4xl | `tw-text-4xl` | `2.11rem` / 33.76px |
| 5xl | `tw-text-5xl` | `3rem` / 48px |
| 6xl | `tw-text-6xl` | `4rem` / 64px |
| 7xl | `tw-text-7xl` | `5rem` / 80px |

### Recommended type roles

| Role | Classes |
| --- | --- |
| Display headline | `tw-font-serif tw-text-5xl tw-font-bold tw-leading-tight tw-text-uab-green` |
| Large section headline | `tw-font-serif tw-text-4xl tw-font-bold tw-leading-tight tw-text-uab-green` |
| Card title | `tw-font-sans tw-text-xl tw-font-bold tw-leading-snug tw-text-uab-green` |
| Body copy | `tw-font-sans tw-text-base tw-leading-relaxed` |
| Large body / intro copy | `tw-font-sans tw-text-lg tw-leading-relaxed` |
| Metadata / captions | `tw-font-sans tw-text-sm tw-leading-normal tw-text-smoke-gray` |
| Stat number | `tw-font-sans tw-text-5xl tw-font-bold tw-leading-none tw-text-uab-green` |

## Layout

### Containers

Use `tw-container` when you want the CSS-defined responsive container with built-in side padding:

| Breakpoint | Container behavior |
| --- | --- |
| Base | `width: 100%`, `margin-left/right: auto`, `padding-left/right: 1rem` |
| `sm` / 640px | `max-width: 640px` |
| `md` / 768px | `max-width: 768px` |
| `lg` / 1024px | `max-width: 1024px` |
| `xl` / 1340px | `max-width: 1340px`, horizontal padding removed |

Use `tw-max-w-7xl tw-mx-auto` when you need a fixed 1280px content rail without the built-in `tw-container` gutter. The CSS also includes `tw-max-w-screen-xl`, which maps to 1340px.

### Page sections

Recommended full-width section pattern:

```html
<section class="tw-bg-smoke-gray-7 tw-py-12">
  <div class="tw-container">
    <!-- content -->
  </div>
</section>
```

Alternate `tw-bg-white` and `tw-bg-smoke-gray-7` to create vertical rhythm. Use `tw-py-12` for the standard 48px top and bottom section padding. Increase to `tw-py-16` or `tw-py-20` for high-emphasis landing-page sections.

When the Joomla article wrapper already provides horizontal padding (the common case inside an article body), use `tw-max-w-7xl tw-mx-auto` without adding `tw-px-*`. Adding horizontal padding produces double-padded sections.

### Semantic grids

The CSS includes semantic grid helpers that collapse to one column by default and switch at `md` / 768px.

| Class | Base | `md` and up |
| --- | --- | --- |
| `uab-grid-two-across` | `display: grid; gap: 1.25rem` | 2 columns, `gap: 2.5rem` |
| `uab-grid-three-across` | `display: grid; gap: 1.25rem` | 3 columns, `gap: 2.5rem` |
| `uab-grid-four-across` | `display: grid; gap: 1.25rem` | 4 columns, `gap: 2.5rem` |

Use the semantic grid classes for author-friendly Joomla page assembly. Use raw `tw-grid`, `tw-gap-*`, and responsive `tw-grid-cols-*` utilities only when a layout does not match the semantic helpers.

### Float helpers

The CSS includes content-image float helpers:

| Class | Mobile/default | `md` and up |
| --- | --- | --- |
| `uab-float-right-half` | vertical padding `1rem` | right float, width `50%`, left padding `1.5rem`, bottom padding `1.5rem` |
| `uab-float-left-half` | vertical padding `1rem` | left float, width `50%`, right padding `1.5rem`, bottom padding `1.5rem` |
| `uab-float-right-third` | vertical padding `1rem` | right float, width `33.333333%`, left padding `1.5rem`, bottom padding `1.5rem` |
| `uab-float-left-third` | vertical padding `1rem` | left float, width `33.333333%`, right padding `1.5rem`, bottom padding `1.5rem` |

## Spacing

The CSS uses a Tailwind-style spacing scale. Common authoring values:

| Token | Class example | Value |
| --- | --- | --- |
| 1 | `tw-m-1`, `tw-p-1` | 4px |
| 2 | `tw-m-2`, `tw-p-2` | 8px |
| 3 | `tw-m-3`, `tw-p-3` | 12px |
| 4 | `tw-m-4`, `tw-p-4` | 16px |
| 5 | `tw-m-5`, `tw-p-5` | 20px |
| 6 | `tw-m-6`, `tw-p-6` | 24px |
| 8 | `tw-m-8`, `tw-p-8` | 32px |
| 10 | `tw-m-10`, `tw-p-10` | 40px |
| 12 | `tw-m-12`, `tw-p-12` | 48px |
| 16 | `tw-m-16`, `tw-p-16` | 64px |
| 20 | `tw-m-20`, `tw-p-20` | 80px |
| 24 | `tw-m-24`, `tw-p-24` | 96px |

Use `tw-p-6` for cards and callouts, `tw-p-8` for stats boxes or feature panels, and `tw-py-12` for standard sections.

## Elevation, borders, and depth

Depth is conveyed primarily through borders, tinted backgrounds, and moderate shadows.

### Borders

Use left borders for card hierarchy:

```html
<div class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green">
  <h3 class="tw-text-xl tw-font-bold tw-text-uab-green">Card title</h3>
  <p class="tw-leading-relaxed">Card content.</p>
</div>
```

Common border utilities include `tw-border`, `tw-border-2`, `tw-border-4`, `tw-border-8`, and directional variants such as `tw-border-l-4`, `tw-border-t`, and `tw-border-b`.

### Shadows

| Class | CSS shadow token |
| --- | --- |
| `tw-shadow-sm` | `0 1px 2px 0 rgba(0,0,0,.05)` |
| `tw-shadow` | `0 1px 3px 0 rgba(0,0,0,.1), 0 1px 2px 0 rgba(0,0,0,.06)` |
| `tw-shadow-md` | `0 4px 6px -1px rgba(0,0,0,.1), 0 2px 4px -1px rgba(0,0,0,.06)` |
| `tw-shadow-lg` | `0 10px 15px -3px rgba(0,0,0,.1), 0 4px 6px -2px rgba(0,0,0,.05)` |
| `tw-shadow-xl` | `0 20px 25px -5px rgba(0,0,0,.1), 0 10px 10px -5px rgba(0,0,0,.04)` |
| `tw-shadow-2xl` | `0 25px 50px -12px rgba(0,0,0,.25)` |
| `tw-shadow-inner` | `inset 0 2px 4px 0 rgba(0,0,0,.06)` |
| `tw-shadow-none` | no shadow |

Use `tw-shadow-md` for standard elevated cards and `tw-shadow-xl` only for high-emphasis images or hero media. Hover variants such as `hover:tw-shadow-lg` are available, but `tw-transition-shadow` is not in this CSS, so the shadow change is instant rather than animated.

## Shapes

| Class | Value | Use |
| --- | --- | --- |
| `tw-rounded-sm` | 2px | Small embedded elements |
| `tw-rounded` | 4px | Default cards, buttons, callouts |
| `tw-rounded-md` | 6px | Slightly softer cards |
| `tw-rounded-lg` | 8px | Hero images, stats boxes, feature panels |
| `tw-rounded-xl` | 12px | Rare large feature surfaces |
| `tw-rounded-2xl` | 16px | Rare large feature surfaces |
| `tw-rounded-3xl` | 24px | Rare large feature surfaces |
| `tw-rounded-full` | 9999px | Pills, circular icon buttons, badges |

Keep most UI surfaces at `tw-rounded` or `tw-rounded-lg`. Reserve `tw-rounded-full` for badges and circular elements.

## CSS frameworks

UAB sites also load **Bootstrap 5** and **UIkit** alongside UAB styles. See `references/frameworks.md` for complete documentation.

| Framework | Prefix | Common uses |
| --- | --- | --- |
| UAB Tailwind | `tw-` | Colors, spacing, layout, brand utilities |
| Bootstrap 5 | (none) | Forms, modals, accordions, tables, list-group |
| UIkit | `uk-` | Lightbox, animations, WidgetKit |

Priority order: UAB semantic helpers first for brand consistency, UAB utilities next, then Bootstrap/UIkit for interactive components.

### Bootstrap table conflict

Bootstrap 5's `.table` sets `background-color: var(--bs-table-bg)` on every `<th>` and `<td>` via `.table > :not(caption) > * > *`. That selector outranks `.tw-bg-*` on specificity, so `tw-bg-uab-green`, `tw-bg-campus-green-15`, and every other `tw-bg-*` utility silently fails on cells inside a `.table`. Text utilities like `tw-text-*` still work because Bootstrap does not set `color` at the cell level.

Workarounds:

- **Override the Bootstrap variable.** Set `--bs-table-bg` on the table or a parent: `<table class="table" style="--bs-table-bg: #1A5632;">`. The variable cascades into every cell because Bootstrap's own rule reads it. Works with stock Bootstrap, no new CSS required.
- **Semantic helper class.** A class like `.uab-table-green > :not(caption) > * > * { background-color: #1A5632; }` matches Bootstrap's specificity. Check the existing tokens list to see if a `uab-table-*` helper already exists in `uab-tailwind.css`; if not, content authors cannot add one (the CSS is read-only), so this option is only available if it ships with the source. Use the variable override or table-drop options below instead.
- **Drop `.table`.** If the markup is not real tabular data, use a `<div>` layout and apply `tw-bg-*` directly.

For `.table-striped`, `.table-hover`, or `.table-active`, Bootstrap also layers `box-shadow: inset 0 0 0 9999px var(--bs-table-accent-bg)` on each cell, which paints a second tint over `--bs-table-bg`. Set both variables for a clean fill.

### Joomla template cascade issues

The UAB Joomla template ships its own resets and link styles that load after `uab-tailwind.css` in some article and module contexts. The result is that a small set of `tw-` utilities applied to `<a>` and `<button>` elements get visibly overridden even though the class is present in the DOM. The pattern is property-specific: layout, spacing, and background utilities almost always render; border-color, border-width, and link color on hover and focus are the recurring casualties.

Verify with DevTools first. If the `tw-` rule is being struck through in the computed-styles panel by a template rule with equal-or-higher specificity, the cascade is the cause; if the rule is winning but you still don't see the effect, look at `box-sizing`, `outline`, or a stacking-context issue instead.

When the cascade is the cause, scope a minimal override into a page-level `<style>` block. Two observed patterns:

**Borders missing on `<a>` and `<button>`.** Template button resets often zero out borders on interactive elements. Restore them with a page-scoped selector and `currentColor` so the border tracks the text color and stays brand-correct without a hex.

```html
<style>
#my-page-id a.tw-border-uab-green,
#my-page-id button.tw-border-uab-green {
  border: 1px solid currentColor !important;
}
</style>
```

**Link color shifts on hover or focus.** Template rules like `.content a:hover { color: ... }` outrank Tailwind's `hover:tw-text-*` (specificity 0,2,0 vs 0,2,1). For a primary button that must keep `tw-text-white` on hover, pin the hover and focus colors directly.

```html
<style>
#my-page-id a.tw-text-white:hover,
#my-page-id a.tw-text-white:focus {
  color: #fff !important;
}
</style>
```

Both rules follow the same recipe: id-scoped selector for specificity, element + class compound to limit blast radius, `!important` to win against equal-specificity template rules. Keep the scope tight; do not promote these to a global stylesheet without a clear reason, because that would change cascade behavior for other pages that depend on the template defaults.

Page-scoped `<style>` blocks are the correct fix here, not a workaround for a missing upstream change. `uab-tailwind.css` is read-only to content authors, so cascade conflicts cannot be solved by raising source-utility specificity or adding new semantic helpers at the CSS layer. When the same override appears on many pages, factor it into a shared HTML pattern in this skill or in a project pattern library, not into the CSS.

## Components

### Buttons

The legacy `btn--green btn--md` is not in the uploaded CSS. Compose buttons from utilities:

```html
<a class="tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green uab-icon-arrow" href="#">
  Apply now
</a>
```

| Pattern | Classes |
| --- | --- |
| Primary action | `tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green` |
| Secondary action | `tw-inline-flex tw-items-center tw-bg-white tw-text-uab-green tw-font-bold tw-px-4 tw-py-3 tw-rounded tw-border tw-border-uab-green hover:tw-bg-uab-green-15` |
| Inline link | `tw-text-uab-green tw-font-bold tw-px-0 uab-icon-arrow` |

If the secondary button's border does not render or the primary button's white text shifts color on hover, see *Joomla template cascade issues* under CSS frameworks. The fix is a page-scoped `<style>` block with `!important`.

### Cards

```html
<article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green">
  <h3 class="tw-text-xl tw-font-bold tw-text-uab-green tw-leading-snug">Program highlight</h3>
  <p class="tw-text-base tw-leading-relaxed">Short, scannable copy and a single link.</p>
  <a class="tw-text-uab-green tw-font-bold uab-icon-arrow" href="#">Learn more</a>
</article>
```

Rotate `tw-border-campus-green`, `tw-border-loyal-yellow`, and `tw-border-uab-green` across a grid for visual rhythm without changing card fills.

### Quote cards

The CSS does not include `tw-opacity-*` utilities, so use tint colors instead of opacity for decorative quote icons.

```html
<figure class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-loyal-yellow">
  <i class="fas fa-quote-left tw-text-3xl tw-text-loyal-yellow-50" aria-hidden="true"></i>
  <blockquote class="tw-text-lg tw-leading-relaxed tw-mt-4">
    Quote text goes here.
  </blockquote>
  <figcaption class="tw-border-t tw-border-smoke-gray-15 tw-pt-4 tw-mt-4">
    <strong class="tw-text-uab-green">Name</strong><br>
    <span class="tw-text-sm tw-text-smoke-gray">Title or department</span>
  </figcaption>
</figure>
```

### Stats highlight boxes

```html
<div class="tw-bg-campus-green-15 tw-p-8 tw-rounded-lg tw-border-l-4 tw-border-campus-green">
  <div class="tw-text-5xl tw-font-bold tw-leading-none tw-text-uab-green">42%</div>
  <div class="tw-text-sm tw-text-smoke-gray tw-mt-2">Metric label</div>
</div>
```

Use stats boxes sparingly. They work best when the number is short, high-confidence, and directly connected to adjacent explanatory text.

### Badges

The CSS includes four badge helpers. All are inline-block pills with 14px bold text, UAB Green text, 1.5rem radius, and `.125rem .5rem` padding.

| Class | Background |
| --- | --- |
| `uab-badge-smoke-gray` | `#F5F5F5` |
| `uab-badge-campus-green` | `#EEF9DA` |
| `uab-badge-uab-green` | `#DDE6E0` |
| `uab-badge-loyal-yellow` | `#ffea83` |

Use badges for metadata, status labels, and category tags. Do not use them as primary calls to action.

### Callouts

| Class | Treatment |
| --- | --- |
| `uab-callout-basic` | 1px `#b9babc` border, 3px UAB Green top border, UAB Green text, 24px padding |
| `uab-callout-campus-green` | Campus Green 15% background, UAB Green text, 24px padding |
| `uab-callout-smoke-gray` | Smoke Gray 7% background, UAB Green text, 24px padding |

Callout title classes are also defined: `uab-callout-basic__title`, `uab-callout-campus-green__title`, and `uab-callout-smoke-gray__title`. The basic title uses a `#EEF9DA` highlight gradient underlay.

```html
<div class="uab-callout-basic">
  <h2 class="uab-callout-basic__title">Important detail</h2>
  <p>Use callouts for content that needs emphasis but should not become a button or alert.</p>
</div>
```

### Card link rows

```html
<a class="tw-flex tw-items-start tw-justify-between tw-bg-white tw-p-4 tw-rounded tw-shadow hover:tw-shadow-md" href="#">
  <span class="tw-flex tw-items-start">
    <i class="fas fa-file-alt tw-text-campus-green tw-mr-4" aria-hidden="true"></i>
    <span class="tw-font-bold tw-text-uab-green">Resource title</span>
  </span>
  <span class="uab-icon-arrow" aria-hidden="true"></span>
</a>
```

For Bootstrap list-group rows, the CSS provides `list-group-item-icon-arrow` and `list-group-item-icon-external-link`, which add a 25px circular trailing Font Awesome affordance.

### Icons

Font Awesome 5 Pro is loaded site-wide. Common patterns:

```html
<i class="fas fa-home"></i>      <!-- solid -->
<i class="far fa-calendar"></i>  <!-- regular -->
<i class="fal fa-arrow-right"></i> <!-- light -->
```

UAB pseudo-icon helpers (apply to the parent anchor or element; they render via `::after`):

| Class | Icon |
| --- | --- |
| `uab-icon-external-link` | external-link icon, 14px, left margin 4px |
| `uab-icon-arrow` | right-arrow icon, 14px, left margin 4px |
| `uab-icon-pdf` | PDF file icon, left margin 4px |
| `uab-icon-word` | Word file icon, left margin 4px |
| `uab-icon-excel` | Excel file icon, left margin 4px |
| `uab-icon-download` | download icon, left margin 4px |

All decorative icons should include `aria-hidden="true"`. If an icon conveys meaning not present in adjacent text, add accessible text with `tw-sr-only`.

### Accessibility helpers

The CSS includes `tw-sr-only` and `tw-not-sr-only`, plus `focus:tw-sr-only`, `focus:tw-not-sr-only`, `focus-within:tw-sr-only`, and `focus-within:tw-not-sr-only`. Use these for skip links, icon-only labels, and progressive disclosure where text should become visible on focus.

```html
<a class="tw-sr-only focus:tw-not-sr-only" href="#main-content">Skip to main content</a>
```

## Quick start examples

### Modern page section

```html
<section class="tw-bg-white tw-py-12">
  <div class="tw-max-w-7xl tw-mx-auto">
    <h2 class="tw-font-serif tw-text-4xl tw-font-bold tw-leading-tight tw-text-uab-green tw-mb-8">Section Title</h2>
    <p class="tw-text-lg tw-leading-relaxed tw-mb-6">Intro paragraph with larger body size for readability.</p>
    <a class="tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green uab-icon-arrow" href="#">Learn more</a>
  </div>
</section>
```

### Two-column layout with image

```html
<section class="tw-bg-smoke-gray-7 tw-py-12">
  <div class="tw-max-w-7xl tw-mx-auto">
    <h2 class="tw-font-serif tw-text-4xl tw-font-bold tw-leading-tight tw-text-uab-green tw-mb-8">Section Title</h2>
    <div class="uab-grid-two-across tw-items-center">
      <div>
        <p class="tw-text-lg tw-leading-relaxed tw-mb-6">Content paragraph.</p>
        <a class="tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green uab-icon-arrow" href="#">Read more</a>
      </div>
      <div>
        <img src="images/folder/image.jpg" alt="Description" class="tw-w-full tw-rounded-lg tw-shadow-xl">
      </div>
    </div>
  </div>
</section>
```

### Feature cards with rotating borders

```html
<div class="uab-grid-three-across">
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green">
    <h3 class="tw-text-xl tw-font-bold tw-text-uab-green tw-leading-snug tw-mb-4">Card one</h3>
    <p class="tw-text-base tw-leading-relaxed tw-mb-4">Card content.</p>
    <a class="tw-text-uab-green tw-font-bold uab-icon-arrow" href="#">Learn more</a>
  </article>
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-loyal-yellow">
    <h3 class="tw-text-xl tw-font-bold tw-text-uab-green tw-leading-snug tw-mb-4">Card two</h3>
    <p class="tw-text-base tw-leading-relaxed tw-mb-4">Card content.</p>
    <a class="tw-text-uab-green tw-font-bold uab-icon-arrow" href="#">Learn more</a>
  </article>
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-uab-green">
    <h3 class="tw-text-xl tw-font-bold tw-text-uab-green tw-leading-snug tw-mb-4">Card three</h3>
    <p class="tw-text-base tw-leading-relaxed tw-mb-4">Card content.</p>
    <a class="tw-text-uab-green tw-font-bold uab-icon-arrow" href="#">Learn more</a>
  </article>
</div>
```

### Stats grid

```html
<div class="tw-bg-campus-green-15 tw-p-8 tw-rounded-lg tw-border-l-4 tw-border-campus-green">
  <div class="uab-grid-three-across tw-text-center">
    <div>
      <div class="tw-text-5xl tw-font-bold tw-leading-none tw-text-uab-green">88%</div>
      <div class="tw-text-sm tw-text-smoke-gray tw-mt-2">Stat label</div>
    </div>
    <div>
      <div class="tw-text-5xl tw-font-bold tw-leading-none tw-text-uab-green">26</div>
      <div class="tw-text-sm tw-text-smoke-gray tw-mt-2">Stat label</div>
    </div>
    <div>
      <div class="tw-text-5xl tw-font-bold tw-leading-none tw-text-uab-green">3 min</div>
      <div class="tw-text-sm tw-text-smoke-gray tw-mt-2">Stat label</div>
    </div>
  </div>
</div>
```

## Joomla and CMS integration

The following conventions are CMS-side (Joomla template and module configuration) and are not represented in `uab-tailwind.css`. Treat them as Joomla integration guidance to validate against the live template, not as CSS-backed tokens.

### Image paths

Always use `images/[folder]/[filename].jpg` format. Ask for the folder path before generating HTML.

### Full-width pages

Set the menu item's Page Class to `layout-wide`. Sidebars and full-width layouts are mutually exclusive.

### Template positions

See `references/template-positions.md` for full documentation.

| Position | Use |
| --- | --- |
| `top` | Full-width above content and sidebars |
| `upper` | Above content only |
| `lower` | Below content only |
| `bottom` | Full-width below content and sidebars |
| `leftupper` / `leftlower` | Left sidebar (above/below content on mobile) |
| `rightupper` / `rightlower` | Right rail (above/below content on mobile) |

Cannot use both left and right rails on the same page. Reserved positions (`banner`, `breadcrumbs`, `ribbon`, `search`, `sidebar`, `footer`) are for specific template features only.

### WidgetKit

See `references/widgetkit.md` for complete documentation. Most commonly used:

| Widget | Use case |
| --- | --- |
| Grid | Card layouts, filterable content, team directories |
| Grid Stack | Alternating image/content rows, feature sections |

Embed widgets in article content with `[widgetkit id="XX"]`. Grid supports tag-based filtering; Grid Stack alternates image position (left/right) across items.

## References

- `references/delivery-patterns.md`: complete examples of banners, grids, and layouts
- `references/annual-report-patterns.md`: modern full-width page design patterns
- `references/components.md`: extended component patterns
- `references/frameworks.md`: Bootstrap 5 and UIkit usage
- `references/template-positions.md`: Joomla module positions
- `references/widgetkit.md`: WidgetKit widget documentation

## Do's and don'ts

### Do

- Use `tw-font-serif` for Kulturista headings (the CSS does not define `font-kulturista`).
- Use `tw-container` for the CSS-defined responsive container with built-in gutters; use `tw-max-w-7xl tw-mx-auto` when you need a 1280px rail without those gutters.
- Alternate `tw-bg-white` and `tw-bg-smoke-gray-7` for full-width page rhythm.
- Use `uab-grid-two-across`, `uab-grid-three-across`, and `uab-grid-four-across` for responsive card grids.
- Use semantic badges, callouts, and icon helpers before inventing new component classes.
- Use `tw-sr-only` for accessible hidden text and labels.
- Maintain a proper heading hierarchy (h1 → h6) for accessibility.
- Include alt text on images and `aria-hidden="true"` on decorative icons.
- When a `tw-` utility appears in the DOM but does not visibly render on the page, check DevTools' computed-styles panel for a template rule overriding it before adding new utilities. Cascade conflicts are common on `<a>` and `<button>` borders, hover colors, and link colors (see *Joomla template cascade issues* under CSS frameworks).

### Don't

- Don't use `font-kulturista`, `btn--green`, `btn--md`, `tw-transition-shadow`, or `tw-text-gray-900` unless another stylesheet on the site defines them.
- Don't assume all colors share the same tint suffixes. The CSS exposes different suffix sets by color family.
- Don't use Campus Green or Loyal Yellow as long-form body text colors.
- Don't rely on opacity utility classes for quote icons; use tint color utilities instead.
- Don't treat Joomla module positions as CSS classes unless the Joomla template confirms them.
- Don't add `tw-px-*` to a `tw-max-w-7xl` wrapper inside a Joomla article body; the article wrapper already provides horizontal padding.
- Don't combine `layout-wide` with sidebar modules on the same page.
- Don't introduce a third typeface; the system is intentionally limited to Aktiv Grotesk and Kulturista.
- Don't expect `tw-bg-*` to fill `<th>` or `<td>` cells inside a Bootstrap `.table`; Bootstrap's per-cell `background-color: var(--bs-table-bg)` wins on specificity. Override `--bs-table-bg` or use a `.uab-table-*` style helper (see CSS frameworks).
- Don't assume `tw-border-*` always renders on `<a>` and `<button>` in Joomla article content, or that `hover:tw-text-*` survives template link rules. When borders disappear or hover color shifts, scope a page-level `!important` override (see *Joomla template cascade issues* under CSS frameworks).


## Appendix: Patterns

Patterns that have emerged from applying this skill in practice. The sections above describe the tokens and rules; this appendix describes how those tokens get assembled, what shows up over and over, and where work tends to repeat itself.

### Workflow patterns

#### Always read SKILL.md first

Every UAB Joomla task begins by viewing `/mnt/skills/user/uab-joomla-websites/SKILL.md`. Branch out from there into `references/components.md`, `references/delivery-patterns.md`, `references/widgetkit.md`, or `references/frameworks.md` as needed. The skill is the source of truth for what classes exist; reading from memory drifts.

#### Ask for the image folder before generating image HTML

If the task involves images, the first question is the folder path (`images/2026/project-name/`). Generating HTML with placeholder paths produces deliverables the user has to find-and-replace before publishing. Asking once up front saves that step.

#### Confirm full-width vs. sidebar before laying out

`layout-wide` (no sidebar) and sidebar modules are mutually exclusive. The structural decision changes container choice (`tw-max-w-7xl tw-mx-auto` for full-width, narrower containers when a sidebar is present). Ask once early; don't guess.

#### Wrap every page in a uniquely-id'd outer div

Use `id="uab-{page-name}-page"` on the outermost wrapper (e.g., `uab-ai-finder-page`, `uab-contract-review-page`, `uab-it-tutorials-page`). Two reasons: (1) cascade overrides in scoped `<style>` blocks need an id selector to win specificity battles, (2) the same id serves as an ARIA landmark anchor for skip links and labelled regions. Make the id specific enough that two pages on uab.edu won't collide.

#### Deliver in the documented sections

For any UAB Joomla build:

1. Confirm image folder
2. Menu Item (title, alias, page class)
3. Article content (copy-paste HTML)
4. Modules (position, title, content) — only if needed
5. WidgetKit (widget type, settings, items) — only if needed
6. Custom CSS (scoped `<style>` block) — only when no utility fits, or for cascade overrides

Skip sections that don't apply; don't pad with empty headings.

### Page architecture patterns

#### Required `.font-kulturista` style block

The CSS does not include `font-kulturista` as a utility (the skill says use `tw-font-serif` instead), but in practice nearly every full-width landing page ships with this scoped block at the top because legacy markup, third-party widgets, or WidgetKit output references the class:

```html
<style>
.font-kulturista {
  font-family: "kulturista-web", Georgia, "Times New Roman", serif !important;
}
</style>
```

If the page only uses `tw-font-serif`, the block is unnecessary. If it inherits markup that references `font-kulturista`, include it. Safari is the specific reason for the `!important` — it doesn't reliably load the face without the override.

#### Alternating section rhythm

Every multi-section UAB page alternates two full-bleed backgrounds for vertical rhythm:

```html
<section class="tw-bg-white tw-py-12">
  <div class="tw-max-w-7xl tw-mx-auto">
    <!-- content -->
  </div>
</section>

<section class="tw-bg-smoke-gray-7 tw-py-12">
  <div class="tw-max-w-7xl tw-mx-auto">
    <!-- content -->
  </div>
</section>
```

`tw-py-12` (48px) is the default. `tw-py-10` for slightly tighter pages, `tw-py-16` for high-emphasis landing sections. Never put horizontal padding (`tw-px-*`) on `tw-max-w-7xl tw-mx-auto` inside a Joomla article body — the article wrapper already provides it. Double-padding is a common bug.

#### Hero / intro section

The standard first section on full-width pages:

```html
<section class="tw-bg-white tw-py-12" id="uab-{page}-hero">
  <div class="tw-max-w-7xl tw-mx-auto">
    <h1 class="tw-text-uab-green tw-text-4xl tw-font-bold font-kulturista tw-mb-4">Page title</h1>
    <p class="tw-text-lg tw-leading-relaxed tw-max-w-4xl">
      One- to two-sentence intro paragraph.
    </p>
  </div>
</section>
```

If Joomla renders the article title as the page `<h1>` above article content, downgrade the hero heading to `<h2>` to avoid duplicate H1s. The page template controls this — check before assuming. When uncertain, use `<h2>` (the safer default).

#### Eyebrow text above section headings

A recurring pattern for labelling section type/context above the headline:

```html
<p class="tw-text-sm tw-font-bold tw-text-smoke-gray tw-uppercase tw-tracking-wide tw-mb-2">Interactive finder</p>
<h2 class="tw-text-uab-green tw-text-3xl tw-font-bold font-kulturista tw-mb-3">Find your AI request track</h2>
```

Uppercase smoke-gray eyebrow → UAB green serif headline → optional intro paragraph. Used on wizards, dashboards, and any section where the type of content benefits from a kicker.

### Component composition patterns

#### Standard card grid

The most-repeated component across UAB pages:

```html
<div class="uab-grid-three-across">
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green">
    <h3 class="tw-text-xl tw-font-bold tw-text-uab-green tw-leading-snug tw-mb-3">Card title</h3>
    <p class="tw-text-base tw-leading-relaxed tw-mb-4">Card content.</p>
    <a class="tw-text-uab-green tw-font-bold uab-icon-arrow" href="#">Learn more</a>
  </article>
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-loyal-yellow"> ... </article>
  <article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-uab-green"> ... </article>
</div>
```

The left border color rotates **campus-green → loyal-yellow → uab-green** down the grid for visual rhythm without changing card fills. If there are more than three cards, the pattern repeats. Sometimes `dragons-lair-green` is added for a fourth position; smoke-gray for "default/cross-cutting" cards.

#### Icon-paired card

When cards have leading icons (common on AI governance, services, and tool pages):

```html
<article class="tw-bg-white tw-p-6 tw-rounded tw-shadow-md tw-border-l-4 tw-border-campus-green">
  <div class="tw-flex tw-items-start tw-mb-3">
    <i class="fal fa-shield-check tw-text-campus-green tw-text-2xl tw-mr-3 tw-mt-1" aria-hidden="true"></i>
    <h3 class="tw-text-uab-green tw-font-bold tw-text-xl">Card title</h3>
  </div>
  <p class="tw-text-base tw-leading-relaxed tw-text-gray-700">Content.</p>
</article>
```

Icon color matches the border accent. Font Awesome `fal` (light weight) for an editorial feel; `fas` (solid) when the icon needs more presence. Always `aria-hidden="true"` on decorative icons.

#### Top-border accent variant

For cards where the left border doesn't compose well (e.g., narrow column widths, tagged badges occupying the top):

```html
<article class="tw-bg-white tw-rounded-lg tw-shadow-sm tw-border tw-border-smoke-gray-33 tw-border-t-4 tw-border-t-uab-green tw-p-5">
  <p class="tw-text-xs tw-font-bold tw-text-smoke-gray tw-uppercase tw-tracking-wide tw-mb-1">Track A</p>
  <h3 class="tw-text-uab-green tw-text-xl tw-font-bold font-kulturista tw-mb-2">Use AI</h3>
  <p class="tw-text-base tw-leading-relaxed tw-text-gray-700">Description.</p>
</article>
```

`tw-border-t-4 tw-border-t-uab-green` requires directional-border support in the build; verify in staging if uncertain. Falls back gracefully to a top border of the default border color if the directional class isn't compiled.

#### Cross-cutting "dashed" card

When a grid needs a card that visually signals "different category" (e.g., a routing note, a cross-cutting principle, a sidebar callout):

```html
<article class="tw-bg-smoke-gray-7 tw-rounded-lg tw-border tw-border-dashed tw-border-smoke-gray-33 tw-p-5 tw-flex tw-flex-col tw-justify-center">
  <p class="tw-text-xs tw-font-bold tw-text-smoke-gray tw-uppercase tw-tracking-wide tw-mb-2">Cross-track routing</p>
  <p class="tw-text-base tw-leading-relaxed tw-text-gray-700 tw-mb-0">Note content.</p>
</article>
```

Tinted background, dashed border, lower visual weight than peer cards. Used to communicate "this is supporting, not parallel."

#### Two-column with image

Standard for hero alternatives, mid-page feature blocks, and section breakers:

```html
<div class="uab-grid-two-across tw-items-center">
  <div>
    <h2 class="tw-font-serif tw-text-4xl tw-font-bold tw-leading-tight tw-text-uab-green tw-mb-4">Headline</h2>
    <p class="tw-text-lg tw-leading-relaxed tw-mb-6">Body paragraph.</p>
    <a class="tw-inline-flex tw-items-center tw-bg-uab-green tw-text-white tw-font-bold tw-px-4 tw-py-3 tw-rounded hover:tw-bg-dragons-lair-green focus:tw-ring-2 focus:tw-ring-uab-green uab-icon-arrow" href="#">Primary CTA</a>
  </div>
  <div>
    <img src="images/folder/image.jpg" alt="Descriptive alt text" class="tw-w-full tw-rounded-lg tw-shadow-xl">
  </div>
</div>
```

`tw-items-center` keeps image and text top-aligned by mid-axis; `tw-items-start` when content heights differ a lot (e.g., one column has a long list). On mobile (`<md`), columns collapse to text-first, image-second, which is usually correct — but if the image carries narrative weight (a hero portrait, a product shot), consider reversing with `flex-col-reverse` on small screens.

#### Interactive wizard / finder layout

The recurring two-column "left intro / right interactive widget" pattern used for the AI request finder, the contract review documents finder, and similar routing tools:

```html
<section id="my-finder" class="tw-bg-smoke-gray-7 tw-py-10" aria-labelledby="finder-heading">
  <div class="tw-max-w-7xl tw-mx-auto tw-px-4 md:tw-px-8 xl:tw-px-0">
    <div class="tw-grid lg:tw-grid-cols-12 tw-gap-6 tw-items-start">
      <div class="lg:tw-col-span-4">
        <p class="tw-text-sm tw-font-bold tw-text-smoke-gray tw-uppercase tw-tracking-wide tw-mb-2">Interactive finder</p>
        <h2 id="finder-heading" class="tw-text-uab-green tw-text-3xl tw-font-bold font-kulturista tw-mb-3">Headline</h2>
        <p class="tw-text-lg tw-leading-relaxed tw-text-gray-700 tw-mb-4">Intro paragraph.</p>
        <div class="tw-bg-white tw-border-l-4 tw-border-uab-green tw-p-4 tw-rounded tw-shadow-sm">
          <h3 class="tw-text-uab-green tw-text-xl tw-font-bold font-kulturista tw-mb-2">Sidebar note</h3>
          <p class="tw-text-base tw-leading-relaxed tw-text-gray-700 tw-mb-0">Context that frames the wizard.</p>
        </div>
      </div>
      <div class="lg:tw-col-span-8">
        <div class="tw-rounded-lg tw-border tw-border-smoke-gray-33 tw-bg-white tw-shadow-sm tw-overflow-hidden">
          <div class="tw-bg-smoke-gray-7 tw-px-6 tw-py-4 tw-border-b tw-border-smoke-gray-33">
            <!-- Header bar with title and reset button -->
          </div>
          <div class="tw-p-5 md:tw-p-6">
            <!-- Wizard body: questions, options, result panel -->
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

Notes:

- The horizontal padding overrides (`tw-px-4 md:tw-px-8 xl:tw-px-0`) are present in production interactive pages but contradict the "no horizontal padding inside articles" guidance. They show up when the wizard is rendered outside the standard article wrapper, or when the page is `layout-wide`. Use them if the wizard sits at the top of the page without a Joomla article wrapper around it; omit them otherwise.
- The 4/8 column split is recurrent. Don't second-guess unless content actually needs different proportions.
- Header bar uses `tw-bg-smoke-gray-7` (tinted), body uses `tw-bg-white`. This matches the "header has subtle differentiation, body is the main canvas" treatment used across all UAB interactive components.

#### Video embed (16:9 responsive)

Don't rely on `tw-aspect-video`; it's not confirmed in the UAB Tailwind build. Use the padding-bottom technique:

```html
<div class="tw-relative tw-w-full tw-max-w-4xl tw-mx-auto tw-my-8" style="padding-bottom: 56.25%; height: 0;">
  <iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Descriptive video title"
    class="tw-absolute tw-top-0 tw-left-0 tw-w-full tw-h-full tw-rounded-lg tw-shadow-md"
    style="border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen></iframe>
</div>
```

The inline `style` is necessary because Joomla's editor strips arbitrary `tw-pb-[56.25%]` values. Use `youtube-nocookie.com` instead of `youtube.com` if the page should avoid tracking until the user clicks play. Always set a descriptive `title` attribute (WCAG 2.4.2 / 4.1.2 require iframes to have an accessible name) — "YouTube video player" is not enough.

### Accessibility patterns

The skill mentions accessibility but the specific WAVE compliance patterns recur across nearly every UAB task. Memorize these.

#### Linkable card pattern (one anchor wraps the whole card)

```html
<ul role="list" class="uab-tutorial-list">
  <li role="listitem" class="uab-tutorial-card">
    <a href="/path/to/tutorial"
       aria-label="How to log in to Office 365 remotely — view tutorial"
       class="tw-block tw-bg-white tw-rounded tw-shadow-md hover:tw-shadow-lg tw-border tw-border-smoke-gray-33 tw-no-underline">
      <img src="images/folder/thumb.jpg" alt="" aria-hidden="true" class="tw-w-full">
      <p class="tw-text-uab-green tw-font-semibold tw-text-base tw-p-4 tw-mb-0">Card title</p>
    </a>
  </li>
</ul>
```

Critical rules:

- **One `<a>` per card.** Cover-link patterns (two adjacent anchors wrapping image and label) trip WAVE's "Redundant Link" error.
- **`alt=""` + `aria-hidden="true"` on the thumbnail** because the link's `aria-label` is the accessible name. Populated `alt` causes double-announcement.
- **`aria-label` describes the destination,** not the visible text. Pattern: `"How to [action] — view tutorial"`.
- **Explicit `role="list"` and `role="listitem"`** because Safari + VoiceOver strips list semantics when CSS sets `list-style: none`. This is a documented bug, not optional.
- **`<section aria-labelledby="...">`** wraps the list with a matching heading `id` to make it a labelled landmark region.

#### External link with new-tab indicator

```html
<a href="https://external.example.com"
   target="_blank"
   rel="noopener noreferrer"
   aria-label="External resource name (opens in new tab)">
  External resource name
  <i class="fas fa-external-link-alt tw-ml-1" aria-hidden="true"></i>
</a>
```

`rel="noopener noreferrer"` is non-negotiable on external links (security + referer privacy). The "(opens in new tab)" in `aria-label` satisfies WCAG 2.1 SC 3.2.2 (Change on Request).

#### Focus-visible ring for keyboard navigation

If the page has bespoke interactive elements (cards, custom buttons, wizard options), include this in the page `<style>` block:

```css
#my-page-id a:focus-visible,
#my-page-id button:focus-visible {
  outline: 3px solid #FDB913;
  outline-offset: 3px;
  border-radius: 4px;
}
```

Loyal Yellow (`#FDB913`) on white achieves the 3:1 non-text contrast ratio required by WCAG 2.1 SC 1.4.11. `outline` rather than `box-shadow` because it respects the underlying element's shape and isn't clipped by `overflow: hidden`.

#### What NOT to ship

- **Lightboxes** (UIkit `uk-lightbox`, WidgetKit lightbox widgets used as primary navigation). Keyboard trap violates WCAG 2.1 SC 2.1.2. If the WidgetKit field forces a lightbox, populate its `Content Description` field with a full descriptive `aria-label` value to at least pass the Empty Link check.
- **Empty links / unlabeled icons** that exist purely for visual flair. WAVE flags both. Every `<a>` needs an accessible name from text content, `aria-label`, or a wrapped image with non-empty `alt`.
- **Heading hierarchy skips** (h1 → h3 with no h2). WAVE flags this; screen readers depend on it for navigation.

### Recovery patterns (when something doesn't render right)

#### Joomla template cascade conflicts

Documented in SKILL.md under CSS frameworks. The two recurring failure modes:

1. **Borders missing on `<a>` and `<button>`** with `tw-border-*` in the class list. Cause: template button resets zero out borders. Fix: scoped `!important` rule using `currentColor`.

2. **Link colors shift on hover/focus** despite `hover:tw-text-*` being applied. Cause: template `.content a:hover` rules outrank Tailwind's hover variant on specificity. Fix: scoped `!important` rule pinning the color.

Recipe template:

```html
<style>
#my-page-id a.tw-border-uab-green,
#my-page-id button.tw-border-uab-green {
  border: 1px solid currentColor !important;
}
#my-page-id a.tw-text-white:hover,
#my-page-id a.tw-text-white:focus {
  color: #fff !important;
}
</style>
```

Diagnose in DevTools first. If the `tw-` rule is being struck through, cascade is the cause; if it's winning but you still don't see the effect, look at `box-sizing`, `outline`, or a `display` issue instead.

#### Bootstrap table cell color overrides

`tw-bg-*` doesn't fill `<th>` or `<td>` cells inside a `.table`. Bootstrap's `--bs-table-bg` per-cell rule outranks Tailwind utilities. Workaround:

```html
<table class="table" style="--bs-table-bg: #1A5632;">
```

The variable cascades into every cell. For striped/hover variants, also set `--bs-table-accent-bg`. `tw-text-*` still works because Bootstrap doesn't set `color` at the cell level. For pages with multiple distinct table tints, define scoped table classes:

```html
<style>
#my-page-id .uab-table-green > :not(caption) > * > * { background-color: #1A5632; }
#my-page-id .uab-table-gray  > :not(caption) > * > * { background-color: #f5f5f5; }
</style>
```

#### WAVE "Empty Link" on WidgetKit lightboxes

The lightbox widget's **Content Description** field maps to `aria-label` on the generated anchor. Populate it with a full descriptive sentence (`"Watch video tutorial: How to log in to Office 365 remotely (opens in lightbox)"`). Set the image alt text on the lightbox item separately. Both fields are needed; one without the other still trips the WAVE check or causes double-announcement.

### Anti-patterns (things to never do)

- Don't use Tailwind's default classes without the `tw-` prefix. They don't render.
- Don't use `font-kulturista` as a utility class without defining it in a page-scoped `<style>` block. The CSS does not include it. `tw-font-serif` is the in-CSS path.
- Don't use `tw-transition-*` classes. They're absent from `uab-tailwind.css`. Hover and state changes happen instantly. If smooth transition matters for a specific effect (image scale on hover, shadow lift), write the transition rule in a scoped `<style>` block.
- Don't combine `layout-wide` (no sidebar) with sidebar modules on the same page. Joomla won't render correctly.
- Don't add `tw-px-*` to a `tw-max-w-7xl` container inside a Joomla article body. The article wrapper already provides horizontal padding; you'll double-pad.
- Don't propose editing `uab-tailwind.css`. Content authors cannot modify it. Every fix lives in the page-level HTML or scoped `<style>` block.
- Don't include the trailing arrow icon (`uab-icon-arrow` or a Font Awesome arrow) on every link. Reserve it for primary CTAs and card "Learn more" links. Putting arrows on every link in a list creates noise.
- Don't use `tw-text-gray-900`, `btn--green btn--md`, or `tw-opacity-50` on icons. These read as legacy but are not in `uab-tailwind.css`. Use `tw-text-black`, the composed button pattern, or tint utilities (`tw-text-loyal-yellow-50`).
- Don't use lightboxes as the primary content navigation pattern. Even with the WidgetKit description workaround, they're keyboard traps for screen reader users.

### Iteration patterns

These are tendencies in how UAB Joomla work gets refined after the first pass. Anticipating them saves iteration cycles.

#### Spacing tightening

Initial `tw-py-12` (48px) often gets reduced to `tw-py-10` (40px) or `tw-py-8` (32px) on dense or interactive pages. `tw-gap-8` reduces to `tw-gap-6` or `tw-gap-5`. `tw-mb-8` between headings and content reduces to `tw-mb-4` or `tw-mb-6`. Default to the larger values initially; expect to tighten on review.

#### Button consistency sweep

After any page is built with multiple secondary buttons (start over, contact, register, etc.), the user typically asks for them all to share styling. Use the same secondary button class string everywhere from the start:

```
tw-inline-flex tw-items-center tw-justify-center tw-rounded tw-border tw-border-uab-green tw-bg-white tw-px-4 tw-py-2 tw-text-uab-green tw-font-bold hover:tw-bg-smoke-gray-7 focus:tw-outline-none focus:tw-ring-2 focus:tw-ring-offset-2 focus:tw-ring-uab-green
```

Pair with the documented primary button (`tw-bg-uab-green ... hover:tw-bg-dragons-lair-green`).

#### Removing "destination" / "next step" preamble

When delivering routing or wizard pages, the first pass often includes a "Destination: ..." or "Next: ..." line on the result panel. These usually get removed in favor of relying on the action button label to communicate the destination. Default to action-button-only; add a destination line only if the destination is non-obvious.

#### Border / outline tightening

Cards built with `tw-border tw-border-smoke-gray-33 tw-shadow-sm` may lose the border on a second pass when the page already has enough visual structure. The shadow alone, or the left-border accent alone, is often plenty.

### When the Appendix conflicts with the main body

If a pattern in this Appendix references a class or behavior that contradicts the main body of SKILL.md (most likely on `font-kulturista`, on horizontal padding inside articles, or on `tw-border-t-*` directional borders), trust the main body for the canonical rule and treat the pattern as "what production pages actually do, including their workarounds." Production drift is normal — but newly built pages should default to the main body and only deviate when there's a specific reason.
