# UShell Modernization – Progress

Plan: `F:\dev\UShell\UShell Plan.txt`. Working branch in all repos: `modernization` (master stays untouched).
Old, unrelated local changes were parked on `archive/old-local-changes-2026-12-19`
(ReactFrontend, CommonComponents, UniversalBFF, DemoApp) – not part of this project.

| Step | Topic | Status |
|------|-------|--------|
| 0 | Park old local changes, create `modernization` branches | done (2026-12-19) |
| 1 | Integrate PR #4 (rene-preidel) into CommonComponents | done (2026-12-19) – merged into `modernization`, tsc + build green; PR stays open on GitHub until `modernization` goes to master |
| 1.1 | Clean up DemoApp, use full UniversalBFF feature set | open |
| 2 | Clean up / update packages consistently | open |
| 3 | Project structure (webpack, tailwind, tests) in ReactFrontend + CommonComponents | open |
| 4 | Bugs / debt / performance in ReactFrontend | open |
| 5 | Bugs / debt / performance in CommonComponents | open |
| 6 | Improve + extend CommonComponents, customizing strategy | open |

## Notes
- Step 2: CommonComponents build warns about outdated browserslist data and uses `npx tailwindcss-cli@latest` (deprecated) – address in steps 2/3.
- PR #4 moved react/react-dom to peerDependencies (^18.2.0), added `@tippyjs/react`, dropped direct `apexcharts` dependency (still pulled in as peer of `react-apexcharts`).
