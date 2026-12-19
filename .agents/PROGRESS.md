# UShell Modernization – Progress

Plan: `F:\dev\UShell\UShell Plan.txt`. Working branch in all repos: `modernization` (master stays untouched).
Old, unrelated local changes were parked on `archive/old-local-changes-2026-12-19`
(ReactFrontend, CommonComponents, UniversalBFF, DemoApp) – not part of this project.

| Step | Topic | Status |
|------|-------|--------|
| 0 | Park old local changes, create `modernization` branches | done (2026-12-19) |
| 1 | Integrate PR #4 (rene-preidel) into CommonComponents | done (2026-12-19) – merged into `modernization`, tsc + build green; PR stays open on GitHub until `modernization` goes to master |
| 1.1 | Clean up DemoApp, use full UniversalBFF feature set | in progress – part 1 done (2026-12-19): DemoApp rebuilt as UniversalBFF host + `depot` module (FUSE + declarative guifad) + User Management OOB module, runs on http://localhost:5300; open: run local ReactFrontend/CommonComponents against it, ComponentsShowcase module |
| 2 | Clean up / update packages consistently | open |
| 3 | Project structure (webpack, tailwind, tests) in ReactFrontend + CommonComponents | open |
| 4 | Bugs / debt / performance in ReactFrontend | open |
| 5 | Bugs / debt / performance in CommonComponents | open |
| 6 | Improve + extend CommonComponents, customizing strategy | open |

## Findings from the DemoApp (to be handled in the named steps)

UniversalBFF = `KornSW/UniversalBFF` (used read-only, local branch `kornsw-master`; no changes there).

| # | Where | Finding | Step |
|---|---|---|---|
| F-01 | CommonComponents | guifad sends filter operator `=` (EntitySchemaService, DataSourceService, LogicUtils, RelationEditor); FUSE contract is `==` (`FieldOperators.Equal`) -> `GetEntityRefs` fails on master-detail navigation | 5 (blocking for demo) |
| F-02 | CommonComponents | `applySorting` crashes on `null` result (no error handling when a FUSE call fails) -> whole shell shows "Unexpected Application Error" | 5 |
| F-03 | ReactFrontend (bundle 3.2.32) | after logon inside the login iframe the complete shell is rendered inside the iframe; reload fixes it | 4 |
| F-04 | UniversalBFF (handoff) | third-party modules cannot bind datastores to the primary UI token source (UB-25); demo uses `PrimaryUiTokenSourceBinder` workaround | handoff |
| F-05 | UniversalBFF (handoff) | every module must normalize JTokens and resolve module-relative datastore URLs itself (copied from UserManagement) | handoff |
| F-06 | UniversalBFF (handoff) | `BffStartupArgs.CreateDefault` internal; parameterless ctor sets dummy resolvers that disable discovery; custom hosts must copy package XML docs or swagger fails | handoff |
| F-07 | packages | transitive `System.Security.Cryptography.Pkcs` 9.0.4 has known vulnerabilities (via FUSE/EF chain) | 2 |

## Notes
- Step 2: CommonComponents build warns about outdated browserslist data and uses `npx tailwindcss-cli@latest` (deprecated) – address in steps 2/3.
- PR #4 moved react/react-dom to peerDependencies (^18.2.0), added `@tippyjs/react`, dropped direct `apexcharts` dependency (still pulled in as peer of `react-apexcharts`).
