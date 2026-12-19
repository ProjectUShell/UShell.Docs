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
| 5 | Bugs / debt / performance in CommonComponents | open |
| 6 | Improve + extend CommonComponents, customizing strategy | open |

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
| F-13 | CommonComponents | `InputField` with `inputType='decimal'` and `unit` shows only the unit, not the value (showcase, Inputs page) | 5 |
| F-14 | CommonComponents | `showNotification(..., 'Success')` is rendered red (showcase, Overlays page) | 5 |
| F-15 | PortfolioDescription (.NET tests) | `LoadAggregatedModuleDescription_HandlesHttpErrorAndInvalidJson` fails when run together with the other tests (static `PortfolioExtensions.HttpClientFactory` shared between tests), passes alone | 3 |
| F-16 | FUSE-fx 3.1.1 (external) | `SchemaCache` reports EF identity keys as `dbGeneratedIdentity=false` and `maxLength 4000` for int fields (3.0.2: true / 0) -> guifad shows the Id as editable field; DemoApp stays on 3.0.2 | report to FUSE-fx |
| F-17 | npm `ushell-portfoliodescription` 4.1.2 (published) | package.json starts with a UTF-8 BOM -> webpack cannot parse it; shell and CC pin 4.1.1 (identical content) until a fixed version is published | publish |
| F-18 | npm `ushell-common-components` (published 1.3.42) | ships Tailwind **2** CSS (15 MB, all classes) because the build used `tailwindcss-cli`; fixed in the repo (Tailwind 3 CLI, 74 KB) - takes effect with the next publish. Modules that relied on 'every class exists' may lose styles then | publish (note for module authors) |
| F-19 | FUSE-fx `SchemaCache` + CommonComponents | a non-nullable `DateTime` (`TodoItem.CreatedAt`, DB default) is reported as `required: false`, so `EntitySchemaService.createNewEntity` sets `null`, which the server cannot deserialize -> 'new' fails for such entities (guifad too); `FuseDataSourceRoute.entityInsertMethod` swallows the fault (logs, returns undefined) while `entityUpdateMethod` throws | 5 (+ report to FUSE-fx) |
| F-20 | CommonComponents (guifad `EntityTable`) | `entityLayout.tableFields` and `displayLabelPlural` are ignored (all fields shown, entity name as title; depot and todo), field labels work | 5 |
| F-21 | ReactFrontend (`WidgetHost`) | `getServiceByName`, `getDataSource`, `subscribeEvent`, `allignWidgetNavPanelLeft` throw 'not implemented'; a widget calling its own service must get URL and token itself (todo module: `tryGetModuleBaseUrl` + token in the UnitOfWork defaults) | **fixed** step 4 (`getServiceByName` via module `services`, `getDataSource` via module `datasources`, `subscribeEvent` returns an unsubscribe function, `allignWidgetNavPanelLeft` = true). The todo module keeps its workaround until the released shell bundle contains it |
| F-22 | ReactFrontend | circular import `PortfolioManager` -> `WorkspaceManager` -> `LogonPage` -> `App.tsx` (`pickBasePath`) -> `PortfolioManager`; `App.tsx` also runs code at import time (`globalWorkspaceManager`) | **fixed** step 4 (`basePath.ts`, `bootstrap.tsx`; App.tsx has no import-time side effects) |
| F-23 | ReactFrontend | `MenuBuilder` passed `mapDynamic` as object instead of array - with target ES5 the loop silently did nothing, with ES2020 it crashed. Fixed in step 3 (array + `ArgumentMapper` accepts a single entry); menu labels are still run through `mapDynamic` and log 'dont know the channel' for every plain label | **fixed** step 3/4 (labels are only mapped when they contain a channel `://`) |
| F-24 | CommonComponents | arbitrary values reference CSS variables that are defined nowhere (`--primary-200..800`, `--editor`), e.g. in `InputField` focus/hover borders | 5/6 |
| F-25 | CommonComponents (guifad) | layouts from JSON are plain objects, the defaults of the `EntityLayout` class never apply; `EntityFormInner` crashed without `partitions` (todo 'All Tasks (table)') and would hide all fields without `dislpayRemainingFields`. Fixed in step 3 (+ regression test); a general normalization of layout descriptions belongs to step 5 | 5 |
| F-26 | ReactFrontend (regression of the step 2 webpack update) | webpack 5.114 minifies html assets itself (`experiments.html: "auto"`) and strips attribute quotes: the built `index.html` had `<base href=/>`, the hosting (UShell.FrontendBundle) only rewrites the literal `<base href="/"/>` -> behind the BFF neither base path nor portfolioLocation would be set | **fixed** step 4 (`optimization.minimizeOptions.html: false`, HtmlWebpackPlugin minify keeps quotes) |
| F-27 | ReactFrontend | after signing in/out the datastores kept the state of the start (schemas need the token): after an in-page login all FUSE datasources were missing until reload | **fixed** step 4 (datastores are reloaded when the sign-in state changes, the workspace waits for it) |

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
