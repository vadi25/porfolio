---
name: doorman
description: Checks every npm / PyPI dependency that was added to package.json, requirements*.txt or pyproject.toml against the real registry before it gets installed. Flags packages that don't exist (made-up names), pinned versions that were never published, names one typo away from a popular package, brand-new packages, packages with almost no downloads, install scripts, deprecated packages and missing source repos. Then swaps bad ones for the real package or removes them. Use after Claude (or anyone) added dependencies, before npm/pip install, before committing a manifest change, or when the user says doorman, "check the new packages", "is this package real".
argument-hint: "[--staged | --worktree | --base main | --all | npm:<name> pypi:<name>]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/doorman.py" *) Bash(git diff *) Bash(git status *) Bash(git show *) Read Grep Glob
license: MIT
---

# Doorman: no package gets in without a check

Coding agents add dependencies from memory. Sometimes the name is made up, one letter off a popular package,
or a version that never existed. Made-up names are exactly what attackers register. Your job: check every new
dependency against the registry, and fix the bad ones before anything gets installed.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/doorman.py" $ARGUMENTS
```

- No arguments: dependencies added in staged changes if anything is staged, otherwise in all uncommitted changes
  (incl. new untracked manifests). `--base main`: everything added on this branch. `--all`: every dependency.
- `npm:<name>` / `pypi:<name>` (optionally `npm:<name>@1.2.3`, `pypi:<name>==1.2.3`): check names directly,
  e.g. a package you're about to suggest.
- Exit code 1 = at least one BLOCKER. Exit code 2 = not a git repo / bad argument: say so and stop.
- It needs network access to registry.npmjs.org, api.npmjs.org and pypi.org. UNCHECKED means it couldn't reach them:
  say so, don't treat it as a pass.

## 2. Judge every flagged package

- **NOT_FOUND**: the name was invented. Find what the code actually needs (read where it is imported) and pick the
  real, well-known package for it. If the standard library already does it, use that and drop the dependency.
- **VERSION_NOT_FOUND**: use the latest published version the scanner printed, or a version the project's other
  packages are compatible with.
- **LOOKALIKE** (blocker): almost always a typo of the popular package it names. Switch to that one. If the user really
  meant this package, they must confirm it.
- **NEW / LOW_USE / NO_REPO / INSTALL_SCRIPT / DEPRECATED** (warnings): not wrong by themselves. Say what you found.
  Prefer an established alternative when one exists; for a deprecated package, use the replacement its message names.
  An install script on a well-known package (esbuild, sharp, bcrypt...) is normal; on an unknown one it is a red flag.

Never install a package flagged as a blocker to "try it". Never use a different name you haven't checked.

## 3. Fix and verify

1. Edit the manifest (package.json / requirements / pyproject.toml) and the imports in the code to use the real package,
   or remove the dependency. If a bad package was already installed, uninstall it with the project's package manager
   and say which one, so the lockfile follows.
2. Check every replacement before you keep it: `python3 "${CLAUDE_SKILL_DIR}/scripts/doorman.py" npm:<name>` (or `pypi:`).
3. Re-run the check with this exact command (same form as step 1, so it stays pre-approved):
   `python3 "${CLAUDE_SKILL_DIR}/scripts/doorman.py" --worktree`
4. Finish with a short report:

```
DOORMAN: ALL CLEAR | n PACKAGE(S) STOPPED
Stopped:  - <name> (<flag>) -> replaced with <real package> / removed
Warnings: - <name>: <flag>, why it's fine or what you suggest
Ask you:  - anything that needs a human decision
```

Do not run installs of new packages, commit, push or open a PR unless the user asked for that in the same request.
