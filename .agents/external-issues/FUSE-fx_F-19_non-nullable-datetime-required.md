# Issue for FUSE-fx (finding F-19)

Status: written 2026-12-20, to be filed by the maintainer at the FUSE-fx repository (no change in FUSE-fx from the
UShell modernization). Workaround on the UShell side: CommonComponents no longer swallows insert faults (C-49).

---

**Title:** Schema reports non-nullable DateTime fields with a database default as `required: false`

For a non-nullable `DateTime` property that gets its value from a database default (e.g. `TodoItem.CreatedAt`),
the entity schema delivered to clients has `required: false`. Clients that create new records from the schema
(e.g. UShell CommonComponents `EntitySchemaService.createNewEntity`) therefore set `null` for it. The server can't
deserialize `null` into a non-nullable `DateTime`, so inserting a new record fails.

**Expected:** a non-nullable value-type field is reported as `required: true`. Alternatively, a DB-generated default
is marked as such (e.g. `dbGeneratedIdentity` or a separate flag), so clients can leave the field out instead of
sending `null`.

**Repro:** an entity with `public DateTime CreatedAt { get; set; }` and a DB default, schema via the FUSE model
reader / schema cache, then "new" + save from a generic UI (UShell DemoApp, module `todo`).

**Additional observation (2026-12-20):** in the UShell DemoApp (depot module) the schema of `Person` reports no field
as required at all (also the non-nullable `DateOfBirth`). A generic form can therefore not mark required fields, and
an empty new record is only rejected by the server ("The request DTO is null or could not be deserialized").
