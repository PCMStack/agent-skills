---
name: pcm-database
description: Open, explore and edit Pro Cycling Manager databases (.cdb) — rider ratings, team rosters, contracts, races. Works through the bundled PCMStack MCP server, with a cdb → SQLite conversion (cdb-converter CLI) as the fallback. Use this skill whenever a .cdb file is mentioned, or whenever someone talks about a PCM / Pro Cycling Manager save, career, database, roster, cyclist stats, or wants to "edit my game" — even if they never say the words "cdb" or "database", and even if they only want to read something rather than change it.
---

# Pro Cycling Manager database editing

Pro Cycling Manager stores everything — cyclists, teams, contracts, races, the whole game
database — in a binary `.cdb` file. It is not readable as-is, but it is _exactly_ a SQLite
database wearing a costume: a lossless conversion exists in both directions. Once you know
that, every PCM question becomes an ordinary SQL question.

Your job is to answer the question with real data (never from memory about how PCM "usually"
works), and, if the user wants changes, write them back without ever putting the original at
risk. The MCP server does the reading and writing; this skill supplies what the tools can't:
how the game's data is organised, which values it accepts, and when to take the other route.

Two words are used precisely throughout this skill. A **database** is a `.cdb` file — it may
be a player save, an official release or a community update, and nothing downstream cares
which. A **save** is narrower: a `.cdb` the game itself wrote as the player played, found
under a PCM edition's `Cloud/` folder. Say "save" only when that distinction matters.

## Start with the MCP server

This plugin ships the server behind the `pcm_*` tools, so **Route A is the default**. It finds
the player's saves, refuses to overwrite a file, and needs no conversion step. Use it for
lookups, analysis and edits alike: `pcm_query_database` accepts any `SELECT`, JOINs and
aggregates included.

Fall back to **Route B** (convert to SQLite) only when one of these is true:

- **The `pcm_*` tools are not in your tool list.** Look; don't assume. Some apps load a
  plugin's skills but not its local server, and the server needs Node 22+ to start. Say once
  that you're working without it, then carry on: don't try to install anything.
- **The server can't reach the file.** It only sees files on the machine it runs on. A `.cdb`
  uploaded into the conversation may exist only in your sandbox.
- **The user handed you a `.sqlite`.** The tools only open `.cdb` files.
- **The edit takes more than two or three separate statements.** Each write call runs one
  statement and produces one file, so a long series leaves a trail of intermediate databases.
  On Route B you make every change, then convert once.
- **You need more than 1000 rows back**, the cap on a query. Try aggregating or filtering first.

Switching is a normal step, not a failure; tell the user in one line why you're doing it. Keep
to one route for a given set of edits, so there is never doubt about which file is current.

Let `pcm_list_saves` find the careers rather than guessing at install locations. It works on
Windows only; if it errors or returns nothing, ask the user for the path instead of hunting
through directories yourself.

## The one rule that matters: never damage the original

The database in front of you may be irreplaceable — a save can represent hundreds of hours of
career, and a hand-tuned community update is no easier to rebuild. Treat the original `.cdb`
as read-only, always:

- **Back it up before touching anything.** `cp database.cdb database_backup.cdb` costs nothing.
- **Write edits to a new file**, e.g. `database_edited.cdb` next to the original. The MCP write
  tools enforce this (they refuse to overwrite); on Route B _you_ enforce it.
- **Watch the CLI's default output path.** `npx cdb-converter database.sqlite` writes to
  `database.cdb` — which is very plausibly the user's original. Always pass an explicit output
  path on the way back.
- Tell the user to load the edited database in-game and verify before deleting anything.

Before writing anything — either route — read `references/database-constraints.md`. It's the running
list of what the game and the write tools actually accept.

## Route A — MCP server (default)

Every `pcm_*` tool is stateless: it takes an absolute `databasePath`, re-reads the `.cdb`
into a fresh in-memory database, and answers. There's no implicitly current file, so carry
the path through the conversation yourself.

Typical flow:

1. **Locate** — `pcm_list_saves` to discover careers, or `pcm_validate_database <absolute path>`
   when the user already gave you a file.
2. **Explore** — `pcm_list_tables` / `pcm_get_table_schema` to learn the shape,
   `pcm_search_cyclist`, `pcm_search_team`, `pcm_get_team_roster`, `pcm_get_player_info`
   for the common questions, `pcm_query_database` for anything else (read-only `SELECT` /
   `WITH … SELECT`, capped at 1000 rows).
3. **Edit** — `pcm_update_cyclist_ratings` for a rider's abilities, `pcm_update_database` for a
   single `INSERT`/`UPDATE`/`DELETE`. Both write to a new `outputPath` and refuse to
   overwrite. DDL and stacked statements are rejected.
4. **Verify** — query the rows you touched in the file at `outputPath`. After
   `pcm_update_database`, check `rowsModified` first: zero means that statement matched nothing,
   so its output file is just a copy of its input. `pcm_update_cyclist_ratings` has no
   `rowsModified`; it returns the cyclist with their ratings after the edit.

`pcm_update_cyclist_ratings` enforces the 50–85 range. `pcm_update_database` does not check
values: it writes whatever valid SQL you give it, so the limits in
`references/database-constraints.md` are yours to apply.

One statement can change many rows, so "raise every rider of this team" is still one call.
When you do need a second call, pass the first call's `outputPath` as the next `databasePath`:
going back to the original would silently drop the first edit. At the end, name the one file
to load and say which intermediate files can go.

## Route B — convert to SQLite, edit, convert back (fallback)

The `cdb-converter` package does a **lossless** round trip: tables, column order,
data types and internal flags all survive `cdb → sqlite → cdb`, so the game reads the result
happily.

Lossless means the _data_ is preserved, not the bytes. A round-tripped file has a different
checksum and is typically ~10% smaller than the original (compression differs), which looks
alarming if you're checksum-comparing. Verify by querying the rebuilt file, as below — never
by comparing file size or hash.

### Open

```bash
cp database.cdb database_backup.cdb                   # backup first, always — keep .cdb
npx -y cdb-converter database.cdb database.sqlite --normalize
```

`--normalize` reconstructs `PRIMARY KEY` / `FOREIGN KEY` constraints from PCM's naming
conventions. Use it by default: it makes the database self-describing, so you can discover
how tables relate instead of guessing, and it's round-trip safe. Costs ~10% time and ~40% size.

Add `--index-fk` only if you're running heavy JOINs on a big database — it roughly doubles the size.

`scripts/open-cdb.sh` bundles the backup, the conversion and a first inventory of tables by
row count — a good starting point when you don't know the database yet.

### Starting from a `.sqlite` that's already converted

Sometimes the user hands you the SQLite file directly, or converted it in an earlier session.
Don't re-convert and don't ask for the `.cdb` — pick up at **Explore**, with three checks first:

```bash
sqlite3 database.sqlite "SELECT COUNT(*) FROM DB_STRUCTURE;"   # must exist and be non-empty
```

If `DB_STRUCTURE` is missing or empty, the file did not come from `cdb-converter` (or it was
rebuilt by hand) and **cannot be converted back** — say so and ask for the original `.cdb`.

Second, the `.sqlite` is now the irreplaceable artefact: back it up (`cp database.sqlite
database_backup.sqlite`) before editing, since there may be no `.cdb` to fall back on. Ask
whether the original `.cdb` still exists; if it does, prefer backing that up too.

Third, don't assume `--normalize` was used — if `PRAGMA foreign_key_list(DYN_cyclist);` comes
back empty, the relations aren't declared and you have to read `references/database-schema.md`
for the naming conventions rather than discovering them from the schema.

Everything else is unchanged: same edit rules, and write back with an explicit `.cdb` output
path (`npx -y cdb-converter database.sqlite database_edited.cdb`).

### Explore

Use the `sqlite3` CLI (or any SQLite library). Discover before querying — PCM's schema
varies across game years, so confirm names rather than trusting recall:

```bash
sqlite3 database.sqlite ".tables"
sqlite3 database.sqlite "PRAGMA table_info(DYN_cyclist);"
sqlite3 -header -column database.sqlite "SELECT ... LIMIT 20;"
```

Read `references/database-schema.md` for the naming conventions (`DYN_` vs `STA_`, `IDx` /
`fkIDx`, the `gene_sz_` prefix), the tables that answer most questions, and ready-made
queries for rosters, ratings, contracts and free agents. Read it as soon as you're writing
anything beyond a single-table `SELECT` — it will save you a round of trial and error.

### Edit and write back

```bash
sqlite3 database.sqlite "UPDATE DYN_cyclist SET ... WHERE IDcyclist = 1234;"
npx -y cdb-converter database.sqlite database_edited.cdb   # explicit output path!
```

Two things break the round trip irrecoverably, so keep them in mind even without opening a
reference file: **no DDL** (`CREATE` / `ALTER` / `DROP` — a column's CDB type and index are
encoded in its declared type string, so hand-made structure has no valid metadata and can't
be converted back), and **never edit or drop `DB_STRUCTURE`** (converter metadata the game
needs). Everything else — value ranges, column types, IDs and foreign keys for new rows — is
in `references/database-constraints.md`, which you should have read before writing anyway.

Then verify what you changed before handing it back — re-open the produced `.cdb` and
`SELECT` the rows you touched:

```bash
npx -y cdb-converter database_edited.cdb verify.sqlite
sqlite3 verify.sqlite "SELECT ... WHERE IDcyclist = 1234;"
```

This catches silent no-ops (a `WHERE` that matched nothing) and is quick.

## Reporting back

Show data as compact tables, with real values from the file — never illustrative numbers.
When you edit, state plainly: which rows changed, what the values were before and after,
which file the user should load, and where their backup is. If a query returned nothing,
say so rather than filling the gap with plausible-looking PCM knowledge; an empty result
usually means the column or table is named differently in that game year, and the fix is to
go look at the schema again.
