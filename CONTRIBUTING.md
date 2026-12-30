# Contributing to bl

Thanks for helping improve `bl`. This project is a small embedded versioned table database written in Blood. It favors clear rules, simple code, and data safety over feature count.

Please read this guide and [SECURITY.md](SECURITY.md) before opening a change.

## Core rules

Keep these rules in mind for every change:

- Never overwrite committed data silently. Merge conflicts must block the branch update until the caller resolves them.
- Treat old commits as immutable. Old snapshots, tables, and SQL queries must keep working after new features are added.
- Change a table's schema only through an explicit migration. A normal commit must keep rejecting schema replacement.
- Keep writes atomic. A crash must leave either the old state or the complete new state; `fsck` must pass after recovery.
- Keep garbage collection conservative. It must keep branches, HEAD, and pending merges, and it must refuse to delete when `fsck` fails.
- Keep v0.1 small. Do not add a server, network protocol, SQL writes, secondary indexes, or automatic conflict resolution without a design discussion.

## Requirements

- Blood **0.0.27**, as pinned in `package.blood` and `package.lock`.
- Clang 16 or newer and `lld` for native builds and the full test suite.
- Git. Use a branch for each change and open a pull request on GitHub.

Put Blood on `PATH` before running commands:

```sh
export PATH="$HOME/.blood/bin:$PATH"
```

Do not upgrade Blood or dependency commits in `package.lock` as part of an unrelated change. A toolchain or dependency update must be its own deliberate change with a clear reason.

## First setup

Run these commands from the repository root:

```sh
blood guide
blood guide list
blood check
blood test
blood build bl.main -o ./bl
./bl --help
```

`AGENTS.md` has the short project rules for coding agents and editors. Blood 0.0.27 has specific syntax and ownership rules; read the guide topics you need before editing an unfamiliar file.

`blood test` caches verdicts. Use a fresh run when you want to verify the whole suite:

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test
```

To run one file or one test while developing:

```sh
blood test gc_tests.blood
blood test 'gc: removes orphan objects and unreachable commits, keeps branches and pending merges' --engine native
```

## Making a change

1. Create a branch from up-to-date `main`.
2. Keep each commit focused on one behavior, fix, or document change.
3. Add or update tests for changed behavior. A bug fix should have a regression test.
4. Run `blood check` and the tests that cover your change. Run the full fresh suite before you finish.
5. Update [README.md](README.md) when you change a command, exit code, JSON input, format rule, merge rule, migration rule, or GC rule.
6. Commit with a short message that says what the change does.

Commit message examples:

```text
Add garbage collection for unreachable history and orphan objects
Fix old snapshot lookup after a table rename
Document the merge conflict order
```

Use the active voice. Do not add attribution trailers or generated-by lines.

A pull request should include:

- What problem it solves and why.
- What behavior changed, including any format or CLI compatibility impact.
- Which checks and tests you ran.
- What you did not test, if anything.

## Code guidelines

- Keep library code in `namespace bl`. CLI code lives in `cli.blood` and calls the library instead of touching storage directly.
- Return `bl.Error` values consistently. Do not turn corruption or missing records into silent defaults.
- Close linear resources such as `Repo` and `kv.KvDb` on every exit path. Use `defer` or a tightly scoped block.
- Write objects before commit records and branch refs. Put the commit record and branch-ref update in one `kv` write batch.
- Keep data encodings deterministic so equal tables produce equal bytes and hashes.
- Do not weaken `fsck`, merge conflict checks, migration validation, or GC root checks to make a test pass.
- Tests that use a temporary repository must use `std.r#test.TempDir`, `provide { std.sys.SystemEnv, std.sys.SystemFs }`, and a deferred cleanup. SQL tests use `provide { std.sys.Host }`.
- Prefer small, focused helper functions and explicit types when Blood needs them for inference.
- Keep comments short and useful. Explain a safety rule or a non-obvious invariant, not the syntax.

## Where things live

| File | Role |
| --- | --- |
| `format.blood` | Table, value, commit, snapshot, and pending-merge types; encoding; decoding; validation. |
| `repo.blood` | Repository open/close, objects, commits, branches, resolve, pending merges, migrations, GC, and `fsck`. |
| `merge.blood` | Table diff and three-way merge rules with conflict reporting and explicit choices. |
| `migration.blood` | Pure `add`, `rename`, and `drop` migration operations and validation. |
| `query.blood` | Read-only SQL `SELECT` over a snapshot through SQLite, and TSV output. |
| `cli.blood` | Command-line parsing, JSON table and migration input, output, and exit codes. |
| `*_tests.blood` | Unit, property, model, crash, soak, migration, GC, SQL, and repository tests. |
| `README.md` | User guide, format description, rules, limits, and test list. |
| `SECURITY.md` | Security model, reporting process, and unsafe-use limits. |

## Testing expectations

The test suite covers these areas:

- **Format and model tests:** deterministic encoding, corruption rejection, and branch/commit invariants.
- **Repository tests:** commits, branches, merge commits, pending merges, locks, time travel, schema rejection, and `fsck`.
- **Merge tests:** hand-written merge cases plus generated property tests for no lost updates and conflict symmetry.
- **Migration tests:** pure migration rules, old snapshot readability, SQL after migration, branch isolation, and schema conflicts.
- **GC tests:** unreachable history and orphan removal, preserved branches and pending merges, idempotence, and refusal on failed `fsck`.
- **SQL tests:** compare `bl` results with rows loaded independently into SQLite, and check rejected writes.
- **Crash and soak tests:** injected write failures and a long multi-branch history ending in `fsck`.

When you add a new safety rule, test both the success case and the failure case. For storage changes, include an `fsck` check after the operation.

## Reporting security issues

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) to report it privately.
