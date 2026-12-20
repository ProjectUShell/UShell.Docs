# F-28: issue text for FUSE-fx (not posted; for the user to post)

Found on 2026-12-20 with the U-Shell DemoApp (depot module, FUSE-fx EF repository via UJMW):
"Edit selected" in `DataSourceTable` calls `MassupdateByKeys`; the repository reports
`SupportsMassupdate`, the call fails. Nothing is changed in the database.

---

**`EfRepository.MassupdateByKeys` / `MassupdateBySearchExpression` / `MassupdateByLinqFilter` fail for values from JSON (`JsonElement`)**

When the mass update is called over a web service (e.g. UJMW), the values of
`Dictionary<string, object> fields` arrive as `System.Text.Json.JsonElement`. The mass update methods
of `EfRepository` set them unchanged with `propertyInfo.SetValue(entity, field.Value)`, which throws:

```
BL-Method 'MassupdateByKeys' has thrown an Exception:
Object of type 'System.Text.Json.JsonElement' cannot be converted to type 'System.String'.
```

`CopyFields2PreservingAutoValues` in the same class already converts `JsonElement` values with
`GetValue(propertyInfo, (JsonElement)fieldValue)`; the mass update paths (`MassupdateByKeys`,
`MassupdateBySearchExpression`, `MassupdateByLinqFilter` - the `SetValue(entity, field.Value)` calls) do not.

Expected: the same conversion in all mass update paths (ideally one helper used everywhere).

Repro: `POST .../Account/MassupdateByKeys` with
`{ "keysToUpdate": [1], "fields": { "Currency": "EUR" } }` against an EF repository with
`SupportsMassupdate`.
