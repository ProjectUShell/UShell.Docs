# UShell Modernization – Progress

Plan: `F:\dev\UShell\UShell Plan.txt`. Working branch in all repos: `modernization` (master stays untouched).
Old, unrelated local changes were parked on `archive/old-local-changes-2026-12-19`
(ReactFrontend, CommonComponents, UniversalBFF, DemoApp) – not part of this project.

| Step | Topic | Status |
|------|-------|--------|
| 0 | Park old local changes, create `modernization` branches | done (2026-12-19) |
| 1 | Integrate PR #4 (rene-preidel) into CommonComponents | done (2026-12-19) – merged into `modernization`, tsc + build green; PR stays open on GitHub until `modernization` goes to master |
| 1.1 | Clean up DemoApp, use full UniversalBFF feature set | **done** (2026-12-19): UniversalBFF via NuGet only; modules `depot` (FUSE + declarative guifad) and `showcase` (React bundle embedded in the module assembly, all CommonComponents) + User Management OOB; shell dev mode `npm run start:demo` (+ `--env moduleDev=<key>@<url>` for bundle dev servers) |
| 2 | Clean up / update packages consistently | open |
| 3 | Project structure (webpack, tailwind, tests) in ReactFrontend + CommonComponents | open |
| 4 | Bugs / debt / performance in ReactFrontend | open |
| 5 | Bugs / debt / performance in CommonComponents | open |
| 6 | Improve + extend CommonComponents, customizing strategy | open |

## Findings from the DemoApp (to be handled in the named steps)

UniversalBFF = `KornSW/UniversalBFF`, consumed only via NuGet. Never change it; collect proposals below.

| # | Where | Finding | Step |
|---|---|---|---|
| F-01 | CommonComponents, ModuleBase | guifad sent filter operator `=`; FUSE contract is `==` -> `GetEntityRefs` failed on master-detail navigation | **fixed** 2026-12-19 (`FieldOperators` constants, legacy `=` normalized before sending) |
| F-02 | CommonComponents | failed FUSE calls were not detected (UJMW answers HTTP 200 + `fault`), `applySorting` crashed on `null` -> whole shell crashed | **fixed** 2026-12-19 (`FuseRequestError`, null-safe/non-mutating sort/filter/paging, Table column filters combined) |
| F-03 | ReactFrontend (bundle 3.2.32) | after logon inside the login iframe the complete shell is rendered inside the iframe; reload fixes it | 4 |
| F-04 | UniversalBFF (handoff) | third-party modules cannot bind datastores to the primary UI token source (UB-25); demo uses `PrimaryUiTokenSourceBinder` workaround | handoff |
| F-05 | UniversalBFF (handoff) | every module must normalize JTokens and resolve module-relative datastore URLs itself (copied from UserManagement) | handoff |
| F-06 | UniversalBFF (handoff) | `BffStartupArgs.CreateDefault` internal; parameterless ctor sets dummy resolvers that disable discovery; custom hosts must copy package XML docs or swagger fails | handoff |
| F-07 | packages | transitive `System.Security.Cryptography.Pkcs` 9.0.4 has known vulnerabilities (via FUSE/EF chain) | 2 |
| F-08 | CommonComponents | lookup values not resolved ("No Entity" in tables, empty lookup dropdown in editors) | **fixed** 2026-12-19 (DropdownSelect takes over a late `initialOption`; EntityTable loads labels via `getEntityRefs` with an `in` filter) |
| F-09 | ReactFrontend | imports CommonComponents via deep paths (`dist/esm` and `dist/cjs` mixed). Target (user decision): no deep imports at all, every relevant component is exported from the CC index - done for the module building blocks (2026-12-19); shell imports still to be switched | 4 |
| F-10 | ReactFrontend | `src/index.html` contains a hard-coded `portfolioLocation` (`http://localhost:55702/portfolio`), title placeholder `{{currentVersion}}` is never replaced in dev | 3 |
| F-11 | ReactFrontend | `FuseDataStore.init` failure ("no SchemaRoot") is an uncaught promise rejection (seen in the nested shell of F-03) | 4 |
| F-12 | ReactFrontend + CommonComponents | two near-identical copies of the tailwind config (shell and library) | 3 |
| F-13 | CommonComponents | `InputField` with `inputType='decimal'` and `unit` shows only the unit, not the value (showcase, Inputs page) | 5 |
| F-14 | CommonComponents | `showNotification(..., 'Success')` is rendered red (showcase, Overlays page) | 5 |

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

## Notes
- Step 2: CommonComponents build warns about outdated browserslist data and uses `npx tailwindcss-cli@latest` (deprecated) – address in steps 2/3.
- PR #4 moved react/react-dom to peerDependencies (^18.2.0), added `@tippyjs/react`, dropped direct `apexcharts` dependency (still pulled in as peer of `react-apexcharts`).
