# Lockfile-check: a Claude Code skill that keeps package.json and the lockfile in sync

Your agent runs `npm install` in a pnpm repo, or bumps a version in package.json and never reinstalls. Now there are
two lockfiles, the lockfile was made for different versions, and CI fails on `npm ci` / a frozen lockfile.
`/locksmith` reads package.json and the lockfile side by side, flags every mismatch, and has Claude delete the stray
lockfile and reinstall with your real package manager, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/lockfile-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s8/lockfile-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/lockfile-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your project and type /locksmith (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/locksmith`: checks the project in the current folder (and its workspace packages). Claude explains each finding
  in one line, proposes the fix ("delete package-lock.json, then run `pnpm install`") and waits for your yes. Then it
  runs the check again and ends with `IN SYNC` plus the CI command to prove it, or what's still open.
- `/locksmith apps/web`: a project in another folder.

It reads `package-lock.json` / `npm-shrinkwrap.json` (v1-v3), `pnpm-lock.yaml` (v5-v9), `yarn.lock` (classic and
berry) and `bun.lock`, and works out the package manager from `packageManager` in package.json or the lockfile that
was already committed.

| Flag | Meaning |
|---|---|
| TWO_LOCKFILES | lockfiles from two package managers (e.g. a new package-lock.json next to pnpm-lock.yaml) |
| WRONG_MANAGER | `packageManager` names one manager, the lockfile belongs to another |
| STRAY_LOCK | a lockfile inside a workspace package (install ran in the subfolder) |
| NOT_IN_LOCK | a dependency in package.json the lockfile doesn't have |
| VERSION_MISMATCH | package.json asks for one range, the lockfile was made for another |
| WORKSPACE_NOT_IN_LOCK | a workspace package the lockfile has never seen |
| BROKEN_LOCK | merge conflict markers, or a lockfile that can't be parsed |
| ONLY_IN_LOCK, NO_LOCKFILE, UNREADABLE (warn) | removed dep still locked, no lockfile, binary bun.lockb |

The script also runs on its own (read only):
`python3 ~/.claude/skills/locksmith/scripts/locksmith.py [PROJECT_DIR] [--json]`.
Python 3.8+, standard library only. Exit 1 when something is out of sync, so it also works in CI.

## Limits

- It compares what package.json asks for with what the lockfile records. It doesn't resolve versions or talk to the
  registry, so it can't tell you whether a range is a good idea, only whether the lockfile matches it.
- Packages pinned by `overrides` / `resolutions` / pnpm overrides are skipped in the version check. pnpm
  `catalog:` ranges are compared as written.
- yarn.lock has no per-workspace section, so ONLY_IN_LOCK isn't reported for yarn.
- `bun.lockb` (binary) isn't compared. JavaScript / TypeScript projects only. Not tested on Windows.
- Deleting and installing happen only after your yes (the skill says so, and in its default permission mode Claude Code asks before it deletes or installs).

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
