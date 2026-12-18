# Leftover-check: a Claude Code skill that sweeps up the files your agent left behind

After a long agent session your repo has a `debug.js`, a `test_fix.py` in the root, `Button2.tsx` next to
`Button.tsx`, an `index.ts.bak` and a `server.log`, and they slip into the commit. `/broom` lists every new file
that looks like a leftover, says what it is, and has Claude delete it or fold it back into the original, after
you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/leftover-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s9/leftover-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/leftover-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /broom (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/broom`: checks the new files in the current repo (untracked + staged as added). Claude explains each one,
  shows a plan (delete / fold into the original / move / keep) and waits for your yes. Then it checks again and ends
  with `CLEAN` or what's still left and why.
- `/broom --base main`: also checks the files already committed on your branch since it left main.
- `/broom src`: only one folder.

| Flag | Meaning |
|---|---|
| SCRATCH | scratch / debug script names (`debug.js`, `tmp_x.py`, `repro.sh`), or a test file dropped in the repo root when the repo keeps tests in a folder |
| BACKUP | `*.bak`, `*.orig`, `*.old`, `foo~`, `utils copy.ts`, `notes (1).md` |
| VARIANT | a second version next to the original: `Button2.tsx`, `api_v2.py`, `ButtonFixed.tsx`, `form-new.vue` |
| DUPLICATE | the same content as an existing file, or 90%+ of the same lines |
| ORPHAN | a new source file whose name (or its CamelCase form) no other file mentions |
| JUNK | logs, dumps, `.DS_Store`, `*.pyc`, local databases, archives, `output.json` |
| BIG | a new file over 5 MB |

The script also runs on its own (read only):
`python3 ~/.claude/skills/broom/scripts/broom.py [PATH] [--base REF] [--json]`.
Python 3.8+ and git, standard library only. Exit 1 when it finds leftovers, so it also works in CI.

## Limits

- It flags by name, content and references. It doesn't run your code, so a file loaded only by a framework
  convention or a glob can show up as ORPHAN (Claude reads it and says "keep" when that's the case), and a leftover
  with a normal name that something does mention won't show up.
- New files only. Edits inside existing files (stray console logs, commented-out code) are not its job.
- Gitignored files are skipped on purpose, they never reach a commit.
- Not tested on Windows.
- Deleting and editing happen only after your yes (the skill says so, and in its default permission mode Claude
  Code asks before it deletes or edits).

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
