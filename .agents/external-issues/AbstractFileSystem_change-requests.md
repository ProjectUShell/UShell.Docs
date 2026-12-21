# Change requests for AbstractFileSystem (not posted; for the user to hand over)

Collected 2026-12-21 while building `AfsExplorer`, `AfsDocuments` and `DataSourceDocuments` (UShell CommonComponents) on
top of `IAfsRepository`. Based on package `KornSW.AbstractFileSystem.Common` 2.5.0, source state `44486e6` (2026-12-18).

- **Checked** = executed against the package 2.5.0 (`AfsLocalRepository`, .NET 10, Windows).
- **Read** = seen in the source or the contract only.

| # | Topic | Kind | Priority | Breaking? |
|---|---|---|---|---|
| 1 | Rename/move folders | contract | high | new method |
| 2 | Copy files and folders on the server | contract | high | new method |
| 3 | Unfinished uploads stay locked | bug | high | no |
| 4 | Discard an upload, replace without data loss | contract | high | new methods |
| 5 | Root folder with `/` or relative path | bug | high | no |
| 6 | Capabilities are reported incompletely | bug | medium | no |
| 7 | Exceptions instead of `null` / `false` | bug | medium | no |
| 8 | Reason of a refusal | contract | medium | new method or fault |
| 9 | Sorting by size is a text sorting | bug | medium | no |
| 10 | Rules on top of `AfsLocalRepository` are hard to write | design | medium | no |
| 11 | File name with a path, two sources for the key | security | medium | stricter |
| 12 | `GetOriginIdentity` tells the server path | security | medium | value changes |
| 13 | Smaller points | - | low | - |
| 14 | License | decision | open | - |

New interface methods break other implementations of `IAfsRepository`. Suggestion: a second, optional interface (e.g.
`IAfsRepositoryExtended`) or default implementations, plus one capability flag per method. The default can be what
clients do today (file by file).

---

## Contract

### 1. Rename and move folders (Read)

Folders are the value range of the attribute `Directory`. There is `TryAddToValueRange` and `TryRemoveFromValueRange`,
but nothing to change a value. Clients have to move every file one by one, create the empty subfolders and remove the old
ones. That is slow, and after a failure or a closed browser the folder is in two places.

Wish: `bool TryUpdateValueRange(string attributeName, string oldValue, string newValue)` with
`CanUpdateValueRange`. For `Directory`: `Directory.Move` including the content; `false` when the target exists.

### 2. Copy on the server (Read)

There is no copy. `AfsExplorer` downloads every file into the browser and uploads it again.

Wish: `bool TryCopyFile(string fileKey, Dictionary<string, string> attributes, out string newFileKey)` with
`CanCopyFile`: same content, other `Directory` and/or `FileName`; `false` when the target exists. The same for a
folder would be helpful.

### 4. Discard an upload, replace without data loss (Checked)

- `ContentOperationComplete` is the only way to end an upload early. The part received so far stays as a normal file
  (5 bytes sent, then completed: a file with 5 bytes). Clients have to delete it themselves; if the browser is closed,
  nobody does.
- `TryBeginOverwriteFile` truncates the file immediately (as documented): when the upload fails, the old content is lost.
  `AfsExplorer` therefore renames the old file, uploads the new one and deletes the old one afterwards.

Wish: a way to discard (`ContentOperationCancel(otp)`), and writing to a temporary file that takes the place of the target
only when the operation is completed. That solves both points, and nobody sees half a file.

### 8. Reason of a refusal (Read)

Nearly everything answers `false` or `null`: no permission, name exists, folder missing, locked, type not
allowed, too large. The user only gets "not possible". Wish: a reason (code + text), e.g. by an additional method or
one documented exception type that is transported as UJMW fault.

## Bugs in `AfsLocalRepository`

### 3. Unfinished uploads stay locked until the restart (Checked)

An operation that was begun and never completed (browser closed, connection lost) keeps its `FileStream` with
`FileShare.None` in `_OpenContentOperations`. There is no timeout. The file is listed, but can neither be read nor deleted
(`TryBeginPullFileContent` and `TryDeleteFile` return `false`), and everybody who may upload can open any number of handles.

Expected: operations without a call for some minutes (configurable) are ended and unfinished new files removed.

### 5. Root folder with `/` or relative path makes the repository unusable (Checked)

`new AfsLocalRepository("C:/data")` and `new AfsLocalRepository("data")` are accepted, but then every key throws
`UnauthorizedAccessException: The given key is pointing outside of the repository root!`. The check compares the
result of `Path.GetFullPath` with the unchanged `rootDir`.

Fix: `_RootDir = Path.GetFullPath(rootDir)` in the constructor.

### 6. Capabilities are reported incompletely (Checked)

`GetCapabilities` returns `CanUpdateAttributes`, `CanUpdateKeys` and `CanAppendContent` as `false`, although
`UpdateAttributes`, `UpdateKey` and `TryBeginAppendFileContent` work. A client that respects the capabilities offers
no renaming and no moving. In the UShell DemoApp the value is corrected in the derived class.

### 7. Exceptions instead of `null` / `false` (Checked)

- `UpdateAttributes` and `UpdateKey` throw an `IOException` when the file is in use. The contract of
  `UpdateAttributes` says `null` on failure.
- `ListAllFiles(null)` throws a `NullReferenceException`; `SearchFilesByAttribute` accepts `null`.
- `TryBeginCreateNewFile` opens the file without `catch` (Read): when two callers create the same file at the same
  time, the second one gets an exception instead of `false`.

### 9. Sorting by size is a text sorting (Checked)

`SearchFilesByAttribute(..., "FileSizeBytes")` returns 10, 100, 9 bytes: the values are compared as text. With paging
the client cannot repair that. Expected: numbers and times are sorted by value. `ListAllFiles` sorts the same way (Read).

## Security and extending

### 10. Rules on top of `AfsLocalRepository` are hard to write (Checked)

No method is `virtual`. A module that needs own rules (allowed types, maximum size, protected folders) must hide the
methods with `new` **and** list `IAfsRepository` again. If the second part is forgotten, the rules are silently ignored for
callers that use the interface. Example: `DocumentFiles.cs` in the UShell DemoApp.

Wish: `virtual` methods, or a pipe for rules next to `AfsCachingPipe` and `AfsAggregationPipe`, with one
hook like `bool IsAllowed(operation, fileKey, attributes)`. It could also carry permissions per user, which the
interface does not know.

### 11. File name with a path, two sources for the key (Checked)

- `TryBeginCreateNewFile` with `Directory = "/a/b"` and `FileName = "../c/x.txt"` creates `/a/c/x.txt`.
- When `FileFullName` is given as well, it wins silently: `FileName = "ok.txt"` and `FileFullName = "/evil.exe"`
  creates `/evil.exe`. A rule that only checks `Directory` and `FileName` is bypassed.

Leaving the root is prevented correctly (`..` in keys and folders throws). Wish: `FileName` with `/`, `\` or
`:` is refused, and contradicting attributes are refused.

### 12. `GetOriginIdentity` tells the path on the server (Checked)

The value is `fs://<machine name>/<full path>` and every caller of the endpoint can read it. For comparing repositories a
hash or a configured name is enough.

## 13. Smaller points

- Filters are case-sensitive (`FileName = "*N9*"` does not find `n9.txt`), although the file system of Windows is
  not (Checked). Either compare without case or document it.
- `TryDeleteFile` returns `true` for a file that does not exist (Checked). Fine when intended, but then it should be documented.
- `LoadThumnail` always returns `null` in `AfsLocalRepository`, clients load whole pictures for the tiles (Read).
- `TryPullFileContent` allocates a block of the size the caller asks for, up to the whole file (Read). An upper limit
  per call would protect the server.
- `AfsDbRepository` (package `DbStore`) is commented out completely (Read).
- Names `LoadThumnail` / `CanLoadThumnails`: typing error, only worth a change together with another breaking one.

## 14. License (decision of the author)

The nuspec files say `GPL-3.0-only`. Referencing the packages in a product that is not published under the GPL can be a
problem. The UShell CommonComponents (MIT) contain an own client and reference no AFS package; the server side of the
modules does. Question: is MIT or LGPL possible at least for `RepositoryContract` and `Common`?

## What UShell can remove afterwards

| Change | Workaround that is no longer needed |
|---|---|
| 1, 2 | moving and copying file by file in `src/files/explorer/afsOperations.ts` |
| 4 | renaming the old file before replacing (`replaceFile`), deleting partial uploads |
| 6, 10, 12 | overrides in `DocumentFiles.cs` of the DemoApp |
