---
name: ushell-design-guidelines
description: Visual design rules and the theming/customizing contract of U-Shell (CommonComponents 2.x) - the four look presets (business, dense, minimal, soft), the configurable primary color, density and dark mode, the semantic Tailwind tokens a module or component must use (bg-surface, text-fg-muted, border-border, bg-primary, h-control, rounded-control, shadow-overlay, ushell-input, ...), how a product sets its corporate identity (portfolio ciDescriptionUrl), how users change it in the shell settings, and the split of theme.css (token names, for every bundle) and looks.css (values, only the page). Load whenever writing or restyling UI of a module or of CommonComponents, when a product needs its own colors/branding, or when deciding which CSS classes a widget may use. Usually together with ushell-module-development or ushell-common-components.
---

# U-Shell design guidelines and theming

Status: CommonComponents 2.0.0 (`modernization`, step 6.1, 2026-12-20).

## 1. Principles

- U-Shell targets **administrative software** (HR, payroll, tax, banking, insurance): dense data,
  long sessions, keyboard users. Calm surfaces, clear hierarchy, readable tables, visible focus.
- **One source of design values.** Components and modules never hard-code colors, radii, shadows or
  control sizes. They use the semantic tokens below; the look, the primary color, the density and
  dark mode then apply everywhere - also to modules written by others.
- **Configurable, not forked.** A product chooses a look and its primary color; users may change
  them unless the product forbids it. Nobody copies or patches CSS of CommonComponents.

## 2. What can be customized

**Structure and look are independent.** The structure is a page template of the CI description, the look only changes token values.

| `template` | Structure | For |
|---|---|---|
| `classic` | whole menu on the left | most applications |
| `menu-bar` | menus at the top, page in full width | few entries, wide tables |
| `areas` | first level of `menuFolder` as tabs at the top, on the left only the menu of the area | many modules |
| `icon-bar` | areas as icons on a narrow bar, their menu opens over the page | small screens, experienced users |
| `two-columns` | areas as icons with name, their menu next to them | many areas with many entries |
| `focus` | only the top bar, the menu as drawer, search finds every page | one task at a time |

Looks (`look` of the CI description): `business` (default), `dense`, `minimal`, `soft`, `modern` (dark navigation and top bar, large radii), `elegant` (warm, much space, serif headings), `vivid` (top bar in the primary color). `modern` and `vivid` color navigation and top bar only with a page template; the former layouts get their other values. `allowTemplateChange: true` lets users choose the page template in the settings (default: the product decides).

`templateOptions`: `breadcrumb`, `pageNavigation` (pages of the same folder above the content; not next to a menu that shows them already), `menuSearch` (default true), `footer` (Markdown), `areaIcons` (lucide icon per area label, e.g. `{ "Sales": "users" }`; folders of a portfolio have no icon, without one `icon-bar` and `two-columns` show initials). Below 768 px the menu is a drawer. Without `template` the shell keeps its former layout and users choose vertical or horizontal. Modules do not need to know the template: they fill the space they get and never build an own page frame. Applications without shell use `AppFrame` of CommonComponents.

UniversalBFF (1.1.1) does not pass `ciDescriptionUrl` of the portfolio file on; `PortfolioCiDescription.cs` of the demo host shows the workaround.

| Setting | Values | Mechanism |
|---|---|---|
| Look | `business` (default, Fluent-like), `dense` (Carbon-like: compact, square, underlined fields), `minimal` (Linear-like: hairlines), `soft` (shadcn-like: rounded, soft shadows) | attribute `data-ushell-look` |
| Primary color | any CSS color, default `#0f6cbd` (blue); hover, pressed, subtle background, link text and the dark-mode variants are derived with `color-mix()` | variable `--ushell-primary` |
| Density | `normal`, `compact` (smaller controls, gaps, paddings) | attribute `data-ushell-density` |
| Color mode | light, dark | class `dark` |

A look differs ONLY in token values (colors, radius, shadows, border style, control height, font).
It never changes the structure or behavior of a component.

All four can be set on `<html>` (whole page) or on any container (nested scope, e.g. a preview);
nested scopes inherit what they do not set themselves.

### Three ways to set them

1. **Product (corporate identity):** the portfolio references a JSON file via `ciDescriptionUrl`
   (relative to the portfolio json). The shell loads it at start; missing or broken files only log
   a warning.
   ```json
   {
     "template": "areas",
     "templateOptions": { "breadcrumb": true, "footer": "© Example" },
     "look": "dense",
     "primaryColor": "#107c41",
     "density": "compact",
     "colorMode": "light",
     "allowUserCustomizing": true,
     "logoUrlLight": "logo-light.svg",
     "logoUrlDark": "logo-dark.svg"
   }
   ```
   `colorMode` is the default until the user picks one. `allowUserCustomizing: false` hides look,
   color and density in the shell settings (light/dark stays a user choice). Logos are relative to
   the CI file and win over `logoUrlLight/Dark` of the portfolio.
2. **User:** cog wheel in the top bar -> Look, Primary color (8 proposals + free color), Density,
   "Reset to product defaults". Stored in `localStorage['ShellSettings']`.
3. **Code / CSS:** `applyUShellTheme({ look, primaryColor, density, colorMode }, element?)` of
   `ushell-common-components`; or plain CSS, e.g. `:root { --ushell-primary: #6b3fc7; }`.

Resolution order: defaults < CI description < user (unless forbidden): `resolveUShellTheme(ci, user)`.

## 3. Tokens to use

Colors (follow look, primary color and dark mode by themselves - **no `dark:` pairs needed**):

| Group | Tokens (`bg-*`, `text-*`, `border-*`, ...) |
|---|---|
| Surfaces | `canvas` (page), `surface` (panels, cards, tables), `surface-raised` (menus, dialogs), `surface-sunken` (table heads, toolbars), `nav` (side navigation), `topbar`, `hover`, `selected` |
| Lines & text | `border`, `border-strong`, `input`, `input-border`, `fg`, `fg-muted`, `fg-subtle` |
| Primary | `primary`, `primary-hover`, `primary-active`, `primary-fg` (text on primary), `primary-subtle` (tinted background, selected rows), `primary-subtle-hover`, `primary-text` (links, primary-colored text), `focus` |
| Status | `success`, `warning`, `danger`, `info` and their `*-subtle` backgrounds (badges: `bg-success-subtle text-success`) |
| Chart series | `chart-1` ... `chart-8`: only for data series, used in this order, never repeated (a 9th series is grey, small pie slices become "Other"); in SVG `var(--us-chart-1)` |
| Overlay | `overlay` (modal backdrop) |

Sizes and shapes: `h-control` (control height), `px-control-x`, `text-control`, `rounded-control`,
`rounded-panel`, `shadow-panel`, `shadow-overlay`, `p-panel`, `gap-gap`.

Helpers: `ushell-input` (frame of input-like controls: outlined or underlined depending on the
look), `ushell-focus` (visible keyboard focus, e.g. `focus-visible:ushell-focus`).

Example (button, field, badge):
```tsx
<button className='h-control rounded-control bg-primary px-control-x text-control text-primary-fg
  hover:bg-primary-hover focus-visible:ushell-focus'>Save</button>
<input className='ushell-input h-control px-control-x text-control outline-none focus:ushell-focus' />
<span className='rounded-control bg-danger-subtle px-1.5 text-xs text-danger'>Blocked</span>
```

### Do / don't

- Do: build forms and toolbars from the controls (`FormField` + `TextInput`/`Select`/..., `Button`,
  `IconButton` with a `label`); one `primary` button per view; `danger` only for destructive actions.
- Do: choose the feedback by urgency - `showToast` for results of an action (offer Undo instead of asking),
  `Alert` for a problem of a page/form that stays, `Dialog`/`confirmDialog` only when the user must decide;
  confirm buttons are verbs ("Delete"), never "Yes"/"No".
- Do: choose the chart by the question - one number `StatTile`, categories `BarChart`, time `LineChart`, few parts
  of a whole `PieChart`, exact values `DataTable`; one unit per chart, title and description name measure, unit, period.
- Don't: two value axes in one chart, status colors for ordinary series, chart text in the series color. New chart
  colors must be validated (color blind distance of neighbours, contrast) on the light and dark surfaces of all looks.
- Do: semantic tokens; `text-fg-muted` for secondary text; status colors only for status.
- Don't: Tailwind palette colors for UI chrome (`bg-gray-100`, `text-blue-600`), hex values,
  `dark:` pairs for things the tokens already cover, own shadows/radii.
- Legacy tokens (`bg-content dark:bg-contentDark`, `prim1..11`, `bg1..14`, `menu*`, `navigation*`,
  `table*`, ...) still work and follow the look, but are deprecated for new code.

## 4. Files and who imports what

| File (`ushell-common-components/dist/`) | Content | Imported by |
|---|---|---|
| `theme.css` | token NAMES for Tailwind 4 (`@theme inline`, pointing to CSS variables), dark variant, `ushell-input`/`ushell-focus` | every Tailwind build: shell AND module bundles |
| `looks.css` | the VALUES: the four looks, density, status colors, resolution of light/dark | only the page (the shell, a stand-alone host, the playground) |
| `base.css` | base rules (page background/text/font, default border color, scrollbars) | only the page |
| `ushell-common-components.css` | precompiled all-in-one for hosts without Tailwind | hosts without Tailwind |

Module bundles therefore contain no theme values and always follow the shell they run in, also
if they were built against another CommonComponents version.

Module CSS:
```css
@import 'tailwindcss/theme' layer(theme);
@import 'tailwindcss/utilities' layer(utilities);
@import 'ushell-common-components/dist/theme.css';
@source './';
```

## 5. Reference

- Live comparison of all looks (with primary color, density and dark preview) and the token list:
  module `showcase` of UShell.DemoApp, page "Theme".
- Implementation: `src/styles/theme.css`, `src/styles/looks.css`, `src/theming/UShellTheme.ts` of
  UShell.CommonComponents.JS.
