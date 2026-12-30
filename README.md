# bl

`bl` is a small embedded table database that keeps every version, in the spirit of Git for tables. It is written in Blood and runs as a library plus one command-line program for a single writer on one machine. There is no server and no network protocol.

Version 0.1 is the first format: tables with typed columns, content-addressed history, branches, diff, three-way merge with explicit conflict resolution, safe schema migrations, garbage collection, time travel, and SQL `SELECT` over any past snapshot.

## Requirements

- Blood **0.0.27** (pinned in `package.blood` and `package.lock`). The toolchain is usually installed under `$HOME/.blood/bin`, so add that directory to `PATH`.
- Clang 16 or newer (and `lld`) for native builds and native tests. Blood can run pure tests with `--engine vm` when no C compiler is available.
- Package dependencies (`kv`, `sql`, `bsqlite`, and test dependency `verify`) are resolved from `package.lock`; no system database is required.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood build bl.main -o ./bl
./bl --help
```

`./bl` is intentionally ignored by git; rebuild it from source.

## Quick start

```sh
./bl init
./bl commit --table users.json -m "seed users" --author ada
./bl branch feature
./bl switch feature
./bl commit --table users-feature.json -m "change on feature" --author bob
./bl switch main
./bl commit --table users-main.json -m "change on main" --author ada
./bl diff main feature
./bl merge feature -m "merge feature" --author ada
./bl log -n 5
./bl show HEAD users
./bl sql HEAD "SELECT id, name FROM users ORDER BY id"
./bl fsck
```

The default repository directory is `.bl`. Use `--db DIR` (or `-d DIR`) before or after the command, or set `BL_DB`. Default author comes from `--author`, then `BL_AUTHOR`, then `USER`, then `unknown`. Times are Unix nanoseconds; `--time NS` makes commits reproducible.

### Table JSON input

`commit --table FILE` reads one table description:

```json
{
  "name": "users",
  "columns": [
    { "name": "id", "type": "int" },
    { "name": "name", "type": "text" },
    { "name": "tag", "type": "bytes" }
  ],
  "pk": 0,
  "rows": [
    [1, "Ada", "0a0b"],
    [2, "Bob", ""]
  ]
}
```

- Column types are `int` (signed 64-bit), `text`, and `bytes`.
- `pk` is the primary-key column index; it defaults to `0`.
- `bytes` cells are lowercase or uppercase hex strings.
- Rows are sorted by primary key on commit. A normal `commit` cannot change an existing table's columns; use `migrate` for an explicit, safe schema change.
- `--table` replaces the whole named table. `--delete TABLE` removes it from the new snapshot. Old commits still hold the old table.
- A commit with no effective change fails with `NoChanges`.

## Commands

| Command | Purpose |
| --- | --- |
| `bl init` | Create an empty repository whose first branch is `main`. |
| `bl commit -m MSG [--table FILE]... [--delete TABLE]... [--branch B]` | Save table changes and move the branch atomically. |
| `bl branch` | List branches and their tips. |
| `bl branch NAME [FROM]` | Create a branch at `FROM` (default `HEAD`). |
| `bl branch delete NAME` | Delete a branch that is not the current branch. |
| `bl branch switch NAME`, `bl switch NAME` | Move `HEAD` to an existing branch. |
| `bl log [REV] [-n N]` | List commits from `REV` or `HEAD`. |
| `bl diff [REV_A] [REV_B]` | Show table, row, and cell differences. |
| `bl merge REV [-m MSG] [--on B]` | Three-way merge `REV` into branch `B` (default: current branch). |
| `bl resolve --side ours\|theirs [ORDINAL] [--all] [--on B]` | Resolve saved merge conflicts and finalize the merge commit. |
| `bl migrate --spec FILE -m MSG [--branch B]` | Change a table's schema with an explicit migration plan and commit the result. |
| `bl sql REV "SELECT ..."` | Run one read-only query against a snapshot. |
| `bl show [REV] [TABLE]` | Show commit metadata, tables, or one table as TSV. |
| `bl fsck` | Verify format tag, every hash, commit/root/parent link, refs, head, pending merges, and report orphans. |
| `bl gc` | Remove unreachable history and orphan objects while keeping branches and pending merges. |

A `REV` may be `HEAD`, a branch name, a full 64-hex commit hash, or a unique hex prefix of at least four digits.

`merge` exits with code `2` and saves a pending merge when conflicts exist; the target branch does not move. `resolve` exits with code `2` while conflicts remain and `0` after it writes the merge commit. Clean merges exit `0`.

## Schema migrations

`bl migrate --spec FILE -m MSG` changes one existing table's schema in a new commit. Old commits keep pointing at their old table roots and chunks, so time travel and `bl sql` at an old commit still see the old columns and rows.

A migration file is JSON:

```json
{
  "table": "users",
  "ops": [
    { "op": "add", "name": "age", "type": "int", "default": 30 },
    { "op": "rename", "from": "name", "to": "label" },
    { "op": "drop", "name": "tag" }
  ]
}
```

Operations run in order on a copy of the table, and the result is validated before anything is written:

- `add` appends a column and fills every existing row with `default`. The default must match the column type. If `default` is omitted, the type default is used: `0` for `int`, `""` for `text`, and empty bytes for `bytes`.
- `rename` changes a column name (`from` to `to`). Both names must be valid, `from` must exist, and `to` must not already exist. Renaming the primary-key column keeps the same key.
- `drop` removes a non-primary-key column and its cells. Dropping a column before the primary key adjusts the key index so the key stays correct.
- Unknown operations, duplicate names, missing columns, dropping the primary key, invalid identifiers, wrong default types, and empty plans are rejected. If any operation fails, the whole plan fails and the branch does not move.
- A normal `commit` still refuses to replace an existing table with a different schema. A schema change must go through `migrate`.
- `migrate` only changes schema shape (add, rename, drop). It does not convert column types between `int`, `text`, and `bytes`.

The CLI command is available through the library as `Repo.migrate_table(branch, table_name, ops, author, time_ns, message)`, and pure plan application is `apply_migration(table, ops)`.

## Garbage collection

`bl gc` removes data that no branch or pending merge needs:

- Roots are every branch ref, HEAD, and both sides (`ours` and `theirs`) of every pending merge. Their commit histories, snapshot roots, table roots, and chunks are kept.
- Any commit record not reachable from those roots is removed. Then any object under `obj/` not referenced by a kept commit is removed. This includes orphan objects left by crashes and objects used only by unreachable history.
- Branch refs, HEAD, and `merge/<branch>` pending records are never changed or deleted. A pending merge stays resolvable even if its source branch was deleted.
- `gc` runs `fsck` first. If the repository fails `fsck`, `gc` refuses to delete anything. All deletions go in one `kv` write batch, so a crash leaves either all old data or all deletions applied. A second `gc` removes nothing.
- The command prints how many commits and objects were removed and kept.

## Merge rules

Merging uses the common ancestor of the target branch and the source. The rules are implemented in `merge.blood` and tested in `merge_tests.blood`:

- Changes to different cells or different rows are kept.
- A cell changed on both sides in different ways is a `Cell` conflict carrying base, ours, and theirs.
- Deleting a row on one side while the other side changes it is a `RowDelete` conflict.
- Deleting a table on one side while the other side changes it is a `TableDelete` conflict.
- A migration on one side merges cleanly when the other side left that table exactly as it was at the ancestor: the migrated table is taken. Two different tables whose schemas differ from the ancestor, including a migration against a row edit in the old schema or two different migrations, become a `TableSchema` conflict. The caller picks a whole side; the merge never combines rows across different schemas silently.
- If one side is unchanged from the ancestor, the other side's change is taken directly.
- If both sides add a row with the same key and different cells, the differing cells are reported as conflicts.
- If the target is an ancestor of the source, the merge is a fast-forward (the branch moves to the source commit without a new commit). If the source is already contained, the result is up to date.
- A clean non-fast-forward merge writes a merge commit with both tips as parents. A merge with unresolved conflicts writes nothing.
- Conflicts have stable 0-based ordinals in deterministic table/key/column order. Resolution picks `.Ours` or `.Theirs` per conflict; v0.1 has no automatic conflict resolution.

A merge never overwrites data silently: every collision is either resolved by the caller or reported and blocks the branch update.

## SQL reads

`sql` loads the selected snapshot's tables into a private in-memory SQLite database through `bsqlite`, then runs exactly one `SELECT` statement. SQL writes (`INSERT`, `UPDATE`, `DELETE`, DDL) are not accepted; writes always go through tables and commits.

Output is tab-separated with a header row. `NULL` prints as `NULL`, blobs print as `X'hex'`, and integers/text print normally. The whole snapshot is materialized in memory for the query, so memory use grows with the size of the snapshot being queried.

## Storage and format

- Storage is the Blood `kv` engine (`kv` provides the write-ahead log, checksums, transactions, snapshots, and the single-writer lock). `bl` adds the object model above it.
- Every table chunk is written once and named by the BLAKE3 hash of its bytes. Reads verify the hash.
- Rows are sorted by primary key and split into chunks of 64 rows. Unchanged chunks keep the same hash, so a small commit stores only changed chunks and the table root.
- A schema migration writes a new table root (with the new schema and rewritten chunks) under the same table name. Old table roots and chunks are untouched, so old snapshots keep decoding with their original schema.
- A snapshot root maps table names to table-root hashes. A commit record contains the snapshot root, parent commits, author, time, and message.
- Keys: `obj/<hash>` stores objects, `commit/<hash>` stores commit records, `ref/<branch>` stores a raw 32-byte commit hash, `head` stores the current branch name, `merge/<branch>` stores a pending merge, and `meta/format` stores the format version (`1`).
- Objects are written before the commit record and branch ref. The commit record and branch-ref update happen in one `kv` write batch, so a reader sees either the old tip or the new tip. A crash can leave unreferenced objects; `fsck` reports them as orphans, and `bl gc` removes them.
- Table schema changes are explicit migrations; normal commits still keep an existing table's schema immutable. Format version 1 is the v0.1 format; the version tag is stored in `meta/format` and in binary records so future changes can be rejected explicitly.
- Hashing is integrity, not encryption. Repository files are not encrypted.

The format and repository layers use only content hashes and atomic `kv` batches; no checksum or hash is treated as a security boundary.

## Limits in v0.1

- One writer at a time per repository directory (enforced by the `kv` lock).
- No server, sync, replication, or PostgreSQL protocol.
- No SQL writes, secondary indexes, or automatic conflict resolution.
- Schema migrations support `add`, `rename`, and `drop` only; they do not convert column types, and conflicting schema changes need a whole-table choice.
- `sql` reads the entire queried snapshot into memory and allows one `SELECT` per call.
- Branch deletion does not delete history immediately. `gc` removes unreachable history and orphan objects; `fsck` only reports orphans.

## Tests

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
```

The test files cover:

- `format_tests.blood`: random table round trips with re-encode byte equality, chunk hashing on one-row changes, corruption/version rejection, schema and key checks.
- `merge_tests.blood`: hand-written merge rules first, then generated-input property tests with shrinking for no lost updates, conflict reporting, and merge symmetry.
- `migration_tests.blood`: pure add/rename/drop rules, key handling, invalid plan rejection, old snapshot and SQL readability after migrations, branch isolation, schema-change merge rules, and CLI spec parsing.
- `model_tests.blood`: a `verify` finite model proving commits stay immutable, branches do not move backward or abandon commits, and merge commits keep the union of both sides' changes.
- `gc_tests.blood`: removes orphan objects and unreachable commits, keeps branches, old snapshots, and pending merges (including a deleted source branch), resolves the pending merge after `gc`, checks idempotence, and refuses to delete when `fsck` fails.
- `repo_tests.blood`: commits, parents, branches, fast-forward and merge commits, conflict/pending/resolve, lock, time travel, schema rejection, corruption detection, and `fsck`.
- `sql_tests.blood`: identical queries against `bl`'s SQL path and rows loaded independently into SQLite; TSV rules; rejected writes.
- `crash_tests.blood`: the simulated file system fails writes at each step; after crash/reopen every case shows either the complete old commit or the complete acknowledged new commit, followed by `fsck`.
- `soak_tests.blood`: 1,000 random commits across 5 branches with merges and conflict resolutions, ending in `fsck`.

The package pins Blood `0.0.27` and locks dependency commits in `package.lock`. Upgrade the compiler and dependencies only as a deliberate change.
