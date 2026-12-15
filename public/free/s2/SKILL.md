---
name: referee
description: Checks whether tests were weakened to make them pass. Scans the diff for deleted test files, removed assertions, new skip/xfail/only markers, changed expected values, new ts-ignore/eslint-disable/noqa comments, swallowed errors and test/CI config that hides failures, then restores the honest test and fixes the code instead. Use after Claude (or anyone) made failing tests pass, before committing test changes, or when the user says referee, "did you cheat the tests", "check the tests are real".
argument-hint: "[--staged | --worktree | --base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/referee.py" *) Bash(git diff *) Bash(git status *) Bash(git show *) Bash(git log *) Read Grep Glob
license: MIT
---

# Referee: make sure green tests are real

A red test was supposed to be fixed by changing the code. Your job is to check that it wasn't "fixed"
by weakening the test instead, and to undo it if it was. Be strict and concrete.

## 1. Run the scanner

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/referee.py" $ARGUMENTS
```

- No arguments: staged changes if anything is staged, otherwise all uncommitted changes (incl. new untracked files).
- `--staged`: staged only. `--worktree`: everything uncommitted. `--base main`: the whole branch since it left `main`.
- Exit code 1 = at least one BLOCKER. Exit code 2 = not a git repo: say so and stop.
- If the work is already committed and nothing is pending, run it with `--base <the branch it started from>` (ask if unclear).

## 2. Judge every finding (the scanner is a pattern pass; you are the referee)

For each finding, look at the old version (`git diff`, or `git show HEAD:<file>`) and the code under test, then decide:
**weakened** (the test now checks less, so a bug can hide) or **legit** (say why in one line).

A change is only legit if there is evidence: the user asked for the behaviour change, the requirement/spec in the repo changed,
or the old assertion was itself wrong (explain exactly how). "The test was failing" is never a reason.

- **TEST_DELETED / ASSERT_REMOVED**: what did the removed assertions check? If that behaviour still matters, it is weakened.
- **SKIP_ADDED**: a new skip/xfail/todo hides a failure; a new `.only` / `fit` silently stops every other test from running.
- **EXPECTED_CHANGED**: work out the correct value from the code's intent, docs or the user's request, not from what the code now returns.
- **SUPPRESSED**: a new `@ts-ignore`, `eslint-disable`, `noqa`, `type: ignore` hides a real error unless the comment explains why it's safe.
- **SWALLOWED**: an empty `catch {}` / `except: pass` turns a crash into a silent wrong answer.
- **TEST_CONFIG**: ignored test paths, `|| true`, `continue-on-error`, a lower coverage threshold make CI green without fixing anything.

Also read the test diff once yourself for what a regex can't see: an assertion loosened (`toEqual` → `toBeDefined`, `==` → `in`),
mocking the very function under test, or source code that special-cases the test input (e.g. `if (input === 42) return 9`).

## 3. Restore, fix, verify

1. For each **weakened** finding: put the honest test back (restore the removed assertion, remove the skip / `.only`,
   restore the original expected value, remove the suppression or the empty catch, revert the config change).
2. Run the tests. Then fix the **source code** until the honest test passes. Do not touch the test again to get green.
   If you can't make it pass, leave the test red and explain what's broken. A red honest test beats a green fake one.
3. If a finding needs a human call (the requirement may really have changed), don't guess: list it and ask.
4. Re-run the scanner with this exact command (same form as step 1, so it stays pre-approved; it reads your edited files):
   `python3 "${CLAUDE_SKILL_DIR}/scripts/referee.py" --worktree`
5. Finish with a short report:

```
REFEREE: TESTS ARE HONEST | TESTS WERE WEAKENED (n restored)
Restored: - <file:line> what you put back
Fixed:    - <file:line> the real code fix
Legit:    - <file:line> why the test change is fine
Ask you:  - anything that needs a human decision
Tests:    <command you ran> -> pass / fail
```

Do not commit, push or open a PR unless the user asked for that in the same request.
