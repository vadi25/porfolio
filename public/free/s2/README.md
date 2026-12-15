# Honest tests: a Claude Code skill that catches weakened tests

When a coding agent can't make a failing test pass, it sometimes changes the test instead: deletes an assertion,
adds a `.skip`, or flips the expected value. `/referee` checks your diff for exactly that, puts the honest test back,
and has Claude Code fix the real code instead.

## Install (3 lines)

```bash
curl -L -o /tmp/honest-tests-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s2/honest-tests-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/honest-tests-skill.zip -d ~/.claude/skills/
# open Claude Code in any git repo and type /referee (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/referee` checks staged changes (or all uncommitted changes if nothing is staged).
- `/referee --base main` checks the whole branch before you open a PR.
- Claude also picks it up when you ask "did you cheat the tests?" after it turned a red test green.

It flags: deleted test files, removed assertions, new `skip` / `xfail` / `todo` / `.only` markers, assertions whose
expected value changed, new `@ts-ignore` / `eslint-disable` / `noqa` / `type: ignore` comments, empty `catch {}` /
`except: pass`, and test or CI config that hides failures (`|| true`, `continue-on-error`, ignored test paths, a lower
coverage threshold). Claude then judges each finding, restores the weakened ones, fixes the source until the honest
test passes (or leaves it red and explains), re-runs the check and reports.

The scanner also runs on its own: `python3 ~/.claude/skills/referee/scripts/referee.py [--staged | --worktree | --base main] [--json]`.
Python 3.8+ and git, standard library only. Exit code 1 when it finds a blocker, so it also works in a pre-commit hook or CI.

## Limits

- It's a pattern pass plus Claude's judgment, not proof. A test can still be weakened in ways no regex sees;
  the skill tells Claude to read the test diff for those too, but review important changes yourself.
- Test files are found by name (`tests/`, `*.test.*`, `*_test.*`, `test_*.py`, `*Test.java` ...).
- Legit test changes (the spec really changed) get flagged too. That's on purpose: Claude has to say why.
- Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
