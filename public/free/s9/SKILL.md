---
name: broom
description: Finds the leftover files a coding agent (or you) added to a git repo and cleans them up after the user says yes. Flags scratch and debug scripts (debug.js, tmp_test.py, a test file dropped in the repo root), backup copies (*.bak, *.orig, "utils copy.ts"), second versions next to the original (Button2.tsx, api_v2.py, ButtonFixed.tsx), files with the same or nearly the same content as an existing file, new source files no other file mentions, and logs, dumps and .DS_Store. Use before a commit or PR, after a long agent session, or when the user says broom, "clean up the junk files", "what did you leave behind", "leftover files".
argument-hint: "[path] [--base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/broom.py" *) Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git ls-files *) Read Grep Glob
license: MIT
---

# Broom: sweep up the files the agent left behind

During a long session an agent writes throwaway files to try things: a `debug.js`, a `test_fix.py` in the repo root,
`Button2.tsx` next to `Button.tsx`, a `.bak` of a file it was scared to edit, a helper that copies an existing one,
a log. They end up in the commit. Your job: find them, say what each one is, and remove or fold them back in after
the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/broom.py" $ARGUMENTS
```

- It checks NEW files only: untracked (not gitignored) and staged-as-added. With `--base main` (or another branch)
  it also checks files already committed on this branch since it split from that branch. If the user is on a
  feature branch and the result says "0 new files", run it again with `--base` and the default branch
  (`git rev-parse --abbrev-ref origin/HEAD`, else main / master).
- The script only reads. Exit 0 = clean, 1 = leftovers found, 2 = error (not a git repo, bad ref): say what went
  wrong and stop.

## 2. Explain each finding in one plain line

Look at each flagged file before you judge it (Read it, or `git diff --no-index <original> <file>` for a VARIANT /
DUPLICATE). Then sort it into **delete**, **fold back** or **keep**:

- **SCRATCH / BACKUP / JUNK / BIG**: usually delete. If a scratch script holds something worth keeping (a real
  test case, a useful one-off script), say so and propose moving it to the right place instead.
- **VARIANT** (`Button2.tsx` next to `Button.tsx`): fold back. Move the real changes into the original, point every
  import at the original (Grep for the variant's name), then delete the variant.
- **DUPLICATE**: keep one copy. Point imports at the existing file and delete the new one, unless the new one is
  the intended replacement (then ask).
- **ORPHAN** (no other file mentions it): either wire it in (if the task needed it and it was forgotten) or delete
  it. Name-based, so files loaded by a framework convention or a glob can show up here: if so, say "keep" and why.

## 3. Propose the plan, then wait for a yes

Show one short table: file, what it is, plan (delete / fold into X / move to Y / keep). Then ask:

```
OK to clean these up? (yes / no / pick numbers)
```

**Do not delete, move or edit anything until the user says yes.** Then:

- Delete untracked files with `rm`. For files already committed on the branch use `git rm`.
- Fold-backs: edit the original with the Edit tool, update the imports, then delete the variant.
- For JUNK, offer to add the pattern to `.gitignore` (one line per pattern, ask first).
- Never touch files the script didn't list, and never touch files the user said to keep.

## 4. Check again and report

Run the script again (same arguments). If you changed imports, run the project's tests or type check if there is
one. End with one line:

- `CLEAN` plus what you removed and folded back, or
- `STILL LEFT: <file: why it stays>`.

## Notes

- Read only until the user says yes. The script never deletes, moves or edits anything.
- Gitignored files are skipped on purpose: they never reach a commit.
- Same-named files in sibling folders (packages/*/tsconfig.json) and config files are not reported as duplicates.
