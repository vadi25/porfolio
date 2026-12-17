# Migration-check: a Claude Code skill that reads your migration before it touches the database

Your agent writes a migration that renames a column the app still reads, drops a column full of data, or adds a
`NOT NULL` column that fails on a table with rows. `/seatbelt` reads the migrations in your changes first, flags every
statement that loses data, breaks the running app or locks a busy table, and has Claude rewrite each one the safe way.
It only edits files: running the migration stays your call.

## Install (3 lines)

```bash
curl -L -o /tmp/migration-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s7/migration-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/migration-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your project and type /seatbelt (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/seatbelt`: checks the migrations in your uncommitted changes (or the staged ones, if anything is staged). Claude
  explains each risk in one line, rewrites it (a default for the new NOT NULL column, the index moved to its own
  `CONCURRENTLY` migration, the drop split into a later migration...), re-runs the scan and ends with
  `SAFE TO RUN` or `<n> NEED YOUR OK` plus the run order.
- `/seatbelt --base main`: every migration your branch added since it left `main` (use it after the agent committed).
- `/seatbelt supabase/migrations/20261217_x.sql`: one file, no git needed.

It finds migrations in plain `.sql` files, `supabase/migrations`, `prisma/migrations`, Drizzle, Rails `db/migrate`,
Django `migrations/`, Alembic `versions/`, Knex and TypeORM migration folders. "down" / "downgrade" sections and
`*.down.sql` files are skipped.

| Flag | Meaning |
|---|---|
| DROP_TABLE / DROP_COLUMN / TRUNCATE / DELETE_ALL (danger) | the data is gone |
| RENAME (danger) | the running app still uses the old name and errors until the new code is live |
| NOT_NULL_ADD (danger) | a new NOT NULL column with no default: fails on a table that already has rows |
| RLS_OFF (danger) | `DISABLE ROW LEVEL SECURITY` |
| EDITED_OLD (danger) | an existing migration was edited: if it already ran somewhere, the edit never runs there |
| TYPE_CHANGE, SET_NOT_NULL, UPDATE_ALL, DELETE_ROWS | can fail, cut values or rewrite every row |
| INDEX_LOCK, FK_LOCK, UNIQUE_ADD | blocks writes while it builds / fails on duplicates (Postgres) |
| DROP_OTHER, OPEN_GRANT | dropped index / constraint / policy / function, `GRANT ... TO anon / PUBLIC` |

Tables created in the same migration aren't flagged for locks, and objects dropped and re-created in the same file
are skipped. The script also runs on its own:
`python3 ~/.claude/skills/seatbelt/scripts/seatbelt.py [--staged | --worktree | --base main | FILE...] [--json]`.
Python 3.8+, standard library only. Exit 1 when there is a danger, so it also works in CI.

## Limits

- It is a pattern scan of the migration text, not a dry run against your database. It doesn't know your table sizes,
  so lock warnings matter on big tables and are noise on small ones.
- Flags are prompts to decide, not verdicts: a drop you really asked for stays, marked as confirmed.
- The skill tells Claude not to apply migrations or connect to a database, and lists the common migrate commands
  (supabase db push, prisma migrate, rails db:, manage.py migrate, alembic upgrade, psql...) under
  `disallowed-tools`. Commands it doesn't list are only covered by the instructions.
- Lock and `CONCURRENTLY` advice is Postgres-first (Supabase, Neon, RDS). MySQL / SQLite get the data-loss checks.
- Needs git for the change modes. Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
