# Done-check: a Claude Code skill that finds the unfinished work in "finished" code

Your agent says "done", but the diff still has `// ... rest of the code unchanged` where real code used to be, a
`throw new Error("Not implemented")`, a fresh TODO, or a `mockUsers` array standing in for the database.
`/punchlist` scans your changes for that unfinished work, has Claude finish each item for real (restoring code an
elision comment replaced), and ends with an honest list of whatever is still open.

## Install (3 lines)

```bash
curl -L -o /tmp/done-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s6/done-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/done-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your project and type /punchlist (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/punchlist`: checks your uncommitted changes (or the staged ones, if anything is staged). Claude opens each flagged
  line, finishes it, re-runs the scan and ends with `PUNCHLIST: DONE` or `<n> STILL OPEN` plus what it needs from you.
- `/punchlist --base main`: everything on your branch since it left `main` (use it after the agent already committed).
- `/punchlist --all`: a whole-repo audit (noisier: old TODOs and base-class stubs show up too).

What the scan reports:

| Flag | Meaning |
|---|---|
| ELIDED (blocker) | a `// ... rest of the code` / `# existing code unchanged` comment where code was, with how many lines that hunk removed |
| STUB (blocker) | `throw new Error("Not implemented")`, `raise NotImplementedError`, `todo!()`, `unimplemented!()`, `panic("TODO")`, a new Python function whose body is only `pass` / `...` |
| TODO | a new TODO / FIXME / XXX / HACK comment |
| FAKE | "for now", "in a real app", "simulate", "hardcoded" comments, and `mockUsers` / `fakeData` style names in app code |
| PLACEHOLDER | lorem ipsum, `YOUR_API_KEY_HERE`, `<your-domain>`, `REPLACE_ME`, `changeme`, `example@example.com` in app code |

Abstract methods, decorated empty functions, test files (for FAKE / PLACEHOLDER), docs, `.env.example` and lock files
are skipped. The script also runs on its own, from inside a git repo:
`python3 ~/.claude/skills/punchlist/scripts/punchlist.py [--staged | --worktree | --base main | --all] [--json]`.
Python 3.8+, standard library only. Exit 1 when there is a blocker, so it also works in CI.

## Limits

- It is a pattern scan of the lines that changed, not a proof that the code works. A function that quietly returns
  a constant with no comment won't be flagged (the skill asks Claude to read the diff for that too).
- Expect some noise on `--all`: interface methods and old TODOs are listed so Claude (or you) can decide.
- Claude can only finish what it has the information for. It lists the rest instead of faking it.
- Needs git. Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
