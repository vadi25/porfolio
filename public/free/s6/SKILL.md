---
name: punchlist
description: Finds the unfinished work a coding agent left in the changes before anyone calls the task done. Scans the diff for "// ... rest of the code" comments that replaced real code, not-implemented stubs (throw "Not implemented", raise NotImplementedError, todo!(), empty function bodies), new TODO/FIXME comments, "for now" / simulated logic, mock data and placeholder values in app code. Then finishes each item or lists what is still open. Use after Claude (or anyone) says a task is done, before committing, or when the user says punchlist, "is it really done", "what's left", "check for stubs".
argument-hint: "[--staged | --worktree | --base main | --all]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/punchlist.py" *) Bash(git diff *) Bash(git status *) Bash(git show *) Bash(git log *) Read Grep Glob
license: MIT
---

# Punchlist: nothing is done while it still has a stub

"Done" means the code really does the job. Your job here: find every piece of unfinished work in the changes,
finish it for real, and be honest about anything you can't finish. Be strict and concrete.

## 1. Run the scan

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/punchlist.py" $ARGUMENTS
```

- No arguments: staged changes if anything is staged, otherwise all uncommitted changes (incl. new untracked files).
- `--staged`, `--worktree`, `--base main` (the whole branch since it left `main`), `--all` (whole-repo audit).
- Exit code 1 = at least one BLOCKER. Exit code 2 = not a git repo or bad `--base`: say so and stop.
- If the work is already committed and nothing is pending, run it with `--base <the branch it started from>` (ask if unclear).

## 2. Go through the list (the scan is a pattern pass; you decide)

Open each flagged line and its function. For each item decide **open** (unfinished) or **fine** (say why in one line).

- **ELIDED** (blocker): a comment like `// ... rest of the code unchanged` where real code used to be. When the scan says
  the hunk removed lines, those lines are probably gone from the file: compare with `git show HEAD:<file>` and put the
  original code back, merged with the intended change. Never leave an elision comment in a source file.
- **STUB** (blocker): `throw new Error("Not implemented")`, `raise NotImplementedError`, `todo!()`, `panic("TODO")`,
  a new function whose body is only `pass`. Fine only for a real abstract/interface method that subclasses override.
- **TODO** (warning): a new TODO/FIXME/XXX/HACK. If it is part of the task, do it. If it is a real follow-up outside
  the task, keep it and list it under "Still open".
- **FAKE** (warning): "for now", "in a real app", "simulate", fake delays, `mockUsers` / hardcoded data in app code.
  Replace it with the real call or data source the project already uses (look for the existing client, model or API).
- **PLACEHOLDER** (warning): lorem ipsum, `YOUR_API_KEY_HERE`, `<your-domain>`, `changeme`, `example@example.com`.
  Read real config from the environment / config the project already uses; never invent or hardcode secrets.

Also read the diff once yourself for what a regex can't see: a function that ignores its input and returns a constant,
an error path that only logs, a UI button with no handler, an endpoint that returns success without doing the work.

## 3. Finish, verify, report

1. Finish every **open** item for real. Removing the TODO or the comment without doing the work does not count.
2. If an item needs something you don't have (an API you can't see, a product decision, credentials), don't fake it:
   leave a clear `TODO(punchlist):` with the reason and list it under "Still open".
3. Run the project's tests / type check if it has them.
4. Re-run the scan with this exact command (same form as step 1, so it stays pre-approved):
   `python3 "${CLAUDE_SKILL_DIR}/scripts/punchlist.py" --worktree`
5. Finish with a short report:

```
PUNCHLIST: DONE | <n> STILL OPEN
Finished:   - <file:line> what you implemented / restored
Fine as is: - <file:line> why
Still open: - <file:line> what is missing and what you need from the user
Checks:     <tests / type check you ran> -> pass / fail
```

Never say the task is done while something is still open. Do not commit, push or open a PR unless the user asked for
that in the same request.
