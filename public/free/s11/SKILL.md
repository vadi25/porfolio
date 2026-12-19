---
name: stowaway
description: Finds imports in the code that the project never declared - packages imported in JS/TS or Python that are missing from package.json, requirements*.txt or pyproject.toml. They work on your machine because something else installed them, then break on a clean install, in CI or on deploy. Flags MISSING (not installed at all, or a made-up name), UNDECLARED (installed by hand, a clean install won't have it), TRANSITIVE (only there because another package depends on it) and DEV_ONLY (server code importing a devDependency). Then declares each one with the project's own package manager, after the user says yes. Use after an agent wrote code that imports new packages, before a deploy or PR, when CI says "Cannot find module" / "ModuleNotFoundError", or when the user says stowaway, "check my imports", "what did I forget to install".
argument-hint: "[path] [--new] [--base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/stowaway.py" *) Bash(npm view *) Bash(pip index versions *) Bash(git status *) Bash(git diff *) Read Grep Glob
license: MIT
---

# Stowaway: every import needs a ticket

Coding agents import packages that happen to be on your machine: pulled in by another package, installed by hand
once, or hoisted in a monorepo. Nothing declares them, so the next clean install, CI run or deploy breaks.
Your job: find every import the manifest doesn't declare, and declare it properly after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/stowaway.py" $ARGUMENTS
```

- No arguments = the whole repo. `--new` = only changed and untracked files, `--base main` = also files changed on
  this branch since it left main. A path = only that folder.
- The script only reads. Exit 0 = no MISSING / UNDECLARED, 1 = at least one, 2 = error (say what went wrong and stop).
- It reads `node_modules` and the project's virtualenv (`.venv`, `venv`, `env` or `$VIRTUAL_ENV`) to tell the flags
  apart. If nothing is installed it can only say UNDECLARED: mention that.

## 2. Judge every flag

Open the file at the line shown before you decide. One plain line per package:

- **MISSING**: not declared and not installed (or, with pnpm, only installed for another package), so the import
  fails right now. First check the name is real: `npm view <name> version` or `pip index versions <name>`. If it
  doesn't exist, the import itself is wrong: find what the code needs (a real package, the standard library, or a
  file in this repo) and fix the code instead of adding anything.
- **UNDECLARED**: installed, but nothing declared needs it. Declare it at the installed version the script shows.
- **TRANSITIVE**: there only because a declared package depends on it. If your code imports it directly, declare
  it (pinned to the installed version so nothing changes). If it should come from the parent package's own API,
  say so instead.
- **DEV_ONLY**: server / CLI code (not a bundled app) imports a devDependency, so a production install drops it.
  Move it to `dependencies`.
- An import the script got wrong (an alias it didn't know, a local folder, an optional import): say so, change
  nothing.

## 3. Show the plan, then wait

Show a short table: package | flag | where | what you'll do (the exact command, e.g. `pnpm add zod@3.23.8` in
`apps/api`, `uv add requests`, "add `pyyaml>=6` to requirements.txt", "fix the import in src/x.ts").
Then ask: "Declare these? (yes / pick some / no)". Do not run a package manager or edit a manifest before the
user says yes. A package manager command changes the lockfile and downloads from the registry: say so.

## 4. After the yes

1. Use the project's package manager in the folder whose manifest is listed (`pnpm add`, `yarn add`, `bun add`,
   `npm install`, `uv add`, `poetry add`), or edit `requirements.txt` by hand when there's no lock tool. Pin to the
   exact version that's already installed (`zod@3.23.8`, not `zod@^3.23.8`, which can pull a newer one). Workspace packages: use the workspace
   protocol the repo already uses (`"workspace:*"` for pnpm/bun/yarn berry, a version for npm).
2. Only touch the manifests and imports from the plan.
3. Run the check again with the same arguments. End with `ALL ABOARD` or the list of what is still open and why.

## Rules

- Never install, upgrade or remove anything the plan didn't name. Never run the package manager before the yes.
- Never invent a version: use the installed one the script printed, or the latest from the registry if it isn't
  installed.
- Don't flag type-only imports, Node built-ins, tsconfig / vite path aliases, relative imports or try/except
  optional imports: the script skips them on purpose.
