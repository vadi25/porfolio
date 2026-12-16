# Leash: a Claude Code skill that keeps the agent inside the task

You ask for one fix and the agent also renames things, reformats a module and "improves" three other files.
`/leash <task>` has Claude Code draw a fence around the files the task needs, blocks edits outside it while it
works, then checks everything that changed (including changes made through Bash) and puts stray edits back.

## Install (3 lines)

```bash
curl -L -o /tmp/scope-fence-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s4/scope-fence-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/scope-fence-skill.zip -d ~/.claude/skills/
# open Claude Code in a git repo and type /leash <your task> (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/leash fix the empty-password bug in login()`: Claude picks the smallest set of files (say `src/auth/login.py`
  and its test), shows you the fence, does the task, checks the diff and reports.
- An Edit / Write outside the fence is blocked by a hook that ships in the skill. Claude has to tell you why it needs
  the file before it widens the fence, or leave it and list it under "Noticed, not touched".
- At the end `check` compares every file with the moment the fence went up and lists anything outside it.
  Stray changes are restored exactly, including your own uncommitted work in those files.

The script also runs on its own, from inside your repo:
`python3 ~/.claude/skills/leash/scripts/leash.py start src/auth/ | check | undo --out | status | done`.
Python 3.8+ and git, standard library only. `check` exits 1 when something is outside the fence.

## Limits

- Needs a git repo. The fence only covers files inside that repo.
- The hook sees Claude's Edit / Write tools. Files changed by Bash commands aren't blocked as they happen; `check`
  catches them at the end and `undo` puts them back. Commits made during the task aren't rewritten.
- Ignored files (.gitignore) and Python caches aren't tracked.
- The hook stays registered until you `/clear` or leave the session, but it does nothing once the fence is removed.
- Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills · Hooks in skills: https://code.claude.com/docs/en/hooks

MIT licensed. Made by javiva.
