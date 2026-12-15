# Doorman: a Claude Code skill that checks new dependencies

Coding agents add packages from memory: sometimes a name that doesn't exist, a version that was never published,
or one letter off a popular package (exactly the names attackers register). `/doorman` checks every dependency
your agent added against the npm and PyPI registries, then has Claude Code swap the bad ones for the real package.

## Install (3 lines)

```bash
curl -L -o /tmp/dep-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s3/dep-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/dep-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your project and type /doorman (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/doorman` checks dependencies added in staged changes (or all uncommitted changes if nothing is staged).
- `/doorman --base main` checks everything added on the branch. `/doorman --all` checks every dependency.
- `/doorman npm:some-package pypi:some-package` checks names directly.
- Claude also picks it up when you ask "is this package real?" or "check the new packages".

It reads `package.json`, `requirements*.txt` and `pyproject.toml` and flags, per new package:

| Flag | Meaning |
|---|---|
| NOT_FOUND (blocker) | no package with that name on the registry |
| VERSION_NOT_FOUND (blocker) | the exact pinned version was never published |
| LOOKALIKE (blocker) | one typo away from a popular package (only a warning if it's a year+ old, linked and widely used) |
| NEW | first published less than 30 days ago |
| LOW_USE | fewer than 500 npm downloads last week |
| INSTALL_SCRIPT | the latest npm version runs preinstall / install / postinstall |
| DEPRECATED | deprecated on npm, or the latest PyPI release is yanked |
| NO_REPO | no source repository linked |

Claude then judges each one, replaces made-up and lookalike names with the real package (checking the replacement too)
or removes them, uninstalls anything bad that was already installed, re-runs the check and reports.

The checker also runs on its own: `python3 ~/.claude/skills/doorman/scripts/doorman.py [--staged | --worktree | --base main | --all] [--json]`.
Python 3.8+ and git, standard library only. Exit code 1 when it finds a blocker, so it also works in a pre-commit hook or CI.

## Limits

- It checks names, versions and registry metadata. It does not read the package's code, so a real, popular package
  can still be compromised. It's a first pass, not a malware scanner.
- npm and PyPI only. Ranges like `^1.2.0` aren't version-checked, only exact pins.
- The popular-package list for LOOKALIKE is built in (140 npm and 115 PyPI names), so typos of less famous packages aren't caught.
- Needs network access to registry.npmjs.org, api.npmjs.org and pypi.org. Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
