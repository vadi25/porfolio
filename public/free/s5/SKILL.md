---
name: rollcall
description: Finds every environment variable the code reads (process.env, import.meta.env, os.getenv, os.environ, Deno/Bun env, Go os.Getenv, Ruby ENV, Rust env::var) and checks each one against .env.example. Flags names missing from the example file, secret-looking names with a public browser prefix (NEXT_PUBLIC_, VITE_...), documented names that aren't in your local .env, and unused ones. Then adds the missing names to the example file, never the values, and tells you what to set where. Use after Claude (or anyone) added code that reads config, before a deploy, or when the user says rollcall, "check the env vars", "what do I need to set on Vercel".
argument-hint: "[--all]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/rollcall.py" *) Bash(git diff *) Bash(git status *) Read Grep Glob
license: MIT
---

# Rollcall: every env var the code reads must be on the list

Coding agents add `process.env.SOMETHING` and move on. Nobody adds it to `.env.example`, nobody sets it on the
host, and the next deploy (or the next teammate) breaks on a value that isn't there. Your job: make every
environment variable the code reads answer roll call, without ever touching real values.

## 1. Run the roll call

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/rollcall.py" $ARGUMENTS
```

It scans the project's code (git-tracked and new files; skips node_modules, build output, virtualenvs) and compares
every env var it reads with the nearest example file (`.env.example`, `.env.sample`, `.env.template`...; in a monorepo
each folder's own example file counts). It reads only variable NAMES from `.env` files, never values.
Exit 1 = something MISSING or EXPOSED. Exit 2 = bad argument: say so and stop.

## 2. Judge every line

- **MISSING**: the code reads it but the example file doesn't list it. Open the line it points to. If it is a real
  read (not a test fixture or a dead branch), it goes on the list.
- **EXPOSED** (blocker): a name with a public prefix (NEXT_PUBLIC_, VITE_, REACT_APP_, EXPO_PUBLIC_...) is bundled into
  browser code, but the name looks secret (SECRET, PRIVATE, PASSWORD, SERVICE_ROLE, DATABASE_URL...). Explain the risk
  and propose the fix (drop the prefix and read it only in server code). Ask the user before you change that code.
- **NOT_SET**: documented, but not in the local `.env` files. Tell the user; don't create or edit `.env` yourself.
- **UNUSED**: listed but never read in code. It may be used by a tool or config file, so only mention it.
- **NOTE** about computed names: look at those lines by hand.

## 3. Fix the list

Add the real MISSING names (UPPER_SNAKE_CASE, several at once) to the example file, with empty values:

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/rollcall.py" add NAME_ONE NAME_TWO
```

Add `--file apps/web/.env.example` when the read lives in a sub-project with its own example file. The script refuses
to write `.env` or `.env.local`. Never put a real value, key or token in the example file, and never print values
from `.env`. If a short hint helps (format, where to get it), add a `# comment` line above the name with the Edit tool.

Run the roll call again until it says ALL PRESENT (or only EXPOSED items the user still has to decide on).

## 4. Report

```
ROLLCALL: ALL PRESENT | n MISSING, n EXPOSED
Added to <example file>: - NAME: read in <file:line>, what it is for
Set these yourself:      - NAME: in your local .env AND your host's env settings (Vercel, Fly, Railway...)
Exposed:                 - NAME: why it's risky, the fix you propose
Unused / notes:          - anything worth a look
```

Do not commit, push, or change any host settings unless the user asked for that in the same request.
