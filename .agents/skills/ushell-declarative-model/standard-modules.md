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
| `allowDelete` | boolean | `true` | Offers "Delete" when the data source can delete records. |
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

## `list-detail` - List with detail

A list and next to it the selected record: its form and, as tabs, everything that belongs to it, for example the orders of a customer.

Also: `master-detail`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `recordKey` | recordKey |  | Key of the record that is selected first. (per start) |
| `fixedValues` | values |  | Only records with these values are shown, new records get them. Typical: the key of the customer whose orders are shown. (per start) |
| `filter` | filter |  | Filter the user neither sees nor removes, for everything beyond equal values. |
| `defaultValues` | values |  | Start values of a new record, the user can change them. |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `details` | list of objects | `[{"title":"Details","widgetClass":"form"}]` | Modules for the selected record, several ones as tabs. Layout and "Read only" are taken over when the entry does not set them. |
| `details[].title` | text | **required** | Shown when there are several details. |
| `details[].widgetClass` | module | **required** | form for the record itself; table, kanban, calendar or timeline for what belongs to it. |
| `details[].keyField` | text |  | Field of the other entity with the key of the selected record, for example CustomerId. Without it the module gets the selected record itself (recordKey). |
| `details[].unitOfWorkDefaults` | moduleParameters |  | Parameters of the module, with a foreign key at least entityName. |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `arrangement` | "beside", "below" | `"beside"` | On narrow screens the detail replaces the list, with a button back. |
| `listSize` | number | `40` | In percent; the user can move the line between list and detail. |
| `fields` | fields |  | Only these fields, in this order. Default: tableFields of the layout, otherwise all. |
| `hiddenFields` | fields |  | Fields that never appear as column. |
| `sorting` | sorting |  | List of { key, descending }; the user can sort differently. |
| `pageSize` | number | `20` | Number of rows at the start. |
| `density` | "compact", "normal", "comfortable" |  | Default: the density of the look. |
| `showSearch` | boolean | `true` | Free text search above the table. |
| `advancedFilter` | boolean | `false` | A "Filter" button for conditions with AND and OR. |
| `allowNew` | boolean | `true` | Shows "New" when the data source can add records. |
| `allowDelete` | boolean | `true` | Offers "Delete" when the data source can delete records. |
| `readOnly` | boolean | `false` | No new records, no changes, no deleting. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` | Double click on a row of the list, for example to open a tab of its own. | `entityName`, `key`, `label`, `record` |

| Output (`unitOfWork://`) | Meaning |
|---|---|
| `selectedKeys` | List with the key of the selected record; use selectedKeys.0. |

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

## `kanban` - Board

Records as cards in columns, for example tasks by status. Moving a card changes the field of the columns at once.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `columnField` | field | **required** | Decides the column of a card: a field with known values, a lookup, yes / no or any other field. |
| `priorityField` | field |  | Number field with the order inside a column; the user can change it. Without it the cards are sorted by the title. |
| `fixedValues` | values |  | Only records with these values are shown, new records get them. Typical: the key of the customer whose orders are shown. (per start) |
| `filter` | filter |  | Filter the user neither sees nor removes, for everything beyond equal values. |
| `defaultValues` | values |  | Start values of a new record, the user can change them. |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `maxRecords` | number | `500` | More records are not loaded, a note tells when there are more. |
| `title` | text |  | Heading above the content. Not needed when the tab already says it. |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `columns` | list of objects |  | Only these columns, in this order. Default: the known values, the records of the lookup, otherwise the values that occur. |
| `columns[].value` | value | **required** | Value of the field. |
| `columns[].title` | text |  | Default: the label of the value. |
| `columns[].color` | text |  | CSS color of the line above the heading, for example var(--us-success). |
| `columns[].limit` | number |  | See limitMode. |
| `limits` | values |  | By value, for example { "2": 5 }, when the columns come from the schema. |
| `titleField` | field |  | Default: the label field of the schema. |
| `cardFields` | fields |  | Further fields, with labels and formats of the layout. |
| `limitMode` | "warn", "block" | `"warn"` | What happens when a column has more cards than allowed. |
| `showSearch` | boolean | `true` | Free text search above the board. |
| `moveMenu` | boolean | `true` | A menu on every card, for touch screens and keyboards. |
| `editInDialog` | boolean | `true` | Without a command for "Record opened" or "New record" a dialog with the form opens. Off: a double click does nothing then. |
| `allowNew` | boolean | `true` | Shows "New" when the data source can add records. |
| `allowDelete` | boolean | `true` | Offers "Delete" when the data source can delete records. |
| `readOnly` | boolean | `false` | No new records, no changes, no deleting. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` | Click or Enter on an entry. Without a command the dialog opens. | `entityName`, `key`, `label`, `record` |
| `newRecord` | Click on "New". | `entityName`, `values` |
| `moved` | A card was moved and saved. | `entityName`, `key`, `label`, `record`, `from`, `to` |

## `calendar` - Calendar

Records with a date as month, week, day or agenda. Entries can be moved, a click on a free time creates a record.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `startField` | field | **required** | The start, or the only date, for example a due date. |
| `endField` | field |  | A date without time counts as the last day. |
| `categoryField` | field |  | Known values, yes / no or a lookup. A legend shows the colors and hides single ones. |
| `maxRecords` | number | `1000` | More records are not loaded, a note tells when there are more. |
| `fixedValues` | values |  | Only records with these values are shown, new records get them. Typical: the key of the customer whose orders are shown. (per start) |
| `filter` | filter |  | Filter the user neither sees nor removes, for everything beyond equal values. |
| `defaultValues` | values |  | Start values of a new record, the user can change them. |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `title` | text |  | Heading above the content. Not needed when the tab already says it. |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `titleField` | field |  | Default: the label field of the schema. |
| `descriptionFields` | fields |  | Shown in the tooltip of an entry. |
| `allDay` | boolean | `false` | Times of the fields are ignored. Without it entries that start at 00:00 count as whole days. |
| `legend` | boolean | `true` | The colors above the entries, when there is a field of the color. |
| `weekStart` | 1, 0, 6 | `1` | Where a week starts. |
| `view` | "month", "week", "day", "agenda" | `"month"` | The user can change it, it stays when the user comes back to the tab. |
| `views` | list of "month", "week", "day", "agenda" | `["month","week","day","agenda"]` | With one view there is no choice. |
| `weekends` | boolean | `true` | Off: only Monday to Friday. |
| `weekNumbers` | boolean | `true` | Numbers of the weeks in the month. |
| `hours` | { from, to } |  | Hours of week and day, for example { "from": 7, "to": 20 }. Earlier and later entries extend it. |
| `workingHours` | { from, to } |  | Other hours have a darker background. |
| `snapMinutes` | number | `15` | Steps when an entry is moved in week and day. |
| `editInDialog` | boolean | `true` | Without a command for "Record opened" or "New record" a dialog with the form opens. Off: a double click does nothing then. |
| `allowNew` | boolean | `true` | Shows "New" when the data source can add records. |
| `allowDelete` | boolean | `true` | Offers "Delete" when the data source can delete records. |
| `readOnly` | boolean | `false` | No new records, no changes, no deleting. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` | Click or Enter on an entry. Without a command the dialog opens. | `entityName`, `key`, `label`, `record` |
| `newRecord` | A free time was clicked or marked. values also has the start and the end. | `entityName`, `values` |
| `changed` | An entry was moved or its length was changed, and saved. | `entityName` |

## `timeline` - Timeline

Records as bars in rows, for example absences per employee. Bars can be moved, made longer and put into another row.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `entityName` | entity | **required** | Name of the entity whose records are shown. Also: `rootEntityName`. |
| `rowField` | field | **required** | Decides the row, usually a lookup, for example the employee. |
| `startField` | field | **required** | The start, or the only date, for example a due date. |
| `endField` | field |  | A date without time counts as the last day. |
| `categoryField` | field |  | Known values, yes / no or a lookup. A legend shows the colors and hides single ones. |
| `maxRecords` | number | `1000` | More records are not loaded, a note tells when there are more. |
| `fixedValues` | values |  | Only records with these values are shown, new records get them. Typical: the key of the customer whose orders are shown. (per start) |
| `filter` | filter |  | Filter the user neither sees nor removes, for everything beyond equal values. |
| `defaultValues` | values |  | Start values of a new record, the user can change them. |
| `storeName` | text |  | Key of the data store, only needed when several stores have an entity of this name. |
| `maxRows` | number | `200` | More rows are not loaded. |
| `title` | text |  | Heading above the content. Not needed when the tab already says it. |
| `layoutDescription` | layout |  | Layout description with one entry per entity: labels, columns of the table, sections of the form, value formats. |
| `titleField` | field |  | Default: the label field of the schema. |
| `descriptionFields` | fields |  | Shown in the tooltip of an entry. |
| `allDay` | boolean | `false` | Times of the fields are ignored. Without it entries that start at 00:00 count as whole days. |
| `legend` | boolean | `true` | The colors above the entries, when there is a field of the color. |
| `weekStart` | 1, 0, 6 | `1` | Where a week starts. |
| `rowGroupField` | field |  | Field of the referenced entity, for example the department of the employee. |
| `rowDescriptionField` | field |  | Field of the referenced entity, for example the role. |
| `rowHeader` | text |  | For example "Employee". |
| `rowHeaderWidth` | number | `200` | In pixels. |
| `onlyUsedRows` | boolean | `false` | Hides rows without entries in the visible time. |
| `markConflicts` | boolean | `false` | Marks entries of a row that overlap. |
| `zoom` | "week", "month", "quarter", "year" | `"month"` | The user can change it, it stays when the user comes back to the tab. |
| `zooms` | list of "week", "month", "quarter", "year" | `["week","month","quarter","year"]` | With one zoom there is no choice. |
| `canChangeRow` | boolean | `true` | Off: entries can only be moved in time. |
| `editInDialog` | boolean | `true` | Without a command for "Record opened" or "New record" a dialog with the form opens. Off: a double click does nothing then. |
| `allowNew` | boolean | `true` | Shows "New" when the data source can add records. |
| `allowDelete` | boolean | `true` | Offers "Delete" when the data source can delete records. |
| `readOnly` | boolean | `false` | No new records, no changes, no deleting. |

| Event | When | `commandArgs://` |
|---|---|---|
| `recordOpened` | Click or Enter on an entry. Without a command the dialog opens. | `entityName`, `key`, `label`, `record` |
| `newRecord` | A free time was clicked or marked. values also has the start and the end. | `entityName`, `values` |
| `changed` | An entry was moved or its length was changed, and saved. | `entityName` |
