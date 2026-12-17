---
name: seatbelt
description: Reads the database migrations in your changes before anything runs them and flags what loses data, breaks the running app or locks a busy table (DROP TABLE / DROP COLUMN, TRUNCATE, DELETE or UPDATE without WHERE, renames, new NOT NULL columns without a default, type changes, indexes built without CONCURRENTLY, foreign keys without NOT VALID, row level security turned off, edits to an old migration). Works with plain SQL, Supabase, Prisma, Drizzle, Rails, Django, Alembic, Knex and TypeORM migrations. Then rewrites each risky step the safe way, without applying anything. Use after Claude (or anyone) writes or edits a migration, before running or deploying it, or when the user says seatbelt, "is this migration safe", "check the migration".
argument-hint: "[--staged | --worktree | --base main | path/to/migration.sql]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/seatbelt.py" *) Bash(git diff *) Bash(git status *) Bash(git show *) Bash(git log *) Read Grep Glob
disallowed-tools: Bash(supabase db push*) Bash(supabase db reset*) Bash(supabase migration up*) Bash(npx supabase *) Bash(prisma migrate*) Bash(npx prisma migrate*) Bash(prisma db push*) Bash(npx prisma db push*) Bash(drizzle-kit push*) Bash(drizzle-kit migrate*) Bash(npx drizzle-kit *) Bash(rails db:*) Bash(bin/rails db:*) Bash(rake db:*) Bash(python manage.py migrate*) Bash(python3 manage.py migrate*) Bash(alembic upgrade*) Bash(alembic downgrade*) Bash(npx knex migrate*) Bash(npx typeorm migration:run*) Bash(psql *)
license: MIT
---

# Seatbelt: read the migration before it touches the database

A migration runs once against real data, and most mistakes can't be undone. Your job here: find every risky
statement in the migrations that changed, rewrite it the safe way, and leave the decision to run it to the user.
**Do not apply, run or deploy any migration, and do not connect to any database during this skill.** You only edit files.

## 1. Run the scan

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/seatbelt.py" $ARGUMENTS
```

- No arguments: staged changes if anything is staged, otherwise all uncommitted changes (incl. new untracked files).
- `--staged`, `--worktree`, `--base main` (every migration the branch added since it left `main`), or file paths.
- Exit code 1 = at least one DANGER. Exit code 2 = not a git repo / bad `--base` / missing file: say so and stop.
- "No migration files in these changes": if the migration is already committed, run it again with `--base <branch>`
  or the file path (ask the user which, if unclear).

## 2. Go through each finding (the scan is a pattern pass; you decide)

Open the migration and the code that uses the tables involved (Grep for the table / column names). For each finding,
say in one plain line what would happen to the data or the users, then fix it like this:

- **DROP_COLUMN / DROP_TABLE / TRUNCATE / DELETE_ALL** (data is gone): check whether the user actually asked for it.
  If not, remove the statement. If yes, Grep that nothing still reads it, and make the drop its own later migration
  that ships after the code stops using it. Offer a backup step first (`CREATE TABLE <t>_backup AS SELECT ...`).
- **RENAME** (the running app breaks until the new code is live): expand and contract. Add the new column, copy the
  data, switch the code to it, and drop the old one in a later migration. Or keep the old name.
- **NOT_NULL_ADD** (fails on a table that has rows): add a `DEFAULT`, or add it nullable, backfill, then
  `SET NOT NULL` in a later migration.
- **SET_NOT_NULL**: backfill the NULLs first. On big Postgres tables, add `CHECK (col IS NOT NULL) NOT VALID`,
  `VALIDATE CONSTRAINT`, then `SET NOT NULL`.
- **TYPE_CHANGE**: check that every existing value fits the new type (say what would be cut or fail). On a big table,
  prefer a new column + backfill + switch.
- **INDEX_LOCK / UNIQUE_ADD**: Postgres: `CREATE INDEX CONCURRENTLY` in its own migration, and that migration must run
  outside a transaction (Rails: `disable_ddl_transaction!` + `algorithm: :concurrently`; Alembic:
  `postgresql_concurrently=True` in an autocommit block; for other tools, check how they run a file without a
  transaction and tell the user). For UNIQUE, say that duplicates make it fail and how to find them.
- **FK_LOCK**: add the foreign key `NOT VALID`, then `VALIDATE CONSTRAINT` in a separate step.
- **UPDATE_ALL / DELETE_ROWS**: make sure the condition matches only what was meant. Batch big backfills.
- **RLS_OFF / OPEN_GRANT**: don't turn security off. Write a policy that allows exactly what the feature needs.
- **EDITED_OLD** (an existing migration was changed): if it may already have run anywhere (prod, staging, a
  teammate, CI), the edit will never run there. Put the change in a NEW migration and restore the old file
  (`git show HEAD:<file>`). Only keep the edit if the user confirms that migration never ran anywhere.
- **DROP_OTHER**: say what used the dropped index / constraint / policy / function and whether it is re-created.

Also read the migration once yourself for what a regex can't see: a backfill that guesses values, a default that is
wrong for existing rows, a migration that depends on code that isn't deployed yet, a missing down/rollback the project
normally writes. Statements the user explicitly asked for stay, marked as confirmed.

## 3. Report, then stop

1. Re-run the scan with this exact command (same form as step 1, so it stays pre-approved):
   `python3 "${CLAUDE_SKILL_DIR}/scripts/seatbelt.py" --worktree`
2. Finish with a short report and a question. Do not run the migration yourself, even if the user's request said to.

```
SEATBELT: SAFE TO RUN | <n> NEED YOUR OK
Rewritten:  - <file:line> what was risky -> what it does now
Confirmed:  - <file:line> kept because you asked for it (what it deletes / locks)
Needs you:  - <file:line> the decision you need to make
Run order:  <which migration / code deploy goes first>
Apply it yourself with your usual command when you're happy (e.g. supabase db push / prisma migrate deploy).
```

Do not commit, push or open a PR unless the user asked for that in the same request.
