# GuiFAD - behavior rules (reference for the guifad family in CommonComponents)

Source: Vodi's Patterns wiki, section "GuiFAD" and the pages it uses (Anatomy 2025, Entity Structure Tree
2025, Navigation Breadcrumbs / Search List / Stack / Sub-Items List, Entity Details, Entity Mini Details,
Model To UI Rules, Action Buttons, GuiFAD Notes) - <http://vodi.de/VodisPatterns/> (HTTP only, the HTTPS
certificate does not match). Summary in own words, read 2026-12-20. **User decision: the wiki wins over the
existing implementation when they conflict**; the 2025 variant wins over 2024 / 2001 (those list known issues).

GuiFAD = "GUI for any data model": the UI is inferred from the data model (schema + layout), no UI code.

## Anatomy (2025)

- Top: **breadcrumbs**, two lines per level: entity type above, record label below; separator `›`.
- Left: **side panel** (👁) with two tabs: **Structure** and **Stack**. Below the structure tree: either the
  **mini details** of the selected node or a **mini list** (sub-items list).
- Right: **main panel** (👀) with a local toolbar and either the **navigation (search) list** or the
  **entity details**. Switching list / details is done by buttons of the main panel (🔎 list, ▥ details).

## Structure tree (2025)

- Header: entity type. Nodes: `⚫ {EntityLabel}` (the current = anchor entity), `🗀 {SubEntityTypes}` per
  1:N relation, `🗎 {SubEntity}` per 1:1 / 1:0..1 relation that is a node (see relations).
- **The tree changes only the side panel, never the main panel.** Highlight = what the side panel shows.
- ⚫ click / double click: mini details of the anchor in the side panel.
- 🗀 click: sub-items list in the side panel; double click: **dive** and show the first child.
- 🗎 click: mini details of the child in the side panel; double click: dive.
- No current entity (empty list, nothing or several selected): only the root (type) is shown.
- Neighbors of different types: do not show a superset of structures.

## Diving / ascending

- Dive via the tree (double click / Enter on a sub entity node) or the sub-items list (double click /
  Enter on a row).
- After diving: breadcrumbs grow to the right; the former sub entity is the new root of the tree (its
  sub entities shown); main panel shows the entity details; the parent filter stays effective.
- Breadcrumb click: ascend to that level and **restore all navigation states from before diving**.

## Navigation search list (main panel)

- Shows the neighbors of the current entity; **parent filter** checkbox, default ON (only sisters = same
  parent), OFF = all.
- Sorting, filtering, insert & delete, powerful search.
- Insert button on top; if a type must be chosen first: button with triangle ⌵ opening the types.
- Empty list: headers stay, a dummy row "No items exist."; 1:1 / 1:0..1: dummy row "Only 1 item allowed here."
- Two highlights: **current** (strong, maybe inverted: the selected row is the current entity) and
  **selected** (selected, not current). Multi-selection: no current, all rows "selected".
  **No checkboxes per row** for multi-select.
- Mouse: click = select the row AND make it current ("navigate"); Shift / Ctrl = multi-select like a file
  explorer (then no current entity); double click = details.
- Keyboard: Up / Down = select and make current; Enter = details.
- Local scope: changes only the current entity, never the parents.

## Navigation stack (side panel tab)

- Collection of sister / neighbor entities for manual iteration; by default synchronous to the result set
  of the search list (with the parent filter off: all neighbors).
- Looks like a sub-items list; highlight = current. Click / double click: change the current anchor entity
  (and the parents if necessary - entries may have different parents).

## Navigation sub-items list (side panel)

- Small list of the children of the current entity: minimal columns, **no** insert / delete / filter.
- Own selection look (a selected row is NOT a current entity). Click: select only. Double click: dive to the
  sub entity and show its details. No multi-select.

## Entity details (main panel)

- Purpose: edit the current entity, 1:1 sub entities, add / remove 1:0..1 sub entities.
- Local toolbar: `← Back to Search List` (always - the only way back), Save, Cancel, further buttons.
- Without tabs: endless form, fields grouped by group labels; 1:1 sub entities embedded (maybe under a group
  label); 1:0..1 under a checkbox (checked = exists); typed 1:0..1 under a combobox (first entry "(None)").
- With tabs: fields spread over tabs; each 1:1 sub entity type may get its own tab.
- Pseudo-modal: behaves like an embedded modal dialog that can be escaped back to the list (Escape key).

## Entity mini details (side panel)

- Minimal read-only form, enough to identify the entity; text must be selectable / copyable.

## Model to UI rules

- Anchor entity -> `⚫ {EntityLabel}`; 1:N -> `🗀 {SubEntityTypes}`.
- 1:1 / 1:0..1: **embedded** (non-diveable; only for leaf children without own sub entities; 1:0..1 with a
  checkbox in the group label, variable type with a combobox "(None)", ...) or **as sub node** `🗎`
  (diveable; required when the child has own sub entities). Switchable in the layout.
- Notes (draft): 1:1 may also be shown like 1:N as a list limited to one element (uniformity, parent filter
  can be switched off).
- N:1 lookups: no navigation item, embedded in the form; few entries: combobox; many: `[...]` button with a
  modal search list; after selection shown as link when the lookup entity can be administrated.
- Lookup entities: show their referrers as extra folder nodes (must look different from child folders);
  double click does NOT dive but opens a link (new tab).
- M:N lookups: ping-pong control / data chooser.
- Sub entities of variable (similar) types: consolidated list; `[+]` with a drop-down of the types.

## Action buttons of lists

Allowed positions for the actions of a selected item: top right, right, bottom. Order: refresh, edit,
add, delete, move up, move down.

## Decisions for the implementation (2026-12-20)

- guifad lists select by click / Shift / Ctrl, no checkboxes (`DataTable` keeps checkbox selection as option).
- Referrer nodes open a new use case via `enterRecord` of the host; without host they dive.
- Lookups: combobox up to 50 entries, `[...]` search dialog above (threshold overridable in the layout).
- Order of work: G7a anatomy + navigation, G7b search list + details, G7c relations.
- Implementation (G7c): embedding is switched per relation with entity layout `embeddedRelations`; the schema cannot
  tell 1:1 from 1:0..1, so embedded sub entities always get the checkbox; the variable-type "(None)" combobox is
  not implemented yet (needs typed sub types).
