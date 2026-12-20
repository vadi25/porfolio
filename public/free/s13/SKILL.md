---
name: copycat
description: "Finds functions the agent just wrote that already exist in the repo: a second formatDate, a slugify copied under a new name, a fetch wrapper rewritten next to the old one. Compares every new top-level JavaScript / TypeScript / Python function in the changes with the rest of the codebase and flags SAME_BODY, SIMILAR_BODY, SAME_NAME and NAME_LIKE. Then, after the user says yes, swaps each copy for the existing helper and deletes the copy. Use after an agent added code, before a commit or PR, or when someone asks whether a helper already exists."
argument-hint: "[path] [--base main] [--include-tests]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/copycat.py" *) Bash(git status *) Bash(git diff *) Bash(git log *) Read Grep Glob
license: MIT
---

# Copycat: use the helper you already have

Agents don't search before they write. They add a new `formatDate` when `utils/date.ts` already has one, copy
`slugify` under the name `toSlug`, or write a second fetch wrapper. The repo ends up with two versions of the
same thing, and the next bug fix only lands in one of them. Your job: find every new function that already
exists, and switch the new code to the existing helper after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/copycat.py" $ARGUMENTS
```

- No arguments: new top-level functions in the uncommitted changes and untracked files. `--base main`: also
  the ones added on this branch since it left main. A path: only new functions under that folder or file.
- Test files are skipped unless `--include-tests` is passed.
- The script only reads. Exit 0 = clean, 1 = findings, 2 = error (not a git repo, no commits yet, bad ref):
  say what went wrong and stop.

## 2. Judge every finding

Open BOTH functions (the new one and the existing one at the line shown) before you decide. One plain line
per finding: **reuse** (switch to the existing helper), **merge** (the existing helper needs a small option to
cover the new case), or **fine** (and why).

- **SAME_BODY**: same code (spacing, comments and local variable names ignored). Almost always **reuse**.
- **SIMILAR_BODY**: a small edit apart. Compare what actually differs (a default, a locale, a status check,
  an extra field). If the difference doesn't matter for the new call sites: **reuse**. If it does: **merge**
  (propose the exact parameter) or **fine**.
- **SAME_NAME**: same name, different code. Two functions called `formatPrice` that do different things are a
  trap. If they mean the same thing, **reuse** the existing one. If they really differ, propose a clearer name
  for the NEW one.
- **NAME_LIKE**: `priceFormat` next to `formatPrice`. Check if it's the same job. Often **reuse**, sometimes
  **fine**.
- "(both new in this change)": the agent wrote the same thing twice in this change. Keep one, in the most
  shared place, and use it in both spots.
- **fine** is right for code that is meant to look alike: framework files (one page/layout/route per folder),
  UI kit components, generated code, parallel getters for different keys. Change nothing for those.

## 3. Show the plan, then wait

Show a short table: new function (file:line) | finding | what you'll do (e.g. `delete toSlug in
src/lib/dates.ts, import slugify from src/utils/date.ts in cart.tsx`). Then ask:
"Switch to the existing helpers? (yes / pick some / no)". Do not edit anything before the user says yes.

## 4. After the yes

1. For each **reuse**: delete the new copy, import the existing helper where the copy was used (same import
   style and path aliases as the rest of the file), and rename the call sites if the names differ. If the
   copy was exported, search the repo for its other callers (Grep) and switch them too.
2. For each **merge**: make only the change in the plan, keep the existing helper's current behavior as the
   default, then reuse it.
3. Edit only the files in the plan, with the Edit tool. Never delete or rewrite the EXISTING helper's
   behavior to match the copy.
4. Run the check again with the same arguments. End with `COPYCAT: ALL CLEAR` or the list of what is still
   open and why.

## Rules

- The existing helper wins. The new code adapts to it, not the other way around.
- If the existing helper has a bug the copy fixed, say so and ask before you touch it.
- Don't run builds, installs or migrations for this. If the project has a quick typecheck or test command and
  the user agrees, you may suggest running it after the edits.
