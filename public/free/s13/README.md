# Duplicate check: a Claude Code skill that stops your agent rewriting helpers you already have

Coding agents don't search before they write. You get a second `formatDate` next to the one in `utils/`, a
`slugify` copied as `toSlug`, a fetch wrapper rewritten from scratch. `/copycat` compares every new function in
your changes with the rest of the repo, flags the copies, then has Claude switch the new code to the helper you
already have, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/duplicate-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s13/duplicate-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/duplicate-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /copycat (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/copycat`: checks the new top-level functions in your uncommitted changes and new files. Claude opens both
  versions of each match, shows a plan (`delete toSlug, import slugify from src/utils/date.ts`) and waits for
  your yes. Then it deletes the copies, imports the existing helpers, checks again and ends with
  `COPYCAT: ALL CLEAR` or what's still open and why.
- `/copycat --base main`: everything added on this branch.
- `/copycat src/lib`: only new functions in one folder or file.

| Flag | Meaning |
|---|---|
| SAME_BODY | same code as an existing function (spacing, comments and local variable names ignored), same name or not |
| SIMILAR_BODY | almost the same code: a small edit away from an existing function |
| SAME_NAME | a function with the same name already lives in another file (two different `formatPrice`s) |
| NAME_LIKE | same words in another order or with filler (`priceFormat` vs `formatPrice`, `format_date` vs `formatDate`) |

It reads JavaScript, TypeScript (`.js .jsx .mjs .cjs .ts .tsx`) and Python. It compares top-level functions:
`function x()`, `const x = () =>`, `const x = function`, and module-level `def`. Framework entry points (`GET`,
`loader`, `main`, `handler`...), test files (unless `--include-tests`), gitignored files, `node_modules`, build
output and `.d.ts` files are skipped. If the same code appears twice inside your change, it says so.

The script also runs on its own (read only):
`python3 ~/.claude/skills/copycat/scripts/copycat.py [PATH] [--base REF] [--include-tests] [--json]`.
Python 3.9+, standard library only. Exit 1 on any finding, so it also works in CI.

## Limits

- Class methods, React hooks inside components and nested functions aren't compared, only top-level functions.
- It matches code, not meaning. Two functions that do the same job written in different ways won't show up.
- Code that is meant to look alike (UI kit components, one layout per route, parallel getters) can show up as
  SIMILAR_BODY. Claude reads both and marks those "fine".
- It needs at least one commit, so it knows what was there before the change.
- Not tested on Windows.
- Edits happen only after your yes. After that yes, Claude Code may ask once more before it re-runs the check.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
