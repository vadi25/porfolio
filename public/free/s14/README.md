# Await check: a Claude Code skill that finds the awaits your agent forgot

A missing `await` doesn't crash. A Supabase, Prisma or Drizzle query without it never runs, `if (isAdmin(user))`
is always true because it checks a Promise, and a save nobody waits for fails without a sound. `/hourglass` scans
the lines you changed, flags these, then has Claude add the awaits and fix the loops, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/await-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s14/await-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/await-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /hourglass (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/hourglass`: checks the changed lines in your uncommitted changes and new files. Claude opens each finding,
  shows a plan (`add await`, `if (await isAdmin(...))`, `for...of` instead of `forEach(async)`) and waits for
  your yes. Then it edits, checks again and ends with `HOURGLASS: ALL CLEAR` or what's still open and why.
- `/hourglass --base main`: everything added on this branch.
- `/hourglass src/api`: one folder or file. `/hourglass --all`: the whole repo (an audit).

| Flag | Meaning |
|---|---|
| NEVER_RUNS | a lazy query with no await: Supabase / PostgREST `.from('t').insert(...)`, `.rpc(...)`, Prisma `prisma.user.create(...)`, Drizzle `db.insert(t).values(...)`, Knex. It only runs when awaited, so the line does nothing |
| IF_PROMISE | an async function used as a condition (`if (isAdmin(user))`, Python `if is_banned(user):`): always true |
| NO_AWAIT | an async function of your repo (or `fetch`, Supabase auth/storage) called as a plain statement: nothing waits for it and its error goes nowhere. In Python the coroutine never runs |
| ASYNC_FOREACH | `.forEach(async ...)`: forEach doesn't wait for the callbacks |
| ASYNC_MAP | `.map(async ...)` whose promises are never awaited (no `Promise.all`) |

It reads JavaScript / TypeScript (`.js .jsx .mjs .cjs .ts .tsx`) and Python. A name counts as async when your repo
defines it as `async` (or returning `Promise<...>`) and never as a normal function, and the file defines or imports
it from your own code. Test files (unless `--include-tests`), gitignored files, `node_modules` and build output are
skipped.

The script also runs on its own (read only):
`python3 ~/.claude/skills/hourglass/scripts/hourglass.py [PATH] [--base REF] [--all] [--include-tests] [--json]`.
Python 3.9+, standard library only. Exit 1 on any finding, so it also works in CI.

## Limits

- It matches names, not types. Async functions from npm / PyPI packages (other than `fetch`, the query builders
  above and Supabase auth/storage) aren't known, and a call only counts when it starts a line. For full
  type-aware coverage in TypeScript, use typescript-eslint's `no-floating-promises` rule.
- Some calls are fire-and-forget on purpose (analytics, a script's `main()`). Claude marks those "fine" and makes
  them explicit with `void ... .catch(...)` instead of adding an await.
- Not tested on Windows.
- Edits happen only after your yes. After that yes, Claude Code may ask once more before it re-runs the check.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
