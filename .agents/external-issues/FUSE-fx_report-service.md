# Issue text for FUSE-fx: SqlReportService (not posted; for the user to post)

Found on 2026-12-20 by reading the code (`EfSupport/Playground/SqlReportService.cs`); not reproduced against a
running service.

> **Before posting:** point 1 is a security hole (SQL injection). Better report it privately to the maintainers
> (GitHub: "Report a vulnerability" / security advisory) and post only the other points publicly.

---

## 1. Private: `SqlReportService.GenerateReport` builds SQL from request values

`reportValues` are put into the `SELECT` list as they are (`string.Join(",", reportValues)`), and the names in
`groupBy` / `stackBy` are only wrapped in brackets (`$"[{g}]"`), a `]` in the name closes them. When the service
is offered over the web (UJMW), every caller who may read a report can run own SQL with the rights of the
database user.

Expected: a value is parsed as `function(field)` with a fixed list of functions (`count`, `sum`, `avg`, `min`,
`max`); all field names are checked against the `EntitySchema`; names are quoted with `]` doubled. Anything
else is rejected. The filter (`CompileToSqlWhere`) should be checked for the same problem.

## 2. Public: functional problems of `SqlReportService`

1. **Fixed table:** the query always reads `FROM dbo.Reports`, not the table of `TEntity` / `entityName`.
2. **`sortedBy`, `limit` and `skip` are ignored:** the rows come back unsorted and complete.
3. **`TotalCount` is counted before stacking:** with `stackBy` it is higher than the number of possible rows.
4. **Only text works as stack field:** `(string)entry[stackKey]` throws an `InvalidCastException` for numbers,
   dates, booleans and `DBNull`.
5. **Text and date results become 0:** `min(date)` / `max(date)` cannot be parsed as `double`, so 0 is returned.
6. **Numbers are parsed with the culture of the server:** `ToString()` and `double.Parse` / `TryParse` should
   use the invariant culture, or better convert without text.
7. **The connection stays open after an error:** `connection.Close()` is not reached; `using` is missing.
