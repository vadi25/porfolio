# Ship-check skill for Claude Code (free, MIT)

A Claude Code skill that checks your diff before you commit. Type `/preflight` and Claude Code reviews only the lines
you're about to commit for hardcoded keys and committed `.env` files, debug leftovers (`console.log`, `print`, `debugger`, `.only(`),
env vars your code now reads that `.env.example` doesn't list, source changes with no test changes, and merge-conflict markers.
It fixes the safe stuff, then tells you what's left (like rotating a key).

## Install (3 lines)

```bash
curl -L -o /tmp/shipcheck-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s1/shipcheck-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/shipcheck-skill.zip -d ~/.claude/skills/
# restart Claude Code, then type /preflight in any git repo
```

Or download [`shipcheck-skill.zip`](shipcheck-skill.zip) and unzip it into `~/.claude/skills/` (just you) or `<your-repo>/.claude/skills/` (your team).
The skill's instructions are in [`SKILL.md`](SKILL.md); the zip also contains the scanner `scripts/preflight.py` and the MIT LICENSE.

## Use

- `/preflight` checks staged changes (or all uncommitted changes if nothing is staged).
- `/preflight --base main` checks the whole branch before you open a PR.
- Claude also picks it up on its own when you say "ready to commit" or "check before I push".

The scanner also runs without Claude: `python3 ~/.claude/skills/preflight/scripts/preflight.py [--staged | --base main] [--json]`
(Python 3.8+ and git, standard library only, looks only at added lines, masks secret values, exits 1 on a blocker).

It's a regex pass plus Claude's judgment, not a full secret scanner: for a team or CI, pair it with a dedicated tool.
If it finds a real key that was already pushed, rotate the key; deleting it from the diff doesn't un-leak it.

Format follows the official Claude Code skills docs: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
