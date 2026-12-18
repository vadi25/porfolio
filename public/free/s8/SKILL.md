---
name: locksmith
description: Checks that package.json and the lockfile still match before you commit or push a JavaScript / TypeScript project. Flags a second lockfile from another package manager (npm install run in a pnpm, yarn or bun repo), a lockfile inside a workspace package, dependencies missing from the lockfile, version ranges the lockfile wasn't made for, a packageManager field that doesn't match the lockfile, and merge conflict markers in the lockfile. Then removes the stray lockfile and reinstalls with the project's real package manager, after the user says yes. Use after Claude (or anyone) added, removed or bumped a dependency, ran an install, or when CI fails on npm ci / a frozen lockfile, or when the user says locksmith, "check the lockfile", "lockfile out of sync".
argument-hint: "[path/to/project]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/locksmith.py" *) Bash(git status *) Bash(git diff *) Bash(git log *) Read Grep Glob
license: MIT
---

# Locksmith: package.json and the lockfile must match

CI installs from the lockfile exactly (`npm ci`, `pnpm install --frozen-lockfile`, `yarn install --immutable`,
`bun install --frozen-lockfile`) and fails when package.json asks for something the lockfile doesn't have. A second
lockfile from another package manager makes installs disagree between machines. Your job: find every mismatch,
fix it with the project's own package manager, and show that it is back in sync.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/locksmith.py" $ARGUMENTS
```

- No argument: the current folder (the project root, where package.json is). Or pass the project folder.
- The script only reads files. Exit 0 = in sync, 1 = at least one DANGER, 2 = error (no package.json, bad path):
  say what went wrong and stop.
- It prints which package manager the project uses and why (the `packageManager` field, or the one lockfile that
  was already committed). If it says UNKNOWN, ask the user which one the project uses before changing anything,
  and suggest adding `"packageManager"` to package.json so it's never a guess again.

## 2. Explain each finding in one plain line

- **TWO_LOCKFILES**: lockfiles from two package managers. The one marked `new` is usually what the agent just made.
- **WRONG_MANAGER**: `packageManager` names one manager, the lockfile belongs to another. Ask the user which is right.
- **STRAY_LOCK**: a lockfile inside a workspace package: an install ran in the subfolder instead of the root.
- **NOT_IN_LOCK / VERSION_MISMATCH / WORKSPACE_NOT_IN_LOCK**: package.json changed without a matching install.
  package.json is the source of truth: it shows what was asked for. If a version in package.json looks like a
  mistake (a downgrade nobody asked for, a typo), say so and ask instead of installing it.
- **BROKEN_LOCK**: merge conflict markers or a lockfile that can't be parsed. Don't hand-merge lockfile conflicts:
  take one side (`git checkout --theirs` or `--ours` on the lockfile, ask which) and let the install rebuild it.
- **ONLY_IN_LOCK** (warn): a dependency removed from package.json is still in the lockfile. The install cleans it up.
- **NO_LOCKFILE / UNREADABLE** (warn): say it; no lockfile means every install can resolve different versions.

## 3. Propose the fix, then wait for a yes

Show one short plan built from the script's `fix:` line, for example:

```
Delete package-lock.json (new, made by npm), then run `pnpm install` in the project root.
OK to go ahead? (yes / no)
```

**Do not delete or install anything until the user says yes.** Then:

- Delete only the lockfiles the script listed to remove (the stray ones). Never delete a lockfile marked
  `committed` without the user naming it explicitly.
- Run the install with the project's own package manager, in the project root (not in a workspace subfolder).
  No `--force`, `--legacy-peer-deps`, `--no-frozen-lockfile` or version upgrades unless the user asks.
- If the install complains about a `node_modules` folder made by another package manager, ask before removing it.
- If the install itself fails (network, registry, peer conflict), stop and show the error. Don't work around it.

## 4. Check again and report

Run the script again. End with one line:

- `IN SYNC` plus the CI command it printed (for example `pnpm install --frozen-lockfile`), and offer to run that
  command as the final proof, or
- `STILL OUT OF SYNC: <what is left and why>`.

Mention any lockfile you deleted and that the lockfile changes should go in the same commit as the package.json change.

## Notes

- Read only until the user says yes. The script never installs, deletes or edits anything.
- `overrides` / `resolutions` / pnpm overrides are respected: those packages are not reported as version mismatches.
- `bun.lockb` (binary) can't be compared: suggest `bun install --save-text-lockfile` once to switch to `bun.lock`.
