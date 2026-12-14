---
name: preflight
description: Pre-ship check before a commit, push or PR. Scans the lines you're about to commit for hardcoded secrets and committed .env files, debug leftovers (console.log, print, debugger, .only), env vars missing from .env.example, source changes with no test changes, and merge-conflict markers, then fixes what's safe and reports the rest. Use when the user says preflight, "ready to commit", "check before I push", "is this safe to ship", or asks to commit/push/open a PR.
argument-hint: "[--staged | --worktree | --base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/preflight.py" *) Bash(git diff *) Bash(git status *) Read Grep Glob
license: MIT
---

# Preflight: check the diff before it ships

You are doing a pre-ship review of the user's pending changes. Goal: nothing embarrassing or dangerous
(keys, debug noise, undocumented env vars, untested code) reaches a commit. Be fast and concrete.

## 1. Run the scanner

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/preflight.py" $ARGUMENTS
```

- No arguments: staged changes if anything is staged, otherwise all uncommitted changes (incl. new untracked files).
- `--staged`: staged only. `--worktree`: everything uncommitted (staged + unstaged + new files). `--base main`: the whole branch since it left `main` (use before opening a PR).
- Exit code 1 means at least one BLOCKER. Exit code 2 means it isn't a git repo: say so and stop.
- The scanner only looks at ADDED lines, and it masks secret values. Never print a full secret value yourself either.

## 2. Triage every finding (the scanner is a regex pass; you are the judgment)

Open each flagged line with Read before deciding. For each finding say: real problem / false positive (why).

- **SECRET (blocker)**: a real key, token, password or private key in code, or a real `.env` file being committed.
  - Move the value to an env var read at runtime, add the name (no value) to `.env.example`, and make sure `.env` is in `.gitignore`.
  - If the file is staged, unstage it (`git restore --staged <file>`) after fixing. Tell the user to **rotate the key**
    if it was ever committed or pushed before: removing it from the diff does not un-leak it.
  - Test fixtures and obvious placeholders are false positives; say so.
- **CONFLICT (blocker)**: resolve the markers with the user; never guess which side wins on non-trivial code.
- **DEBUG**: remove `console.log` / `print` / `debugger` / `breakpoint()` / `.only(` that were clearly added for debugging.
  Keep intentional logging (a CLI's output, a structured logger call); say which ones you kept and why.
- **ENV**: for each new env var the code reads, add `NAME=` (empty or a fake example value) to `.env.example`
  (create it if the repo has none). Never copy a real value into it.
- **TESTS**: look at what changed. If it's logic (not config, copy, styles), write or extend a focused test next to the
  existing tests, using the project's test framework, and run it. If you skip it, say why in one line.
- **BIG**: ask whether the file belongs in git (build output, datasets, videos usually don't).
- **TODO**: just list them; don't block on them.

Also read the diff once yourself (`git diff --cached` or `git diff`) for things a regex can't see:
leftover commented-out blocks, hardcoded localhost URLs or test user IDs, a changed public API without a docs/README update.

## 3. Fix, re-run, report

1. Apply the safe fixes above (remove debug lines, move secrets to env, update `.env.example`, add tests).
   Ask before deleting anything that might be intentional.
2. Re-run the scanner until it shows 0 blockers. Use this exact command (same form as step 1, so it stays pre-approved;
   `--worktree` reads your edited files instead of the old staged copy):
   `python3 "${CLAUDE_SKILL_DIR}/scripts/preflight.py" --worktree`
   If the user had staged files, remind them to re-stage what you edited (don't stage for them unless asked).
3. Finish with a short report, in this shape:

```
PREFLIGHT: READY TO SHIP | NOT READY (n blockers)
Fixed:   - <file:line> what you changed
Kept:    - <file:line> why it's fine
Left for you: - anything that needs a human decision (key rotation, conflict, big file)
```

Do not commit, push or open the PR yourself unless the user asked for that in the same request.
