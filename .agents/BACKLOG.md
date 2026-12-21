# Backlog: component ideas that are not planned yet

Decision of the user on 2026-12-21: not needed for now, kept here so that they are not forgotten.
The planned components and their order are in `PROGRESS.md`, step 6.3. Numbers = numbers of the proposal list.

| No. | Component | Used for | Effort | Notes |
|---|---|---|---|---|
| 1 | Grouped table: groups that open and close, subtotals, sum row | payroll journal, postings per account, premiums per contract | large | `DataTable` has no grouping or sum rows on purpose (see G5). Sums over all pages need the server |
| 2 | Editable grid: edit cells with the keyboard, paste from Excel, validation per cell, save together | time sheets, posting lines, tariffs | large | the import assistant (9) needs a small correction table and could later use this grid |
| 6 | History and comparison of changes: who, when, old -> new; two versions side by side | traceability, sensitive data | medium | short spec existed (2026-12-21, not approved): `ChangeHistory`, `RecordComparison`, `DataSourceHistory` for a log entity (one row per changed field or a full version per change); recording belongs to the server. Open decisions: restore an old version, form of the log in the demo, comparison before saving |
| 7 | Status workflow: allowed actions as buttons, reason where required, blocked actions with explanation (four-eyes principle) | approvals, checks | medium | configured transitions, the server decides; fits to the history (6) |
| 8 | Calculation trace: a result that opens down to its single values | gross/net, interest, premiums | medium | |
| 11 | Pivot table | analyses | large | builds on 1 |
| 12 | Comments and notes on a record | working together | small | |
| 13 | Progress of long operations with a log | payroll runs, server commands | medium | belongs to UB-32 (progress of server commands), skill `ushell-server-commands` |
| 14 | Command palette (Ctrl+K): search and open menu entries | frequent users | small | belongs to the shell; the docs site already has a similar search |
| 15 | QR code display (optionally scan) | payments, sign-in | small | UB-61, reference: the legacy QR widget |
