---
name: signpost
description: "Checks that a repo's README and docs point at things that really exist. Every npm/pnpm/yarn/bun script, make target, file or folder used in a shell command, python -m module, relative link, image and #anchor in the Markdown is checked against the repo. Flags SCRIPT_MISSING, TARGET_MISSING, FILE_MISSING, MODULE_MISSING, LINK_BROKEN and ANCHOR_BROKEN, then fixes the docs to match the real code after the user says yes. Use after an agent wrote or updated a README, setup guide or docs, before a release, or when someone says the setup steps don't work."
argument-hint: "[path] [--changed] [--base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/signpost.py" *) Bash(git status *) Bash(git diff *) Bash(git log *) Read Grep Glob
license: MIT
---

# Signpost: every step in the docs has to lead somewhere

Agents write confident READMEs: `npm run seed` when there is no seed script, `make deploy` with no deploy target,
`cp .env.sample .env` when the file is `.env.example`, a link to `docs/api.md` that was never written. The next
person who follows the steps gets stuck on line one. Your job: find every step that points at nothing, and make the
docs match the real repo after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/signpost.py" $ARGUMENTS
```

- No arguments: every Markdown file in the repo (changelogs skipped). A path: only that folder or file.
  `--changed`: only Markdown files you changed or added (uncommitted). `--base main`: also the ones changed on this
  branch since it left main.
- The script only reads. Exit 0 = clean, 1 = findings, 2 = error (not a path, bad ref): say what went wrong and stop.
- It checks commands in shell code blocks (bash, sh, console, no language) and in inline code that starts with
  npm / pnpm / yarn / bun / make. It follows `cd` inside a section, `git clone` of this repo, and `cp` / `mkdir`
  that create files.

## 2. Judge every finding

Open the doc at the line shown and look at the real thing (package.json, the Makefile, the folder) before you decide.
One plain line per finding: **fix the doc**, **fix the code**, or **fine** (and why).

- **SCRIPT_MISSING**: no such script where the command runs. If the hint says it exists in another package, the doc
  needs `cd <that folder>` or the workspace flag (`pnpm --filter <name>`, `npm -w <name>`). If a similar script
  exists (the hint says "did you mean"), use the real name. If nothing like it exists, the step is invented: remove
  it, or replace it with what the project really uses. Only propose adding a new script if the user wants one.
- **TARGET_MISSING**: same for `make` targets.
- **FILE_MISSING**: a file or folder the command needs isn't in the repo. Use the real path (the hint shows the
  closest file). If the doc means a file the reader creates first, say so in the doc ("create `hello.py` with ...").
- **MODULE_MISSING**: `python -m pkg.thing` where `pkg` is in the repo but `thing` isn't. Point it at the real module.
- **LINK_BROKEN**: a relative link or image to nothing. Point it at the file that exists, or remove the link (keep the
  text). Never create an empty file just to make a link pass.
- **ANCHOR_BROKEN**: a `#section` with no matching heading. Use the real heading's anchor (the hint shows the closest).
- **fine**: a step that is right but the script can't see it (a file the build generates, a docs-site route, a
  command for a project the doc tells you to generate first). Change nothing.

## 3. Show the plan, then wait

Show a short table: file:line | finding | what you'll change (the exact new text, e.g. `npm run seed` ->
`npm run db:seed`). Then ask: "Fix these docs? (yes / pick some / no)". Do not edit anything before the user says yes.

## 4. After the yes

1. Edit only the lines in the plan, with the Edit tool. Keep the doc's wording and style; change the command, path
   or link, not the prose around it.
2. If the user picked "fix the code" for an item (add the missing script, restore the file), do only that item.
3. Run the check again with the same arguments. End with `SIGNPOST: ALL CLEAR` or the list of what is still open
   and why.

## Rules

- The repo is the truth, the docs follow it. Never invent a script, file, flag or URL to make a doc pass.
- Never run the commands from the docs to "test" them (they can install, migrate or deploy). This check is static.
- Don't touch CHANGELOG / release notes: old versions are allowed to mention old names.
