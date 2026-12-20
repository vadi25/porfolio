---
name: hourglass
description: "Finds async calls the agent left without await: a Supabase / Prisma / Drizzle query that never runs, an if on an async check that is always true, a fire-and-forget save whose error nobody sees, forEach(async) loops nothing waits for. Checks the changed lines of JavaScript / TypeScript / Python files and flags NEVER_RUNS, IF_PROMISE, NO_AWAIT, ASYNC_FOREACH and ASYNC_MAP. Then, after the user says yes, adds the missing awaits and fixes the loops. Use after an agent wrote async code, before a commit or PR, or when data silently doesn't save."
argument-hint: "[path] [--base main] [--all] [--include-tests]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/hourglass.py" *) Bash(git status *) Bash(git diff *) Read Grep Glob
license: MIT
---

# Hourglass: wait for what you started

Agents drop `await` all the time. In JavaScript that line still "works": a Supabase, Prisma or Drizzle query
without await never even sends the query, `if (isAdmin(user))` checks a Promise (always truthy), and a save
nobody waits for fails in silence. In Python a coroutine called without await never runs at all. Your job: find
every one of these in the changes and fix the real ones after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/hourglass.py" $ARGUMENTS
```

- No arguments: the changed lines in uncommitted changes and new files. `--base main`: everything added on this
  branch. A path: only that folder or file. `--all`: every line of the repo (an audit, expect older noise).
- Test files are skipped unless `--include-tests` is passed.
- The script only reads. Exit 0 = clean, 1 = findings, 2 = error (not a git repo, bad ref): say what went wrong
  and stop.

## 2. Judge every finding

Open the file at the line shown (Read) and look at the function around it before you decide. One plain line per
finding: **fix** (and how) or **fine** (and why).

- **NEVER_RUNS**: a lazy query builder with no await. It does nothing. Almost always **fix**: add `await` (and
  check the result's `error` for Supabase: `const { error } = await ...; if (error) throw error;`).
- **IF_PROMISE**: an async function used as a condition. The check always passes. Always **fix**: `if (await isAdmin(...))`.
- **NO_AWAIT**: an async call used as a plain statement. **fix** when the next lines, the response or the user
  depend on it finishing (saves, deletes, emails before a redirect, guards that throw, anything in a serverless
  handler that returns right after). **fine** only for deliberate fire-and-forget (analytics, a `main()` at the
  bottom of a script): then make it explicit with `void fn().catch(<log the error>)` and say so.
- **ASYNC_FOREACH**: `forEach(async ...)` doesn't wait. **fix**: `for (const x of items) { await ... }` when order
  matters or calls must not overlap, otherwise `await Promise.all(items.map(async ...))`.
- **ASYNC_MAP**: promises from `map(async ...)` nobody awaits. **fix**: `await Promise.all(...)`.
- Python **NO_AWAIT**: the coroutine never runs. **fix** with `await`, or `asyncio.create_task(...)` (keep a
  reference) if it really should run in the background.

## 3. Show the plan, then wait

Show a short table: file:line | finding | fix or fine | the exact change (`add await`, `if (await isAdmin(...))`,
`for...of`). If adding `await` needs the enclosing function to become `async`, say so in the plan and list its
callers that would then need an `await` too (Grep). Then ask: "Apply these fixes? (yes / pick some / no)".
Do not edit anything before the user says yes.

## 4. After the yes

1. Make only the changes in the plan, with the Edit tool. Keep the code's style (semicolons, quotes).
2. When a function becomes `async`, update its callers in the plan the same way.
3. Run the check again with the same arguments. End with `HOURGLASS: ALL CLEAR` or the list of what is still open
   and why (e.g. "kept as fire-and-forget on purpose").

## Rules

- Never remove a call to make a finding go away.
- Don't change what the code does beyond waiting for it: no new retries, no swallowed errors.
- Don't run builds, installs, servers or migrations for this. If the project has a quick typecheck or test command
  and the user agrees, you may suggest running it after the edits.
- This check matches names, not types. For full coverage in TypeScript, suggest typescript-eslint's
  `no-floating-promises` rule; don't set it up unless asked.
