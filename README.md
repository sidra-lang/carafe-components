# carafe-components

Standalone pure-Sidra L6 component library extracted from [`sidra-lang/carafe`](https://github.com/sidra-lang/carafe).

Provides the theme token system, optical-stroke vector icons, pipeable modern UI kit, generic derived forms, flat Markdown renderer, and native GPU DisplayList charts — with zero host FFI and zero L3/CPS promotion (`effect-l3 = "deny"`).

## Modules

| Module | Purpose |
| --- | --- |
| `carafe_components.theme` | Unified `Theme`, Light/Dark & WCAG AAA High Contrast presets (`defaultThemeLightHighContrast` / `defaultThemeDarkHighContrast`), `reducedMotion` & `highContrast` theme fields/signals, `ThemeScale`, `T.*` `Token` lenses, `DomainToken`, `Env`-scoped overrides |
| `carafe_components.icon` | 1.5px optical-stroke vector icons (`OP_ICON`), reactive size/stroke/ink, 174 built-in 24×24 icons + `allBuiltinIcons()` catalog |
| `carafe_components.a11y` | Verified roving keyboard navigation kernel (`rovingStepRaw`, `rovingFindEnabled`, `rovingHandleKey`, `rovingController`), focus-visible ring helpers, and structured ARIA state helpers (`ariaRole`, `ariaExpanded`, `ariaSelected`, `ariaChecked`, `ariaInvalid`, `ariaBusy`) |
| `carafe_components.ui` | Pipeable modern UI controls (`button`, `iconButton`, `textField`, `searchField`, `listRow`, `segmentedTabs`, `section`, `disclosure`, `emptyState`, `badge`, `asyncView`, `checkbox`, `toggle`, `stepperInt`, `stepperFloat`, `segmented`, `splitPane`, `card`, `heading`, `mutedText`, `selectableText`, `divider`, `pressable`) |
| `carafe_components.controls` | High-frequency form controls: `radioGroup` (roving keyboard nav, horizontal/vertical, disabled items), `slider` / `sliderInt` & `rangeSlider` (verified quantization, clamping, and `low <= high` invariant) |
| `carafe_components.select` | Popover-backed `select`, searchable `combobox`, and multi-select Tag/Chip `multiCombobox` with real-time case-insensitive filtering and verified roving keyboard navigation |
| `carafe_components.datetime` | Verified Gregorian calendar kernels (`isLeapYear`, `daysInMonth`, `clampDateTriple`, `dateShiftMonth`, `timeAddMinutes`), `datePicker` (min/max bounds, today highlight, keyboard selection), and `timePicker` |
| `carafe_components.feedback` | Minimal flat feedback components quartet: `progress` (linear + ring, determinate & indeterminate), `spinner` (`sm`/`md`/`lg`), `skeleton` (block/line/circle/`skeletonLines`), and `alert` / `banner` (info/success/warning/danger, action, dismiss) — all automatically degrade to static presentation when `Theme.reducedMotion` is enabled |
| `carafe_components.form` | Zero-macro `std.generic` auto-derived `Choice` (`tabs`, `choicePicker`, `hmrChoice`), two-way `Form`, plus `formField` validation container, `passwordField` (visibility toggle), and `otpInput` (verified focus progression, paste, backspace) |
| `carafe_components.markdown` | Flat minimalist Markdown renderer backed by `sidra-lang/markdown.sdr`, `Env`-derived `MdStyle`, `MdHooks`, math & custom block/fence slots |
| `carafe_components.chart` | Pure GPU DisplayList charts (`sparkline`, `barChart`, `hbarChart`, `lineChart`, `areaChart`, `donutChart`, `scatterChart`) with hover crosshair & tooltip |
| `carafe_components.overlay` | Theme- & icon-aware overlay components and helpers: `dialog` / `alertDialog`, `dropdownMenu` / `contextMenu` (actions, dividers, labels, checkbox, radio, submenu, roving keyboard nav), `tooltip` (delayed hover, edge avoidance), `installCarafeThemeBridge`, `themeFloatingSurface`, `defaultToastSurface`, `themedToastHost`, `MenuItem` builders |
| `carafe_components.data_table` | Virtualized `dataTable` backed by `carafe.list.virtualList` with fixed header, column alignment, sortable headers (verified `tableNextSortState` rotation & `tableSortIndexValid`/`tableClampColIdx`/`tableClampColWidth` kernels), single/multi row selection, loading & empty states |
| `carafe_components.tree_view` | Collapsible hierarchical `treeView` with arbitrary nesting, `RovingController` keyboard nav (`ArrowUp`/`Down`/`Right`/`Left`/`Home`/`End`/`Enter`), `ariaExpanded`/`ariaSelected`, and verified `treeClampDepth`/`treeIndentPxInt`/`treeSafeIndex`/`treeParentTargetIdx` kernels |
| `carafe_components.command_palette` | `Cmd+K` global `commandPalette` built on `carafe.overlay.modal` + `RovingController` with live case-insensitive filtering, section grouping, shortcut badges, keyboard execution, and smooth enter/exit motion |
| `carafe_components.structure` | High-frequency flat structural components: `accordion` (`AccordionSingle`/`AccordionMultiple` with `crossfadeReveal` & `ariaExpanded`), `avatar` / `avatarGroup` (verified `avatarOverflowCount`/`avatarVisibleCount`), `tag` / `chip` (tones, closable `×`, selectable), `breadcrumb` (separator & verified long-trail collapse), and `pagination` (verified `pageClamp`/`pageWindowStart`/`pageWindowEnd`/`pageTotalFromItems`) |

## Usage

Add `carafe_components` to `sidra.toml`:

```toml
[deps]
carafe_components = { git = "github.com/sidra-lang/carafe-components", rev = "<SHA>" }
```

Import from the umbrella module or individual submodules:

```sidra
use carafe_components.{T, button, primary, sm, iconPlus, markdownView}
use carafe_components.theme.{defaultThemeLight, provideThemeEnv}
use carafe_components.chart.{barChart, ChartSeries, ToneGreen}
```

## Interactive Gallery

A standalone pure-Sidra WasmGC Component Gallery lives in [`gallery/`](./gallery) showcasing every Wave 1–4 component, Light / Dark / High Contrast / Compact / Touch / Reduced Motion toggles, `Cmd+K` command palette, and a searchable 174-icon browser with one-click copy.

- Live GitHub Pages site: `https://sidra-lang.github.io/carafe-components/` (deployed automatically via [`.github/workflows/pages.yml`](./.github/workflows/pages.yml)).
- Local build:

```sh
cd gallery
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/gallery.wasm
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify --timeout 15000
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/carafe_components.wasm
```
