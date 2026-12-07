# Changelog

## 0.32.1

### Patch Changes

- [#89](https://github.com/itc-labs/react-ui/pull/89) [`50fe6aa`](https://github.com/itc-labs/react-ui/commit/50fe6aa2c5161799d6a3646a382e9b9a33577915) Thanks [@vungbt](https://github.com/vungbt)! - Switch: the unchecked track uses the `line` token instead of `sidebar`, so it stays visible when a theme sets the sidebar to the same color as the surface (the white thumb disappeared on white sidebars).

## 0.32.0

### Minor Changes

- [#87](https://github.com/itc-labs/react-ui/pull/87) [`bd0e517`](https://github.com/itc-labs/react-ui/commit/bd0e5171a92baf6fd974662c422d96f92552bd5b) Thanks [@vungbt](https://github.com/vungbt)! - Add token-based sm/md/lg UploadField gallery sizes with container-based columns, accessible compact add tiles, and scaled overlays and reorder handles. Default to md and preserve custom grid classes.

## 0.31.0

### Minor Changes

- [#85](https://github.com/itc-labs/react-ui/pull/85) [`86557db`](https://github.com/itc-labs/react-ui/commit/86557db4b170669b5f242a001835590dd562ecba) Thanks [@vungbt](https://github.com/vungbt)! - Add discriminated multiple selection to OptionGroup chips and swatches with array form binding, accessible toggle buttons, selection limits, selected labels, and required native form validation.

- [#84](https://github.com/itc-labs/react-ui/pull/84) [`0332ce0`](https://github.com/itc-labs/react-ui/commit/0332ce0257ff4dc1c404e19ff6c6e0c50eebc5b0) Thanks [@vungbt](https://github.com/vungbt)! - AvatarUpload and AvatarField now select the original file without cropping by default. The boolean crop prop is replaced by an opt-in AvatarCropPlugin. To migrate, pass `crop={createAvatarCrop()}` and install `react-easy-crop` (`pnpm add react-easy-crop@^6`), importing createAvatarCrop from `@itclabs/react-ui/avatar-upload/crop`. Remove `crop={false}` to retain uncropped uploads. The core avatar-upload entry no longer imports the optional crop runtime.

## 0.30.0

### Minor Changes

- [#82](https://github.com/itc-labs/react-ui/pull/82) [`05449e7`](https://github.com/itc-labs/react-ui/commit/05449e7827ed598ae7540482e2e3cee6f92f150f) Thanks [@vungbt](https://github.com/vungbt)! - Add optional pointer and keyboard reordering to UploadField galleries and dropzone file lists, via reorder={createUploadReorder()} from @itclabs/react-ui/dnd. Core UploadField has no DnD runtime imports. Gallery onItemsReorder emits the full controlled ID order; dropzone reordering uses onValueChange.

## 0.29.0

### Minor Changes

- [#80](https://github.com/itc-labs/react-ui/pull/80) [`59c62c0`](https://github.com/itc-labs/react-ui/commit/59c62c063abf9ab70720cb99999e63852ca8a0d5) Thanks [@vungbt](https://github.com/vungbt)! - Add per-item actions and a selected accent ring to UploadField gallery tiles, with accessible action labels and a controlled thumbnail example.

## 0.28.0

### Minor Changes

- [#78](https://github.com/itc-labs/react-ui/pull/78) [`d3f1f56`](https://github.com/itc-labs/react-ui/commit/d3f1f565eabf425aec2420313c8adb8d87d71676) Thanks [@vungbt](https://github.com/vungbt)! - Add AlertDialog confirmIcon/cancelIcon props, ReactNode action labels, icon class slots, and an optional danger tone with confirmVariant precedence. Preserve Radix cancel focus/dismissal and caller-controlled async confirmation behavior.

## 0.27.2

### Patch Changes

- [#76](https://github.com/itc-labs/react-ui/pull/76) [`610b74d`](https://github.com/itc-labs/react-ui/commit/610b74d530e8e4a36cf2a56dec151f3d9f7091eb) Thanks [@vungbt](https://github.com/vungbt)! - Mark the gallery add tile in danger (border and text) when UploadField has a field or file rejection error.

## 0.27.1

### Patch Changes

- [#74](https://github.com/itc-labs/react-ui/pull/74) [`e5f5a0d`](https://github.com/itc-labs/react-ui/commit/e5f5a0d13b68e8e306ed2064eca1b4f71ad0bc80) Thanks [@vungbt](https://github.com/vungbt)! - Use kit Progress for dropzone uploads with percentage text, indeterminate loading, and smooth width transitions. Rotate the StatusTag chevron while its menu is open, respecting reduced motion.

## 0.27.0

### Minor Changes

- [#72](https://github.com/itc-labs/react-ui/pull/72) [`119af3d`](https://github.com/itc-labs/react-ui/commit/119af3d830f143f2e1b4154fc3fc6f36da094c3d) Thanks [@vungbt](https://github.com/vungbt)! - Add semantic DropdownMenu item and submenu tones, plus a per-option StatusTag `actionTone` that colours the menu item for moving to that status (menu items stay plain without it).

## 0.26.0

### Minor Changes

- [#70](https://github.com/itc-labs/react-ui/pull/70) [`3bc3197`](https://github.com/itc-labs/react-ui/commit/3bc3197751cf26a8dbad9ec30951fa763f30ce71) Thanks [@vungbt](https://github.com/vungbt)! - Add StatusTag, a controlled status chip with allowed transitions, confirmation dialogs, async saving, localized defaults and a dedicated status-tag entry point.

### Patch Changes

- [#69](https://github.com/itc-labs/react-ui/pull/69) [`2beee97`](https://github.com/itc-labs/react-ui/commit/2beee97403a49a65be96bdaef60a758177cb8950) Thanks [@vungbt](https://github.com/vungbt)! - Redesign gallery upload and error tiles with accessible circular progress, contrasting media scrims, localized captions, and retry error tooltips. Add tileOverlay, tileProgress, and tileCaption slots while preserving existing slots.

## 0.25.0

### Minor Changes

- [#66](https://github.com/itc-labs/react-ui/pull/66) [`c27d493`](https://github.com/itc-labs/react-ui/commit/c27d493c4572404fac9e9cdae427356772adc288) Thanks [@vungbt](https://github.com/vungbt)! - Add UploadField gallery tiles with controlled remote items, upload progress, retry actions and lazy image previews. Add PageHeader back navigation with button and host-adapted link support.

- [#68](https://github.com/itc-labs/react-ui/pull/68) [`4517b2a`](https://github.com/itc-labs/react-ui/commit/4517b2a66e5a96cfa8f2f750a2f57429574979a7) Thanks [@vungbt](https://github.com/vungbt)! - Add setErrors and clearErrors for API field feedback with automatic clearing and scoped focus, useLinkedField for derived values with manual override and relinking, and the server-safe slugify helper at the root and format entry. Include form recipes and a linked slug/API error story.

- [#65](https://github.com/itc-labs/react-ui/pull/65) [`7068fc2`](https://github.com/itc-labs/react-ui/commit/7068fc24475cb9ed7e0975a30dc623c532fa8735) Thanks [@vungbt](https://github.com/vungbt)! - Load any catalog icon name on demand without registration. Share glyph requests and cached results, preserve synchronous registered icons, and reserve space with an accessible loading placeholder. Registration remains available to preload glyphs and avoid the placeholder flash.

## 0.24.1

### Patch Changes

- [#63](https://github.com/itc-labs/react-ui/pull/63) [`2657098`](https://github.com/itc-labs/react-ui/commit/2657098ea06b897d5077c0c264119caa3aa33e1c) Thanks [@vungbt](https://github.com/vungbt)! - Navbar's `secondary` row is transparent again, so it keeps the bar's surface instead of a grey tint.

## 0.24.0

### Minor Changes

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - `Button` and `IconButton` accept `href`, `target` and `rel`. With `href` they render through the `link` adapter, so navigation keeps native link behavior. A disabled or loading action stays a disabled button.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Navbar standardisation, matching Sidebar:

  - `appearance` presets (`default`, `floating`, `dark`, `brand`, `transparent`) set tone, item style and density; `tone`, `itemVariant` (`underline`, `pill`, `solid`, `ghost`) and `density` override them. `activeIndicator` still works as an alias of `itemVariant`.
  - `align` (`start`, `center`, `split`) and a `topbar` row above the bar.
  - Multi-level menus: dropdowns nest to any depth and open to the side; mega menus take a featured column, `columns`, a footer row and "Show all" links per section, or `layout="categories"` with categories on the left.
  - The mobile drawer goes one level deeper at a time with a back button and opens on the current page's branch.
  - `Button` and `IconButton` expose `data-variant`.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - The default theme now uses a common neutral palette: slate greys, a white surface and a blue primary (`brand-700` `#2563eb`), with Tailwind-standard status and chart colours. Projects keep their own branding through tokens; `forestTheme` from `@itclabs/react-ui/theme/presets` reproduces the previous green default, including its neutrals and charts.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Sidebar standardisation:

  - `appearance` presets (`default`, `soft`, `dark`, `brand`) set tone, item style and density in one prop; `tone`, `itemVariant` and the new `density` (`compact`, `default`, `comfortable`) still override them.
  - New `tone="soft"` and `itemVariant="pill"` (rounded current-page fill with an edge bar; ancestors stay plain).
  - Tone colours are CSS variables scoped by `data-sidebar-tone`, with theme tokens `--color-sidebar-soft` and `--color-sidebar-soft-active`; the aside no longer carries inline colour styles.
  - `footerItems` (pinned entries in a secondary nav, sharing active resolution), `account` (UserMenu that adapts to the rail) and `SidebarMobileTrigger` with `mobileTrigger={false}` to open the drawer from the page header.
  - Items accept `description` (tooltip beside the row and in the rail) and `trailing`.
  - Fixes: a provider-backed Sidebar with `onCollapsedChange` now toggles; rail flyouts no longer open on collapse because of `defaultOpen`.
  - Accessibility: labelled groups (`role="group"` with `aria-labelledby`), including collapsible groups.
  - WorkspaceShell/DashboardShell: `variant="soft"` (DashboardShell uses `appearance="soft"`); floating shells keep the header on the page surface.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - `UIProvider` accepts a `router` adapter next to `link` and `image`. It returns the host's current `pathname`, and Sidebar, Navbar and TopLoaderProvider follow it when `currentPath` is omitted.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - WorkspaceShell gains optional `topbar` (full-width bar above sidebar and page; the sticky sidebar starts below it) and `aside` (secondary column from xl, `--container-aside` token) slots, plus `WorkspaceAside`. A direct Sidebar now follows the shell variant (`floating` panel, `soft` appearance) unless its props differ. The shell no longer centres itself at `--container-workspace`, so the sidebar stays at the viewport edge on wide screens. DashboardShell: `account` is optional with `accountPlacement` (`header` or `sidebar`), it provides a SidebarProvider when needed and opens the mobile drawer from a header menu button instead of a separate row. Sidebar button items now align their labels to the start.

### Patch Changes

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Chart category axes thin long label lists evenly instead of crowding the first labels.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Sidebar `tone="dark"` now uses `--color-sidebar-dark`/`--color-sidebar-dark-ink` instead of ink/surface, so it stays dark in dark themes. Chart contains its screen-reader data table in a clipped box (a table ignores `sr-only` width), so charts no longer widen narrow pages.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - `DropdownMenu` items and `EmptyState` now accept an imported glyph for `icon`, like IconButton and Tag, so hosts can use them without registering the full icon catalog.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - `InputOTP` keeps `defaultValue` itself instead of forwarding it to the native input next to `value`, which removes React's controlled/uncontrolled warning.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Full-width Navbar mega panels re-render only their frame when their position is measured, instead of every link inside them.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Navbar's mobile menu button follows its own classes, so a host can keep it visible past lg when it hides the menu at that width. Selected ghost items stand out from a grouped menu, and centred menus no longer overlap the brand or actions.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - Coalesce chart container resize bursts into a final layout update instead of redrawing on every sidebar animation frame. Keep the SVG fitted to the live container, apply reduced-motion resizes immediately, and cancel pending resize work on unmount.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - WorkspaceShell drops its topbar padding, border and background when the topbar holds a Navbar, so a default Navbar sits flush without a double border.

- [#61](https://github.com/itc-labs/react-ui/pull/61) [`6c257d2`](https://github.com/itc-labs/react-ui/commit/6c257d26f19b06be6fd692c1b0d5600f606fc17e) Thanks [@vungbt](https://github.com/vungbt)! - `VirtualList` skips re-rendering when a resize reports unchanged dimensions and no longer scans every item when nothing is focused. Sidebar no longer commits twice on route changes.

## 0.23.0

### Minor Changes

- [#59](https://github.com/itc-labs/react-ui/pull/59) [`f98c2e6`](https://github.com/itc-labs/react-ui/commit/f98c2e64d991f67d4eb17b41dcb12491d34e2cb3) Thanks [@vungbt](https://github.com/vungbt)! - Add `variant="stack"` to `ImagePreview`: tiles overlap the previous one by about a third with a surface ring, and lift on hover or focus.

## 0.22.0

### Minor Changes

- [#57](https://github.com/itc-labs/react-ui/pull/57) [`cbc148a`](https://github.com/itc-labs/react-ui/commit/cbc148adde20d4f8ef8b620ab570d182ab2392c4) Thanks [@vungbt](https://github.com/vungbt)! - Add `ImagePreview` (`@itclabs/react-ui/media-gallery`): compact thumbnails for one or many images with sizes, rounded or circle shape and a `+N` overflow tile; clicking opens the fullscreen `Lightbox` at that image.

## 0.21.0

### Minor Changes

- [#55](https://github.com/itc-labs/react-ui/pull/55) [`7a204ff`](https://github.com/itc-labs/react-ui/commit/7a204ff26fc26ca6e1b504855e64c1bdfcc891bd) Thanks [@vungbt](https://github.com/vungbt)! - Add `DescriptionList` for read-only label/value pairs with native `dl` semantics, responsive columns, stacked or inline layout, and a localized empty value.

## 0.20.0

### Minor Changes

- [#53](https://github.com/itc-labs/react-ui/pull/53) [`35ce9d9`](https://github.com/itc-labs/react-ui/commit/35ce9d930271322c0b56fa65cd2d61a44d7e8a20) Thanks [@vungbt](https://github.com/vungbt)! - DataTable: `preservePageHeight` now measures only settled pages. While `loading` is true, or while a server host still shows more rows than one page (for example the previous 50 rows after switching to 10 per page), no height is recorded, so a smaller page size shrinks the table instead of keeping the taller height until reload.

  Sidebar: add `collapseToggle?: 'sidebar' | 'none'` (default `'sidebar'`) to omit the desktop collapse toggle from the sidebar header. WorkspaceShell and WorkspaceHeader accept `sidebarToggle` (`true` or a custom node) to render a `SidebarTrigger` before the breadcrumb, wired to the SidebarProvider's sidebar (`aria-controls`, `aria-expanded`, localized label) and hidden below `lg`, where the drawer button remains. `SidebarTrigger` gains an optional `tooltip`.

## 0.19.0

### Minor Changes

- [#51](https://github.com/itc-labs/react-ui/pull/51) [`7adbe68`](https://github.com/itc-labs/react-ui/commit/7adbe68d2523b2e02a63abf981a63a68d127be17) Thanks [@vungbt](https://github.com/vungbt)! - Add form layout building blocks: `FormLayout` (readable max width), `FormSection` (titled `section` or `fieldset`, plain or card), `FormGrid` / `FormGridItem` (container-responsive field grid of up to four columns with clamped spans) and `FormActions` (end-aligned action bar with a `start` slot, phone stacking and an optional sticky footer). They are exported next to `Form`.

## 0.18.0

### Minor Changes

- [#49](https://github.com/itc-labs/react-ui/pull/49) [`0904f7c`](https://github.com/itc-labs/react-ui/commit/0904f7c5dda443182130f89b391883ca0b506ab8) Thanks [@vungbt](https://github.com/vungbt)! - Sidebar: `groupLabel="caps"` renders small uppercase group labels so they read as headings rather than menu items, and `groupDividers` draws a hairline between top-level groups. The active `indicator` item now tints its icon with the sidebar accent, like the `raised` item. Group labels carry `data-sidebar-group-label`.

## 0.17.0

### Minor Changes

- [#47](https://github.com/itc-labs/react-ui/pull/47) [`3368533`](https://github.com/itc-labs/react-ui/commit/33685336eb7c0fb7b02abb824404ad3237e28c4c) Thanks [@vungbt](https://github.com/vungbt)! - Add the `--color-table-header` token (`bg-table-header`) for the DataTable header row. It defaults to the canvas colour, so tables look the same; apps whose pages sit on the canvas can give the header its own colour instead of blending into the page.

## 0.16.0

### Minor Changes

- [#45](https://github.com/itc-labs/react-ui/pull/45) [`902222a`](https://github.com/itc-labs/react-ui/commit/902222aced99f22a96bd76e59e4d523370a28c3e) Thanks [@vungbt](https://github.com/vungbt)! - Add `KpiCard`, `MetricTrend` and `KpiGrid` for dashboard key figures. KpiCard shows a label, formatted value and unit with a semantic tone bar, optional icon, badge, trend, supporting line and accessible progress; `href` or `onClick` turns the whole card into a link or button, and `loading` shows skeletons. MetricTrend separates direction from intent so a decrease can read as good, with localized screen-reader text. KpiGrid lays cards out in a container-responsive grid.

  Chart's numeric Y axis now sizes itself to its formatted tick labels instead of a fixed 64px, so long values such as `40.000.000 ₫` are no longer clipped. The new Cartesian `axisValueFormatter` prop formats axis ticks only (for example compact `40 Tr`), while tooltips, the legend and the data table keep `valueFormatter`.

## 0.15.0

### Minor Changes

- [#43](https://github.com/itc-labs/react-ui/pull/43) [`6182c7b`](https://github.com/itc-labs/react-ui/commit/6182c7b2e9720f2109cac36dbfba36fedf9950b8) Thanks [@vungbt](https://github.com/vungbt)! - `WorkspaceMain` now fills the workspace column instead of capping content at `max-w-6xl` and centring it, so app pages no longer leave wide empty margins; constrain readable pages (forms, articles) at the page level. Sidebar item hover now tints with the ink colour (`--sidebar-hover`), so it stays visible when the sidebar colour equals the surface.

## 0.14.0

### Minor Changes

- [#41](https://github.com/itc-labs/react-ui/pull/41) [`503124b`](https://github.com/itc-labs/react-ui/commit/503124b9302eba71039cad6a8b8afec67ea662d7) Thanks [@vungbt](https://github.com/vungbt)! - Add `MonthPicker` for month-only `YYYY-MM` values such as billing periods. It shares the DatePicker field and popover, shows a localized 3×4 month grid with year navigation, `min`/`max` bounds, current-month and clear actions, and grid keyboard navigation. Use it with `FormField` or the new `field.MonthField` bound field.

- [#38](https://github.com/itc-labs/react-ui/pull/38) [`af91bfb`](https://github.com/itc-labs/react-ui/commit/af91bfb07d44ffdf29295f4759580044c5843cf4) Thanks [@vungbt](https://github.com/vungbt)! - Use system fonts by default in both UI stylesheets. Import `@itclabs/react-ui/theme/fonts.css` after the UI stylesheet to keep Be Vietnam Pro. Both optional font stylesheets ship with self-hosted assets.

### Patch Changes

- [#42](https://github.com/itc-labs/react-ui/pull/42) [`9137ecc`](https://github.com/itc-labs/react-ui/commit/9137ecc5a8024c54d61e5090139c0a5019dc2de0) Thanks [@vungbt](https://github.com/vungbt)! - Ship the DatePicker/DateRangePicker calendar styles in `theme/styles.css` and `ui.css`. They were only imported from JavaScript, which the library build drops, so the calendar popup rendered unstyled in apps.

- [#40](https://github.com/itc-labs/react-ui/pull/40) [`e900f02`](https://github.com/itc-labs/react-ui/commit/e900f02891a23c367e821f4b6ba5269604cd303f) Thanks [@vungbt](https://github.com/vungbt)! - Sidebar: a flat item list keeps the tight in-group spacing. The nav no longer puts `gap-5` between every top-level entry; only group boundaries get the 20px space, so grouped menus look the same as before. Group roots now carry `data-sidebar-group`.

## 0.13.0

### Minor Changes

- Export DashboardShell for application templates with responsive sidebar navigation, a sticky header, and an avatar account menu. Includes inset, classic, and floating layout examples for sales, fulfillment, and service health.

- Add the Sidebar `itemVariant="indicator"` style with a thin accent line and a tinted background for the active navigation item in both expanded and collapsed layouts.

## 0.12.0

### Minor Changes

- [#35](https://github.com/itc-labs/react-ui/pull/35) [`5cd75b5`](https://github.com/itc-labs/react-ui/commit/5cd75b5fe8efed23ab30ed2933279cef715ab839) Thanks [@vungbt](https://github.com/vungbt)! - Accept any synchronous Standard Schema rule (Valibot, Zod, ArkType) in `Form schema`, and make `valibot` an optional peer that the kit no longer imports. Add `createStandardSchemaFieldValidators` and the `StandardSchemaV1` types; `createValibotFieldValidators` remains as a deprecated alias. Field errors are now Standard Schema issues (`message`, `path`) rather than Valibot-specific issue objects. Asynchronous schemas throw with guidance to use an `onChangeAsync` validator.

## 0.11.0

### Minor Changes

- [#34](https://github.com/itc-labs/react-ui/pull/34) [`2069803`](https://github.com/itc-labs/react-ui/commit/2069803a9cab82d4207806d074f267cb715b543e) Thanks [@vungbt](https://github.com/vungbt)! - Add LanguageSwitcher with flag slots, compact two-language segmented selection and opt-in toggling and a keyboard-accessible multilingual menu. Add controlled ThemeToggle icon, button and sun/moon switch appearances. Add semantic tones for Icon, Button and IconButton, plus soft and outline button variants. Dropdown actions use pointer cursors and retain disabled feedback.

  Expose useDataTable, DataTableRoot and DataTablePagination for shared controllers and host-positioned pagination. Add top, bottom, both and external pagination placement, compact top navigation, measured page-height preservation and consistent vertical cell alignment. Existing DataTable use remains supported.

  Draw raised Sidebar active-item borders inside their rounded bounds so overflow-clipped navigation regions and groups do not cut their contours.

  Add dashed Button/IconButton variants and dashed DropdownMenu entries/submenu triggers, with semantic tone support. Expand consumer utility-class and editor IntelliSense documentation.

  Add stateless formatDate, formatCurrency and formatNumber helpers on the server-safe format subpath, with explicit locale/currency/time-zone options and documented missing-value handling.

  Add optional Forest, Ocean, Violet, Slate and Ember orange light/dark token presets on the isolated theme/presets entry, with contrast coverage, an interactive guide and reproducible bundle measurements.

  Bind UI formatters to UIProvider locale with typed useFormatters defaults and per-call overrides. Add DateFormat presets and custom date-fns pattern support (default dd/MM/yyyy), retaining the Intl options overload and server-safe pure helpers.

  Add typed custom Carousel arrow/dot renderers and keep large-avatar upload text inside its overlay without a duplicate native tooltip.

  Clarify Timeline progress with visible localized state/outcome labels, completed checkmarks, an active marker and item-level pending spinners. Support explicit item phases, custom status copy and optional visually hidden labels. Preserve Stepper behavior.

- [#32](https://github.com/itc-labs/react-ui/pull/32) [`8ec05cc`](https://github.com/itc-labs/react-ui/commit/8ec05ccc0dffe6a0d0385c6bdfe1afabe6f5b2fb) Thanks [@vungbt](https://github.com/vungbt)! - Keep DataTable row border colors stable while sorting. Rows moving out of the last position no longer animate their separator from the text color to the line color.

  Match small Select control and menu typography to other small controls.

  Add Input clearable/onClear support for controlled values, using the same clear-indicator styling as Select.

## 0.10.0

### Minor Changes

- [#30](https://github.com/itc-labs/react-ui/pull/30) [`f574627`](https://github.com/itc-labs/react-ui/commit/f574627a7f3a80c34aa41d4203d732f6218807f2) Thanks [@vungbt](https://github.com/vungbt)! - Add Sidebar floating variants, icon/offcanvas/none collapse modes, tones, item styles and shared SidebarProvider/SidebarTrigger controls, plus matching WorkspaceShell floating layouts. Add workspace switching, search launchers, collapsible groups, item actions, hover expansion and two-tier sections.

  Add the isolated `@itclabs/react-ui/dnd` entry with wrapper components Sortable, SortableItem, SortableHandle, SortableGroup and SortableOverlay (asChild supported) plus DragHandle, DndProvider and useSortableItem, plus opt-in createTransferDnd and createRowReorder plugins for Transfer and DataTable. Show a placeholder, live board preview or drop line where an item will land; board columns follow the pointer. VirtualList adds loadingIndicator (spinner, skeleton, bar) and renderLoadingMore. DataTable rowReorder accepts getLabel. Include keyboard interaction, localized announcements, focus restoration and reduced-motion support.

  Add the isolated `@itclabs/react-ui/virtual-list` entry with measured VirtualList and responsive VirtualGrid, infinite loading, container/window scrolling and scroll restoration. Document all additions with typechecked guides, catalog links, entry points, refreshed bundle measurements and dependency notices.

## 0.9.1

### Patch Changes

- [#28](https://github.com/itc-labs/react-ui/pull/28) [`f64e680`](https://github.com/itc-labs/react-ui/commit/f64e6809ede43f435b557b768fb5bad73ba2d7e5) Thanks [@vungbt](https://github.com/vungbt)! - Apply the inset card to `WorkspaceBody` when it is passed as `WorkspaceShell` children, not only through the `header`/`content` slots.

## 0.9.0

### Minor Changes

- [#26](https://github.com/itc-labs/react-ui/pull/26) [`07dde32`](https://github.com/itc-labs/react-ui/commit/07dde326a55301b652aa8a81843553030199205d) Thanks [@vungbt](https://github.com/vungbt)! - Add core Divider, Kbd, Timeline, and Slider controls, including localized key combinations, event progress, and single/range numeric selection. Add isolated RichTextView, TreeSelect, and Transfer subpaths for sanitized HTML, virtualized hierarchical selection with cascade/lazy loading/paging/remote search, and searchable dual-list transfers. Slider, TreeSelect, and Transfer bind automatically through FormField.

  Extend Editor with secure links and a link popover, code blocks, and horizontal rules. Document public imports, typed form and display recipes, bundle budgets, and dependency licenses.

  Refresh the Sidebar look: compact rows, raised active item without a border, quiet numeric counts (Badge objects keep their tone), sentence-case group labels, an aligned submenu guide and the collapse toggle in the header row. `WorkspaceShell` gains `variant` (`inset` by default, or `classic`) and the sidebar width token grows to 15rem.

## 0.8.0

### Minor Changes

- [#24](https://github.com/itc-labs/react-ui/pull/24) [`6316e3c`](https://github.com/itc-labs/react-ui/commit/6316e3ca20df7761ae067d486abaf024e47b2d9f) Thanks [@vungbt](https://github.com/vungbt)! - Add OptionGroup for chip and color/image swatch selection, QuantityInput for bounded quantity editing, and ColorPicker for hex/alpha colors, presets, and supported screen sampling. All three core controls support automatic FormField binding.

  Add the isolated `@itclabs/react-ui/media-gallery` subpath with MediaGallery and Lightbox for images and videos, responsive thumbnails, keyboard navigation, hover zoom, fullscreen image zoom, and drag panning. Include usage guides, catalog links, and bundle budgets.

  Rating stars sit closer together and use the new `--color-rating` / `--color-rating-empty` tokens (amber by default).

  OptionGroup `maxVisible` now lists the remaining options in a "+N" dropdown instead of expanding them inline. ColorPicker and Rating show the required marker on their labels.

## 0.7.0

### Minor Changes

- [#22](https://github.com/itc-labs/react-ui/pull/22) [`9a35da0`](https://github.com/itc-labs/react-ui/commit/9a35da08a1722fb2fe3aa3f71925502f717bd2dd) Thanks [@vungbt](https://github.com/vungbt)! - Add optional modal queue priority with FIFO ties and no interruption of visible dialogs. Preserve ID de-duplication and immediate stacking, and document sequential onboarding/changelog flows with host-owned show-once persistence.

- [#22](https://github.com/itc-labs/react-ui/pull/22) [`9a35da0`](https://github.com/itc-labs/react-ui/commit/9a35da08a1722fb2fe3aa3f71925502f717bd2dd) Thanks [@vungbt](https://github.com/vungbt)! - Accept optional link and image adapters directly on UIProvider, with per-adapter inheritance across nested scopes. Breaking change: remove LinkImageProvider and LinkImageProviderProps from the public API. Migrate `<LinkImageProvider Link={AppLink} Image={AppImage}>` to `<UIProvider link={AppLink} image={AppImage}>` (and update the closing tag). UIProvider is now the only adapter configuration API, including scoped overrides. This breaking change ships as a minor release while the package is 0.x. Update provider recipes and document editor autocomplete and class sorting for classNames.

## 0.6.0

### Minor Changes

- [#20](https://github.com/itc-labs/react-ui/pull/20) [`9f609e1`](https://github.com/itc-labs/react-ui/commit/9f609e1586c1723bd58505113105b7d7eaf72836) Thanks [@vungbt](https://github.com/vungbt)! - Add four data display components with typed styling slots, localized labels, and accessible keyboard interactions:

  - Rating in the core API supports whole and half scores, read-only display, custom glyphs, and automatic FormField binding.
  - JsonView in the core API provides expandable tree navigation, long-string expansion, extended-value rendering, and clipboard copying.
  - CodeView on `@itclabs/react-ui/code-view` provides themed syntax highlighting, line numbers and highlights, wrapping, and clipboard copying.
  - Carousel on `@itclabs/react-ui/carousel` supports responsive columns, multi-row layouts, hero slides, drag scrolling, and autoplay with reduced-motion support.

  Document imports and usage recipes, refresh measured bundle sizes, and enforce gzip budgets while keeping Prism and Embla isolated from the root entry.

## 0.5.1

### Patch Changes

- [#18](https://github.com/itc-labs/react-ui/pull/18) [`a2497f0`](https://github.com/itc-labs/react-ui/commit/a2497f05b0d295235a11ea228f4eb2504b24f817) Thanks [@vungbt](https://github.com/vungbt)! - README: single-command install and form examples using FormField with a plain submit Button.

## 0.5.0

### Minor Changes

- [#15](https://github.com/itc-labs/react-ui/pull/15) [`54b03fe`](https://github.com/itc-labs/react-ui/commit/54b03fe043bf26c17bed178782155fa29df4e9a0) Thanks [@vungbt](https://github.com/vungbt)! - A `Button type="submit"` inside `Form` now shows its loading state and stays disabled while the form submits, so a plain submit button is enough. Pass `loading` explicitly to opt out; `FormSubmit` remains for buttons that also need `canSubmit`.

## 0.4.1

### Patch Changes

- [#12](https://github.com/itc-labs/react-ui/pull/12) [`797916d`](https://github.com/itc-labs/react-ui/commit/797916d35646435f0ea98c8bc43f624c5406c4d7) Thanks [@vungbt](https://github.com/vungbt)! - README: complete provider setup (theme, locale options and Next.js link/image adapters), a working Valibot form example and a fixed npm badge.

## 0.4.0

### Minor Changes

- [#10](https://github.com/itc-labs/react-ui/pull/10) [`83036f8`](https://github.com/itc-labs/react-ui/commit/83036f83bffce0d193a364d0016c7ed1e3102531) Thanks [@vungbt](https://github.com/vungbt)! - Smaller bundles and shared peer dependencies.

  **Breaking:** `valibot`, `date-fns`, `@date-fns/tz`, `@tanstack/react-form` and `@tanstack/react-table` are now required peer dependencies, so the app and the kit share one copy. Install them next to the kit:

  ```sh
  pnpm add @itclabs/react-ui valibot date-fns @date-fns/tz @tanstack/react-form @tanstack/react-table
  ```

  **Breaking:** `UILocale.calendarLocale` is now optional and the built-in `viVN`/`enUS` locales no longer carry a date-fns locale. Date components resolve it themselves; `calendarLocales` on `UIProvider` and `defineLocale({ calendarLocale })` still override it.

  - `Form`, `FormField` and `FormSubmit` no longer pull every form control: about 135 KB → 16 KB gzip. `useAppForm` is unchanged.
  - Components that do not show dates no longer bundle date-fns locales (Button about 28 KB → 17 KB gzip).
  - Kit components import only the icon glyphs they render; the public `Icon` still resolves any registered name and theme overrides keep working.
  - The DataTable page-size control and the event calendar's compact view switcher are now dropdown menus instead of `Select`, so neither bundles react-select (DataTable about 127 KB → 82 KB, event calendar about 120 KB → 94 KB gzip).
  - Gzip budgets for common imports are enforced in tests.

## 0.3.0

### Minor Changes

- [#8](https://github.com/itc-labs/react-ui/pull/8) [`b60ba1a`](https://github.com/itc-labs/react-ui/commit/b60ba1a2a75ac4ccdf9497ae6e8eb178e57ac733) Thanks [@vungbt](https://github.com/vungbt)! - Improve EventCalendar month, time-grid and list readability with ellipsized event text, readable overlapping columns, centered tone dots, a larger today marker and compact list dates. Add the overridable calendar.listDayLabel message and consistent localized time ranges with calendar-day offsets for overnight events. Existing props, class slots and selectors are preserved.

- [#8](https://github.com/itc-labs/react-ui/pull/8) [`b60ba1a`](https://github.com/itc-labs/react-ui/commit/b60ba1a2a75ac4ccdf9497ae6e8eb178e57ac733) Thanks [@vungbt](https://github.com/vungbt)! - Add an event calendar at `@itclabs/react-ui/calendar` (`Calendar` there; `EventCalendar` from the root and `modules`, since `Calendar` remains the date picker).

  - **Views:** month (week numbers, "+N more" popover), week as a time grid or day grid, day, and list; all-day and multi-day events, business hours, now indicator, localized titles and week start.
  - **Interactions:** select-to-create (`selectable`, `onSelect`), drag to move and resize (`editable`, `onEventChange` with `revert` for optimistic updates, `eventAllow`), touch long-press, and a full keyboard model with live announcements.
  - **Data:** controlled or uncontrolled `date`/`view`, `onRangeChange` for range-based loading, `loading`, `renderEvent`, `toolbarStart` actions and typed `classNames`/test IDs.
  - **Engine:** React-free helpers (`viewRange`, `navigate`, `layoutMonth`, `layoutTimeGrid`, `layoutList`, `moveEvent`, `resizeEvent`, …) for custom views.

  Recurrence, time zones and resource timelines are planned for later phases.

## 0.2.0

### Minor Changes

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Add Progress with linear and circular variants plus ProgressList and SegmentedProgress modules, with localized values, accessible progress/distribution summaries, theme tones, thresholds, sorting, typed class slots and stable test selectors.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Expose Navbar and NavbarProps, NavbarItem, NavbarLink, NavbarSection and
  NavbarClassNames from the root and modules entries, with navbar localization keys.
  Document shared navigation data, host router adapters, permission protection,
  TopLoader integration and PageHeader breadcrumbs in Overview/Navigation.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Add Navbar with Radix desktop dropdown and mega navigation, a mobile Drawer,
  brand/actions/secondary slots, shared active-route and permission helpers,
  UiLink adapters, localized labels, sticky scroll elevation and typed class slots.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Upgrade Navbar with structured brand blocks, a context switcher slot, icon names or glyphs on all item types, and a default underline active indicator with a pill option. Preserve route matching, permission filtering and mobile drawer navigation, including brand and switcher content.

  Export UserMenu, UserMenuProps and UserMenuClassNames from modules and the package root. Add an accessible avatar/name chip, responsive and compact modes, typed DropdownMenu entries, optional header content, localized trigger labels, refs, class slots and test selectors. DropdownMenu also accepts header content and a header class slot.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Add router-independent matchPath, resolveActiveNav and filterNavByAccess helpers at the root, modules and navigation entries. Sidebar now accepts currentPath, isActive and typed canAccess callbacks, with permission pruning and route-aware branch selection while preserving explicit active overrides.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Upgrade Sidebar with structured brand headers, standalone item badges, controlled or uncontrolled icon rails, label tooltips, keyboard-accessible submenu flyouts, optional toggle shortcuts and a mobile Drawer trigger slot. Export SidebarBrand and SidebarClassNames, add localized controls and the container-sidebar-collapsed theme token, and let WorkspaceShell follow the collapsed desktop width. Add complete application and top-navigation layout examples.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Badge (label) is now Tag; Badge is now the count/dot indicator.

  Breaking in 0.x: migrate label-pill JSX and imports from Badge to Tag, and BadgeProps/BadgeTone to TagProps/TagTone. No deprecated alias is provided. Icon names and glyphs containing badge are unchanged.

  Tag retains all label tones and adds sm/md sizes, leading/trailing icons, localized removal, keyboard deletion, disabled and selectable/clickable behavior. The new Badge supports counts, max overflow, dots, placements, offsets and localized accessible notification labels. Both expose typed class slots, refs and derived test selectors. See docs/UI_TAG_BADGE.md for migration and API details.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Add router-independent TopLoader, TopLoaderProvider, useTopLoader and hook-free createTopLoaderClient/topLoader controllers with optional link tracking, delayed display and route completion.

- [#5](https://github.com/itc-labs/react-ui/pull/5) [`78e87fe`](https://github.com/itc-labs/react-ui/commit/78e87fe7794afdfd4b5d4317066de4e39ca4f32f) Thanks [@vungbt](https://github.com/vungbt)! - Add linear and circular variants to Progress with shared value formatting and typed shape-specific props. Add the PageHeader breadcrumb slot above its per-page title, with class customization and derived test selectors.

## 0.1.2

### Patch Changes

- [#3](https://github.com/itc-labs/react-ui/pull/3) [`404dce7`](https://github.com/itc-labs/react-ui/commit/404dce7a985916495dd72c5e02b9f4d3a53279f2) Thanks [@vungbt](https://github.com/vungbt)! - Simplify the README usage section into small, independent examples (form controls, data-driven menus/dialogs, toasts and confirmations).

## 0.1.1

### Patch Changes

- [`29717df`](https://github.com/itc-labs/react-ui/commit/29717df90cd213e766b39682b538b66b6c722268) Thanks [@vungbt](https://github.com/vungbt)! - Link the hosted Storybook from the package homepage and README, and publish releases from CI with npm provenance.

## 0.1.0

Initial public release of `@itclabs/react-ui` under the MIT license.

- React 19 controls, accessible overlays, forms, data tables and layout compositions.
- Tailwind CSS v4 tokens, precompiled styles, runtime themes and typed localization.
- Tree-shakeable icons and optional editor, chart and avatar upload entry points.
- ESM output, TypeScript declarations, Storybook examples and contributor documentation.
