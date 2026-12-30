# Security policy

`bl` is a local embedded database for one writer on one machine. It is designed to protect data integrity against crashes and accidental corruption. It is not designed as a multi-user security boundary.

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x (format version 1) | Yes |
| Older or unreleased snapshots | No |

Security fixes target the current `main` branch. Format version 1 is the only format in this release line.

## Reporting a vulnerability

Report security issues privately. Do not open a public GitHub issue.

Use the repository's **Security** tab on GitHub and choose **Report a vulnerability** (private vulnerability reporting), or contact the maintainer directly through GitHub at [@Samyra312007](https://github.com/Samyra312007). Include:

- The affected commit or version and the format version.
- Your Blood version, operating system, and compiler version.
- A short description of the impact and the attack path.
- A minimal reproduction, proof of concept, or crash input if you have one.
- Any relevant logs or error output, with secrets and personal data removed.

Please do not include real secrets, private keys, or personal data in a report. Send only the smallest data needed to reproduce the problem.

This is a small project maintained on a best-effort basis. We will try to confirm the report, agree on a fix and disclosure plan, and credit you if you want credit. Please keep the issue private until a fix or mitigation is available.

If the issue is in Blood, `kv`, `sql`, `bsqlite`, or another dependency, report it to that project as well when appropriate.

## Security model

### What `bl` protects

- **Accidental corruption:** objects and commit records are content-addressed with BLAKE3. Reads verify hashes, and `fsck` checks the format tag, hashes, commit links, branch refs, pending merges, and object references.
- **Partial writes on crash:** objects are written before commit records and branch refs. The commit record and branch-ref update use one `kv` write batch, so a reader sees either the old tip or the new tip after recovery.
- **Silent data loss during merge:** conflicting cell, row, table, and schema changes are reported instead of silently overwritten. A merge with unresolved conflicts does not move the branch.
- **Bad schema changes:** migrations validate the whole plan before writing. A failed plan does not move the branch.
- **Unsafe garbage collection:** `gc` runs `fsck` first and refuses to delete when `fsck` fails. It keeps every branch, HEAD, pending merge record, and all history and objects those roots need. Deletions go in one `kv` batch.
- **SQL writes:** `sql` accepts one read-only `SELECT` and rejects write statements and DDL through the `bl` SQL path.

### What `bl` does not protect

- **No encryption at rest.** Repository files, table data, commit messages, authors, and history are stored in clear form. Do not store secrets or sensitive personal data unless the storage location is protected by other means.
- **No login or access control.** Anyone who can read the repository directory and files can read all committed tables and history. Anyone who can write them can modify, replace, or delete the repository and cause denial of service. Use operating-system file permissions and disk encryption.
- **No signatures or tamper-evident authentication.** Content hashes detect accidental corruption and some simple tampering, but they are not signatures. Hashes are an integrity check, not a security boundary. A party with write access can rewrite history and refs. There is no trusted author verification.
- **No network security.** There is no server, sync, remote protocol, or network listener. Do not expose the repository files over a network file share to untrusted writers.
- **No secure erase.** Deleted tables, unreachable commits, and garbage-collected objects may remain in files, free space, snapshots, backups, or the underlying `kv` storage. `bl` does not promise secure deletion.
- **No sandbox for SQL.** `sql` runs a `SELECT` through an in-memory SQLite database created by `bsqlite`. The whole queried snapshot is loaded into memory. Untrusted or very complex queries can consume CPU and memory. Run only queries you trust, and do not treat SQL as a sandbox for hostile input.
- **No hostile-repository defense beyond format checks.** A malicious repository can cause `bl` to return errors or consume excessive resources. Do not open repositories from untrusted sources on a machine where that matters.
- **No multi-user concurrency control.** There is one writer lock per repository directory. It prevents two `bl` writers at once; it is not a multi-user authorization system.

## Safe use

- Restrict repository directory permissions to the account that runs `bl`.
- Back up the repository directory as a whole. A backup of only some objects or refs is not a consistent snapshot.
- Run `bl fsck` after crashes, disk errors, or suspicious behavior.
- Run `bl gc` only when you want to discard unreachable history. Commit and push or back up anything you need first. Pending merges and branches are kept, but commits reachable only from deleted branches are removed.
- Do not commit secrets. History keeps old values, and `gc` cannot remove data still reachable from a branch.
- Keep a table backup before a migration if you need a copy outside the repository. Old commits keep old schemas, but `gc` can remove them if they become unreachable.
- Use the pinned Blood toolchain and locked dependencies in `package.lock`. Review changes to `package.blood` or `package.lock` carefully.
- Treat author names, commit messages, table names, and SQL queries as untrusted when they come from another person.
- Verify that `bl` is the program you expect before running it on important data; the CLI is a build artifact from this source tree.

## Dependency and build notes

`bl` uses `kv` for storage, `sql` and `bsqlite` for read-only SQL, and `verify` for model tests. Those packages are pinned in `package.lock`. Native builds use Clang and `lld` from your system. Problems in those components may need an upstream fix in addition to a change here.

The release does not ship a server, daemon, or network service, so there is no listening port or remote authentication surface to secure.
