---
name: leash
description: Keeps a coding task inside the files it actually needs. Draws a fence around those files, blocks Edit/Write outside it while the task runs, then checks everything that changed since the start (including changes made through Bash) and puts stray edits back exactly as they were. Use when the user runs /leash with a task, or says "only touch these files", "don't refactor anything else", "keep the diff small".
argument-hint: "[the task, e.g. fix the login redirect bug]"
disable-model-invocation: true
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" *) Bash(git status *) Bash(git diff *) Read Grep Glob
hooks:
  PreToolUse:
    - matcher: "Edit|Write|MultiEdit|NotebookEdit"
      hooks:
        - type: command
          command: 'for d in "${CLAUDE_PROJECT_DIR:-.}/.claude/skills/leash" "$HOME/.claude/skills/leash"; do if [ -f "$d/scripts/leash.py" ]; then exec python3 "$d/scripts/leash.py" gate; fi; done; echo "leash: scripts/leash.py not found, gate off" >&2; exit 0'
license: MIT
---

# Leash: do the task, touch nothing else

The user asked for one change. The diff should contain that change and nothing else: no drive-by refactors,
no renamed variables in other files, no reformatted modules, no "while I was there". Task: $ARGUMENTS

If no task was given, ask for it and stop. The fence needs git: if this isn't a git repo, say so and stop.

## 1. Draw the fence

Read only what you need to understand the task. Then pick the smallest set of files or folders the task needs:
the files to change, plus their tests. Prefer exact files; use a folder only when the task really spans it.
Never fence the whole repo.

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" start <file-or-folder> [<file-or-folder> ...]
```

Tell the user the fence in one line. Files that already had uncommitted changes are saved as the starting point.

## 2. Do the task, inside the fence

- Make every file change with the Edit / Write tools, never with Bash redirects, heredocs, sed -i or scripts:
  the fence only sees Edit / Write.
- Edits and writes outside the fence are blocked by this skill's hook. When one is blocked, do NOT write that file
  another way (no sed, echo, cp, tee or scripts through Bash).
- If the task truly can't be done without that file, tell the user why in one sentence, then widen the fence:
  `python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" allow <path>`
- If it's just something you noticed (a typo, an old helper, style), leave it and list it at the end.

## 3. Check the diff against the fence

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" check
```

This compares every file with the moment the fence went up, so it also catches changes made by Bash commands,
formatters, code generators and installs, and it lists the edits the gate blocked. For each OUT_OF_FENCE line:
- not needed for the task: put it back with `python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" undo <path>`
  (or `undo --out` for all of them). It restores the start state exactly, including the user's own uncommitted work.
- truly needed (e.g. a lockfile from an install the task required): `allow` it and give the reason in the report.

Run `check` again until it prints ALL INSIDE. If the project has an obvious test command for the fenced files, run it.

## 4. Take the leash off and report

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/leash.py" done
```

```
LEASH: <n> file(s) changed, all inside the fence
Changed:  - <path>: what and why
Widened:  - <path>: why it was needed   (or "none")
Put back: - <path>: what had changed    (or "none")
Noticed, not touched: - <thing worth a separate task>
```

Do not commit, push or open a PR unless the user asked for that in the same request.
