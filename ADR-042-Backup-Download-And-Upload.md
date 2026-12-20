# ADR-042: Backup Download and Upload

## Status

Accepted (implemented: #2405)

Extends [ADR-037](ADR-037-Backup-Archive-Format-And-In-Place-Restore) (archive format and restore) and [ADR-041](ADR-041-Personal-API-Tokens) (session-only routes).

## Context

Admins want to keep a copy of a backup off the server and to bring in a backup made elsewhere. Until now an archive never left `BACKUP_DIR` through the app, and the restore read only files that Cornerstone or someone with host access had put there. Upload turns the archive into untrusted input, and download takes the database, with its credentials, off the server. Backups can be many GB because they contain the photos.

## Decision

### 1. Files in `BACKUP_DIR`

| Name | Meaning |
| --- | --- |
| `cornerstone-backup-<ts>.tar.gz` | Created here (`source: "local"`) |
| `cornerstone-upload-<uploaded ts>-created-<ts>.tar.gz` | Uploaded (`source: "upload"`) |
| `.cornerstone-backup-<ts>.partial` | A backup being written |
| `.cornerstone-upload-<uuid>/` | An upload being received and checked |

- `<ts>` is `YYYY-MM-DDTHHMMSSZ`. The server generates every name; the client's file name is never used.
- The file name is the only marker for an upload. There is no sidecar file and no database row: a restore would replace the row, and a sidecar can get lost.
- `created` comes from the name of the database snapshot inside the archive. If that has no valid past timestamp, it is the upload time.
- Both kinds of files get their final name by `rename` when complete, so a half-written archive is never listed, downloaded or restored.
- Startup deletes leftover `.partial` files and `.cornerstone-upload-*` directories.
- With no manifest (format v1), an uploaded archive uses its newest snapshot by name, because its original file name is unknown. A bare database file without a snapshot is not accepted. Local archives keep the order of ADR-037 §7.
- **Retention** counts and deletes only local backups. Uploads stay until an admin deletes them.
- **Home › Check backups** counts only local backups. An uploaded file is not a backup of this instance.
- The same content uploaded twice gives two entries; nothing is ever replaced. If a name is taken, the upload timestamp moves on by one second.

### 2. Download

`GET /api/backups/:filename/download` opens the file first (`O_NOFOLLOW`, regular files only), takes `Content-Length` from the open handle and streams it. Because the handle is open, a delete or a retention run does not break a running download. No `Range` support, no compression, and no `HEAD` route (Fastify's automatic one would read the whole file).

**CSRF.** `SameSite=Lax` sends the cookie on a top-level navigation from another site. Such a link could make an admin's browser save a backup, although the other site cannot read it. The route therefore refuses requests whose `Sec-Fetch-Site` is `cross-site` or `same-site`. Browsers omit this header on plain HTTP; the request is then allowed.

### 3. Upload

The request body is the raw file with `Content-Type: application/gzip`, not multipart. The photo limit and the 50 MB multipart cap do not apply, and the content type forces a CORS preflight, so no other origin can send it.

The archive is checked **while it arrives**, in one pipeline: count bytes, write to the temp file, gunzip, parse tar. Only small chunks are in memory. The content of the gzip must be a tar: a second compression inside (gzip or zstd, which node-tar would unpack by itself) is refused, because it would bypass the size count. A wrong file is refused at its start, and after the last byte only the database check remains (§5, in a child process). A check after the upload would leave the connection silent for minutes, and proxies would cut it.

Limits:

| Limit | Value |
| --- | --- |
| Compressed size | `BACKUP_UPLOAD_MAX_SIZE_MB`, default 20480 (20 GB) |
| Free space kept on the `BACKUP_DIR` volume | 512 MiB; checked at the start and every 64 MiB |
| Decompressed size | 100 × the compressed bytes so far + 1 GiB |
| Entries | 1,000,000 |
| Database snapshots in the archive | 16 entries, together 2 GiB; an empty one creates no file and does not count as a database |
| Manifest | 64 KiB |
| No data received | 2 minutes, then the upload is aborted |
| Speed | at least 600 KiB in every 60 seconds after the first 5 minutes, else the upload is aborted. A client that sends a few bytes now and then would otherwise hold the upload lock for ever |
| Parallel uploads | 1 |

The upload has its own lock, not the backup/restore lock, so a slow upload never stops a scheduled backup.

**Refusing an upload early.** The server answers and removes its temp files at once, so a new upload can start. A browser that is still sending does not read the answer, and closing the connection would make it report a network error instead of the reason. Node drains a request body by itself only if nobody has read from it, not one that was read halfway. So `discardRequestBody` reads the rest and drops it, within limits: 2 GiB, 10 minutes, and 120 seconds without data. Past a limit it closes the connection. Once the answer has been sent, Node's keep-alive timeout (72 seconds in Fastify) replaces the 120 seconds. The request is never piped or read with `for await`, because both destroy it on an early exit.

**Parser errors.** Since tar 8 (#2413) the upload and the restore pre-pass use node-tar's pull parser: the code gives it input with `push()` and asks for events with `next()`. A damaged archive makes those calls throw, inside our own `try`, so no late `error` event can end the process, and the parser needs no listener. The extraction uses `tar.extract({ input })`; its problems arrive in `onwarn` or as the rejection of that call.

**Cancel.** If the client cancels during the check, or before the answer is delivered, the file is not kept.

### 4. Archive rules (upload and restore)

One shared entry check is used by the upload scan, the restore pre-pass and the extraction:

- only regular files and directories; links, devices, FIFOs and unknown types are refused, not skipped (node-tar marks an entry type it does not know with `ignore`; such an entry is refused);
- one common root directory; no absolute path, empty, `.` or `..` segment, backslash, or control character (U+0000 to U+001F, U+007F);
- no link target on a file or directory entry (`linkpath`, also when set by an extended header). A genuine archive has none. tar 8 ignores such a target, but other tar programs may not, and tar 7 could wait for ever for it. The check reads the target wherever an entry can carry it: the parsed entry, the header block and the extended headers (`entryLinkTarget`).

The restore also has these rules, for every archive:

- The archive is opened with `O_NOFOLLOW`, for the pre-pass and again for the extraction.
- The pre-pass compares the number of entries with the free inodes of the data volume. A file system that reports 0 inodes or 0 blocks is not checked for that value.
- Restored files get mode 0600 and directories 0700, whatever the archive says. The data directory belongs to the app alone.
- **Watchdog.** The pre-pass and the extraction fail when they make no progress for 120 seconds. Progress means bytes read from the archive or a new entry reached, so a slow disk with a large backup keeps going. A stalled run fails in Phase A, before anything is swapped, and the current data stays.

The restore fixes that this needs (a failed write fails the restore, migrations before the swap) shipped first, for every archive: ADR-037 §4 and §6.

### 5. The database of an uploaded backup

The check runs twice: at upload on a temporary copy, and at restore on the staged database. It upgrades and cleans the file it checks.

**In a child process.** A hostile definition (a `CHECK` or an index with `zeroblob`, or millions of objects) can keep SQLite busy inside one native call for minutes, and nothing in the server process can interrupt that. `backupCheckRunner.ts` therefore starts the compiled `backupCheckChild.js` with `spawn(process.execPath, …)`, without a shell:

| Bound | Value |
| --- | --- |
| Time | 120 seconds, then `SIGKILL` |
| Memory | `SIGKILL` above 768 MiB, read as `VmRSS` from `/proc/<pid>/status` every 100 ms; JavaScript heap 256 MiB |
| Out of memory | the child sets its `oom_score_adj` to 1000, so the kernel kills it before the server |
| Environment | only `SQLITE_TMPDIR`, the folder of the checked file, which is also the working directory. A read-only container has no other place for temp files |
| Result | a fixed exit code; stdin, stdout and stderr are not connected, so nothing from the file travels back |

SQLite's own `hard_heap_limit` has no effect, because better-sqlite3 is built with `DEFAULT_MEMSTATUS=0` (measured). The child is also killed when the client leaves and when the server exits. A **watchdog thread** inside the child is the second line: it ends the process 10 seconds after the time limit, or within about a second when the parent is gone, for example after a hard crash. It is a worker thread because the main thread can be stuck in a native call, where no timer runs. The parent waits until the process is gone, and after a success it requires a regular file without `-wal`, `-shm` or `-journal` beside it. A crash, a limit or an unknown exit code means `invalid`. If the script is missing, the upload or restore fails; the file is never checked in the server process instead.

**Steps**, with `trusted_schema = OFF` and `cell_size_check = ON`:

1. The definition of `_migrations` is the genuine one. Read its names, at most 10,000. The cap only bounds the read; it must not be near our own number, or a backup from a much newer version would be called invalid, not newer. An unknown name above our newest one means a newer version; any other unknown name is invalid.
2. **The complete schema equals a reference database at the file's own level**: every `sqlite_master` row with its type, name, table and SQL text, nothing extra and nothing missing. The reference is an in-memory database with exactly those migrations applied. This refuses every trigger, view, virtual table, default, conflict clause, check or generated column that is not ours, and a forged `_migrations` table. `sqlite_stat1` to `sqlite_stat4` are left out of the comparison and then dropped.
3. `quick_check` must be `ok`.
4. `REINDEX`. `quick_check` does not compare an index with its table, and a forged index could hide rows from the later steps or from the app.
5. Run the pending migrations.
6. The complete schema equals a reference database with all migrations.
7. Every `photos.id` is a lowercase UUID and every `photos.mime_type` is an allowed image type. The id becomes a directory name that is read and deleted, and the type is sent as `Content-Type`. The photo routes accept only UUIDs as well.
   At least one active admin (`role = 'admin'`, not deactivated) who can sign in exists: an OIDC admin (`auth_provider = 'oidc'` or an OIDC subject), whether or not OIDC is configured on this server, because the owner may set it up after moving; or a local admin whose password hash login would accept (`scrypt`, the parameter sets login accepts, 16-byte salt, 64-byte key; one check in `server/src/services/scryptHash.ts`, shared with login). Without such an admin the set-up page could be open after the restore, and the first visitor would become admin.
8. Delete all sessions and API tokens, clear all DAV tokens, and delete all OAuth data: `oauth_tokens`,
   `oauth_grants`, `oauth_authorization_requests`, then `oauth_clients`
   ([ADR-043](ADR-043-MCP-Server-And-OAuth-Authorization-Server)). Then count that none is left (the count
   covers `oauth_tokens`, `oauth_grants` and `oauth_clients` too). Client rows are deleted although they hold
   no secret, because a crafted row would skip every registration check (redirect URI rules, name
   sanitising, the pending cap).
9. Leave WAL mode, then close (ADR-037 §6).

**A file SQLite cannot read is `damaged`, at any step.** When SQLite reports the file as corrupt
(`SQLITE_CORRUPT`: page or b-tree corruption, found by `quick_check` or by any later read; or `SQLITE_NOTADB`: not a database file. A `SQLITE_CORRUPT` whose message is "malformed database schema" is a forged schema and stays `invalid`), the result is
`damaged` (`BACKUP_DAMAGED`), not `invalid`, whichever step hits it. A readable file whose schema or
content is wrong (a forged schema, unknown migrations, a missing admin) stays `invalid`.

**At restore** this is part of Phase A (ADR-037 §4): the live database is open and nothing has been moved. Startup recovery never runs it.

**Local backups** are checked in the server process and without limits, because a slow disk must never make the owner's own backup unusable: `quick_check`, migration level, pending migrations, sessions deleted, WAL mode left.

**Rules for migrations.** The comparisons in steps 2 and 6 include the SQL text, so a genuine backup is refused if its schema was built from other text than the bundled files. Therefore:

- A migration file is never edited after it was released (any tag, beta included), not even a comment or a space inside a `CREATE` statement. A new migration fixes a released one.
- The same holds for the text of `CREATE TABLE IF NOT EXISTS _migrations (…)` in `server/src/db/migrate.ts`, including its line breaks and indentation. SQLite stores it as written, and step 1 compares it. Reformatting that string refuses every existing backup.
- The schema changes only through migrations. An instance whose schema was changed by hand can still restore its local backups, but every instance refuses them as uploads.
- A migration removes a trigger only with `DROP TRIGGER IF EXISTS`.

Databases built from all 619 release tags (the 11 oldest have no migrations) and then upgraded match the reference. So do databases that went through the releases one by one, from every starting point, with beta tags and without, both at each level on the way (step 2) and at the end (step 6).

The app's own connection also sets `trusted_schema = OFF`.

### 6. Credentials

- **Sessions are no longer part of a backup.** The raw snapshot loses its sessions and is then copied with `VACUUM INTO` into a new file, which is archived. A downloaded file would otherwise contain usable session ids. `secure_delete` was measured and is not enough: session ids stayed readable in the file. Creating a backup briefly needs twice the database size on the data volume.
- **Every restore deletes all sessions**, because local archives made before this change still contain them. Everyone signs in again after a restore.
- A backup still contains password hashes, DAV tokens in plain text, API token hashes and OAuth token hashes. The UI and docs say that the file must be kept safe.
- An uploaded file has been outside the server, so its tokens are not trusted (§5 step 8). Agents need new tokens, calendar apps must be connected again, and every MCP client must register and authorize again (the upload loses all OAuth clients, grants, tokens and pending authorization requests; for the sbx gateway: `sbx mcp auth rm <name>` and authorize again, or remove and re-add the server). Local backups keep their tokens (ADR-041 §6) and their OAuth clients and grants (ADR-043 §6).

### 7. What remains risky

- **Accounts come with the database.** After restoring an uploaded backup, its users, passwords, roles and OIDC links apply. Someone else's admin gets in, and the current admin may have no account. The software cannot decide this; the restore dialog says it, and the docs say to check Settings › Users.
- The content itself can be false. No check can detect that.
- **The child process is not a sandbox.** It runs as the same user as the server. It keeps a freeze, a crash or high memory use away from the server, but a SQLite defect that runs foreign code could read and change everything the server can.
- Where `/proc` does not exist (not Linux), only the time limit and the JavaScript heap limit apply.
- A check that is stopped by the time limit is reported as "not a Cornerstone backup"; the log names the real reason. A genuine database of 991 MB took 6.5 seconds.

### 8. Versions

The manifest gets an optional `appVersion`, from the `APP_VERSION` environment variable that the Docker build sets. It is only used for messages; the migration level decides. `formatVersion` stays 2.

## Alternatives considered

- **Multipart upload**: needs its own exception from the global cap and gives no exact size up front.
- **Chunked, resumable upload**: much more code for a rare admin action.
- **Only free space as the limit**: the admin must see a limit before starting.
- **Background check with polling**: not needed, because the check runs during the upload.
- **Rebuilding the database**: create a fresh database from the migrations and copy only the rows of known tables. No schema object of the file would survive, so the schema checks would not be needed. Not done for now: the copy needs an upgrade to the current level first, so the file must be opened and migrated anyway, and it adds a second full copy. It is the next step if the checks ever prove too weak.
- **Signed backups**: would refuse backups from other instances, which is the purpose of the upload.

## Consequences

- Moving to another server works without host access.
- A reverse proxy can refuse or cut large uploads (body size, read timeout, buffering). The docs list the settings; the app cannot change them.
- Released migration files are frozen (§5, Rules for migrations).
- Interrupted downloads and uploads start again from zero.
- Photos stored outside the data directory are still not part of a backup (ADR-037 §9).

## Amendments

- **2026-12-20 (PR #2427, ADR-043):** §5 step 8 and §6 extended to the OAuth tables: an uploaded backup loses all OAuth tokens, grants and pending authorization requests, and the count check covers `oauth_tokens` and `oauth_grants`; `oauth_clients` stay. §5 now says that a file SQLite reports as corrupt is `damaged` at any step, while a readable file with a wrong schema stays `invalid`. Found by the CI diagnosis of PR #2427.
- **2026-12-20 (PR #2427 follow-up):** §5 step 8 now also deletes `oauth_clients` (last, after tokens, grants and authorization requests; covered by the count check), and §6 says every MCP client must register again after an uploaded backup. Reason: client rows are trusted only when they came through registration or a local restore.
- **2026-12-20 (PR #2427 review):** the damaged rule names `SQLITE_NOTADB` too, and states that a `SQLITE_CORRUPT` "malformed database schema" (a forged schema) stays `invalid`, as the code does.
