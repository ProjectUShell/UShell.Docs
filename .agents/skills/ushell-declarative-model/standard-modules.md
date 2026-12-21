# Standard modules (reference)

Taken from `standardModules` of CommonComponents (`src/modules`), version 2.0 - the descriptions there win. Update this file with them.

A use case names the module in `widgetClass` and sets the parameters in `unitOfWorkDefaults`. Events: `events: { "<event>": "<command key>" }`, or per entity `{ "<Entity>": "<command key>" }` where marked. Commands read event values with `commandArgs://<name>` and outputs with `unitOfWork://<name>`. "per start" parameters are normally set by the command that opens the use case.

## `table` - Table

Records of one entity with search, filters, sorting and paging. A double click opens the record: in a dialog, or with a command, for example in a new tab.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `fixedValues` | values |  | Only records with these values are shown, new records get them. Typical: the key of the customer whose orders are shown. (per start) |
| `filter` | filter |  | Filter the user neither sees nor removes, for everything beyond equal values. |
| `defaultValues` | values |  | Start values of a new record, the user can change them. |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `title` | text |  | Heading above the content. Not needed when the tab already says it. |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `fields` | fields |  | Only these fields, in this order. Default: tableFields of the layout, otherwise all. |
| `hiddenFields` | fields |  | Fields that never appear as column. |
| `sorting` | sorting |  | List of { key, descending }; the user can sort differently. |
| `pageSize` | number | `20` | Number of rows at the start. |
| `pageSizes` | numbers | `[10,20,50,100]` | The sizes the user can choose. |
| `density` | "compact", "normal", "comfortable" |  | Default: the density of the look. |
| `selectionMode` | "none", "single", "multiple" | `"none"` | The selected keys stand in selectedKeys of the unit of work, for commands of the use case. |
| `showSearch` | boolean | `true` | Free text search above the table. |
| `advancedFilter` | boolean | `false` | A "Filter" button for conditions with AND and OR. |
| `savedFilters` | boolean | `false` | The user can store filters under a name. |
| `massEdit` | boolean | `false` | "Edit selected" sets the same values in several records. Needs the selection "Several rows". |
| `editInDialog` | boolean | `true` | Without a command for "Record opened" or "New record" a dialog with the form opens. Off: a double click does nothing then. |
| `allowNew` | boolean | `true` | Shows "New" when the data source can add records. |
| `allowDelete` | boolean | `true` | Shows "Delete" in the row menu when the data source can delete records. |
| `readOnly` | boolean | `false` | No new records, no changes, no deleting. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` | Double click or Enter on a row, or "Open" in its menu. | `entityName`, `key`, `label`, `record` |
| `newRecord` | Click on "New". | `entityName`, `values` |
| `selectionChanged` | Rows were selected or deselected. key, label and record are empty unless exactly one row is selected. | `entityName`, `key`, `label`, `record`, `keys` |

| Output (`unitOfWork://`) | Meaning |
|---|---|
| `selectedKeys` | List of the keys of the selected rows; the first one is selectedKeys.0. |

## `form` - Form

One record of an entity: a new one, or the one whose key is passed. Typically opened by a double click in a table.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `recordKey` | recordKey |  | The record to edit. Without a key the form creates a new record. (per start) |
| `defaultValues` | values |  | Start values of a new record, for example the key of the customer. (per start) |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `title` | text |  | Heading above the form. Default: the entity and the label of the record. |
| `recordLabel` | text |  | For the title of the tab: pass commandArgs://label and write {recordLabel} in the title of the use case. It follows the record after saving. (per start) |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `sectionsAs` | "cards", "tabs", "accordion", "plain" | `"cards"` | How the sections of the layout (partitions) are shown. |
| `columns` | "auto", 1, 2, 3 | `"auto"` | Number of fields next to each other. |
| `labelPosition` | "top", "left" | `"top"` | Where the labels are. |
| `toolbar` | "top", "bottom" | `"top"` | Where "Save" and the other buttons are. |
| `allowNew` | boolean | `true` | Off: without a key the form says that no record is selected. |
| `allowDelete` | boolean | `false` | Shows "Delete" when the data source can delete records. |
| `readOnly` | boolean | `false` | The values can only be read. |
| `closeAfterSave` | boolean | `false` | Closes the tab or the dialog after saving. No effect in fixed tabs. |

| Event | When | `commandArgs://` |
|---|---|---|
| `saved` | The record was saved. | `entityName`, `key`, `label`, `record`, `wasNew` |
| `deleted` | The record was deleted. | `entityName`, `key`, `label`, `record` |
| `cancelled` | The form was closed with "Cancel". | `entityName`, `key` |
| `recordOpened` (per entity) | Click on the link of a chosen lookup value. The link only appears for entities with a command. | `entityName`, `key` |

| Output (`unitOfWork://`) | Meaning |
|---|---|
| `recordKey` | Also set after a new record was saved. |

## `guifad` - Guifad

The generic interface over an entity and everything that belongs to it: search list, details, sub entities with diving, breadcrumbs and stack.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `recordKey` | recordKey |  | Starts with the details of this record instead of the search list. (per start) |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `pageSizes` | numbers | `[10,20,50]` | The sizes the user can choose in the search list. |
| `labelPosition` | "top", "left" | `"top"` | Where the labels of the details are. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` (per entity) | Double click or Enter in the search list, a record that refers to the current one, or the link of a chosen lookup value. Entities without a command open inside the guifad. | `entityName`, `key`, `label`, `record` |
| `saved` (per entity) | A record was saved in the details. | `entityName`, `key`, `label`, `record` |

| Output (`unitOfWork://`) | Meaning |
|---|---|
| `currentRecord` | The selected or shown record; single fields with currentRecord.<Field>. |
