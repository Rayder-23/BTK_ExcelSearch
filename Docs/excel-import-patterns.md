---
title: Importing Excel files into an application - patterns and lessons
status: current
last_verified: 2026-12-01
source: https://github.com/Rayder-23/BTK_ExcelSearch (commit 8d3eecc, 2026-10-28)
scope: Any application that loads spreadsheet rows into a database. Not tied to a language, framework or project.
---

# Importing Excel files into an application

This file is self-contained: you should not need to open the source repository to use it. It records the design, rules and measured lessons of **ExcelSearch**, a desktop app that imports bank-transaction workbooks (up to 200,000+ rows) into SQL Server or SQLite and searches them. Source: <https://github.com/Rayder-23/BTK_ExcelSearch>.

Names here are generic: **batch** (one uploaded file), **staging** (its rows waiting for approval), **target** (the real table). Code references are .NET because the source is; the rules are not.

Sections 1-18 describe what the source does or measured. Section 19 turns that into decisions to make. Section 20 lists what the source does **not** cover, and is advice rather than evidence.

## 1. The pipeline

```
choose file -> parse (streamed) -> create batch -> bulk load into staging -> classify in the database
            -> preview (user reviews, chooses) -> [re-check] -> commit  OR  discard
```

Nothing touches the target before commit. Parsing, storage and screen are separate layers: the parser knows nothing about the database, the store knows nothing about spreadsheets or screens, and the screen logic uses interfaces only, so each can be tested alone.

## 2. Principles

1. **Preview before writing.** The user sees what each row will do, in counts and row by row.
2. **Never guess a value.** An unrecognised date or amount makes the row invalid with a message.
3. **Never silently drop or overwrite.** Every row ends in a named group with a stated outcome.
4. **One bad cell must not stop the file.** It invalidates its row only.
5. **Re-verify at write time.** The preview can be out of date; the commit must not rely on it.
6. **All or nothing.** The commit is one transaction.
7. **Expected failures are results, not exceptions.** "Already committed", "locked", "data changed" come back as typed outcomes with a plain sentence for the user.
8. **Memory stays flat** whatever the file size, for import and export alike.

## 3. Reading the file

- **Stream it.** Read one row, normalise, validate, hand it on, drop it. Never build a list of the whole file.
- **Hash the file** (SHA-256, streamed) and store the hash on the batch, to recognise a file seen before. Decide whether a repeat is blocked or only warned. The source stores it for a warning that it never actually shows, which is a gap to avoid.
- **Open with shared read access**, so a workbook still open in Excel can be imported.
- **Find the header row**: scan the first N rows (source: 10) of each sheet for the first row holding all required headings; use the first sheet that has one. Title lines above the header are normal.
- **Match headings by name, in any order.** Normalise each heading to lower-case letters and digits only (`Txn Ref/ Seq No` becomes `txnrefseqno`), then look that up in an alias table that maps normalised spellings to fields. Put the source files' real misspellings in the alias table. If a heading repeats, the first wins. Unknown columns are ignored.
- **Require as few headings as possible**, only those without which a row means nothing.
- **Reject a bad file as a whole**, naming the problem (missing headings, listed; not a readable workbook). A rejected file creates no batch.
- **Skip fully blank rows** silently.
- **Keep the sheet row number** on every row. Every message and export refers to it.
- **Check how your library reports Excel error cells** (`#DIV/0!`, `#N/A`). ExcelDataReader returns them as empty, so a broken cell looks blank and can import as valid. The source detects them from the sheet XML (`t="e"`): a cheap byte search first, a full parse only if one exists.
- Read formula cells by their stored value.
- Release the file when reading ends, fails or is cancelled.

## 4. Normalising and validating cells

Keep these as pure functions with no spreadsheet types, so they can be tested directly.

| Kind | Rule |
|---|---|
| Text | Trim; blank becomes null. |
| Number in a text column | Plain digits: no `1E+12`, no trailing `.0`. |
| Identifiers (account no, national ID, reference) | Store as **text**: leading zeros matter and values overflow integers. Strip formatting where only digits are meaningful. |
| Amount | Accept numbers, or text with thousands commas. Round to the column scale, half away from zero. Junk, NaN and absurd magnitudes are errors. |
| Date | A real date cell, an Excel serial number in a valid range, or text in an **explicit list of formats**. Choose day-first or month-first once; `03/04/2024` must never depend on the server's locale. |
| Too-long text | Mark the row invalid **and** truncate the value, so it can still be stored in staging. |

- Collect **all** errors of a row and join them (cap the joined length to the column).
- Parse with the invariant culture.
- One odd value must never throw. The source once crashed a whole parse on a number too large for a decimal.

## 5. Row identity and duplicates

Decide this before designing tables.

- **Row hash**: SHA-256 of every business field in a fixed order, invariant formatting, null as empty, joined with a separator that cannot occur in cell text (U+001F). Leave derived values out. It answers "is this exactly what we already have?" cheaply.
- **When the data has a reliable key**: same key + same hash = already there (skip); same key + different hash = **conflict** (the user decides); unknown key = new. The same key twice in one file with different values makes **every** such row invalid, each naming the other rows; identical copies keep the first and skip the rest.
- **When it does not**: do not force one. Use a surrogate primary key, keep the business key optional and unique only where complete (a filtered or partial unique index). Rows without a key are compared by hash, then by hints, and **flagged, never blocked**: the user can tick "skip flagged duplicates". Genuine identical transactions exist, so a hint must not delete data.
- **Hints in tiers**, strongest first, each recording *why* it matched so the preview can say so (for example: same reference with other values; same slip number + date + account + amounts; same date + amount + branch + bank). Keep the weak tiers narrow: a row that has a reference is matched only by the reference rule, never by date and amount, and the date + amount rule does not fire when both rows carry different slip numbers. Do not apply a weak rule inside one file where coincidences are common (the source saw hundreds of legitimate same-date, same-amount groups).
- **Derived hints** pulled from free text (numbers inside a description) are useful for searching and matching. Treat them as unreliable, never overwrite the raw text, and keep them out of the hash. Keep the extraction rules in one small module.
- Remember the database **collation**: with case-insensitive keys `ab1` and `AB1` are one key, in the database and in any in-memory comparison.

## 6. Staging schema

**Batch table** (one row per file): file name, sheet name, file hash, imported by, imported at, status (`Staged` / `Committed` / `Discarded`), committed at, and counters: total, new, updated, skipped, rejected.

**Staging table** (one row per file row, valid or not): primary key `(batch id, sheet row number)`; a status; an overwrite flag (default off); error text; row hash; **hash of the matching target row at classification time**; match reason; then the data columns.

- All data columns are **nullable** (invalid rows may lack anything).
- Column types, sizes and collation **match the target**, so comparisons behave identically and the load cannot fail on length.
- Index `(batch, key)` for classification and `(batch, status, row)` for the preview.
- Every statement filters by batch id, so several users can work at once.
- Record the person who imported from the application's user or the OS user, not a shared database login.
- Keep the batch row after the import as the audit trail. Give target rows the batch id and source row number so any record can be traced to its file. The source deletes staging rows once the batch is committed or discarded.

Suggested status codes. Store the numbers and never renumber them:

| Code | Meaning | At commit |
|---|---|---|
| 0 | Pending (loaded, not yet classified) | blocks the commit |
| 1 | Invalid | never written |
| 2 | New | inserted |
| 3 | Already in the database (identical) | skipped (keyed); optional (key-less) |
| 4 | Repeated in this file | skipped (keyed); optional (key-less) |
| 5 | Conflict / changed | written only if ticked |
| 6 | Possible duplicate (hint) | optional |

## 7. Loading staging

- **Use the database's bulk path**, not an ORM saving row by row. This was by far the largest gain measured (section 15).
- Feed it from a **forward-only reader over the lazy parsed rows**, so no list or in-memory table of the file exists. Map columns by name.
- SQL Server: `SqlBulkCopy` with streaming, 10,000-row batches, progress notifications, and **no table lock** so other users can load too. Each bulk batch commits on its own, so on failure or cancel, discard the whole import batch.
- SQLite: one `BEGIN IMMEDIATE` transaction with one prepared `INSERT` re-used per row.
- Write the total row count to the batch **after** the load; the commit uses it to detect a partial load.
- Run the load off the UI or request thread, with progress and cancel. A cancelled load leaves nothing behind.

## 8. Classification

- Do it **set-based in the database**, joined to the target, not one lookup per row from the application.
- Order: (1) repeats inside the file, using window functions over the key or the hash; (2) the remaining pending rows against the target.
- Update in **row-number ranges** (source: 4,000) to stay under SQL Server's lock-escalation threshold (about 5,000 locks), so one import never locks the table for everyone.
- For conflicts, store the target row's hash you saw.
- Write the classification rule **once** and share it between first classification and re-check. If two database engines need two copies, keep them side by side and change them together.

## 9. Preview

- One tab or filter per status, each with its count, and a sentence saying what will happen to those rows.
- **Page on the server** (source: 100 rows). Load a tab only when opened. Never fetch a whole status.
- Sorting uses a **whitelist** of columns mapped to fixed expressions (nothing from the caller reaches the SQL), with the sheet row number as tie-break so paging is stable. Sorting applies to the whole status, not the page.
- Let the user choose which columns to show, from a sensible default.
- **Conflicts show a column-by-column difference**, old value against new, with a short summary per row ("Debit: 12,500 → 13,000"). Compare text exactly (a change of case is a change). Handle "the existing row has since been removed".
- Overwrite is **per row and off by default**, saved as soon as it is ticked so it survives paging; on a failed save, put the box back. Offer "Overwrite all" and "Skip all" over the whole batch, not the visible page.
- Counts shown to the user are **read from the database**, never counted from rows on screen.
- The commit button states the numbers ("Import 103 new, update 2"). The confirmation lists insert, overwrite, skip and not-imported counts. It is disabled when there is nothing to write.
- The result screen reports what was actually written, by group.

## 10. Re-check

Others may change the target while a preview is open. Offer **"Re-check against the database"**:

- Lock the batch row, and refuse if it is no longer staged.
- Recompute only statuses that depend on the target (new, identical, conflict, possible duplicate). Invalid and repeated-in-file rows cannot change.
- Write only rows whose result differs.
- Keep an overwrite tick **only** if the row was a conflict, still is, and the existing row is unchanged; otherwise clear it.
- Report what moved: "10 New → Already in database, 2 New → Conflict; 1 overwrite choice cleared."

## 11. Commit

In one transaction:

1. Take an **exclusive commit lock** (`sp_getapplock`, owned by the transaction; SQLite: `BEGIN IMMEDIATE`) with a timeout (source: 120 s) that returns "another import is committing, try again".
2. Lock the batch row (`UPDLOCK, HOLDLOCK`) and check: it exists and is `Staged`; the staging count equals the recorded total; no row is still pending.
3. **Re-verify against the target as it is now**: a new row that now exists identically becomes a skip; a new row that now exists differently **aborts**; a ticked overwrite whose target hash changed or disappeared **aborts**. On abort write nothing and point to Re-check.
4. Insert and update set-based (`INSERT ... SELECT`, `UPDATE ... JOIN`).
5. **Compare the affected row counts with the expected ones** and roll back if they differ.
6. Set the batch counters and status in the same transaction.

After the transaction, delete staging rows in chunks, outside the lock. A failure there is harmless because cleanup removes them later.

Keep the unique index on the target as the final backstop.

## 12. Discard, cleanup and interruption

- **Discard** first flips `Staged` → `Discarded` with one conditional update (exactly one caller wins), then deletes staging rows in chunks. Committed or already discarded batches are refused with a reason. Because the commit holds the batch row, discard and commit cannot race: the result is one or the other, never a mix.
- **Cleanup** at startup (or on a schedule): discard batches still staged after a set age (source: 24 hours, judged by the **server** clock) and delete leftover staging rows of finished batches. Never touch a recent staged batch.
- **Interruptions**: leaving during a load asks, then cancels and keeps nothing; leaving during a commit is refused; leaving with a preview open asks discard / keep / stay.
- Assume a load can fail half way (a dropped network connection happened in testing) and that the discard may then fail too; cleanup must cope with an empty or partial staged batch.
- Status and error messages stay until dismissed: one can appear after a long unattended import.
- Log the full exception; show the user one plain sentence plus the detail.

## 13. Exports

**Invalid rows** (the way back for the user):

- Export the **original cell values** (numbers stay numbers, dates dates, text text) plus `Source Row` and `Errors` columns, so the user fixes the file and imports it again. The extra columns are ignored on import.
- Re-read the source file **only if its hash still matches**; otherwise (edited, moved, deleted) fall back to the staged values and say so.
- Keep the original headings (name blank ones `Column N`, suffix repeats). Write Excel error text back into error cells.
- With a large file, fetch invalid row numbers in keyset pages and merge them with one pass over the source.

**Any export:**

- Write to `name.part` and rename on success; delete it on cancel or failure; create no file when there are no rows.
- Fetch in keyset chunks (source: 10,000), never offset paging or one huge list.
- Let the user choose columns, from a fixed table of exportable fields.
- A sheet holds 1,048,575 data rows: refuse `.xlsx` above that and offer CSV.
- CSV: UTF-8 with BOM, CRLF, quote fields containing commas, quotes or line breaks. Warn that Excel drops leading zeros when opening CSV.
- Excel limits a cell to 32,767 characters, and XML cannot hold most control characters: cut and strip them.
- **Check your writer's memory use.** One library tested (MiniExcel) kept each sheet in memory until close: +213 MB for 100,000 rows. A forward-only writer (zip in create mode, sheet XML written row by row, inline strings, a small stylesheet for dates, frozen header) used +13 MB.

## 14. Concurrency summary

| Risk | Defence |
|---|---|
| Two users loading | everything scoped by batch id; no table lock; chunked updates |
| Two commits at once | application lock around the commit |
| Commit against discard | conditional status update plus a lock on the batch row |
| Target changed after preview | re-verify in the commit; stored target hash; Re-check |
| Commit twice | status guard |
| Partial load committed | total-row and no-pending checks |
| Readers blocked by a large commit | snapshot reads (`READ_COMMITTED_SNAPSHOT`; SQLite WAL) |

## 15. Measured performance

One synthetic 200,000-row `.xlsx`, a developer PC with a local SQL Server Express. Treat as relative; runs varied 10-25%.

| Step | Result |
|---|---|
| Load with an ORM, row by row | 284 s (705 rows/s), +125 MB |
| Load with `SqlBulkCopy` from a streaming reader | 17 s (about 12,000 rows/s), +42 MB; the insert alone about 4 s |
| Parsing the workbook | 7-14 s: the floor, about 80% of the load once bulk loading is used |
| Classify (set-based) | 6-9 s |
| Commit | 17-27 s |
| `COUNT(*)` from another connection during the commit | 2-62 ms with snapshot reads |
| Re-check, 200,000 rows against 500,000 | about 2 s |
| Export 100,000 invalid rows | about 6 s, +13 MB |
| Real file, 50,921 rows | stage and classify 11 s, commit 4 s |
| SQLite, same 200,000 rows | load 13 s, classify 4 s, commit 14 s (before four more indexes were added to the target; afterwards a 100,000-row commit took 22-38 s) |
| Older database server on another machine over a LAN | whole load about 4x slower (the insert step alone about 7x), commit about 3x; classify unchanged. Not separated: how much is the network, the older server version or its hardware |

- Measure before optimising, and record what was tried and rejected. Rejected after measurement: `WITHOUT ROWID` tables in SQLite (doubled commit time) and ordering the insert by key (slower with many indexes).
- Every secondary index on the target slows the commit; adding four roughly doubled SQLite commit time.
- Not yet tried: parsing and inserting in parallel (producer and consumer).
- For browsing imported data: make the sort tie-break follow the sort direction so an index can be read backwards (one default query went from 2.36 s to 0.01 s with no new index), and run page, count and totals as separate queries so rows appear first.

## 16. Database-specific pitfalls

**SQLite**: money stored as integer cents (decimals become text and then sort and sum wrongly); dates as ISO text; lengths not enforced, so the parser must apply them; `COLLATE NOCASE` is ASCII only; EF's `Contains` is case-sensitive there (use `LIKE` with an escape character); one writer at a time; never on a network share or synced folder; schema versions in `PRAGMA user_version`, refuse a newer file.

**SQL Server**: old versions lack `STRING_AGG`, `OPENJSON`, `CREATE OR ALTER` and inline `INDEX` in `CREATE TABLE`; check the production version early. Filtered indexes need `QUOTED_IDENTIFIER ON` in the creating session (`sqlcmd` defaults to off).

**Schema changes** ship as numbered, re-runnable scripts with tested rollback scripts. Reverting code does not revert the database.

## 17. Testing and sample files

Behaviours worth a test each:

- Parser: header aliases and typos; header below title rows; missing required heading; error cells; blank rows; each date and amount form, and junk; over-long text; hash stability; streaming releases the file; cancel.
- Load and classify: every status; repeats identical and differing; case-insensitive keys; failure mid-load leaves nothing; two batches in parallel.
- Commit: inserts; skips; conflicts off and on; commit twice; partial load; each "changed since preview" case; parallel commits; commit against discard.
- Re-check: each status movement; ticks kept or cleared; unchanged rows untouched; other batches untouched.
- Export: original values; round trip (export invalid, fix, import); source missing or changed; no invalid rows; cancel leaves no file.

Practices: test behaviour and risk, not every property. If two database engines are supported, write contract tests once and run them on both. Database tests take their connection from one dedicated environment variable, never the app's configuration, refuse a database that looks like production, use unique prefixed keys and delete only their own rows.

Keep a **script that generates sample workbooks deterministically**, one per scenario, with the expected preview counts written down: all new; invalid rows; re-import with duplicates and conflicts; repeats within a file; missing required heading; large file for paging; not really an Excel file; headings on row 4 with variant spellings; headings with no data. Keep real files out of version control; they hold personal data.

## 18. Lessons from real data

- **Get real files before fixing the design.** The original design used two columns as the primary key. The first real file had them on almost no rows, so about 99.99% was invalid, and the schema had to be rebuilt.
- Measure how often each column is actually filled before calling it required.
- Different suppliers send different shapes in the "same" file (one had unique references; another had none). Expect per-source rules.
- Headings are misspelled, and the spellings stay.
- Values the user thinks are unique often repeat.
- A column limit chosen from sample data was too small (24 rows rejected out of 50,000); the invalid-row export is what made it visible and fixable.
- Re-importing a file where duplicates are imported by default doubles the rows. Choose that default deliberately and make the consequence visible.

## 19. Decisions to make when applying this

1. Is there a reliable natural key? If so, which columns? If not, what hints exist?
2. For existing records: keep unless ticked (safest), overwrite by default, or never update?
3. For flagged duplicates: import or skip by default?
4. Same file twice: block, warn, or allow? May a discarded or failed file be retried?
5. May a blank cell clear an existing value, keep it, or make the row invalid? Say what a **new** record gets, and do not let a default invent a meaningful value (for example, marking someone absent because a status was blank).
6. Keep staging rows after commit (full audit, more storage), or delete them and keep a batch reference on target rows plus a change log (compact)?
7. Which date order, which time formats, which time zone?
8. How large are real files? Under a few thousand rows, simpler loading is fine; beyond that use the bulk path.
9. Who may import, and who may overwrite?
10. Should exports round-trip through the importer? If so, use the same headings and test that an untouched export shows no changes.

Minimum worth building even for a small import: stage, classify, preview with counts, explicit commit that re-verifies, discard, row-numbered error messages, and a batch record of who, what file and when.

## 20. Not covered by the source

The source is a single-user desktop app reading local files for trusted users. For a web or multi-tenant application also consider the following. These are general cautions, not findings from the source.

- Limit upload size, row count and uncompressed size (an `.xlsx` is a zip), and check the content, not only the extension.
- Authorise every staging action (view, tick, commit, discard) and protect the posts against cross-site requests.
- Long imports may exceed request timeouts: use a background job with progress.
- Escape cell text when shown in HTML. Text beginning with `=`, `+`, `-` or `@` written to CSV can run as a formula when opened.
- Decide how long uploaded files and staging rows, which may hold personal data, are retained.
- Write an audit entry with old values for every overwrite if the data must be traceable.
