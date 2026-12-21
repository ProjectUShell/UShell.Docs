---
name: ushell-common-components
description: Layer requirements for UShell.CommonComponents.JS (npm ushell-common-components) - what belongs into the generic, business-free component and transport library and what does not, the expected configuration-first component catalog (tables, entity browser/editor, CRUD overview, filters, selection, reports, charts, dialogs, user input, progress, QR), the data connectors (FUSE, service proxy, local stores) and their duties for tokens and side channels, plus status and gaps. Load before adding or changing anything in CommonComponents or before writing a custom widget (check here first). Requires ushell-architecture.
---

# U-Shell CommonComponents (generic layer)

Implementation repository: `UShell.CommonComponents.JS`, published as npm
`ushell-common-components`. Consumed by ReactFrontend and by module bundles.

Snapshot for status blocks: 2026-10-19, CommonComponents.JS `47f1629`; EntityTable, state
and settings findings 2026-11-06, CommonComponents.JS 1.3.42 / `fddb2eb`.

Active epic: `UShell.CommonComponents.JS/doc/epics/epic-configuration-first-widgets-and-uow-state.md`
(backlog Epic J, UB-94 to UB-102). Local fine-grained backlog and tech debt:
`UShell.CommonComponents.JS/doc/work/`.

## 1. What belongs here

| Belongs here | Does not belong here |
|---|---|
| Business-free UI components (atoms to templates) | Any domain concept (customer, study, invoice, ...) |
| Generic widgets usable as `WidgetClass` (entity browser/editor, report, dashboard, schema editor) | Shell orchestration: menus of the portfolio, use-case lifecycle, command execution, persistence |
| Data connectors implementing `IDataSource` / `IDataStore` (FUSE, local, object graph) | Token acquisition and storage (only consume a token **callback**) |
| Transport helpers (`createServiceProxy`, FUSE connectors) with hooks for token, 401 handling and side channel | Reading ApplicationScope or tokens from global state (receive them via callbacks/factories) |
| `LocalWidgetHost` and local data managers for stand-alone widget development | Direct access to `WorkspaceManager` or `PortfolioManager` |
| Shell-layout primitives the shell and stand-alone modules share | |

Test for every addition: "Would this component be useful unchanged in a completely different
business application?" If not, it belongs into a module.

Components interact with the shell only through what they are given: props, an `IWidget` /
`IWidgetHost`, `IDataSource`, callbacks. That keeps them usable inside the shell and stand-alone.

## 2. Expected component catalog (configuration-first coverage)

"Exists" and "usable by a module bundle" are two different things: only what
`src/index.tsx` exports is reachable through npm `ushell-common-components`. The `Exported`
column states that separately. A ❌ there is design debt DD-04, not a missing component.

| Capability | Target | Status 2026-10-19 | Exported |
|---|---|---|---|
| Table with paging, sorting, column filters, debounced search | generic over `IDataSource` | ✅ `components/Table`, filter molecules, `SearchBar`; ⚠ `EntityTable` ignores `layoutDescription` under the shell and has fragile error handling (DD-19, DD-20) | ✅ `Table`, `MultiSelectFilter` |
| Generic entity browser/editor incl. master-detail and relations | `guifad` family, driven by FUSE schema | ✅ `Guifad`, `GuifadFuse`, `GuifadModule`, `EntityTableModule` | partly: `Guifad`, `GuifadFuse`, `EntityForm`, `EntityTable` yes; `GuifadModule`, `EntityTableModule` **no** |
| CRUD overview pattern: list + side panel for create / edit / delete-confirm, validation issues block submit, error inside the panel, reload after close | part of the entity browser | ❓ verify coverage against this pattern (from CtExpert legacy) | - |
| Entity reference labels (FK display, select options) via `getEntityRefs` with caching | generic resolver | ❓ verify (UB-50) | - |
| Entity selection (pick a record) | `EntitySelection` | ✅ | ❌ |
| Reports | `components/report` | ✅ | ✅ |
| Dashboard, card board | `src/boards`, `binding/DataSourceKanban` | ✅ `Dashboard` (arranged by the user), `KanbanBoard`, `DataSourceKanban` | ✅ |
| Icons | `src/icons` | ✅ `Icon`, `registerIcons`, 150 icons by name | ✅ |
| Business inputs | `src/controls`, `binding/valueFormats` | ✅ amount, percent, IBAN, tax ID, period, month, time, duration; `valueFormat` in the layout | ✅ |
| Files and documents | `src/files` | ✅ `FileInput`, `FileUpload`, `DocumentList`, `FilePreview`, `DataSourceDocuments`, `AfsDocuments`, `AfsExplorer`; stores for `IAfsRepository`, HTTP, memory | ✅ |
| Schema editor | `components/schema-editor` | ✅ | ❌ |
| Charts | generic chart widget | ❓ | ❌ |
| PDF viewing | `src/files` | ✅ `FilePreview` (viewer of the browser) | ✅ |
| Log viewer | generic viewer | ❌ | - |
| Dialog, notification, loading/error screens | primitives | ✅ `Dialog`, `Notification`, `LoadingScreen`, `ErrorScreen` | ❌ |
| Stand-alone widget harness | `LocalWidgetHost` | ✅ | ❌ **blocks the documented module workflow** |
| Confirmation dialog for commands | primitive used by the shell | ❓ (UB-10) | - |
| `userInput://` dialog (typed fields, collected per command) | generic form dialog | ❌ (UB-07) | - |
| Server command progress/notification area | generic progress UI | ❌ (UB-32) | - |
| QR code display (and optionally scan) | generic component; reference port of the legacy QR widget | ❌ (UB-61) | - |
| Wizard mechanics | `src/wizard`, `controls/Stepper` | ✅ `Wizard`, `useWizard`, `WizardSummary`, `DataSourceWizard` (record of a data source), `Stepper` | ✅ |
| CSV / Excel import | `src/import` | ✅ `ImportWizard`, `DataSourceImport`, `readTable` | ✅ |
| Calendar and timeline | `src/calendar` | ✅ `Calendar`, `Timeline`, `DataSourceCalendar`, `DataSourceTimeline` | ✅ |

### The public surface is part of the layer contract

A component that exists but is not exported is not available to this layer's consumers. The
shell currently works around that by deep-importing `ushell-common-components/dist/cjs/...`
(DD-05); a module bundle must not copy that, because a deep CJS import can pull a second React
instance into a federated bundle (M-5 in `ushell-hosting`).

Completing the export surface is additive and therefore always safe. See UB-85 and the
repository skill `ushell-common-components-development` for the mechanics.

Status 2026-12-19 (`modernization` branch): the package root additionally exports the building
blocks for module UIs - `InputField`, `DropdownSelect`, `DropdownMultiSelect`, `MultiSelect`,
`DropdownButton`, `SearchBar`, `TabControl1`/`TabItem`, `Menu`/`Menu1`/`MenuItem`, `TreeView`,
`MultiPanelLayout`, `KanbanBoard`, `Modal`, `Dialog`/`showDialog`/`showDialog2`,
`showNotification`, `Tooltip`, `LoadingScreen`, `ErrorScreen`, `EntitySelection`,
`LocalStoreDataSourceManager`, `FieldOperators`, `FuseRequestError` and the types `Option`,
`TreeNode`, `TableColumn`, `TableColors`, `NotificationLevel`, `DialogResult`.
Rule: import **only** from `'ushell-common-components'`, never from `dist/esm` or `dist/cjs`;
a component that is missing in the index gets exported there.
Live catalog: module `showcase` of UShell.DemoApp (`js/DemoApp.ComponentsShowcase`), which uses
nothing but the package root.

How a module uses `guifad`, `Guifad`, `EntityTable` and `Table` from a widget (cases A to F,
including pitfalls seen in existing consumers) is described in `ushell-module-development`
section 3.9.

## 3. Data connectors and transport duties

Connectors in `src/data/`: `FuseDataStore`, `FuseConnector`, `FuseDataSource*`,
`GenericFuseFxRepositoryConnector`, `ServiceFactory` (`createServiceProxy`),
`LocalDataSourceManager`, `LocalStoreDataSource`, `ObjectGraphDataSource*`,
`LocalWidgetHost`, `EntitySchemaService`.

Target duties of every transport (FUSE and service proxy alike):

- obtain the token through an **async** callback supplied by the caller (the shell),
- on 401: call the supplied `onUnauthorized(tokenSourceUid)` callback once, then retry the original request exactly once,
- add the ApplicationScope side channel through a supplied **per-call** factory (body `_` or header, per configuration),
- never parse, store or renew tokens itself,
- keep the public response shapes stable (`{ return, fault }` for the service proxy).

### Status quo (2.0.0)
- `FuseDataStore.getTokenMethod` is a static, synchronous token getter shared by all stores of shell and
  modules; a store can take precedence with its own provider (`setTokenProvider(fn)` or the optional 8th
  constructor argument). No `Authorization` header is sent without a token. Additional body/header args are factories.
- `FuseDataStore.init()`/`getSchemaRoot()` throw `SchemaRootLoadError` (url, status, cause) - show it, don't compare strings.
- FUSE data sources: insert/update/delete reject with the fault; delete resolves `true` only if every
  requested key was deleted (`false` = partially/not deleted). `Count` always gets a filter (`countFilter`,
  FUSE-fx rejects null). Without paging, `getEntityRefs` returns the backend default (500) with the real total.
- FUSE-fx schemas usually contain only the primary key index: a relation's `foreignKeyIndexName` is then
  the name of the foreign key field. `DataSourceService` and `EntitySchemaService.getFields` resolve the
  index first and fall back to the field of that name. A parent without key yields a match-nothing filter.
- int64 values travel as strings (never `BigInt`); dates of type `date` are calendar days (`YYYY-MM-DD`,
  no UTC conversion).
- `createServiceProxy(baseUrl, headersFactory?, additionalBodyPropertiesFactory?)` returns `{ return: null, fault }` for any non-OK, empty or non-JSON response, without 401 handling or retry; the proxy is not thenable.
- Storage access goes through `src/_Utilities/SafeStorage.ts` (never throws, corrupt JSON -> default).
- Ids: `newGuid()` from `src/utils/Guid.ts`, never `crypto.randomUUID` directly (only available in secure contexts).

### Binding data sources to tables (2.0, `src/binding`)
- One line: `<DataSourceTable dataSource={host.tryGetDataSource('Person')} dataSourceManager={host} />`. The
  manager (WidgetHost, `FuseDataStore`, `LocalStoreDataSourceManager`) is needed for lookup labels and lookup
  filters; without it keys are shown.
- Columns come from the entity schema (`columnsFromSchema`); adjust with `layout` (EntityLayout: `tableFields`,
  `displayLabel`), `include` / `exclude`, or `columns` (list = override by key / add, function = full control).
- `filter` = fixed (AND, invisible, e.g. the parent record); `defaultFilters` = initial chips the user can change.
- Column filters never get built by hand: `ColumnFilterValue` + `columnFilterToExpression` /
  `columnFiltersToExpression` / `combineExpressions` follow the FUSE operator table (see the docs page
  "Filters and FUSE operators"). Never filter a server page in the browser.
- Optional `IDataSource` members (ModuleBase 1.1): `count`, `getCapabilities`, `getRecordsBySearchExpression` -
  always check for presence; old data sources lack them.
- `useDataSourceTable` gives the same binding as a hook (`tableProps` for a `DataTable`, `setFilter`, `reload`,
  `expression`, `total`).
- guifad `EntityTable` is a `DataSourceTable` with the guifad commands; the guifad `Table` is a deprecated shell on
  `DataTable` (keep its path: modules deep-import it). New code: `DataTable` / `DataSourceTable`, trees via
  `isParent` (`flatTree`). The former filter editors live in `src/_deprecated` as shells.
- AND / OR filters: `FilterBuilder` (fields from `filterFieldsOf(columnsFromSchema(...))`, lookups via
  `lookupOptionsLoader(manager, entity)`) returns a FUSE `LogicalExpression`; in a table use
  `<DataSourceTable advancedFilter savedFilters />` instead of an own builder - it holds several filters
  (one chip each, combined with AND; hook: `advancedFilters`, `addAdvancedFilter`, ...). The tree model
  (`filterGroupToExpression` / `expressionToFilterGroup`) is the only place that maps UI operators to FUSE
  operators - do not build such predicates by hand. `describeExpression` gives the chip text.
- Saved filters: `SavedFilters` / `loadSavedFilters` - storage key `QueryLib_<entity>`, value
  `{ name: LogicalExpression[] }` (the format of the former guifad QueryLibrary; keep it). Every array entry
  is one filter (one chip); `onApply` returns the parts, do not merge them into one filter.

### Refactoring & compatibility
- UB-20: add optional async token callback and `onUnauthorized` hook next to the existing parameters. Existing callers keep working unchanged.
- UB-22: accept a side-channel configuration (transport, dimensions) and a per-call value factory.

## 3b. Standard modules (`src/modules`, 2.0)

Whole use cases that a `module.json` names in `widgetClass`. Each module exports one description
(`StandardModule`: parameters, events, outputs, component) - the only source for the docs pages, the checks at
runtime and the designer. Rules for a new module:

- Build it on the bound component (`DataSourceTable`, `DataSourceForm`, ...), only add what a use case needs.
- Read parameters with `useModuleContext(widget, parameters)`: aliases and defaults are resolved, objects keep their identity while the content is the same (the shell parses the state again on every rendering).
- Every parameter needs type, title and description, choices their values; the test "are complete" checks it.
- Working state: `useViewState` (`viewState` in the UoW, delayed, only on real changes, flushed on unmount). Values for commands: `updateUnitOfWork` and an entry in `outputs`.
- Events: `fireModuleEvent(widget, name, args, ownEntity)`; keep a useful behavior without a command (dialog, details inside). Never call commands by fixed keys.
- After writing records `announceRecordsChanged(entity)`; lists use `useRecordsChanged`.
- No "Cancel" or "Close" when `canCloseUsecase(widget)` is false.
- Start with `useRecordModule` (parameters, data source, mistakes in the description) and take opening, creating and deleting from `useModuleRecords`, so that commands, dialog and rights behave the same everywhere. `useReloadKey` loads again after changes of other modules.
- Names of fields are parameters of type 'field': they are checked against the schema. Use `fieldOf` when the field belongs to a referenced entity.
- A module inside another one: `NestedModule`. It keeps its state in `nested.<id>` of the unit of work around it, cannot close the use case and passes all other host calls on. Values set from outside win over the state of the module.
- Register it in `standardModules.ts`, add a docs page (`ModulePages.tsx`, one example per parameter) and update `ushell-declarative-model/standard-modules.md`.
- A form that stands alone shows the keys of parent records (`showParentKeys`); a table with `fixedValues` hides the fixed ones.

## 3a. Widget state and personal settings

Decided 2026-11-06:

- **Widgets are stateless.** All working state of a generic widget - paging, sorting,
  filters, search, selection, mode, navigation path, dirty marker - lives in `uow.viewState`
  (versioned sub-object) and is published as a full, immutable copy through
  `populateChangedState`. The plain components get an opt-in controlled mode
  (`viewState`, `onViewStateChange`); without it they behave as today.
- **Personal settings go through a settings layer**, never directly to a storage. Working
  name `ISettingsStore` (async `get`, `set`, optional `remove`). Backends, chosen by
  configuration and not by the component:

| Backend | Use |
|---|---|
| `localStorage` | default; keeps today's keys so existing users keep their settings |
| FUSE `IRepository<SettingsEntry, string>` via UJMW | settings follow the user across devices; user resolved server side from the token |
| Host API (`ushell-host-api`) | embedded in a .NET host; the host redirects into .NET via a WebView2/CefSharp hook |

### Status quo
- Working state lives in component state and in the global `localStorage` key `filterByEntityName` (DD-21); `Guifad` stores live data sources in its UoW (DD-22); settings are written directly to `localStorage` in many components (DD-23).

### Refactoring & compatibility
- UB-97 (stateless widgets, opt-in), UB-98 (Guifad UoW, read-compatible), UB-99 (settings layer, default backend = today's keys). Open: D-14, D-15.
- The `dist/cjs` and `dist/esm` file paths are de-facto API while the shell deep-imports (DD-05): never move or rename deep-imported files. Guard: UB-102.

## Styling: Tailwind 4 and the U-Shell theme

- **Design rules, looks and customizing:** see skill `ushell-design-guidelines` (4 looks, primary color,
  density, dark mode, semantic tokens, CI description of a product).
- **Token names:** `src/styles/theme.css` (`dist/theme.css`): Tailwind-4 `@theme inline`, every token points to a
  CSS variable; dark variant (`@custom-variant dark` = class `dark`). No `tailwind.config.js` anywhere.
- **Token values:** `src/styles/looks.css` (`dist/looks.css`): the looks, density and light/dark values -
  imported **once, by the page only** (shell, playground), never by module bundles.
- **Base rules** (Tailwind-3 compatibility: gray border default, button cursor; scrollbars; `.Unit`):
  `src/styles/base.css` (`dist/base.css`) - imported **once, by the shell only**.
- **The shell compiles the one full stylesheet** (`ushell-ts/src/styles/shell.css`): `@import "tailwindcss"`
  + theme + looks + base, `@source` over its own sources and the CommonComponents. CommonComponents no longer
  injects CSS as a side effect of `import ... from 'ushell-common-components'`.
- **Module bundles generate only their own utilities:** `tailwindcss/theme` + `tailwindcss/utilities`
  (layers) + `theme.css`, `@source "./"`; no preflight, no base rules (they would reset the shell).
  Reference: `js/DemoApp.Todo/src/todo.css` in UShell.DemoApp.
- Module stylesheets load after the one of the shell, so a plain utility of a module (`fixed`) beats a responsive one of
  the shell (`lg:static`). In shell layout write one-sided variants that cannot conflict: `max-lg:fixed`.
- Use the semantic tokens (`bg-surface`, `text-fg-muted`, `border-border`, `bg-primary`, `h-control`, ...) - no
  palette colors, no `dark:` pairs. Legacy tokens (`bg-content dark:bg-contentDark`, `prim1..11`, ...) still work and
  follow the look, but are deprecated; components are migrated group by group (step 6.2).
- Tailwind 4 has no `bg-opacity-*` / `text-opacity-*`: use `bg-black/50`, `text-fg/65`.
- Hosts without Tailwind can use the precompiled `dist/ushell-common-components.css`.
- Look up components and their variants in the playground of the repository (`npm run demo`, documented examples with source code) and, inside the shell, in the showcase module of UShell.DemoApp.

## Controls (2.0) and documentation

- New code uses the design system controls from the index: `Button`, `IconButton`, `MenuButton`, `SplitButton`,
  `Popover`, `Tooltip`, `FormField`, `TextInput`, `TextArea`, `NumberInput`, `DateInput`, `Checkbox`, `Switch`,
  `RadioGroup`, `CheckboxGroup`, `Select`, `Spinner`, and for overlays/feedback `Dialog`, `Drawer`, `confirmDialog()`,
  `showToast`, `Alert`, `ProgressBar`, and for navigation `Tabs`, `NavMenu`, `Accordion`, `Breadcrumb`,
  `SearchInput`, `Pagination`, `TreeView`, and for layout `Card`, `Toolbar`, `PageHeader`, `SplitPane`
  (`ResizeHandle`), `Divider`, `EmptyState`, `Skeleton`, and for records `DataTable` (source: `src/controls/`). Put inputs into a `FormField` (label, description,
  error, ids and ARIA are wired automatically).
- Deprecated, still working: `DropdownSelect`, `DropdownButton`, `MultiButton`, `Tooltip2`, `Modal`/`Modal3`,
  `showDialog`/`showDialog2`, `showNotification`, `TabControl`, `Menu`/`Menu1`/`VerticalMenu`/`HorizontalMenu`,
  `SearchBar` and the
  `styleType`/`classNameBg` props of the old inputs (they override the look - avoid them in new code).
- Keyboard: tabs, menus and accordions use roving tabindex (arrow keys, Home/End); keep one tab stop per widget.
  The shell menu (shell-layout) is built on `NavMenu`. Command rows use `Toolbar` (one tab stop, overflow menu);
  empty lists show an `EmptyState`, loading content a `Skeleton` with `aria-busy` on the region.
- Tables: `DataTable` takes `records` + `columns` (`key` = property path, `type` formats/aligns/sorts). Server data:
  pass `total` (server paging) and `manualSorting`, load in `onPagingChange` / `onSortingChange`. Give it an
  `aria-label`, use `storageKey` for everyday tables, `rowActions` for row commands (no buttons in cells),
  `getChildren` for trees. Data sources (FUSE-fx, any `IDataSource`) are bound by `DataSourceTable` /
  `useDataSourceTable` (G5b) - do not hand-roll loading code around `DataTable`.
- Record forms: `DataSourceForm` (data source + `recordKey`, or nothing for a new record; `layout` for labels,
  units, limits, partitions -> sections; `sectionsAs` cards / tabs / accordion / plain; `columns`; `validate` for
  own rules; `onSaved`). Own layouts: `useDataSourceForm` + `SchemaFieldControl` inside `FormField`. Describe
  fields in schema / layout, not in form code; required comes from the schema (layout can only add it).
  A given unsaved record: `record` + `isNew`. guifad `EntityForm` / `EntityFormModal` / `EntityFormInner` are
  shells over these (same props) - use `DataSourceForm` in new code.
- Mass edit: `DataSourceTable massEdit` (+ `selectionMode='multiple'`, optional `massEditFields`) -> "Edit
  selected"; `MassEditDialog` / `massUpdateRecords` for own UIs. Only fields with setability flag 4 (batch
  update); uses `IDataSource.massupdateByKeys` / `massupdate` when `getCapabilities()` reports
  `supportsMassupdate`, otherwise saves record by record. Errors stay in the dialog (never silent fallback).
- `DateInput type='datetime-local'` accepts server strings (7 fraction digits, Z / offset) via
  `toDateTimeInputValue`; pass them unchanged.
- Foreign keys / lookups: `LookupSelect` (dataSource or dataSourceManager + entityName) - never load all entries
  into a `Select`. Lists of values: `Select multiple copyPaste`. Few visible multi choices: `CheckboxGroup`.
- Links that look like buttons: `Button href` (navigation, downloads) - actions stay `<button>`.
- Drawers / dialogs with input that must be saved or discarded: `dismissible={false}`.
- Deprecated shells (G6a): `DropdownMultiSelect` (-> Select multiple), `MultiSelect` (-> CheckboxGroup),
  `MultiSelectFilter`; `InputField` renders the new controls but stays legacy API (new forms: G6b DataSourceForm).
- Widths of input controls: put the width into `className` (`w-56`); the frame drops its default `w-full` then.
- guifad (Guifad / GuifadFuse / GuifadModule and its parts) follows the GuiFAD pattern rules in
  [guifad-spec.md](guifad-spec.md) - read them before changing guifad; they win over the existing code.
  The engine (`Guifad1`) is built from the exported parts in `components/guifad/navigation`
  (`GuifadBreadcrumbs`, `GuifadStructureTree`, `GuifadStack`, `GuifadMiniDetails`, `GuifadSubItemsList`,
  `subEntitiesOf`); the tree only changes the side panel, diving / ascending changes the level and the
  navigation state per level is kept in the unit of work. Old navigation parts: `_deprecated/guifad`.
  Relations: entity layout `embeddedRelations` embeds 1:1 leaf sub entities in the details (checkbox = exists),
  lookup entities get referrer folders (`kind: 'referrer'`); lookups in forms are `LookupField` ([...] search
  dialog above `lookupDialogThreshold`, default 50; open link via `RecordUiProvider` `openRecord`).
  guifad lists (`EntityTable`) select by row (click current, Ctrl / Shift multi, no checkboxes; `DataTable`
  `selectionStyle='row'` + `activeStyle='strong'`), show the GuiFAD dummy rows, and `maxRecords={1}` for 1:1.
- Charts (`src/charts`): `BarChart`, `LineChart`, `AreaChart` (`data`, `categoryKey`, `series`), `PieChart`
  (`donut`), `StatTile`. Never use recharts directly in widgets and do not add a second chart library. Values are
  formatted by `format` / `categoryFormat` (DataTable types + `duration` in ms). Keep `tableToggle` on (the
  accessible form); pass `loading` / `error` / `onRetry` instead of swapping the chart for own placeholders. Give
  series an explicit `color` slot when filters add or remove series. Old report charts are shells over these.
- Amounts, percent, IBAN, tax numbers, periods, months, times and durations: the business inputs, never a `TextInput`
  with own checks. In declarative modules `valueFormat` in the field layout (docs page "Value formats"). The checks also
  work without React (`validateIban`, `parseMinutes`, ...).
- Rare entries with an order: `Wizard`, for one record `DataSourceWizard` (a step names its `fields`). Give every step its
  `fields`, also with own `render`: server errors, "Skip" and the summary need them. Save once at the end. Progress goes
  to the unit of work with `onProgressChange` / `initialProgress` (null = finished, store that too). The shell keeps the
  unit of work unencrypted in the local storage of the browser: no personal or bank data on shared computers.
- Import of CSV / Excel / copied cells: `DataSourceImport` for a data source (`fields` only for `aliases` and changes,
  `keyFields` when there is no unique index, `defaultValues` for the parent record), `ImportWizard` with `saveRow` for
  everything else, `readTable` without user interface. Keep `fields` constant (`useMemo`). `allowUpdate` only when it is
  wanted. One request per row, no transaction: "all or nothing" and more than some thousand rows need `saveRows` or an
  import on the server. Never guess numbers or dates of files (`detectFormats` returns `unclear`: ask).
- "What is when": `DataSourceCalendar` (`startField`, `endField`, `categoryField`); "who is busy when":
  `DataSourceTimeline` (plus `rowField`, usually a lookup, `rowGroupField`). Own data: `Calendar` / `Timeline` with
  `applyCalendarChange`. They need a height. The end of an all-day entry is its last day (inclusive). An entry without
  end is one day in the calendar and open in the timeline. Dates are wall time (minutes, `calendarModel.ts`): never
  calculate days with local `Date` objects (summer time). No series rules, no dependencies between bars, no time zones.
- Moves that are saved at once: `useOptimisticUpdates` (`src/binding`, also used by `DataSourceKanban`): shown at once,
  saved one after the other, taken back with a message when the server refuses.
- Never name an optional function of an options object like a method of `Object` (`valueOf`, `toString`): it is never
  missing.
- In components with own arbitrary grid classes do not add `grid-cols-1`: the style sheet of a module wins over it.
- Files: `FileInput` when they belong to a record that is not saved yet, `DataSourceDocuments` for the documents of a
  record (entity with file name, size, key; `saveDocuments` after creating the record), `AfsDocuments` for a plain folder,
  `AfsExplorer` for folders with subfolders (multiple selection, copy/move/rename/delete also of folders, search,
  clipboard; logic without UI in `src/files/explorer/afsOperations.ts`). `directory` only limits the view, the server must protect the rest;
  never let the explorer show folders with files of records (moving breaks their keys).
  Contents never go into an entity field: they go through a `FileStore`. Standard on the server is `IAfsRepository`
  (AbstractFileSystem) registered as UJMW endpoint, on the client `createAfsFileStore(service, { directory })`.
  Create the store with `useMemo`.
- The checks of the browser (type, size) are only comfort. The server must check type, size and overwriting itself
  (example: `DocumentFiles.cs` in the DemoApp), and `IAfsRepository` knows no permission per file.
- Never show contents with the type the server names (html would run in the application): use `FilePreview`.
- Fields that depend on other values: `fieldApplies` of the form, not own hiding (hidden required fields would block).
- A control that checks its value itself reports it with `useFieldReport`; the `FormField` shows it.
- Icons: `<Icon name='pencil' />`, never an own svg or a new file in `_Icons`; alone and with a meaning only with
  `label`. Missing in the set: `registerIcons` in the module, a new entry in `iconSet` only if several products need it.
  `iconKey` / `iconName` in module.json take the same names (`fa-...` too).
- Records that pass through states: `DataSourceKanban` (`columnField`, `cardFields`, `priorityField`, `limits`; saves
  moves itself). `KanbanBoard` only for cards without data source: save all `changedCards` of `onMove`.
- Start pages with figures and charts: `Dashboard` with `cards` (stable `id`, `width` of 12, `height` in rows) and a
  `storageKey`; charts with `height='100%'`, `StatTile` with `frame: false`. Do not build own grids.
- Charts and reports of a data source: `DataSourceChart` (`groupBy`, `splitBy`, `value`, `filter`) instead of loading
  and summing records by hand; group dates by period with `month(Field)` (year, quarter, day); the clicked point has a
  `filter` for a `DataSourceTable`. User-defined reports: `ReportManager1` with `DataSourceReportService` (browser, at
  most `maxRecords` = 10,000 records, never hide the "Incomplete" note) or `ReportServiceConnector` (backend, large
  tables, no periods). Create the service with `useMemo` (it caches the records).
- Workspaces: `PageHeader` on top, `SplitPane` for master/detail, `MultiPanelLayout` for guifad-like side panels.
- Positioning (tooltips, menus, lists) uses `@floating-ui/react`; overlays render in a portal.
- Developer documentation: `npm run demo` (http://localhost:3010), source `src/demo/docs/`. A new or reworked
  component gets a page there: description, examples as `// #region Name` blocks (shown as source), props table,
  guidelines, keyboard table. Show every variant, size, state and option with its own example - not one sample. Register the page in
  `docsEntries.tsx` with a `section` of `docsAreas.ts`; write `lead`, `title` and `description` as plain string
  literals: overview and search (Ctrl+K) are read from them. Static build: `npm run demo:build` -> `dist-demo/`.

- Long pages (documentation, settings, long forms): `TableOfContents` with `useTableOfContents`; give target
  headings stable ids, mark embedded areas with own headings `data-toc-ignore`.
- Docs pages: `Section` and `Example` headings get anchors automatically (`DocPage` shows "On this page").

## Tests

Vitest + React Testing Library (jsdom) in CommonComponents and the shell: `npm test`,
`npm run test:watch`, type check incl. tests `npm run typecheck`. Tests live next to the code
(`Foo.ts` + `Foo.test.ts`) and are excluded from the library build. Unit-test logic without the
shell runtime (mock `PortfolioManager` & co. with `vi.mock`); every fixed bug gets a regression test.

## 4. Repository conventions

- Coding and structure guidelines: `guidelines.md` in the repository (atomic design, PascalCase components, Tailwind).
- Folders `src/[Move2LayoutDescription]` and `src/[Move2Logging]` mark code that is planned to move into separate packages. Do not extend them; ask before moving.
- Versioning is driven by the KVU tooling in `vers/` (`versioninfo.json`). The `version` in `package.json` is not the published version. `vers/changelog.md` (KVU, https://github.com/KornSW/VersioningUtil): every commit adds its changes under `## Upcoming Changes` (replace `*(none)*`), one ` - ` line each; prefix `New Feature:` (minor) or `Breaking Change:` (major), plain lines count as patch. Never edit the head or the version history - `kvu.exe` moves the entries into a new version section on release.
- Every change to the widget contract must also be reflected in `LocalWidgetHost`.
