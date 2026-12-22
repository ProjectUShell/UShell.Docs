# UShell Modernization – Progress

Plan: `F:\dev\UShell\UShell Plan.txt`. Working branch in all repos: `modernization` (master stays untouched).
Old, unrelated local changes were parked on `archive/old-local-changes-2026-12-19`
(ReactFrontend, CommonComponents, UniversalBFF, DemoApp) – not part of this project.

| Step | Topic | Status |
|------|-------|--------|
| 0 | Park old local changes, create `modernization` branches | done (2026-12-19) |
| 1 | Integrate PR #4 (rene-preidel) into CommonComponents | done (2026-12-19) – merged into `modernization`, tsc + build green; PR stays open on GitHub until `modernization` goes to master |
| 1.1 | Clean up DemoApp, use full UniversalBFF feature set | **done** (2026-12-19): UniversalBFF via NuGet only; modules `depot` (FUSE + declarative guifad) and `showcase` (React bundle embedded in the module assembly, all CommonComponents) + User Management OOB; shell dev mode `npm run start:demo` (+ `--env moduleDev=<key>@<url>` for bundle dev servers) |
| 2 | Clean up / update packages consistently | done (2026-12-19) - see section 'Step 2 - package decisions' |
| 3 | Project structure (webpack, Tailwind, tests) of ReactFrontend and CommonComponents | done (2026-12-19) - see section 'Step 3 - project structure' |
| 4 | Bugs / debt / performance in ReactFrontend | done, **awaiting review** (2026-12-19) - see section 'Step 4 - shell review' |
| 5 | Bugs / debt / performance in CommonComponents | done, uncommitted (review) - see section 'Step 5' |
| 6 | Improve + extend CommonComponents, customizing strategy | **in progress** - 6.0 done, 6.1 waiting for review, see section "Step 6" |

## Findings from the DemoApp (to be handled in the named steps)

UniversalBFF = `KornSW/UniversalBFF`, consumed only via NuGet. Never change it; collect proposals below.

| # | Where | Finding | Step |
|---|---|---|---|
| F-01 | CommonComponents, ModuleBase | guifad sent filter operator `=`; FUSE contract is `==` -> `GetEntityRefs` failed on master-detail navigation | **fixed** 2026-12-19 (`FieldOperators` constants, legacy `=` normalized before sending) |
| F-02 | CommonComponents | failed FUSE calls were not detected (UJMW answers HTTP 200 + `fault`), `applySorting` crashed on `null` -> whole shell crashed | **fixed** 2026-12-19 (`FuseRequestError`, null-safe/non-mutating sort/filter/paging, Table column filters combined) |
| F-03 | ReactFrontend (bundle 3.2.32) | after logon inside the login iframe the complete shell is rendered inside the iframe; reload fixes it | **fixed** step 4 (OAuth redirect inside the iframe renders only "Signed in."; the outer shell continues) |
| F-04 | UniversalBFF (handoff) | third-party modules cannot bind datastores to the primary UI token source (UB-25); demo uses `PrimaryUiTokenSourceBinder` workaround | handoff |
| F-05 | UniversalBFF (handoff) | every module must normalize JTokens and resolve module-relative datastore URLs itself (copied from UserManagement) | handoff |
| F-06 | UniversalBFF (handoff) | `BffStartupArgs.CreateDefault` internal; parameterless ctor sets dummy resolvers that disable discovery; custom hosts must copy package XML docs or swagger fails | handoff |
| F-07 | packages | transitive `System.Security.Cryptography.Pkcs` 9.0.4 has known vulnerabilities (via FUSE/EF chain) | 2 |
| F-08 | CommonComponents | lookup values not resolved ("No Entity" in tables, empty lookup dropdown in editors) | **fixed** 2026-12-19 (DropdownSelect takes over a late `initialOption`; EntityTable loads labels via `getEntityRefs` with an `in` filter) |
| F-09 | ReactFrontend | imports CommonComponents via deep paths (`dist/esm` and `dist/cjs` mixed). Target (user decision): no deep imports at all, every relevant component is exported from the CC index - done for the module building blocks (2026-12-19); shell imports still to be switched | **fixed** step 4 (shell imports only the CC index; new CC exports: shell menu/state/settings, GuifadModule, LocalStoreDataSource, icons) |
| F-10 | ReactFrontend | `src/index.html` contains a hard-coded `portfolioLocation` (`http://localhost:55702/portfolio`), title placeholder `{{currentVersion}}` is never replaced in dev | **fixed** step 4 (no baked portfolioLocation in production; title placeholder kept for the release, "dev" in the dev server; see F-26) |
| F-11 | ReactFrontend | `FuseDataStore.init` failure ("no SchemaRoot") is an uncaught promise rejection (seen in the nested shell of F-03) | **fixed** step 4 (boot chain with error handling; a failing datastore is reported and left out) |
| F-12 | ReactFrontend + CommonComponents | two near-identical copies of the tailwind config (shell and library) | 3 |
| F-13 | CommonComponents | `InputField` with `inputType='decimal'` and `unit` shows only the unit, not the value (showcase, Inputs page) | fixed (step 5) |
| F-14 | CommonComponents | `showNotification(..., 'Success')` is rendered red (showcase, Overlays page) | fixed (step 5) |
| F-15 | PortfolioDescription (.NET tests) | `LoadAggregatedModuleDescription_HandlesHttpErrorAndInvalidJson` fails when run together with the other tests (static `PortfolioExtensions.HttpClientFactory` shared between tests), passes alone | 3 |
| F-16 | FUSE-fx 3.1.1 (external) | `SchemaCache` reports EF identity keys as `dbGeneratedIdentity=false` and `maxLength 4000` for int fields (3.0.2: true / 0) -> guifad shows the Id as editable field; DemoApp stays on 3.0.2 | report to FUSE-fx |
| F-17 | npm `ushell-portfoliodescription` 4.1.2 (published) | package.json starts with a UTF-8 BOM -> webpack cannot parse it; shell and CC pin 4.1.1 (identical content) until a fixed version is published | publish |
| F-18 | npm `ushell-common-components` (published 1.3.42) | ships Tailwind **2** CSS (15 MB, all classes) because the build used `tailwindcss-cli`; fixed in the repo (Tailwind 3 CLI, 74 KB) - takes effect with the next publish. Modules that relied on 'every class exists' may lose styles then | publish (note for module authors) |
| F-19 | FUSE-fx `SchemaCache` + CommonComponents | a non-nullable `DateTime` (`TodoItem.CreatedAt`, DB default) is reported as `required: false`, so `EntitySchemaService.createNewEntity` sets `null`, which the server cannot deserialize -> 'new' fails for such entities (guifad too); `FuseDataSourceRoute.entityInsertMethod` swallows the fault (logs, returns undefined) while `entityUpdateMethod` throws | 5 (+ report to FUSE-fx) |
| F-20 | CommonComponents (guifad `EntityTable`) | `entityLayout.tableFields` and `displayLabelPlural` are ignored (all fields shown, entity name as title; depot and todo), field labels work | fixed (step 5) |
| F-21 | ReactFrontend (`WidgetHost`) | `getServiceByName`, `getDataSource`, `subscribeEvent`, `allignWidgetNavPanelLeft` throw 'not implemented'; a widget calling its own service must get URL and token itself (todo module: `tryGetModuleBaseUrl` + token in the UnitOfWork defaults) | **fixed** step 4 (`getServiceByName` via module `services`, `getDataSource` via module `datasources`, `subscribeEvent` returns an unsubscribe function, `allignWidgetNavPanelLeft` = true). The todo module keeps its workaround until the released shell bundle contains it |
| F-22 | ReactFrontend | circular import `PortfolioManager` -> `WorkspaceManager` -> `LogonPage` -> `App.tsx` (`pickBasePath`) -> `PortfolioManager`; `App.tsx` also runs code at import time (`globalWorkspaceManager`) | **fixed** step 4 (`basePath.ts`, `bootstrap.tsx`; App.tsx has no import-time side effects) |
| F-23 | ReactFrontend | `MenuBuilder` passed `mapDynamic` as object instead of array - with target ES5 the loop silently did nothing, with ES2020 it crashed. Fixed in step 3 (array + `ArgumentMapper` accepts a single entry); menu labels are still run through `mapDynamic` and log 'dont know the channel' for every plain label | **fixed** step 3/4 (labels are only mapped when they contain a channel `://`) |
| F-24 | CommonComponents | arbitrary values reference CSS variables that are defined nowhere (`--primary-200..800`, `--editor`), e.g. in `InputField` focus/hover borders | fixed (step 5) |
| F-25 | CommonComponents (guifad) | layouts from JSON are plain objects, the defaults of the `EntityLayout` class never apply; `EntityFormInner` crashed without `partitions` (todo 'All Tasks (table)') and would hide all fields without `dislpayRemainingFields`. Fixed in step 3 (+ regression test); a general normalization of layout descriptions belongs to step 5 | 5 |
| F-26 | ReactFrontend (regression of the step 2 webpack update) | webpack 5.114 minifies html assets itself (`experiments.html: "auto"`) and strips attribute quotes: the built `index.html` had `<base href=/>`, the hosting (UShell.FrontendBundle) only rewrites the literal `<base href="/"/>` -> behind the BFF neither base path nor portfolioLocation would be set | **fixed** step 4 (`optimization.minimizeOptions.html: false`, HtmlWebpackPlugin minify keeps quotes) |
| F-27 | ReactFrontend | after signing in/out the datastores kept the state of the start (schemas need the token): after an in-page login all FUSE datasources were missing until reload | **fixed** step 4 (datastores are reloaded when the sign-in state changes, the workspace waits for it) |
| F-28 | FUSE-fx | `EfRepository` mass update methods set `JsonElement` values unchanged (exception over web services) | open, issue text in `external-issues/` (FUSE-fx not changed) |

## Proposals for UniversalBFF (collected, not implemented)

| # | Proposal | Seen in |
|---|---|---|
| B-01 | Official way for a module datastore to use the primary UI logon token (e.g. alias `tokenSourceUid: "primary"`, UB-25/D-17) | `PrimaryUiTokenSourceBinder` in the demo |
| B-02 | Load the embedded `module.json` centrally: JToken normalization + module-relative datastore/service URLs (currently copied into every module) | `ModuleJsonLoader` in the demo, UserManagement |
| B-03 | Make `BffStartupArgs.CreateDefault(IConfiguration)` public; parameterless ctor should mean auto-discovery, not dummy resolvers | `DemoApp.Host/Program.cs` |
| B-04 | `UniversalBFF.AspHost` nuspec (net10.0): `SmartStandards.Logging.Centralized` pinned to 3.4.3 while `Logging.AspSupport` 3.4.4 requires 3.4.4 -> NU1605 for every consumer | `DemoApp.Host.csproj` |
| B-05 | Swagger setup must not fail when package XML docs are missing (or ship a build target in the package that copies them) | `DemoApp.Host.csproj` |
| B-06 | `SinglePortfolioDefinitionProvider` sets `_AutoAppendModuleUrls = true` in both branches | source review |
| B-07 | Module providers are called frontend-first; a backend provider that migrates its DB runs after its module description was registered (ordering not documented) | demo |
| B-08 | `UniversalBFF.AspHost` 1.1.1 pulls vulnerable packages (`Microsoft.AspNetCore.Authentication.Negotiate` 10.0.8, `Microsoft.OpenApi` 2.4.1, `System.Security.Cryptography.Pkcs` 9.x); the demo overrides them directly |
| B-09 | `RegisterUjmwServiceEndpoint` registers the service as DI singleton **per contract type**: two modules with the same contract (e.g. FUSE `ISchemaProvider`) share one instance -> every `/{module}/api/v1/store/GetSchemaRoot` answers with the schema registered last (also the User Management!). Needs a keyed registration per route. Demo workaround: module-specific schema contracts |
| B-10 | Proposal: a file store module for all products on top of `IAfsRepository` (AbstractFileSystem), with permissions per record; today every module registers its own endpoint | step 6.3-5 |
| B-12 | `ModuleRegistrar.GetPortfolioDescription` always returns the portfolio `default`, also when the requested one exists (`_PortfoliosPerName["default"]`) | Z4.1, `/Test.portfolio.json` answers "U-Shell Demo" |
| B-13 | `ModuleRegistrar.GetPortfolioIndex` is a fixed list with one entry "Default" (`//TODO: reicht nicht`); the right entries (`_PortfolioEntries`: title, url, tags from the meta attributes) are built in `ModuleRegistrar.Init` but never used | Z4.1 / Z5 |
| B-14 | Portfolio files are read once at the start from the output directory (`FileBasedProductDefinitionProvider`, `_PortfoliosPerName`): a portfolio saved at runtime (designer) is never seen; proposal: a file based provider that rereads (or watches) a configurable folder | Z4.1 |
| B-11 | `ciDescriptionUrl` of a portfolio never reaches the browser: `FileBasedProductDefinitionProvider` copies only title, logos, modules and landing workspace, `ProductDefinition` has no field for it. Also lost: `LegalContactMdUrl`, `UserAgreementMdUrl`, `UserAgreementVersion`, `ApplicationScope` of the file | Z2 check, running host answers `null` |

## Step 6 - CommonComponents: improve, customizing, new components (2026-12-19, in progress)

Plan agreed with the user (order: 6.0 -> 6.1 -> G1..G9 -> 6.3). Per group: inventory + proposal ->
**user decision** -> implementation with tests, playground and showcase page -> browser check -> review/commit -> skills.

Decisions (user, 2026-12-19):
- Look: Fluent-like default. Several selectable look presets if feasible (proposal: 4 presets that differ only
  in tokens - colors, radius, density, shadows, borders, font; neutral preset names, the inspiration is only
  documented). Primary color always configurable, default blue. Dark mode everywhere.
- **Compatibility is very important:** refactor freely (names, signatures), but keep the old components/names
  as thin shells that forward to the new implementation, in clearly marked deprecated places
  (`src/_deprecated/**`, "deprecated" in file names). Existing modules must not break. Paths that consumers
  deep-import (CtExpert: ~35 `dist/esm|cjs/...` imports) keep a re-export file at the old path marked `@deprecated`.
- Icons: `lucide-react` allowed (G9), old icon names stay as aliases.
- int64 in number inputs: as is (number, string only beyond 2^53).
- Schema editor: removed (the real one is SmartStandards/FUSE-fx.ModelDesigner).

### 6.0 Clean-up (done, committed CC `613c636`)
Removed: `components/schema-editor/**` (+ its playground section), empty `shell-layout/tailwind.config.ts`,
`components/UShellLayout.tsx` (counter demo), `data/GenericFuseFxRepositoryConnector.ts` (empty),
`shell-layout/MenuBuilder.tsx` (copy of the shell's), `ComponentFactory.tsx`.
Exported: `EntitySchemaService`, `IDataSourceManagerWidget`, `ObjectGraphDataSource(+Manager)`,
`EntityTableModule`, report contracts/connector/local repository, `ReportDonutChart`, `getReportColor`.
Still unreachable (19 files) - decided in their groups: `ModalOld` (G2), `Table/*`, `Table2`, `ResizableTable`,
`ResizeableTable`, `StringFilter` (G5), `dashboard/*` (G8), `FuseDatasource` + `FuseConnector` (G7, legacy FUSE
access), `PowerIcon`, `FolderIdcon`, `ClipboardIcon`, `HomeIcon` (G9), `UtilityFunctions` (debug hooks, G1).

### 6.1 Design foundation & customizing (done, committed CC `01f4799`)
Agreed concept (user, 2026-12-19): 4 looks + primary color + density + dark mode; 3 ways to configure
(CSS, product CI description, user in the shell settings). Skill: `ushell-design-guidelines`.
- CC `src/styles/theme.css` = token NAMES only (`@theme inline` -> CSS variables): semantic colors (`surface`,
  `fg-muted`, `primary`, `danger-subtle`, ...), sizes (`h-control`, `rounded-panel`, `shadow-overlay`, ...),
  helpers `ushell-input`, `ushell-focus`; all legacy tokens (`content*`, `prim1..11`, `bg1..14`, `menu*`, ...) mapped
  onto the new values (they follow look and mode now).
- CC `src/styles/looks.css` (new, `dist/looks.css`) = the VALUES: looks `business` (default), `dense`, `minimal`,
  `soft`; `--ushell-primary` (default `#0f6cbd`) with derived shades via `color-mix`; density; status colors;
  light/dark resolution, also for nested scopes. Imported only by the page (shell, playground, all-in-one CSS),
  never by module bundles -> modules always follow the shell (verified: module bundle contains no values).
- CC `src/theming/UShellTheme.ts`: `applyUShellTheme`, `getAppliedUShellTheme`, `resolveUShellTheme`, `ushellLooks`,
  `ushellPrimaryColors`, `UShellCiDescription` (+ 6 tests). `ShellSettings` got `look`, `density`, `primaryColor`.
- Shell settings menu (cog wheel): look, primary color (8 proposals + free color), density, reset; hidden when the
  CI description says `allowUserCustomizing: false`. `ShellLayout` prop `ciDescription`.
- Shell: `PortfolioLoader.loadCiDescription` loads the portfolio's `ciDescriptionUrl` (relative to the portfolio,
  logos relative to the CI file; errors only warn); CI logo wins over the portfolio logo.
- Fixed on the way: Tailwind-3 `bg-opacity-*`/`text-opacity-*` leftovers (Tailwind 4 ignores them): the dropdown
  click catcher painted the whole page black, modal backdrops were opaque, the modal header red; the vertical shell
  layout forced `white-space: nowrap` onto all widget content (texts did not wrap).
- DemoApp showcase: new page "Theme" (all 4 looks side by side with primary color, density and dark preview, token list).
- Browser check: settings menu, look/color/density switching, persistence, dark mode, theme page, depot pages - no
  console errors.
- Not yet migrated: the components themselves still use legacy/palette classes -> done group by group in 6.2.
### 6.2 G1 basics (done, committed CC `a264313`)
Decisions (user, 2026-12-20): old style props stay accepted but deprecated (the look decides; explicit values still
override); full control list in G1; `@floating-ui/react` added (`@tippyjs/react` still needed by
`_Atoms/AnchoredToast.tsx` -> remove in G2).
- New `src/controls/` (exported from the index): Button, IconButton, Spinner, MenuButton (+MenuList), SplitButton,
  Popover, Tooltip, FormField (+useFormFieldContext/useControlA11y), TextInput, TextArea, NumberInput
  (parseLocaleNumber/formatLocaleNumber), DateInput (toDateInputValue), Checkbox, Switch, RadioGroup, Select;
  helpers `cx`, `controlSizeClassName`, `inputFrameClassName`. 20 tests.
- Deprecated shells with unchanged props: `_Atoms/DropdownSelect` -> Select, `_Atoms/DropdownButton` -> Popover,
  `_Atoms/MultiButton` -> SplitButton, `_Atoms/Tooltip` + `Tooltip2` -> controls/Tooltip (also `targetId` mode).
- Legacy inputs: `getInputStyleClassName` uses tokens; internal `styleType = 0` defaults removed (InputField family,
  EntityForm*, UForm*, EntityTable `formStyleType`, Guifad templates) -> guifad forms follow the look.
- Still own implementation: `DropdownMultiSelect` (handle API, show-only-selected, value separator) - restyled only;
  becomes a shell over `Select` when G6/G7 touch it.
- ShellLayout also sets the color mode on `<html>` (portal lists/menus/tooltips were light in dark mode).
- Developer documentation (`npm run demo`, port 3010; `npm run demo:build` -> `dist-demo/`, static, hash routing):
  `src/demo/docs/` (docsKit, pages per component, examples with `#region`s shown as source, props tables,
  guidelines, keyboard tables, theme bar). Old playground pages are listed as "legacy" and migrate group by group;
  the old overview stays under `#/playground`.
- DemoApp showcase: "Inputs & Selection" starts with the new controls.
- Checks: CC typecheck, 152 tests, build, demo:build; shell tsc, 46 tests, prod build and both modules against a
  packed CC 2.0.0; browser: docs pages (select search/multiple, menu keyboard, theming), guifad form with lookup in
  the DemoApp (dark), showcase - no console errors.
- Known, unchanged: F-13 (decimal InputField with unit shows only the unit) - G6.
### 6.2 G2 overlays and feedback (done, committed CC `2528832`)
- New controls (`src/controls/`, exported from the index): `Dialog` (sizes small..xlarge/full/auto, title,
  description, footer, dismissible, closeOnBackdrop, role alertdialog, initialFocusRef/[data-autofocus]),
  `Drawer` (left/right, 3 sizes), `confirmDialog()` (Promise<boolean>, danger focuses Cancel),
  `showToast`/`dismissToast`/`ToastView` (levels info/success/warning/danger, title, one action, pause on hover,
  max 5), `Alert`, `ProgressBar` (indeterminate animation `animate-progress-indeterminate` in theme.css),
  `StatusIcon`. Shared `modalLayer.ts`: stack (Escape closes only the top layer, ignored when an inner control
  handled it), own focus trap (no inert/aria-hidden - portal lists/menus/popovers inside dialogs keep working),
  focus return, scroll lock. 15 tests.
- Deprecated shells with unchanged props: `_Atoms/Modal3` (= index `Modal`), `_deprecated/ModalOld`,
  `_deprecated/Modal2Old` (moved, now exported), `_Molecules/Dialog` (showDialog/showDialog2; the component is the
  new Dialog which accepts `buttons`/`onResult` and positions), `_Molecules/Notification` (showNotification,
  showNotification1, Notification -> showToast/ToastView). Behaviour changes: Escape answers 'Cancel' in legacy
  dialogs with a Cancel button; toasts 4 s / errors 8 s.
- `AnchoredToast` on @floating-ui; `@tippyjs/react` removed. GlobalElementsContainer no longer paints a background
  wrapper around global elements.
- F-14 was already fixed in step 5 (C-60); notifications now use the toast look.
- Docs: pages Dialog, Drawer (Overlays), Toast, Alert, ProgressBar (Feedback), migration table extended.
  DemoApp showcase "Overlays & Feedback" starts with the new controls.
- Checks: CC typecheck, 167 tests, build, demo:build; shell tsc, 46 tests, build and both modules against a packed
  CC 2.0.0; browser: dialog with select inside (Escape order, focus return), confirm, toasts (dark), alert,
  progress; DemoApp: legacy Modal, showDialog2 (Escape -> Cancel), showNotification - no console errors.
### 6.2 G3 navigation (done, committed CC `d8f2d89`)

- New controls in `src/controls/`: `Tabs`, `NavMenu`, `Accordion`, `Breadcrumb`, `SearchInput`, `Pagination` (+ `pageList`);
  tests in `controls/navigation.test.tsx`; docs section "Navigation" (TreeView moved there, status stable).
- Shells with former props: `_Organisms/TabControl` (+TabControl1 unchanged), `_Molecules/VerticalMenu`, `HorizontalMenu`
  (via `toNavMenuItems` / `expandedIdsOf` / `applyExpandedIds` in `_Molecules/Menu.tsx`), `_Molecules/Accordion`
  (re-export of the new Accordion), `SearchBar` (SearchInput, searches on Enter and blur).
- Shell layout: `VerticalMenu` / `HorizontalMenu` (shell menu) on NavMenu with the ShellMenuState (collapse state stays
  in the stored menu state, filtering does not change it), `MenuSearchBar` on SearchInput, `AppBreadcrumb` on Breadcrumb,
  `TopBarTabs` on the TabControl shell. C-76 (keyboard in menus and tabs) is done.
- `TreeView` rebuilt in `controls/TreeView` (selection, checkboxes, lazy loading, filter, row actions, keyboard);
  it accepts the former props; `_Molecules/TreeView` (+ `TreeView1`) is the deprecated path (deep-imported by the BFF
  UserManagement module). CtExpert is a dead project (user, 2026-12-20) and no reason to keep old code. `AccordionMenu`: tokens.
- Docs rule (user, 2026-12-20): every docs page shows all variants, sizes, states and options of its component.
  All G1-G3 pages were expanded. Fixed on the way: TextInput clear button (uncontrolled), TextArea maxRows
  (uncontrolled), DateInput Date objects for month/datetime-local. Open gaps found while documenting (for G6 forms):
  MenuButton without aria-label passthrough (fixed in G4), Button without link support (href/as),
  Switch without invalid/required, Drawer without a `dismissible` option.
- Behaviour changes: legacy SubMenus expand inline (no flyout); closing the only open Accordion section does not open the
  next one; SearchBar placeholder "Search".

### 6.2 G4 layout (done, committed c36b490)

- New controls in `src/controls/`: `Card`, `Toolbar` (overflow menu measured with an invisible copy + ResizeObserver,
  priority high/normal/low, roving arrow keys), `PageHeader`, `SplitPane` + `ResizeHandle` (WAI-ARIA window splitter),
  `Divider`, `EmptyState`, `Skeleton` (`LayoutBits.tsx`); tests in `controls/layout.test.tsx`; docs section "Layout"
  (all variants) incl. a new MultiPanelLayout page (old examples kept under Legacy components).
- `MultiPanelLayout` modernized in place (API unchanged): tokens, buttons with names for tabs and arrows, splitters with
  keyboard resizing (from the set size, the panel animates), token context menu. guifad side panels use it, so they
  follow; Kanban stays for G8.
- `MenuButton` passes `aria-label` / `title` (gap from G3 closed).
- Showcase "Navigation & Layout": section "Design system layout".

### 6.2 G5 table - plan (user, 2026-12-20)

The value of CC lies in binding data sources (FUSE-fx) easily. G5 in three parts, each reviewed and committed:
- **G5a `DataTable`** (presentational, knows no data source) - done, committed CC `2491b77`.
- **G5b FUSE binding:** `columnsFromSchema(entitySchema, entityLayout?)` (FieldSchema/FieldLayout -> columns:
  types, `systemInternal` hidden, `identityLabel` first, known value ranges as text, lookups resolved via
  `getEntityRefs`, `filterable`), column filters that build valid FUSE expressions (operator table of the
  contract: text contains `>=`, starts `|*`, ends `*|`, ranges for numbers/dates, choices as OR subtree / `in`;
  column filters combined with AND, nothing dropped), `useDataSourceTable(dataSource, options)` (no react-query,
  server paging/sorting/count, search, parent filter, fixed filter), `DataSourceTable` (one-line binding).
  Docs section "Binding data" (guide "Bind a FUSE-fx repository", examples on `LocalStoreDataSource`, operator
  table), showcase page against the depot backend. **ModuleBase** (user OK): optional `IDataSource.count?` and
  `getRecordsBySearchExpression?` (FUSE `Count`, `GetEntitiesBySearchExpression`); the table uses them when
  present, otherwise the filter path.
- **G5c migration:** `EntityTable` (same props) on `DataSourceTable`; `Table` (path kept, deep-imported by the BFF
  UserManagement) and `PreviewTable` / `ReportTable` on `DataTable`; `Table2`, both `ResizableTable` and
  `components/Table/*` as shells in `_deprecated` (user: shells, not deleted); browser check of guifad in depot
  and todo and the BFF UserManagement via the old path.
- Decisions: names `DataTable` / `useDataSourceTable` / `DataSourceTable`; no inline cell editing in G5 (own
  component in 6.3; mass update via `Massupdate` in G6), no virtualization (FUSE pages on the server), grouping
  and sum rows belong to the "grouped table" of 6.3.

### 6.2 G5a DataTable (done, committed CC `2491b77`)

- `src/controls/DataTable.tsx` + pure model `src/controls/dataTableModel.ts` (values and paths, formatting by
  column type via Intl, compare/sort with empty values last, `nextSorting`, paging, tree flattening,
  `childrenFromFlatList` / `rootsOfFlatList`, column arrangement and moving). Controlled or uncontrolled sorting,
  paging, selection and expansion; `total` = server paging, `manualSorting` = server sorting.
- Keyboard: WAI-ARIA grid (treegrid with `getChildren`), roving tabindex over cells incl. header; header keys
  Enter/Space sort, Alt+arrows resize, Alt+Shift+arrows move, Alt+Down opens the column filter. Interactive content
  in cells has tabIndex -1 (one tab stop); `MenuButton` got a `tabIndex` prop for that.
- Clicks inside a portaled popover bubble through React to the header: the filter wrapper stops them (else sorting).
- Tests `controls/dataTable.test.tsx` (18). Docs page "DataTable" (section "Data", 25 examples).
- Fixed on the way: a width in `className` of the input controls was ignored (frame `w-full` won) ->
  `withOwnWidth()` in `controlStyles.ts`; `Pagination` page size choice too wide, label wrapped.

### 6.2 G5b FUSE binding (done, committed CC `90e72cf`, ModuleBase `f95b3b4`)

- `src/binding/`: `schemaColumns.tsx` (`columnsFromSchema`: FUSE type -> column type, identity label first,
  `systemInternal` hidden unless named, guid primary key hidden by default, labels from FieldLayout or
  `beautifyPascalCase`, order from `include` / `tableFields`, known values and `dropdownStaticEntries` as labels
  and choice filter, lookup foreign keys (relation by `foreignKeyIndexName` = index or field name) render the label
  of the referenced record, header = `foreignNavigationName`; values via `getValue` (PascalCase schema, camelCase
  JSON)); `columnFilters.ts` (ColumnFilterValue -> FUSE expression after the operator table, JSON values, date-only
  `to` = `<` next day, choice with null = OR sub tree, columns combined with AND); `ColumnFilterEditor.tsx`;
  `useDataSourceTable.tsx` (plain effects with a stale-request guard - no react-query dependency; lookup label
  cache per entity, unresolvable keys remembered; search: `filter` mode = contains on the search fields (OR),
  `backend` = `getRecordsBySearchExpression` alone, `auto` = backend only when `supportsSearchExpressions` and no
  other filter; an emptied page jumps to the last page); `DataSourceTable.tsx` (toolbar: own content, search,
  chips with "Clear all"; column chooser on by default).
- Search fields: string fields with `filterable == 2`, the identity label or in an index; fallback all visible
  strings. `filterable` is a hint only: it never disables a column filter (usually 0 in FUSE models).
- **ModuleBase 1.1.0** (compatible minor): optional `IDataSource.count?`, `getCapabilities?` (new
  `IDataSourceCapabilities`: canRead/canUpdate/canAdd/canDelete/supportsMassupdate/supportsKeyUpdate/
  supportsSearchExpressions - added in addition to the agreed two, needed for the 'auto' search) and
  `getRecordsBySearchExpression?`. CC requires `^1.1.0`. **Publish order: ModuleBase 1.1.0 before CC 2.0.0.**
- FUSE data sources implement the new members (Route: `${name}/Count|GetCapabilities|GetEntitiesBySearchExpression|
  CountBySearchExpression`; Body: same methods with entityName; Method: `Get${name}Count` only).
- Fixed on the way: `LocalStoreDataSource.getEntityRefs` ignored filter/sorting/paging; the client filter ignored
  `<` / `>` and compared dates as text.
- Tests `binding/binding.test.tsx` (15) + 2 in `LogicUtils.test.ts`. Docs section "Binding data" (guide, DataSourceTable
  with 18 examples on a local demo database, useDataSourceTable, operators). Showcase page "Data binding (FUSE-fx)"
  against the depot repositories (the showcase declares no datastore; the shell's data sources are global).
- Browser check against the real FUSE backend: Kind (enum) and Amount filters, chips, search, lookup filter
  Nationality (`in` over keys), sorting, accounts of the selected person (fixed filter); no console errors.

### 6.2 In between: page navigation for the docs (done, uncommitted - waiting for review)

- User request: long docs pages need a navigation of their sections. New control `TableOfContents`
  (`src/controls/TableOfContents.tsx`, Navigation group) + hook `useTableOfContents` + `collectTocItems`.
- Scroll spy measures heading positions against the scroll area (offset 48px), the end of the page marks the last
  section unless the user just jumped to a visible one; a jump keeps its section until smooth scrolling stopped.
  Scrolls only its own scroll area (scrollIntoView would move every ancestor). Links are real `#id` links with
  click handling (the docs use hash routing: no hash update by default).
- Docs: `DocPage` renders the TOC (sticky aside from `xl`, MenuButton "On this page" below); `Section` ids are slugs,
  example headings `<section>--<example>`; example previews are `data-toc-ignore`.
- Tests `controls/tableOfContents.test.tsx` (6). Docs page "TableOfContents" (7 examples).
- Planned for G5c (user agreed): a modern `FilterBuilder` (AND/OR groups, nesting, negation, typed values from the
  schema) as "advanced filter" of `DataSourceTable`, `QueryLibrary` on top of it, `LogicalExpressionEditor` /
  `LogicalExpressionTree` as shells in `_deprecated` (EntityTable and ReportEditor use them).

### 6.2 G5c part 1 - FilterBuilder (2026-12-20, done - waiting for review)
- `src/binding/filterModel.ts`: tree model (`FilterGroup` {matchAll, negate, items} / `FilterCondition`), operators
  per field kind (`operatorsOf`), `filterGroupToExpression` (incomplete conditions left out, single-condition groups
  flattened, choice/lookup with one value -> `==`, several -> `in`, `!=` on a list -> AND of `!=`, contains `>=`,
  starts `|*`, ends `*|`, empty `== null`) and back (`expressionToFilterGroup`, also raw/old values),
  `filterFieldsOf`, `describeExpression`. Yes/no columns are `boolean` fields (operator "is").
- `FilterBuilder.tsx`: groups (All/Any radio group, Not, + Condition, + Group up to `maxDepth`), rows (field,
  operator, typed value incl. lookup search via `lookupOptionsLoader`), controlled/uncontrolled, onChange reports
  incomplete/condition counts.
- `SavedFilters.tsx`: storage `QueryLib_<entity>` (QueryLibrary format kept: `{name: LogicalExpression[]}`).
- `DataSourceTable` / `useDataSourceTable`: `advancedFilter`, `defaultAdvancedFilter`, `savedFilters`; draft in a
  popover, Apply/Clear/Cancel, chip with lookup labels (labels also resolved for keys not on the page).
- Tests: `filterBuilder.test.tsx` (8) + 1 in `binding.test.tsx`; CC 247 tests. Docs pages FilterBuilder (6
  examples), SavedFilters; DataSourceTable example "Advanced filter and saved filters". Showcase "Data binding":
  persons with advanced filter and saved filters (browser: Nationality in Austria/France = 3, Not = 37, total 40,
  against the real FUSE backend; no console errors).
- Follow-up (user: the former guifad allowed several filters as tags): advanced filters are a list -
  "Filter" adds one (popover "New filter", "Add" disabled until complete), each filter is a chip
  ("Filter n", click = edit with "Remove"/"Apply", x = remove), all combined with AND. Hook: `advancedFilters`,
  `add/update/remove/setAdvancedFilters`, `advancedFilterDescriptions`, option `defaultAdvancedFilters` (the
  single-filter API of part 1 was replaced, it was never published). `SavedFilters`: `current` takes a list,
  `onApply(parts, name)` returns the parts (one chip each, as the QueryLibrary tags). CC 248 tests; docs
  checked in the browser (edit chip, new filter, chips, no console errors).

### 6.2 G5c part 2 (table migration) - uncommitted

- `EntityTable` (+ `EntityTable1`) on `DataSourceTable`, same props. Toolbar: New / Copy / Delete (confirmDialog,
  toasts), Export menu (raw / table as CSV / TSV, with the current expression and sorting), `toolbarItems`, tree
  toggle (`isParent`), parent filter toggle; "Filter" + saved filters (`enableQueryEditor`), search
  (`enableSearch`, mode 'filter'). Filters persist in `filterByEntityName` as before (old universal search
  entries dropped). Custom columns (`TableColumn`) via `legacyColumnsToDataTable`; their `renderFilter`
  expressions become part of the fixed filter. `tableFields` order incl. custom columns (unlisted ones hidden,
  as before). `reloadTriggerObject` by identity -> reload. No react-query anymore in EntityTable.
- `Table` (path kept for the BFF UserManagement deep import) = deprecated shell on `DataTable`: TableColumn ->
  DataTableColumn, client / server sorting (`onSortingParamsChange` = server), server paging only with
  `pagingParams` + `onPagingParamsChange`, `useClientFilter`, `renderFilter` panels, `expandableRowProps`,
  `isParent` tree, legacy row ids, `rowHeight` -> density, fills the parent height.
- `_deprecated`: LogicalExpressionEditor / Tree / RelationEditor / FilterTag / FilterTagBar (FilterBuilder,
  fields via `legacyFilterFields`), QueryLibrary (SavedFilters), Table2 (Table shell), ResizableTable x2
  (DataTable), `Table/*` building blocks + hooks (moved unchanged, unused). ReportEditor imports the shells.
- `PreviewTable`, `ReportTable` render DataTable directly. `DataSourceTable`: `isParent` / `showTree`
  (`flatTree`), toolbar wraps in narrow tables. `columnsFromSchema`: no grouping for keys / identities.
- Tests: EntityTable 8 (rewritten for the new UI + stored filters, commands, custom columns, parent filter),
  Table shell 5, LogicalExpressionTree shell 1; CC 252 tests, typecheck, build, docs build green. Showcase and
  Todo: tsc + build against the packed 2.0.0 (shell not reinstalled: it uses none of the changed APIs).
- Browser (shell :3000 with the CC sources, real depot backend): persons table, selection -> relations,
  Accounts with parent filter (1) and without (40, person labels), todo table + details, BFF UserManagement
  users (EntityTable), showcase "Data & Tables" (legacy Table: height, ctrl multi selection), docs trees;
  no console errors. Found and fixed on the way: render loop (onStateChange), ids with thousands separator,
  legacy Table overflowing its parent, guifad toolbar wrapping in narrow panels.
- Open: DateTime columns show date + time (the former table showed the date only) - for G7 (guifad).

### 6.2 G6 forms - plan (decided 2026-12-20)

- Three parts with own review: G6a controls and shells, G6b `DataSourceForm` / `useDataSourceForm` /
  `fieldsFromSchema`, G6c guifad forms on DataSourceForm (+ legacy shells) and mass update.
- Decisions: names `DataSourceForm`, `useDataSourceForm`, `fieldsFromSchema`, `LookupSelect`; ModuleBase 1.1.0
  gets optional mass update members (`massupdateByKeys?`, `massupdate?` by filter); DateTime shows no time at
  00:00, layout `showTimePortion: false` = date only; F-19: issue text for FUSE-fx in `external-issues/` (no change
  in FUSE-fx).

### 6.2 G6a (controls and shells) - committed (CC d57be5c, Docs 5b8ead6)

- New: `LookupSelect` (binding: getEntityRefs, open-time loading, server search with delay, "Load more", labels
  of unloaded selected keys via `in` on the single key, fixed filter, onCreateNew, multiple + copyPaste),
  `CheckboxGroup`, `controls/clipboard.ts` (`copyToClipboard`, `splitValueList`).
- Select (multiple): `copyPaste` / `valueSeparator`, `showSelectedOnlyToggle`, status line (aria-live).
- Gaps closed: Button `href` (link), Switch `invalid` / `required`, Drawer `dismissible`.
- Shells: `DropdownMultiSelect` (Select; same props + handle), `MultiSelect` (CheckboxGroup), `MultiSelectFilter`
  (CheckboxGroup + Button). `InputField` / `GuidInputField` render TextInput / TextArea / Button / IconButton
  (TextInput / TextArea got deprecated `legacyStyleType` / `legacyBgClassName`). Paths unchanged (only the
  index exports them; no deep imports by modules). BoolInputField was already on Select (DropdownSelect).
- Dates: datetime at 00:00 shows the date only; `columnsFromSchema` honors the field layout date/time portions.
- F-13 confirmed fixed (showcase: "4250.5 EUR", test in InputField.test.tsx).
- Tests: 270 (18 new: `controls/forms.controls.test.tsx`, `binding/lookupSelect.test.tsx`); typecheck, build,
  docs build green; Todo + Showcase tsc/build against the packed 2.0.0. Browser: docs LookupSelect (labels,
  paging 5/10/64, server search, fixed filter, create new), CheckboxGroup, legacy InputField page, showcase
  Inputs (shell), depot person form; no console errors.
- Next: G6b.

### 6.2 G6b (DataSourceForm) - committed (CC 671ac58, DemoApp c64464d, Docs 6c99700)

- New in `src/binding/`: `schemaFields.ts` (`fieldsFromSchema`: kind per FUSE type / layout / known values /
  lookups, required = schema OR layout true, setability flags 1/2, keys never updatable, hides identities,
  systemInternal and parent keys; `sectionsFromLayout`: groups, columns, remaining "General";
  `validateFieldValue`; `propertyKeyOf` camelCase/PascalCase), `useDataSourceForm.tsx`, `SchemaFieldControl.tsx`,
  `DataSourceForm.tsx`; tests `dataSourceForm.test.tsx` (11).
- getRecord gets the raw key for single key entities (FUSE `getPrimaryKeyExpression` serializes the value).
- Read-only date times at 00:00 show the date only; editable ones keep the time input.
- Docs: pages DataSourceForm (20 examples, local "Contact" entity with all kinds) and useDataSourceForm.
  Showcase "Data binding": form of the selected person + "New person" against depot (load, save, table reload
  checked in the browser; test change reverted).
- Observed (F-19 family): the depot Person schema reports no field as required (non-nullable DateOfBirth too),
  so an empty "Create" passes client validation and the server rejects the DTO - the form shows the server
  error above the fields; fix belongs to FUSE-fx (see `external-issues/`).
- Tests 281, typecheck, build, docs build green; Todo + Showcase against the packed 2.0.0.
- Next: G6c (guifad forms on DataSourceForm, legacy shells, mass update).

### 6.2 G6c (guifad forms, legacy shells, mass update) - committed (ModuleBase d70dd6a, CC 694a39a, DemoApp 8a32494, Docs 9db48d3)

- guifad `EntityForm` / `EntityForm1` / `EntityFormInner` / `EntityFormModal`: same props, now on
  `useDataSourceForm` + `DataSourceForm` (sections, lookups, validation, server errors). Kept: dirty / setDirty,
  onSaved with the saved record, top toolbar (toolbarItems, discard, edit, save, Ctrl+S) / bottom (Cancel / Ok),
  type selection for several data sources (new records only), unit of work. Style props ignored.
  `EntityFormInner` stays controlled (writes into the given entity, onChange, onValidationChanged);
  `convertNumberInput` kept.
- Unit of work: only unsaved edits are stored (`editingEntity`, `editingIsCreation`), cleared after save /
  discard, restored only for the same record (key) - before, a new record in guifad showed the values of the
  last viewed record (found in the browser, test added).
- `useDataSourceForm`: option `isNew` for a given record (insert, setability on creation).
- Shells in `src/_deprecated/`: `UForm`, `UForm1` (InputField already on the new controls), `EntityFormGroup`,
  `LookUpSelect` (now over `LookupSelect`); the old paths in `guifad/_Molecules` re-export them.
- Mass update: ModuleBase `IDataSource.massupdateByKeys?` / `massupdate?` (1.1.0, unpublished); FUSE route and
  body data sources implement them (`MassupdateByKeys`, `Massupdate`); `schemaFields`: `settableOnBatchUpdate`
  (flag 4); `MassEditDialog` + `massUpdateRecords` (bulk with `supportsMassupdate`, else record by record with
  progress and failure count; scope "all records of the filter" only with bulk); `DataSourceTable`
  `massEdit` / `massEditFields` ("Edit selected", toast, reload).
- `DateInput` datetime-local / month: strings from servers (7 fraction digits, `Z` / offset) were rejected by
  the input and showed empty (BFF user dialog: Created / Last Logon) - new `toDateTimeInputValue`, tests.
- Docs: page "Mass edit" (6 examples, props, guidelines). Showcase "Data binding": "Edit selected" on the
  accounts.
- **F-28 (FUSE-fx):** `EfRepository.MassupdateByKeys` (also `MassupdateBySearchExpression` /
  `MassupdateByLinqFilter`) sets the `JsonElement` values of `fields` without conversion -> exception over UJMW.
  depot reports `SupportsMassupdate`, so "Edit selected" in the showcase shows the server error (nothing
  changed). Issue text in `external-issues/`; FUSE-fx unchanged.
- Checks: tests 291, typecheck, build, docs build green; Todo + Showcase tsc/build against the packed 2.0.0
  (+ ModuleBase 1.1.0). Browser: docs Mass edit (all examples), legacy EntityForm page; shell: depot person form
  edit + save (server checked, reverted), todo new record (empty, validation, discard), BFF user dialog
  (timestamps, cancel), showcase mass edit dialog; no console errors.
- Next: G7 (guifad: templates, structure navigation, relations).

### 6.2 G7 plan (guifad, user decisions 2026-12-20)

- Reference: the GuiFAD section of Vodi's Patterns (<http://vodi.de/VodisPatterns/>, anatomy 2025); **it wins
  over the existing implementation**. Summary in own words: skill reference
  `skills/ushell-common-components/guifad-spec.md`.
- G7a anatomy + navigation, G7b search list + details, G7c relations (1:1 / 1:0..1, lookups, referrers); review
  after each part.
- Decisions: (1) guifad lists select by click / Shift / Ctrl, no checkboxes (DataTable keeps checkbox selection
  as an option); (2) referrer nodes open a new use case via `enterRecord`, without host they dive; (3) lookups:
  combobox up to 50 entries, `[...]` search dialog above, threshold overridable in the layout; (4) spec
  summary as skill reference; (5) order G7a -> G7b -> G7c.

### 6.2 G7a (guifad anatomy and navigation) - committed (CC a0e11c7, Docs d894260)

- `Guifad1` (engine behind `Guifad`, `GuifadFuse`, `GuifadModule`) rebuilt after the 2025 anatomy, same props:
  two-line breadcrumbs, side panel (`SplitPane`, collapsible, width stored) with the tabs Structure / Stack, main
  panel with 🔎 search list / ▥ details and "Back to Search List".
- New parts in `components/guifad/navigation/` (exported): `GuifadBreadcrumbs`, `GuifadStructureTree`
  (⚫ anchor, 🗀 1:N, 🗎 1:1; click = side panel only, double click / Enter = dive), `GuifadMiniDetails`
  (read-only, layout tableFields), `GuifadSubItemsList` (few columns, no insert / delete / filter, double click
  dives), `GuifadStack`, `guifadModel` (`subEntitiesOf`, `typeLabelOf`, `recordLabelOf`).
- Diving: breadcrumbs grow, the sub entity becomes the root, details of the first child (or of the double
  clicked row; none: empty search list); parent filter on. Ascending restores the level (current record,
  view, side panel node, parent filter) - kept in the unit of work (`guifadHistory`, ...), read compatible.
- Stack: neighbors with the parent filter (loaded by guifad, also when the search list is not shown), replaced by
  the result set of the search list; a click makes an entry current and follows its parents (`getParentKey`).
- Unsaved changes block diving, ascending and the stack (reason as tooltip); leaving the details asks.
- `EntityTable`: `parentFilterActive` / `onParentFilterChange` (controlled), `onRecordsLoaded`.
- `TreeView`: `onActivate` (double click / Enter; Space still selects). `DataSourceService.getParentKey`; index
  exports `getParentFilter`, `getParentKey`, `setParentId`.
- Shells in `src/_deprecated/guifad/`: `StructureNavigation`, `StructureNavigation2000`,
  `EntityStructureControl`, `SidePanelTabControl`, `SidePanelSecondary` and the guifad `Breadcrumb`; old paths
  re-export. `PreviewTable` stays (already on DataTable).
- Docs: page "Guifad" (5 engine examples, 5 parts with all states, props, keyboard, guidelines) with its own
  demo database (Customer 1:N Order 1:N OrderLine, Customer 1:1 Profile, Country lookup); the former examples
  remain as "Guifad (former examples)".
- Not yet (G7b): click / Shift / Ctrl selection without checkboxes, current vs. selected highlight, dummy rows
  "No items exist." / "Only 1 item allowed here.", insert with type drop-down, Escape back to the list. 1:1 nodes
  show the mini details of the child; embedding and 1:0..1 checkboxes come in G7c.
- Checks: tests 297 (6 new for the engine), typecheck, build, docs build green; Todo + Showcase tsc/build against
  the packed 2.0.0. Browser: docs page (dive, stack, ascend, parts), shell depot Person -> Addresses (dive,
  stack, ascend); no console errors.

### 6.2 G7b (guifad search list and details) - committed (CC 378e65c, Docs a3b6b93)

- `DataTable`: `selectionStyle='row'` (no checkbox column; click / Ctrl / Shift like a file explorer, ↑ ↓ select
  the next row, Shift extends) and `activeStyle='strong'` (current row inverted, selected rows subtle).
- `EntityTable` (guifad list): `selectionStyle` default 'row' (user decision: no checkboxes in guifad lists;
  'checkbox' still possible), current row strong when exactly one row is selected; dummy rows "No items
  exist." / "Only 1 item allowed here." (`maxRecords={1}`, insert blocked when reached); with several
  `dataSourcesForm` the insert button is a menu of the types and `onCreateRecord(type)`; a host without current
  record no longer clears the selection (multi-selection in guifad). `EntityTable1` exported.
- `Guifad1`: levels reached over a 1:1 relation (`ObjectGraphNode.relationKind`) limit the list to one record
  (while the parent filter is on); typed insert; details pseudo-modal - Escape goes back to the search list (not
  from popups; asks when dirty). Main panel is a named region (was a second `main` landmark).
- BFF user management and todo tables now select by row as well (EntityTable default).
- Docs: DataTable "Row selection (GuiFAD lists)" and "activeStyle='strong'" + props; Guifad page: section
  "Search list" (empty, 1:1, insert with type) and keyboard rows.
- Checks: tests 303 (6 new), typecheck, build, docs build green; Todo + Showcase tsc/build against the packed
  2.0.0. Browser: docs (selection, multi-selection, arrows, Escape with a real key press, 1:1, typed insert),
  shell depot (row selection, Shift range -> no current, details, Escape), BFF users table; no console errors.
- Next: G7c (1:1 embedded / 1:0..1 checkbox, lookups with [...] search dialog, referrer nodes).

### 6.2 G7c (guifad relations) - committed (CC 1c83f88, Docs 6b9049a)

- Follow-up (user feedback; committed CC 6da36be, Docs fa4fc90): embedded groups sit directly below the fields inside the form scroll area
  (`EntityForm` `children`), before they were pushed below the full-height form.

- Entity layout (optional, JSON-compatible): `embeddedRelations` (navigation or entity names of 1:1 / 1:0..1
  sub entities embedded in the details; leaf entities only, a sub entity with own sub entities stays a 🗎 node)
  and `lookupDialogThreshold` (default 50).
- Embedded: `GuifadEmbeddedSubEntity` - a group with a checkbox in its label (checked = exists); checking creates
  a new child with the parent key (saved with Create), unchecking deletes after a confirmation (a new unsaved one is
  just discarded). Unsaved embedded changes block diving / breadcrumbs like the main form; leaving asks.
- Lookups: `LookupField` (combobox; above the threshold a [...] button with a search list dialog; open link when the
  entity can be administrated) used by `SchemaFieldControl`, so by `DataSourceForm` and the guifad details.
  `RecordUiProvider` carries `openRecord` / `canOpenRecord` / `lookupDialogThreshold`; guifad provides it,
  open links only with a host `enterRecord` (the record is loaded and handed to the host).
- Referrers: `subEntitiesOf` adds the entities referring to a lookup entity (`kind: 'referrer'`, italic and a
  dashed folder icon, tooltip "Referring records"); the side panel lists them; a row double click opens the record
  via `enterRecord`, without host it dives; the folder double click dives.
- Gap: the variable-type combobox "(None)" for 1:0..1 of several types needs typed sub types (inheritance) in the
  schema - not covered. FUSE-fx schema has no flag for "foreign optional", so 1:1 and 1:0..1 look the same: both
  are shown with the checkbox (proposal for FUSE-fx if the distinction is needed).
- Docs: Guifad page sections "Relations" (embedded, referrers, enterRecord with a sales rep lookup of 80 entries)
  and "Lookups" (few, many, dialogThreshold, open link) + props (entity layout, LookupField, RecordUiProvider);
  demo DB `docs-guifad-2` with SalesRep (80) as lookup of Order.
- Checks: tests 310 (7 new), typecheck, build, docs build green; Todo + Showcase tsc/build against the packed
  2.0.0. Browser: docs (embedded: create a profile; referrers; [...] dialog choose by double click; open link),
  shell depot person details, BFF users; no console errors.

### 6.2 G8 plan (reports, charts, kanban, dashboard; user decisions 2026-12-20)

- G8a charts, G8b reports, G8c kanban + dashboard; a review by the user after each part.
- Decisions: (1) ApexCharts removed (was not exported, no shells), recharts 2 -> 3; (2) reports are evaluated in the
  browser (`DataSourceReportService`, at most 10,000 records, option, visible note when not all were loaded);
  (3) the user can arrange and resize dashboard cards, stored; (4) issue text for the FUSE-fx report service in
  `external-issues/`, FUSE-fx unchanged; (5) report "Favorites" stored in the browser, "New Folder" dropped
  (folders come from the field "Folder").
- To do in G8b: `ReportChartEditor` shows "avg" for existing values, changes have no effect, `min` is labeled
  "Max"; `ReportEditor` uses the deprecated LogicalExpressionTree (-> `FilterBuilder`); Favorites / New Folder do
  nothing; `ReportServiceConnector.generateReport` swallows errors. Stored `horizontal: true` means upright columns
  (recharts layout name): keep the stored meaning, relabel it in the editor.

### 6.2 G8a (charts) - committed 2026-12-21 (CC `34d6825`, DemoApp `9be8653`, Docs `0f6171f`)

- `src/charts`: `chartModel` (colors, formats, round axis values, pie slices), `ChartFrame` (title, legend, states,
  table view), `CartesianCharts`, `PieChart`, `StatTile`; exported from the index.
- Tokens `--us-chart-1..8`, light and dark, validated with the dataviz palette validator on white and all dark
  surfaces: no failure; light 2-5 have less than 3:1 contrast to white, so the table view / value labels stay.
- Plot rows hold the values by position: recharts reads keys as paths, "sum(a.b)" would be empty.
- Reports: `ReportChartView` maps a report result to the charts, `getReportSeries` finds the value columns over all
  rows. Eight old chart files (Apex and recharts 2) deleted; `ReportDonutChart`, `getReportColor` are shells.
- `styled-components` was only imported by a leftover line in two `_deprecated/guifad` files (line removed).
- Docs: section "Charts" (overview, StatTile, BarChart, LineChart, AreaChart, PieChart), tokens page; showcase page
  "Charts".

### 6.2 G8b (reports) - committed 2026-12-21 (CC `77e94a2`, DemoApp `6886f2a`, Docs `675ae81`)

- `components/report/reportEvaluation.ts` groups and aggregates records; rows have the format of the FUSE-fx report
  service plus period keys (`month(BookingDate)`), gaps between periods are filled with 0.
- `DataSourceReportService` (pages of 1000, sorted by key, cap 10,000, 30 s cache), `DataSourceChart` in `binding`.
- `ReportManager`, `ReportEditor`, `ReportExplorer`, `ReportResultViewer` rebuilt; same props and stored format.
  All points of the G8b to-do list above are done. Old stored values that cannot be parsed stay untouched.
- `multiAxis` and `stacked` of a report are documented as without effect.
- Docs: `DataSourceChart`, `ReportManager` (section "Charts and reports"); showcase page "Reports".

### 6.2 Navigation of the docs site - committed 2026-12-21 (CC `9ad1d0d`, ReactFrontend `aef4444`, Docs `c602cae`)

- 83 pages were one list. Now `docsAreas.ts` (areas and their groups), `docsEntries.tsx` (pages), `docsIndex.ts`
  (search index, read from the source of the pages), `DocsSearch.tsx` (Ctrl+K).
- `docsIndex.test.ts` fails when a page has no area or no summary. All search targets were checked in the browser.
- Found on the way: `GuifadFuse` rendered an Error object when the backend was not reachable (fixed, with test).
- Found on the way: the own JavaScript minifier of webpack 5.114 (default, no longer terser) breaks our production
  bundles: empty page, no error, in the shell and in the static docs. Both use terser now
  (`minimizer-webpack-plugin`, comes with webpack). A successful build is not enough: open the production bundle
  (`npx webpack serve --mode production --env localLibs --port 3015`). The DemoApp modules still use the default;
  their bundles run in the shell, which provides react.

### 6.2 G8c (kanban, dashboard) - reviewed and committed 2026-12-21

- `src/boards`: `KanbanBoard` (superset of the former props), `kanbanModel` (order, `placeCard`: only the cards that
  must change get a new priority), `Dashboard`, `dashboardModel` (layout = order, size, hidden; plain JSON).
- `binding/DataSourceKanban`: columns from known values, yes / no, lookup or occurring values; moves are saved one
  after the other with `entityUpdateMethod`, then reloaded; a refused move goes back with a toast.
- Shells: `components/card-board/_Organisms/KanbanBoard` (re-export), `components/dashboard/_Templates/Dashboard`
  (maps `data` to the new one). `BoardCard` / `CardData` are unused and deprecated.
- Docs: area "Charts & boards", group "Boards"; the former kanban page is in "Old examples" (same link). Showcase
  page "Boards" (todos by priority, depot dashboard).
- Found on the way (shell, fixed with test): `DatasourceManager.appendEntitySchema` kept the known value ranges of the
  first datastore only; enums of all other modules showed numbers.
- Checks: 364 CC tests, 47 shell tests, builds and docs build green. Browser: keyboard move saved and moved back
  (todos), dashboard add / resize / move / reset.
- The browser tool cannot drop with native drag and drop (also not on a bare test element): test with dispatched
  `DragEvent`s, and by hand.

### 6.2 G9 (icons) - reviewed and committed 2026-12-21

- `src/icons`: `Icon`, `iconSet` (150 icons in 7 groups, drawings of `lucide-react`), `iconAliases` (Font Awesome,
  PrimeIcons, former `getIcon` names), `iconRegistry` (`registerIcons`; on `globalThis`, shared by shell and modules).
- All own drawings in controls, guifad, reports and shell are replaced. The files in `_Icons` are deprecated shells
  (`legacyIcon`) with their former props and units.
- Shell: `iconKey` in the menu; `iconName` of the usecase, otherwise of the workspace, in the workspace tabs
  ("modal" is still a marker, no icon). `TabItem.icon` in CC.
- Size: about 12 kB compressed for the whole set; modules get it from the shell.
- `lucide-react` is a new dependency of CC. Installing it needs the local ModuleBase tgz until 1.1.0 is published.
- Docs: Components > Basics > Icon (search, click copies the name). Showcase: page "Theme".
- Found on the way (not caused by G9, fixed): the side menu covered the content. The stylesheet of a module comes after
  the one of the shell; its `.fixed` beat `lg:static`. The menu uses `max-lg:fixed` now.

### 6.3 New components for administrative software (user selects/prioritizes; spec first)

Selected by the user on 2026-12-21, in this order (numbers of the proposal list). Per component: spec, OK, build with
FUSE-fx binding where it makes sense, docs, showcase, tests, review.

| Order | No. | Component | Status |
|---|---|---|---|
| 1 | 4 | Business inputs: amount with currency, percent, IBAN, tax id, period, month/year, time/duration | done (2026-12-21) |
| 2 | 3 | Wizard: steps with validation, saved intermediate state, summary | done (2026-12-21) |
| 3 | 5 | File upload and document list with preview (PDF, images) | done (2026-12-21) |
| 4 | 9 | Import assistant for CSV/Excel: map columns, show errors, take over (uses the wizard) | done (2026-12-21) |
| 5 | 10 | Calendar and timeline | done (2026-12-21) |
| 6 | 6 | History and comparison of changes: who, when, old -> new | moved to `BACKLOG.md` (decision of the user, 2026-12-21) |

All others are in `BACKLOG.md`.

#### 6.3-5 Files and documents - reviewed and committed 2026-12-21

- `src/files`: `FileInput` (form value, no upload), `FileUpload` / `useFileUpload` / `FileDropZone`, `DocumentList`,
  `FilePreview`, `DataSourceDocuments` (documents of a record), `AfsDocuments` (a folder without database).
- Contents go through the interface `FileStore` (upload, download, delete): `createAfsFileStore` (`IAfsRepository` over
  UJMW), `createHttpFileStore`, `createMemoryFileStore` (tests, docs).
- AbstractFileSystem (github.com/KornSW/AbstractFileSystem, 2.5.0) is applicable: `IAfsRepository` is transportable over
  UJMW as it is. CC contains only an own TypeScript client. The packages are GPL-3.0-only, CC is MIT: only the server
  side references them.
- Deviation from the approved spec: the contents are in a folder, only the records are in LocalDB. The repository for
  databases (`AfsDbRepository`) is commented out in AbstractFileSystem.
- Demo: module `depot`, entity `PersonDocument`, endpoint `depot/api/v1/files` (`DocumentFiles.cs`: allowed types, 25 MB,
  no overwriting). Showcase page "Files & Documents".
- Checked against the real server: upload in several blocks, umlauts, preview of a PDF, text and picture, rename,
  properties, delete, refused type and size (no rest of the file stays).
- Fixed on the way: `LocalStoreDataSource` ignored delete calls with a list of keys; times of the database arrived
  without UTC mark in the demo.
- Open: guifad shows the relation "Documents" as a normal table (no upload there). The endpoint has no permission per
  record: who may call it can read every file whose key is known or listed.
- Hints for the author of AbstractFileSystem: an upload that is never completed stays locked until the restart;
  `AfsLocalRepository.GetCapabilities` does not report `CanUpdateAttributes` although it works; `GetOriginIdentity`
  tells the path on the server.

#### 6.3-5b File explorer - reviewed and committed 2026-12-21

- Wish of the user after 6.3-5: `AfsExplorer` (`src/files`): folder tree (loaded when opened), files of the open folder
  (`AfsDocuments`), new folder, delete empty folders, move files by drag and drop or "Move to…".
- Folders are the value range of the attribute `Directory`; moving = `updateAttributes` with another `Directory`.
- Not included: renaming and moving folders (not part of the interface), several sources in one tree (server:
  `AfsAggregationPipe`), selecting several files. The AFS-Explorer of AbstractFileSystem is an own application (GPL).
- `useFileUpload` has a `context`: uploads go on when the folder changes and stay in the folder they were started in.
- Demo: the endpoint does not list, move or rename the files of records (folder "Person") any more. Reading and deleting
  still work with the key (it contains a random GUID); there is still no permission per record.
- Checked against the real server; the drag with a mouse only with simulated events (the test tool misses the target).

#### 6.3-5c: `AfsExplorer` version 2 (2026-12-21)

- Goal of the user: at least equal to the AFS-Explorer of the AbstractFileSystem repo. Added: multiple selection (Ctrl, Shift,
  frame, checkboxes), folders in the list, rename/move/copy/delete of folders, clipboard (also files of the OS), Ctrl while
  dragging = copy, search below the open folder, context menus, shortcuts, back/forward, path input, status bar,
  replace / keep both / skip, progress + cancel. Left out: mounting sources, "Open with".
- `IAfsRepository` has neither copy nor folder rename: folders are moved file by file, copies go through the browser
  (scan first, then files, then remove the emptied folders; skipped files keep their folder). Wish for the
  AbstractFileSystem: own methods for copying and for renaming/moving folders.
- All change requests for the AbstractFileSystem (14 points, most checked against 2.5.0):
  `external-issues/AbstractFileSystem_change-requests.md`.
- Replacing never deletes first: the old file gets a temporary name, is deleted after the new one is stored, otherwise renamed back.
- Dialogs and menus are rendered outside of the region element: React events bubble through portals, F2/Del/Ctrl+V of
  a dialog would reach the explorer.
- Uploads keep their target per file (`useFileUpload.add(files, context)`); one refresh for all uploads finished within 250 ms.
- Testing: jsdom has no DragEvent (`ctrlKey` has to be defined on the event); injecting files into the hidden input without
  the Upload button uses the last chosen folder.

#### 6.3-10 Calendar and timeline - reviewed and committed 2026-12-21

- `src/calendar`: `calendarModel.ts` (dates as wall time, lanes, conflicts, header; no React), `useEntryEditing.ts` (mouse
  and keyboard for both), `Calendar`, `Timeline`; `src/binding`: `useCalendarRecords.tsx` (filter of the visible time,
  categories, form, undo), `DataSourceCalendar`, `DataSourceTimeline`, `useOptimisticUpdates.ts` (taken out of
  `DataSourceKanban`).
- Decisions of the user: built without a library; recurring appointments only as single records; a move is saved at once,
  with "Undo" in the message, and goes back when the server refuses.
- No conversion between all-day and timed entries by dragging: in the form. In the timeline moving changes days only.
  With a finger the page scrolls, entries are changed in the form.
- Not included: Outlook, reminders, dependencies between bars, time zones per entry, virtual rows (200 are loaded).
- F-19 again: a new record needs `defaultValues` for values the server does not accept empty (todo: Priority, Done, CreatedAt).
- A module bundle is copied into the host by `dotnet build`: after a rebuild of only the module, stop the host and build.
- Checks: CC 499 and shell 47 tests, builds, docs; showcase page "Calendar & Timeline" against the real server (move by
  mouse and keyboard, undo, create, delete; database compared, no test data left).

#### 6.3-9 Import assistant - reviewed and committed 2026-12-21

- `src/import`: `readTable` (`tableFile.ts` CSV, `xlsx.ts` own reader for values of .xlsx, no library), `importModel.ts`
  (columns, formats, checks, repeated and existing rows; no React), `ImportWizard`, `DataSourceImport` (`importBinding.ts`:
  references and existing records over FUSE filters).
- Decisions of the user: own Excel reader instead of a library; existing records are skipped, changing them is an option;
  rows are stored one by one and go on after errors, "all or nothing" only with an own function (`saveRows`).
- Numbers and dates that can be read in two ways are asked. Repeated rows: skipped with key fields, asked without them.
  Records without changes are not stored again.
- The insert of FUSE is `AddOrUpdate`: with the primary key in the file existing records are always looked up first.
- References are matched by label, key, then the fields of the free text search (indexed or `filterable == 2`).
- `createRecordOf` (new record with start values) is shared by form and import.
- Not included: .xls, Excel export, several entities per file, import on the server.
- Rebuilding: stop host AND shell before packing (locked DLL, broken webpack cache).
- Checks: CC 467 and shell 47 tests, builds; two workbooks written by ClosedXML; docs and showcase page "Import" in the
  browser against the real server (insert, change, database compared, test persons deleted).

#### 6.3-3 Wizard - reviewed and committed 2026-12-21

- `src/wizard`: `useWizard` (logic), `Wizard` (view), `WizardSummary`, `DataSourceWizard` on top of `useDataSourceForm`;
  `controls/Stepper`.
- Decisions of the user: the stepper leads to visited steps (option `navigation='free'`); the progress is a plain object
  for the unit of work, `storageKey` for the browser is off by default; no declarative wizard for `module.json` yet
  (steps are plain objects with field names, so it can be added).
- New form option `fieldApplies`: fields of steps that do not apply are not checked and saved with their former value.
- Finding: the shell stores the unit of work in the local storage, unencrypted. Documented; same privacy as `storageKey`.
- Fixed on the way: a required lookup of a new record had the value 0 and counted as filled.
- Not included: several entities in one transaction (own service in `onFinish`).

#### 6.3-4 Business inputs - reviewed and committed 2026-12-21

- `src/controls`: `businessValues.ts` (read, check, format; no React), `ParsedInput` (internal base: free typing, format
  when left, error text only after leaving), eight inputs on top. `PeriodInput` uses two native date inputs.
- Decisions of the user: percent stored as 19 (option 0.19), duration in minutes only, a wrong IBAN / tax ID prevents
  saving (option `warn`).
- A text that cannot be read stays visible and is delivered as NaN (numbers) or as typed (time, month), so that forms
  block it. It is never replaced by the old value.
- `FormField` shows the text a control reports (`useFieldReport`), an own `error` wins.
- `valueFormat` in `FieldLayout` (`src/binding/valueFormats.ts`): forms, Guifad, mass edit and tables. Period end and
  currency are combined with their partner field only when both can be changed at the same time.
- `formatDuration` was already exported by the charts (milliseconds): ours are `parseMinutes` / `formatMinutes`.
- Checks: 391 CC tests, 47 shell tests, builds, docs, showcase page "Inputs & Selection" in the browser.

## Additions Z1-Z3 (plan approved by the user on 2026-12-21)

Order: Z1 -> Z2 -> Z3, because the designer can only offer modules and templates that exist.

| Step | Topic | Status |
|---|---|---|
| Z1.1 | Base: widget registry, parameter descriptions, events -> commands; modules table, form, guifad; "double click opens a tab" | done (2026-12-21) |
| Z1.2 | Further standard modules: list with detail; kanban, calendar, timeline; chart, reports, dashboard; wizard, import; documents, file explorer; markdown, external page, start page with tiles | done |
| Z2 | Page templates (classic, menu bar, areas, icon bar, two columns, focus), options breadcrumb / menu search / page navigation / footer, two or three new looks | done (2026-12-21) |
| Z3.1 | `ushell-designer` (React project next to `ushell-ts`): CRUD interface for descriptions, local JSON file service, frame | done (2026-12-21) |
| Z3.2 | Portfolio editor with preview | done (2026-12-21) |
| Z3.3 | Module editor: workspaces, menu, commands, modules with parameters, layouts of tables and forms, links | done (2026-12-21) |
| Z3.4 | Undo, checks (missing targets), JSON view, starting templates | done (2026-12-22) |

## Additions Z4-Z5 (plan approved by the user on 2026-12-22)

| Step | Topic | Status |
|---|---|---|
| Z4.1 | DemoApp: folder `Descriptions` delivered as it is on the disk (portfolios with the sign-in of the server, portfolio index, modules, CI) | done (2026-12-22) |
| Z4.2 | DemoApp: file service of the designer (`/api/files`) on that folder; designer build under `/designer/` hosted by the DemoApp | done (2026-12-22) |
| Z5 | Portfolio chooser as CC standard module (`portfolio-chooser`), switching portfolios in the shell (`.json` named twice today) | done (2026-12-22) |
| Z4.3 | ModelDesigner (own repo, own branch): logic out of the WinForms app into a library, HTTP API, frontend without WebView2, base path, `AddModelDesigner`/`UseModelDesigner` with the paths of the host; option: generated project uses the in-memory `LocalRepository` (fusefx-repositorycontract) instead of EF | done (2026-12-22) |
| Z4.4 | DemoApp: new domain project (inventory) whose model is built with the hosted ModelDesigner | moved to V5 |

## Connecting the components V1-V5 (plan section "Verbindung der Komponenten", approved by the user on 2026-12-22)

Goal of the user: a Web API project with the BFF plus a project for the own logic; start in a designer mode (one
app, only the BFF is started, with portfolio designer and model designer as menu entries); the model designer
writes the model and its code into the logic project; the portfolio designer edits the portfolios and modules
(as files of the own project) and binds the generated data stores; started normally, the shell shows the designed
portfolio.

| Step | Topic | Status |
|---|---|---|
| V1 | PortfolioDescription: `IPortfolioRepository` (the `DesignerStore` of the designer in .NET), `FilePortfolioRepository`, `FilePortfolioService` (live), `portfolioTags` | done, waiting for review (2026-12-22) |
| V2 | UniversalBFF (new branch `modernization`): option "Rapid Development Portfolio" - file repo/service from V1, designer interface, builds of both designers and of the new shell embedded, portfolio with both designers as menu entries (pages in a workspace) | open |
| V3 | ModelDesigner in the BFF: scan the projects of the solution, choose the target project, generate several stores (EF, SQL, in-memory), the BFF chooses which one is used | open |
| V4 | Portfolio designer: offer the generated data stores as data sources | open |
| V5 | DemoApp on this path; inventory project as the run through it (was Z4.4) | open |

Decisions of the user (2026-12-22):
- Z4.4 moves to V5.
- UniversalBFF may now be changed, on a new branch `modernization` (from `kornsw-master`); the DemoApp gets it as
  locally packed NuGet packages in a git-ignored folder.
- The portfolio repo is the .NET counterpart of `DesignerStore`; the files are plain files in a folder of the own
  project (resources cannot be written).
- Only the BFF is started: it serves both designers (pages in a workspace are fine; both stay standalone apps;
  module federation is optional).
- Consequence: the preview of the portfolio designer uses the new shell served by the BFF, not the dev shell on 3000.

Decisions of the user (2026-12-22):
- "Local repo of FUSE" means the in-memory `LocalRepository` of fusefx-repositorycontract.
- Builds of designer and ModelDesigner come into the DemoApp by a build script into a git-ignored folder (later: BFF).
- The preview of the hosted designer uses the dev shell on port 3000 (the NuGet bundle 3.2 has no preview mode).
- Order: Z4.1, Z4.2, Z5, Z4.3, Z4.4. Google sign-in postponed.

### V1 (2026-12-22): portfolio repository and file-based portfolio service - waiting for review

Repo UShell.PortfolioDescription (.NET only).
- `PortfolioDescription/IPortfolioRepository.cs` (shared, also net48): interface + `DescriptionFile`,
  `DescriptionFileInfo` (+ `KindOf`), `DescriptionFileKind`, `PortfolioRepositoryError` (400/404/409),
  `PortfolioRepositoryException`.
- `PortfolioHosting.Mvc/FilePortfolioRepository.cs`: C# port of `ushell-designer/server/fileStore.js` (same as the
  first try in `UShell.DemoApp/.../DesignerHosting.cs`).
- `PortfolioHosting.Mvc/FilePortfolioService.cs`: `IPortfolioService` on a folder, read on every call (fixes B-12 to
  B-14 for hosts that use it); typed like every portfolio service (the C# classes know all fields of the js types,
  checked; missing fields are delivered with the C# defaults, as with the other services); the index reads title and
  tags as they are in the file (no class defaults like the title 'Web-Frontend'). Controller unchanged.
- First draft had an `IPortfolioJsonSource` (controller sends the stored JSON); dropped on request of the user (the
  service alone does the work).
- New field `portfolioTags` (C# `PortfolioDescription.PortfolioTags`, js `portfolioTags`): tags for the index.
- Tests: `FilePortfolioTests` (5: repo create/save/versions/conflicts, rename/trash/pictures, refused paths, service
  live/index/names/modules, controller over TestServer). Test project: TestHost 10.0.0 (8.0.0 fails on net10 with
  System.Text.Json output), framework reference ASP.NET Core.
- Builds: net10, net8, net48 (shared code is C# 7.3-safe). There is no net6 project (folder `PortfolioHosting.Mvc.net6.0`
  holds only `obj`).
- Found, not changed: `PortfolioExtensionsTests.LoadAggregatedModuleDescription_HandlesHttpErrorAndInvalidJson` fails
  already on the last commit (expects 1 workspace, gets 2).

### Z4.3 (2026-12-22): ModelDesigner as library and hosted - committed

Repo `F:\dev\SmartStandards\FUSE-fx.ModelDesigner`, branch `modernization` (from `master`; `.github/` there is not ours).
- New `FUSE-fx.ModelDesigner.Core` (net10.0): `ModelDesignerService` (the logic of `SchemaEditor.cs`, per instance),
  `ModelDesignerSettings` (+ `FromFile`, enum as text, relative paths), `DataStoreKind.InMemory` (generates
  `{Schema}InMemoryDataStore : InMemoryDataStore, I{Schema}DataStore`, no DbContext / EF store),
  `AddModelDesigner` / `UseModelDesigner` (frontend folder below a base path, `api/model` GET/PUT with versions,
  `api/generate-code`, `api/model-from-code`; loopback + localhost only, header `X-ModelDesigner`). README.
- WinForms app: `SchemaEditorService` is a wrapper with the same static members (reads `GenerationSettings.json`).
- Frontend `js/schema-editor`: `bl/HttpModelHost.ts`; `App.tsx` uses it without WebView2 (load at start, save with
  version, bar: file, kind of store, status, "Generate code", "Model from code"); WebView listener in an effect;
  `homepage: "."`, no `<base href="/">`; the committed `build/` is rebuilt (the WinForms app embeds it).
- "Local repo" (user): the C# package has no `LocalRepository`; its in-memory types are `InMemoryDataStore` /
  `InMemoryRepository` (System.Data.Fuse.Convenience) - used for the option.
- Checks: old vs. new generator on a sample model (inheritance, domain objects, relations, indices, both flag sets,
  code -> model) byte-identical; generated in-memory store compiled against FUSE-fx.RepositoryContract 3.0.2 and run
  (add + count + get) - needs `FUSE-fx.EntityAnnotations` at runtime (not a dependency of 3.0.2); test project
  `FUSE-fx.ModelDesigner.Core.Tests` (MSTest, TestServer) 5 tests; solution builds; browser on a probe host:
  `/modeldesigner/` loads, create entity, save, generate (3 files), reload shows the model.
- Seen, unchanged: after loading a saved model the editor shows the nodes at other screen positions than before
  (positions are saved; camera/board mapping of the editor).

### Z5 (2026-12-22): portfolio chooser - committed

- CC `src/modules/PortfolioChooserModule.tsx`: standard module `portfolio-chooser` (alias `portfolioChooser`, so it wins
  over the shell widget), parameters `title`, `description`, `indexUrl` (default `PortfolioIndex.json` next to
  `<meta name="portfolioLocation">`), `filterTags`, `searchFrom` (7); component `PortfolioChooser` (`entries`,
  `onChoose`, `current`) and helpers. Cards like the start page, tag filters as toggle rows (only values that still
  lead somewhere), search, current one marked (`aria-current`), loading / error with "Try again" / empty / no match
  with "Show all"; broken entries are skipped, an HTML answer counts as error. A choice is a link to
  `<base>?portfolio=<name>` (full start of the shell, new tab possible). 8 tests, docs page with 9 examples.
- Shell: `PortfolioLoader` strips `.json` from the portfolio name; `PortfolioSelector` (deprecated) wraps the new
  component; `PortfolioConnector` unused but kept. Designer: offers the module automatically (registry).
- Skills: standard-modules reference, declarative model, widget contract, design debt.
- Checks: CC 639 tests + typecheck, shell 78, designer 55, both typechecks against CC packed as 2.0.0 (version set only
  inside the archive); browser: docs page (filters, current, empty, error); a probe portfolio in `Descriptions` was
  listed by the DemoApp index and loaded by the shell 3000 (workspace needs sign-in, not done); probe removed.
- To do for the user: configure the default portfolio in the designer (workspace with a `portfolio-chooser` use case).

### Z4.2 (2026-12-22): designer hosted by the demo - committed

- `DemoApp.Host/DesignerHosting.cs`: `/designer/` serves `designer-dist` (from `build-designer.ps1`, git-ignored; a hint
  page when it is missing), `/designer/api/files` and `/designer/api/pictures` = the file interface of the designer's
  dev server in C# (same rules: versions = first 16 hex of SHA-1, 409 on create of an existing / stale version,
  `.trash`, skipped folders, depth 5, 5 MB), on the descriptions folder; loopback + localhost host only, changes need
  `X-UShell-Designer`.
- Designer: `store/apiBase.ts` (interface next to the page), production `publicPath: "auto"`; picture URLs too.
- Shell dev server: designer origins default `http://localhost:3020 http://localhost:5300`.
- Checked: page, redirect, list/create/409/save/stale 409/rename/delete over HTTP, bad paths, foreign host; a saved
  portfolio is delivered to the shell at once; browser: hosted designer opens `default.portfolio.json`, preview (dev
  shell 3000) shows the demo.

### Z4.1 (2026-12-22): descriptions folder of the demo - committed (DemoApp 59a73a5)

- `DemoApp.Host/DescriptionsFolder.cs` (middleware before UniversalBFF): `/{name}.portfolio.json` = file of
  `Descriptions/` + sign-in fields of the server answer (`primaryUiTokenSourceUid`, `authenticatedAccess`,
  `anonymousAccess`, `authTokenConfigs`; the rest of the answer is the portfolio `default`, B-12); module names
  `depot` -> `depot/module.json`; `/portfolioindex.json` from the folder (label = title, tags from `portfolioTags`);
  other `.json` and pictures of the folder read-only; safe paths (segments, no `..`, stays inside the folder).
- `default.portfolio.json` / `default.ci.json` moved to `Descriptions/`; the build copies the portfolios to the output
  root (UniversalBFF needs `default.portfolio.json` there). `PortfolioCiDescription` stays for files in the output
  directory (the user's own test files stay where they are).
- Checked over HTTP: index, merge with sign-in, CI, old files, server modules, path safety (falls through to the
  SPA), a portfolio created and changed at runtime counts at once; shell 3000 gets everything through its proxy.

Decisions of the user:
- The template (structure) stands in the CI description next to look and color; template and look are independent. Before
  Z2: check that UniversalBFF passes `ciDescriptionUrl` on.
- The portfolio decides the template; users can only switch it when the portfolio allows it.
- The designer takes entities and fields from the schema of the running data source, otherwise from a schema file;
  typing them is always possible.
- Review after Z1.1, then the other modules. Single inputs or buttons are no modules.
- The preview of the designer is the real shell in a frame, own modules are shown as placeholders.

### Z1.1 (2026-12-21)

- CC `src/modules`: registry `standardModules` with descriptions (parameters, events, outputs), modules `table`, `form`,
  `guifad`; `RecordDialog` taken out of the calendar binding; docs area "Standard modules" (tables of parameters and events
  come from the descriptions).
- Shell: registry instead of the `if` cascade (UB-17, UB-90), `WidgetHost` bound to its use case (UB-01, `closeUsecase`),
  `singletonActionkey` (UB-05, `usecaseInstances.ts`). Found and fixed on the way: modals were shown as tab too, tab titles
  did not follow the unit of work, wrong tab after closing, menu entry not marked after a reload.
- ModuleBase: optional `IWidgetHost.closeUsecase`.
- Demo: workspace "Customer Desk" in the depot module (`module.json` only).
- Reference for AI: `ushell-declarative-model/standard-modules.md`, generated from the registry.
- For Z3: the same layout is repeated per use case (table and form of an entity). A layout per entity in the module
  description would avoid it - decide before the module editor.
- Not checked: touch devices, composite keys against a real server, portfolios of other products.

### Z1.2 a (2026-12-21): list with detail, board, calendar, timeline

- CC `src/modules`: `list-detail`, `kanban`, `calendar`, `timeline`; shared `moduleRecords.tsx` (taken out of the table module),
  `planningParameters.ts`, `NestedModule.tsx` (a module inside another one, also the base for the dashboard), `registry.ts`.
- New parameter types for the designer: 'items' (with `items`), 'choices', 'range', 'value', 'module', 'moduleParameters'; `fieldOf`.
- `list-detail` hands its layout to the details: the repeated layout (see above) only remains between use cases.
- Demo: "Customer File", "Contract Timeline" (depot), "Board", "Calendar" (to-do), `module.json` only.
- Shell: changed `unitOfWorkDefaults` reach stored use cases (needed for the live preview of Z3 as well).
- Next: Z1.2 b chart, dashboard, reports; c wizard, import, documents, file explorer; d text/markdown, external page, start page with tiles.

### Z1.2 b (2026-12-21): chart, key figure, dashboard, reports

- CC `src/modules`: `chart`, `figure` (alias `kpi`), `dashboard`, `reports`; shared `analysis.tsx` (filter, format, records behind a
  value). The cards of the dashboard are standard modules (`NestedModule`, `ModuleInCardContext`), the arrangement stands in
  `viewState.layout` of the use case.
- New parameter types for the designer: 'object', 'groups', 'aggregates'; fields inside of them are checked against the schema.
- Reports take a layout now (`layout` of `DataSourceReportService`, `DataSourceChart`, the editors): labels, static values.
- Found and fixed on the way: a date without time counted as UTC in local filters; a click on a color of a split chart gave the
  filter of the whole group; "26.076,8 EUR" in key figures; tables ignored a start sorting by a field that is no column.
- Own reports of users are stored in their browser; storing them on a server needs an `IReportRepository` with backend (open).
- Demo: "Dashboard" and "Reports" in the depot module, `module.json` only.

### Z1.2 c (2026-12-21): assistant, import, documents, file explorer

- CC `src/modules`: `wizard` (alias `assistant`), `import`, `documents`, `files` (alias `file-explorer`); shared `fileModules.tsx`
  (service by name, upload rules, record of the documents from `fixedValues` by the relation of the schema).
- New parameter types for the designer: 'texts' (list of texts), 'service' (entry of `services`). Fields named inside of lists are
  checked now, for example those of the steps.
- The condition of a step is declarative (`when: { Field: value or list }`); more than equal values is not possible yet.
- Shell, found on the way: closing a use case that had just opened another tab led to the first tab; fixed tabs stored by a
  released shell never got changed start values.
- Demo: `services` in the `module.json` of the depot module, `PrimaryUiTokenSourceBinder.BindServices` (B-01 also concerns services);
  "New customer", "Import customers", "Files", documents in "Customer File".

### Z1.2 d (2026-12-21): start page, text, web page

- CC `src/modules`: `start-page` (alias `tiles`), `text` (alias `markdown`), `web-page` (alias `iframe`); shared `moduleAddress.ts`.
- New control `Markdown` with its own small parser (`markdownModel.ts`): no new dependency, creates elements and never HTML,
  only http, https, mailto and tel are links. Not supported: HTML, footnotes, reference links.
- New parameter types for the designer: 'command', 'url', 'markdown'.
- A tile with a number passes its filter to the command, so the opened list shows exactly the counted records.
- UniversalBFF answers unknown addresses with the shell: a wrong `url` of `web-page` showed the shell in itself again and again,
  the module stops that and names the address.
- Tiles cannot know whether the user may start their command, the host does not tell (open, for Z2 or Z3).
- Demo: "Start" (`landingWorkspaceName`), "Help", "API of the server" in the depot module, `module.json` only.
- Z1 is complete with this. Next: Z2 page templates (first check that UniversalBFF passes `ciDescriptionUrl` on).

### Z2 (2026-12-21): page templates - approved

- Check: UniversalBFF drops `ciDescriptionUrl` (B-11). Proposal: middleware in the demo host adds it, UniversalBFF unchanged.
- Six templates over the same menu (`ShellMenu`), the first level of `menuFolder` = area: `classic` (menu left), `menu-bar`
  (menus on top), `areas` (areas as tabs on top, menu of the area left), `icon-bar` (narrow icons left, menu flies out),
  `two-columns` (areas as icons left, their entries next to it), `focus` (only top bar, menu as overlay).
- Options for each: `breadcrumb`, `menuSearch`, `pageNavigation` (entries of the same folder as tabs above the page), `footer`.
  Narrow screens: always the menu as drawer.
- CI description: `template`, `templateOptions`, `allowTemplateChange` (default false). Without `template` everything stays as
  today, users can choose vertical or horizontal.
- `ShellLayout` stays the entrance; new `AppFrame` can be used without shell. A look still only changes token values.
- New looks: `modern` (dark navigation, large radii), `elegant` (warm, much space, serif headings), `vivid` (colored top bar).
- Steps: Z2.1 frame, classic, menu bar, areas, options; Z2.2 icon bar, two columns, focus, narrow screens; Z2.3 looks,
  choice in the settings, docs gallery with all templates and looks, demo.

### Z2.1 (2026-12-21): frame, classic, menu bar, areas, options - committed

- CC `src/frame`: `AppFrame`, `menuModel.ts` (path, pages, neighbours, filter), `MenuSearch`, `pageTemplates.ts`. It works on
  `NavMenuItem`; `TemplateShellLayout` translates the `ShellMenu`. The former layouts stay for CI descriptions without `template`.
- An area opens with the page shown there last (until the reload). The drawer for narrow screens is already part of the frame,
  it depends on the width of the frame, not of the window.
- `TopBarActions` separated from `TopBar`, used by both. `NavMenu` got `overflow`.
- Demo: `default.ci.json` with `areas`; `PortfolioCiDescription.cs` (B-11).
- `allowTemplateChange` comes with the choice in the settings (Z2.3).
- Committed 2026-12-21.

### Z2.2 (2026-12-21): icon bar, two columns, focus - committed

- `AreaRail` (areas as a vertical row, arrow keys, tooltips or labels, initials without icon). icon-bar: menu of the
  area over the page, Escape/click outside close it, focus goes back to the area. focus: drawer also on wide screens.
- `templateOptions.areaIcons`: folders of the portfolio are text only, the CI description gives them icons.
- Docs: own area "Page templates" in the top bar of the docs, overview with small previews of all templates.
- Committed 2026-12-21.

### Z2.3 (2026-12-21): looks modern, elegant, vivid, template choice, gallery - committed

- Looks change only token values. New tokens per look: heading font, panel padding, gap (a test checks that every
  look defines every value - nested looks would inherit missing ones). `modern`/`vivid` give the regions
  `data-ushell-region` (AppFrame) the values of a dark area; inline popups there (legacy `Dropdown`, `MenuSearch`)
  are `data-ushell-scope` and get the normal values back. Popover/Dialog use portals anyway.
- `allowTemplateChange`: `ShellSettings.template`, used only while the product allows it.
- Docs: page "Gallery" (one look all templates, one template all looks).
- Z2 complete, committed 2026-12-21.
- Decision of the user (2026-12-21) for Z3: layouts stay per use case in the ModuleDescription (the same entity may look
  different in different use cases). The designer avoids the repetition: a new use case starts with the layout of
  another use case of the same entity, or one generated from the schema; no shared layout per entity.

### Z3 (2026-12-21): designer `UShell.ReactFrontend/ushell-designer` - plan approved

- Same stack as the shell (React 18, TS, webpack, CommonComponents ^2.0.0), port 3020, uses `AppFrame` itself.
- Storage: `DesignerStore` interface; local dev server (`server/api.js`) on a folder (`--env folder=`), later a BFF.
  Saving keeps the style of the file (indent, line ends). Deleted files go to `.trash`.
- Preview (stage 2): the real shell in a frame; `ushell-ts` gets a preview mode that takes the draft by message, only
  when its configuration allows the designer origin. Own modules as placeholders, data from the real data sources.
- Stages: 1 frame + storage; 2 portfolio editor (all properties, CI with template/look pictures, live preview);
  3 module editor: use cases (standard module or own placeholder, parameter forms incl. layouts, start from another use
  case), use-case toolbar = commands with `menuOwnerUsecaseKey` (values like `unitOfWork://selectedKeys.0` offered,
  `usecase-action` not offered while the shell throws for it), workspaces (appearance, required scopes from the
  portfolio), static use case assignments, command targets as choice, overview where use cases land, data sources /
  datastores / services, all command fields; entities/fields from the running data source's schema, else a schema
  file, typing always possible; double click on a table row opens a use case with the row as input (new parameter of
  the table module); 4 undo/redo, checks (unknown workspace / scope / use case, unreachable use case), JSON view,
  starting templates.

### Sign-in of shell and designer (2026-12-22) - waiting for review

- Shell (committed, ReactFrontend d1b669d): `authentication/signIn.ts` (ways to sign in, sign-in requests of the
  user menu), `SignInPanel` (one way: the page of the server right away; several: a choice; pages that refuse
  frames: a popup window), `SignInDialog` (user menu), `LogonPage` (on a protected page); after signing in the
  start page with the full menu (before, the shell stayed on `/login`, the iframe was lost when the token arrived).
- Designer: the preview sends the token sources the server adds to the delivered portfolio
  (`ushell-preview-sign-in`, without secrets); the sign-in section of the portfolio shows them; checks warn about
  client secrets and signing keys in the portfolio; issue mode `OAUTH_IMPLICIT_FLOW` (also in
  UShell.PortfolioDescription js).
- Providers with a client secret (Google, ...) belong in the user management of UniversalBFF
  (`sec.OAuthProxyTargets`, needs an existing `TenantUid`; `IntrospectorParamsJson` is not evaluated, `{ }`).

### Z3.4 (2026-12-22): undo, checks, JSON view, templates - committed (ReactFrontend 5afeb42)

- Designer: undo / redo in `App.tsx` (history of texts per open file, steps after 800 ms pause, 200 at
  most; buttons and Ctrl+Z / Ctrl+Y outside of text fields); `checks/checks.ts` (`checkModule`,
  `checkPortfolio`) with `ChecksPanel` above the form, findings of modules lead to their place
  (`goRequest` of `ModuleForm`); `ListEditor` shows the selected entry as JSON; `store/templates.ts`
  with templates per kind, chosen in `NewFileDialog` (entity asked when needed).
- Workspaces of other modules: targets in the folder are fine, others are a warning (the server may
  deliver the module).
- Checked: designer 47 tests, typecheck; browser: module of the user (no findings), undo buttons, the
  template choice in "New file" (nothing created).

### Z3.3 (2026-12-21): module editor - committed (ReactFrontend 837ac5f, Docs 7f7cc31)

- Designer `src/module`: `ModuleForm` (tabs Overview, Workspaces, Use cases, Commands, Data), `moduleModel.ts`
  (place of a command from `menuFolder` + `menuOwnerUsecaseKey`, where use cases land, renaming keys with
  all references incl. nested `events` and `command` of dashboards / start pages, proposals for
  `mapDynamic`), `ParameterField` (editor per `ModuleParameterType` of the CC registry), `LayoutEditor`,
  `DynamicMapping`, `schemas.ts`. Shared: `forms/ListEditor`, `forms/JsonField`.
- Shell preview: `ushell-preview-schema` per data store (key, SchemaRoot) after loading it - the shell joins
  all modules into one, so the module itself is unknown there; the designer joins the stores of a module.
  `ushell-designer-show` navigates to a workspace path (pattern checked, keeps `?designerPreview`).
- Static assignments can be set on both sides: "Always there in" of a use case (several workspaces) and
  "Always there" of a workspace (with order and start values) - asked by the user.
- `targetWorkspacePath`: the shell does not read it; the command editor chooses `targetWorkspaceKey` (what
  the shell uses) and shows an existing `targetWorkspacePath` as "old" field. `usecase-action` is not
  offered for new commands, existing ones stay editable with a hint.
- Fields the shell does not evaluate (semantic, WarningToConfirm, iconKeyChecked, availability tags,
  locateAfterCommand, locationPriority, set-runtime-tag, navigate, datasources) are marked.
- Checked: designer 38 tests, shell 67, typecheck; browser: depot module (overview, use case form, events,
  link to the command, workspaces, data), schemas of depot/todo/usrmgmt stores arrive, "show" works.
- Not checked: the module editor together with the preview of the same folder (the module lives in
  `DemoApp.DepotManagement`, the designer of the demo serves `DemoApp.Host`); saving (nothing saved).

### Interim (2026-12-21): top bar of the shell - committed (CC 51951cf, ReactFrontend f724e43, Docs ea0094b)

- User decision: settings move into the avatar menu; appearance in a side panel; open use cases as a list with actions.
- CC: `UserMenu` (avatar with initials from `ShellMenu.user`, dark mode, "Appearance…" -> Drawer `AppearanceSettings`
  with pictures of templates and looks, sign in/out), `TopBarActions` with Popover + equal buttons (label, tooltip,
  badge, focus ring; one click switches menus; legacy `<button>` icons unwrapped). `SettingsDropdown` stays unused.
- CC looks.css: region colors per look element (`--usn-*`, `--ust-*`): the nearest look decides (pictures in other looks
  were colored by vivid/modern of the page).
- Shell: open use cases (icon, current marked, close one / all, live count via
  `WorkspaceManager.onUsecaseStatesChanged` - the count used to stay at the value of the last menu build), user name from claims (name, login, id
  only as second line). The icons `UserCircleIcon`, `UserPlusIcon`, `UserMinusIcon` of the shell are unused now (not
  deleted).

### Z3.2 (2026-12-21): portfolio and CI editor, preview - committed (CC 501f2a7, ReactFrontend 99cf366, Docs a13b477)

- Designer: "Form" / "JSON" per file. `PortfolioForm` (all properties of `PortfolioDescription`: application, CI url,
  module list with order, application scopes with known values and constraints, runtime tags, sign-in with
  `authenticatedAccess.primaryUiTokenSources`, token sources (`authTokenConfigs`, fields the shell does not read are
  marked, warning for `clientSecret`), anonymous access, legal), `CiForm` (template and look as radio cards with
  `PageTemplatePreview` in the chosen color, options, footer, area icons, color presets and picker, density, mode,
  customizing, logos with picture). Proposals from the folder (workspace, command, use case keys, CI and module files).
  Unknown properties stay; empty optional fields are removed.
- Shell preview mode (`ushell-ts/src/portfolio-handling/DesignerPreview.ts`): `?designerPreview` in a frame +
  `<meta name="designerOrigins">` (dev server: `http://localhost:3020`, `--env designer=`); messages
  `ushell-preview-ready` / `ushell-designer-draft`, only from the parent with an allowed origin. The draft (portfolio
  FILE) is laid over the portfolio the server delivers (UniversalBFF adds its sign-in and maps `depot` to
  `depot/module.json`); modules and CI of the draft are not loaded; user look/template settings are off.
- Designer server: `GET /api/pictures/<path>` (pictures of the folder, read only, CSP for SVG).
- CC: `PageTemplatePreview` exported (was a docs helper), docs example "Pictures of the templates".
- Checks: designer 29 tests, shell 62, CC tests, typecheck, docs build; browser against the DemoApp folder: CI
  template/look/color changes appear in the preview without saving, the user's `ShellSettings` unchanged.
- Open for Z3.3: module form; the preview restarts the shell in place for each change (open tabs may stay).

### Z3.1 (2026-12-21): frame and storage - done

- `server/fileStore.js` (list, read with version, write only with the read version or as new file, rename, delete into
  `.trash`, paths only inside the folder, only `.json`, no build folders, atomic write with fallback on Windows),
  `server/api.js` (localhost only, header `X-UShell-Designer` for changes, starter files for an empty `workspace`).
- UI: `AppFrame` classic, files by kind, JSON editor with line/column of errors, Save (Ctrl+S), Revert, Format (style of
  the file), Rename, Delete, unsaved marker, question before losing changes, conflict dialog. 16 tests.
- CommonComponents 2.0.0 and ModuleBase 1.1.0 are unpublished: installed with `--no-save` from the packed archives, no
  package-lock yet.

## Step 5 - CommonComponents review (2026-12-19, done - waiting for review)

Review of `src` (23k lines) in three parts (guifad, data layer, generic UI). Findings `C-xx`; status
`fixed` = done in step 5, `open` = still to do, `decide` = needs a user decision.
48 files are not reachable from `src/index.tsx` (e.g. `schema-editor/*`, `Table/*`, `Table2`,
`ResizableTable`, `dashboard/*`, `FuseConnector`, `ObjectGraphDataSource*` (reachable), ...) - **decide**,
nothing deleted yet.

DemoApp: module bundles copy `module.json` in an `afterEmit` hook (webpack warned about an asset outside
`output.path`). **After publishing CC 2.0.0:** `npm uninstall copy-webpack-plugin` in both module folders
(npm cannot resolve the tree before) and `npm install` (lockfile gets ushell-common-components).

Verification (step 5): CC typecheck 0 errors, Vitest 28 files / 126 tests, library build, playground build
(`npm run demo:build`); shell and both demo modules typecheck/build/tests against CC packed as 2.0.0;
browser against the DemoApp: depot list/detail/lookups/relations, todo (widget and table), showcase
(inputs, navigation, overlays) without console errors.
Found while testing and fixed: Count without filter is rejected by FUSE-fx (`countFilter`); FUSE schemas
have no FK indices -> `EntitySchemaService.getFields` falls back to the field of the same name;
`showDialog`/`showDialog2` default sizes (80% x 40%) were never applied and are no longer passed
(dialogs fit their content as before); Kanban playground demo used a stale state closure.
Notes for consumers: see the CC changelog (`Breaking Change:` lines of step 5). FUSE-fx: required
non-nullable DateTime (F-19) still to be reported there.

### Data layer (`src/data`, `src/utils`)
| ID | Finding | Status |
|---|---|---|
| C-01 | `crypto.randomUUID` only in secure contexts: dropdowns, tables, inputs, notifications crash on plain http (intranet) | fixed |
| C-02 | LocalStore delete kept ONLY the deleted record (`records = records.splice(...)`) | fixed |
| C-03 | LocalStoreDataSourceManager: all entity types shared one storage key | fixed |
| C-04 | new records without key were "identical" (insert overwrote the previous new record); `compareDeep` crashed on null, compared one-way | fixed |
| C-05 | composite keys: `entity(...)` called as function, keys named `key01`/`key11` vs `key_1` | fixed |
| C-06 | ObjectGraphDataSource: delete of unknown entity removed the last record; total = page length; ids sorted as text (duplicate ids); running numbers > 9 | fixed |
| C-07 | parent filter without parent key returns an empty filter -> all children of all parents shown; FK index name used as field name | fixed |
| C-08 | client sorting crashed for every type except exact `int32` and on null values | fixed |
| C-09 | client filtering: `negate` ignored, case-sensitive field names (match everything), string operators crash on null, missing arrays crash | fixed |
| C-10 | CSV export: loops up to 1000 pages against FUSE (`total` never 0); no quoting/escaping, formula injection, columns misaligned, fixed file name | fixed |
| C-11 | date-only values shift by one day (`toISOString` = UTC) in forms and `convertToString` | fixed |
| C-12 | int64 parsed to `BigInt` -> `JSON.stringify` throws on save; `parseInt` for decimals in `EntityFormInner` truncates 12.5 -> 12 | fixed |
| C-13 | `getErrors`: required number '' passes, `double` not numeric, case-sensitive range checks, 5 console.log per keystroke | fixed |
| C-14 | `getRecord` not implemented for route patterns 'method'/'route' | fixed |
| C-15 | entity refs: `total: 1000` hard-coded, `limit: 10` without paging (lookups cut at 10) | fixed |
| C-16 | `createServiceProxy` is "thenable" (`await proxy` posts `/Then` and hangs), symbol keys throw, empty bodies throw | fixed |
| C-17 | FuseConnector without fault handling (legacy, only used by `guifad/FuseDatasource`) | decide (legacy, only used by `guifad/FuseDatasource`, both unreachable from the index) |
| C-18 | delete returns the raw envelope (always truthy -> "Deletion successful" when nothing was deleted); insert swallowed faults (F-19) | fixed |
| C-19 | ObjectGraphDataSourceManager: missing schema not detected, logs of the whole graph | fixed |
| C-20 | `clone` truncates labels (`substring(0, marker.length)`), crashes on null label | fixed |
| C-21 | unguarded `JSON.parse` of persisted/external data (LocalStore, LocalWidgetHost, knownValues, filters) | fixed |
| C-22 | FuseDataStore: `init` hides the real error (401/500) behind 'no SchemaRoot'; static synchronous `getTokenMethod` shared by all stores of shell and modules, header `Authorization: null`; `post` mutates the caller's body; negative int64 | fixed |
| C-23 | LocalStore `getRecords` ignored filter/sort/paging and returned the internal array; `getEntityRefs` label 'hi'; insert resolved `undefined` | fixed |

### guifad
| ID | Finding | Status |
|---|---|---|
| C-30 | **F-20**: `EntityTable1` dropped `layoutDescription`/`classNameBgToolbar` when a QueryClient exists (always in the shell) -> tableFields, labels, layouts ignored; columns memo without layout | fixed |
| C-31 | new `QueryClient` on every render (cache lost, table remounts, reload on every click) | fixed (EntityTable, reports) |
| C-32 | displayLabel/displayLabelPlural never shown (breadcrumb, structure navigation) | fixed |
| C-33 | paging, column filters, hidden columns and saved queries leak across entities (same instance) | fixed |
| C-34 | Table row selection stored as index: wrong highlight after delete/paging/tree mode; double-click opens `records[i]` of the unfiltered list | fixed |
| C-35 | create modal rebuilds the new entity on every render (typed values lost) | fixed |
| C-36 | Guifad resets navigation on every parent render (`rootNode` literal); related record race without error handling; state mutation in updater | fixed |
| C-37 | universal search appends filters (AND of all searches), empty search keeps the filter | fixed |
| C-38 | page number not reset on page size/filter/sort change (empty pages) | fixed |
| C-39 | filter editor mutates the applied filter, delete without re-render | fixed |
| C-40 | EntityFormGroup: nested partitions without `fields` crash, lookups in nested columns lost | fixed |
| C-41 | known values crash without schema root, JSON.parse per cell | fixed |
| C-42 | booleans render empty, dates raw/1.1.1970 in tables | fixed |
| C-43 | EntityForm: unsaved edits (uow) never restored, wrong data source guessed; modal Ok skips validation | fixed |
| C-44 | delete/clone/export without error handling | fixed |
| C-45 | PreviewTable refetches on every render, races | fixed |
| C-46 | LookUpSelect capped at 200 refs, crash on null labels | fixed |
| C-47 | Table: resize uses unordered columns, expand state by index; tree mode O(n^2) per render and mutates records; console.log in hot paths | fixed |
| C-48 | **F-13** unit input showed no value (`toLocaleString`), `step` = number of decimals | fixed |
| C-49 | **F-19** insert faults swallowed (now thrown, callers notify); root cause in FUSE-fx schema (required=false for non-nullable DateTime) | CC part fixed, FUSE handoff |

### Generic UI (`_Atoms`, `_Molecules`, `_Organisms`, shell-layout, report)
| ID | Finding | Status |
|---|---|---|
| C-60 | **F-14** success notification red (unconditional `bg-red-400`); notifications overlap, no aria-live | fixed |
| C-61 | MultiPanelLayout crashes when tabs are moved/dragged (index out of range); one global storage key for all instances; empty side panels; context menu stays open | fixed |
| C-62 | VerticalMenu crashes on folders without children (whole sidebar) | fixed |
| C-63 | localStorage parsed without guards during render (shell settings/menu state) -> app does not start | fixed |
| C-64 | reports: errors show "Loading" forever, new QueryClient per render, editor mutates definitions, `splice(i)` deletes all following reports | fixed |
| C-65 | Dropdown: Escape listener added on every render and never removed (`window` vs `document`) | fixed |
| C-66 | GlobalElementsContainer: needs `#root2`, drops elements added before mount, 8 console.log | fixed |
| C-67 | Modal3/Dialog: size props ignored, content clipped, TDZ crash, no dialog role/Escape/focus, div buttons | fixed |
| C-68 | HorizontalMenu dropdown stays open (state mutated) | fixed |
| C-69 | EntitySelection "Select" checks the function instead of the selection | fixed |
| C-70 | AccordionMenu renders nothing without initial key; SearchBar clears search on blur | fixed |
| C-71 | TabControl active tab by index (blank after close), content without key | fixed |
| C-72 | DropdownSelect: Escape opens, stale filter, Enter on empty list; DropdownMultiSelect logs every mouse move, paste compare, clipboard on http | fixed |
| C-73 | KanbanBoard mutates caller cards, stale drag target | fixed |
| C-74 | AppBreadcrumb (CC) does not update; menu filter ignores collapsed folders | fixed |
| C-75 | Tooltip (public export) side effects in render, stale closures | fixed |
| C-76 | nested interactive content (dropdowns/buttons inside `<button>` in TopBar); keyboard access of menus, tabs, accordion | nested buttons fixed; keyboard access done in 6.2 G3 |
| C-77 | TreeView fires selection callbacks on every parent render; global DOM queries | fixed |

## Versioning (user decision 2026-12-19)

The modernization as a whole is released as a new **major** version: changelog entries are added under
`## Upcoming Changes` with every commit (KVU, see skills). CommonComponents -> 2.0.0, shell
(ReactFrontend) -> 4.0.0, DemoApp -> 1.0.0 (`Breaking Change:` entries); shell and demo module bundles
depend on `ushell-common-components` `^2.0.0`. ModuleBase and PortfolioDescription have only patch
entries so far.

## Step 4 - shell review (2026-12-19)

Reviewed all of `ushell-ts/src`; fixed in the shell (tests: 46, `npm test`):

- Structure: entry `index.ts` -> `bootstrap.tsx` (router, render, globals; `globalWorkspaceManager` is a
  getter now - it pointed to the WorkspaceManager of the first portfolio), `App.tsx` (component only),
  `basePath.ts`. 20 dead files removed (old shell layout now in CC, unused login variants, custom
  datastores), local copies of `ShellMenu`/`ShellMenuState`/`ShellSettings` replaced by the CC exports.
- App: async boot with error screen; no state updates or manager registration with stale closures
  during render; breadcrumbs as pure functions (`force` kept the removed tail; clicks did nothing);
  menu/active item refresh; token changes of other documents via `storage` events.
- Security (TokenService): no tokens/codes/OAuth responses in the console or local storage
  (`oauth2-test-params`), a failed code exchange stored the fake token `token_todo` (= signed in),
  expired tokens were returned once more, tokens stayed in the address bar (`access_token`, hash);
  OAuth urls encoded, several scopes space separated, JWT payload decoded as base64url/UTF-8,
  runtime tags from token scopes are removed again after sign-out.
- Login: `PopupLogin` opened a popup on every render, `IFrameLogin` started a new interval on every
  render (never cleared); hooks after early returns.
- Module federation: `React.lazy` was created on every render -> every remote widget was remounted
  (state lost) on each shell render; scripts were removed/reloaded on unmount; a failed load showed
  "Loading..." forever. Now: one script load and one container init per remote, error boundary.
- Menu: nested folders were created twice (also on top level), `root` handling, `Scope_`/`NotScope_`
  read a non-existing `value`, every plain label logged an error.
- WorkspaceManager: `terminateUsecase` of an unknown instance removed the LAST usecase
  (`splice(-1)`), navigation used a backslash, reading the states wrote the local storage on every
  render, unknown command types threw into click handlers, missing module folder crashed.
- PortfolioManager/Loader/DatasourceManager: anonymous access checks used the wrong lists,
  `SetAppScope` never added new keys, stored scopes replaced labels/known values of the portfolio;
  modules are loaded in parallel with HTTP error checks, `services`/`datasources` are merged; datastores
  initialized in parallel, schema reset on re-init (it grew with every scope switch), relation dedupe
  compared the wrong property.
- ArgumentMapper: `applicationScope://<name>` (by name; index form still works), null-safe
  `pickValue` (kept falsy values), arrays replace instead of append when merging uow data.
- `index.html`: release/hosting contract documented (F-10, F-26); empty stylesheet link removed.
- Verified in the browser against the DemoApp: sign-in in the iframe, sign-out/sign-in without reload,
  depot (person -> accounts), todo (widget state survives a shell re-render), guifad table, user
  management (remote widget), no console errors.

Needs a CommonComponents release: the shell uses new CC index exports (`^2.0.0`, typecheck/build
verified with a locally packed 2.0.0); lockfile is updated with the first `npm install` after publishing.

## Step 3 - project structure (2026-12-19)

User decisions: delete legacy, Tailwind 4 with ONE theme from CommonComponents, Vitest + React Testing
Library, keep webpack 5.

- Removed: ReactFrontend `ushell/` (old CRA shell), tutorial root `package.json`, old demo JSONs in
  `ushell-ts/public` (images kept); CommonComponents `MyComponent`, `index_old`, `tsconfig.txt` (was a zip
  with a .git folder), the fully commented-out eslint config, both `tailwind.config.js`, duplicate `tailwind.css`.
- Tailwind 4: `src/styles/theme.css` (tokens as CSS variables, dark variant) + `base.css` in
  CommonComponents, published in `dist/`; the shell compiles the one stylesheet (`src/styles/shell.css`),
  modules only their utilities. Palette values generated once from the former JS formula (saturation
  bug of that formula fixed; 5 unused test colors dropped). Class renames by the official upgrade tool.
  CommonComponents no longer injects its CSS on import.
- CommonComponents component playground (`src/demo`, 68 files: documented examples + source code view)
  kept and made runnable again without CRA: `npm run demo` (webpack dev server :3010, Tailwind 4 like the
  shell, raw-loader for the code view), `npm run demo:build`; excluded from the library build. The showcase
  module of the DemoApp is the test bed INSIDE the shell, the playground the reference of all variants.
- CommonComponents: tsc target ES2020 (was ES5); build `build:esm`/`build:cjs`/`build:css`.
- Shell: webpack config restructured (documented options; `npm start` = against the DemoApp with local
  libs, `start:packages`, `build`), babel-free, tsconfig for an app (was a library config).
- Tests: Vitest in both repos (CC 16 tests: filters/FUSE operators, createNewEntity, UJMW proxy,
  DropdownSelect F-08; shell 10 tests: ArgumentMapper incl. F-23, module urls).
- **Requires publishing CommonComponents** before the shell builds with npm packages (`dist/theme.css`,
  `dist/base.css`; the published 1.3.42 still injects its Tailwind-2 CSS). Verified locally with `npm pack`.
- DemoApp module bundles reference `ushell-common-components` only as npm devDependency `^2.0.0`
  (types + `dist/theme.css`), no sibling-repository paths. **Until 2.0.0 is published** their `npm ci`
  fails and the lockfiles do not contain the package; locally a packed build is installed with `--no-save`.
  After publishing: `npm install` in both module folders (updates the lockfiles); adjust the range if the
  published version is not 2.0.0.
- Modules that relied on the shell CSS containing classes only they use (published CC 1.3.42 shipped
  every Tailwind class) must generate their own utilities (pattern above) - see F-18.

## Step 2a - module with own frontend (2026-12-19)

DemoApp module `todo` (user request): own React widget 'My Tasks' (FUSE datasource, own UJMW service
`ITodoService`, filter in the use case state, command to the `guifad` table use case), EF Core on LocalDB
(`UShellDemo.Todo`). Found B-09 (schema endpoints of all modules answered with the last registered schema
-> shell crashed with 'No DataSource for entityName Person') and F-19..F-21.

## Step 2 - package decisions (2026-12-19)

User decisions: React stays 18 (18.3.1; React 19 later as a coordinated step with all modules - singleton sharing),
Tailwind stays 3.4.19 (v4 migration in step 3 together with the central config), TypeScript 5.9 (not 7).

- ModuleBase.JS, PortfolioDescription/js: TypeScript 5.9, prettier 3, tslint removed (deprecated; `lint` = `tsc --noEmit`),
  fusefx-* aligned (modeldescription 2.0.22, repositorycontract 3.0.2 = same content as 0.5.16); PortfolioDescription/js
  dropped its unused fusefx-modeldescription dependency.
- CommonComponents.JS: removed unused/legacy packages (react-scripts, raw-loader, react-resizable, fs-extra + copy-dev.js,
  tailwindcss-cli, cross-env, css-/style-/postcss-loader); CSS built with the Tailwind 3 CLI (15 MB -> 74 KB);
  old CRA playground (src/demo, DemoOverview, MyComponent) excluded from the library build (decision about it: step 3);
  ushell-portfoliodescription 1.x -> 4.1.1; peer react ^18.3.1. Major updates NOT done (decide in step 5/6 together with
  chart library consolidation): recharts 2 -> 3, react-apexcharts 1 -> 2.
- ReactFrontend/ushell-ts: babel removed (entry is `src/index.ts`), build tools moved to devDependencies, react/react-dom
  to dependencies; webpack 5.114, webpack-cli 7, webpack-dev-server 6, css-loader 7, style-loader 4, postcss-loader 8,
  react-router-dom 7, uuid 14. Remaining audit findings are build-time only (css-what via html-webpack-plugin) or come
  from the published CC 1.3.42 (glob via tailwindcss-cli).
- .NET: PortfolioDescription: AuthTokenHandling 6.0.7 (nuspec was still at 3.0.4), PortfolioHosting.Mvc net8 uses the
  ASP.NET Core framework reference instead of the vulnerable 2.2 packages (nuspec: frameworkReferences), MSTest 4.
  DemoApp: EF Core 10.0.16, patched transitive packages (Pkcs, Negotiate, OpenApi) referenced directly; EF/ASP.NET 11.x
  not used (would need net11, UniversalBFF is net10); FUSE-fx stays 3.0.2 (F-16).

## Notes
- Step 2: CommonComponents build warns about outdated browserslist data and uses `npx tailwindcss-cli@latest` (deprecated) – address in steps 2/3.
- PR #4 moved react/react-dom to peerDependencies (^18.2.0), added `@tippyjs/react`, dropped direct `apexcharts` dependency (still pulled in as peer of `react-apexcharts`).
