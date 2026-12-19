# README check: a Claude Code skill that makes your docs point at things that exist

Coding agents write confident READMEs: `npm run seed` when there's no seed script, `cp .env.sample .env` when the
file is `.env.example`, a link to `docs/api.md` that was never written. The next person gets stuck on step one.
`/signpost` checks every script, make target, file path, link and `#anchor` in your Markdown against the real repo,
then has Claude fix the docs to match the code, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/readme-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s12/readme-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/readme-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /signpost (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/signpost`: checks every Markdown file in the repo (changelogs skipped). Claude reads each finding, shows a plan
  (`npm run seed` -> `npm run db:seed`) and waits for your yes. Then it edits only those lines, checks again and
  ends with `SIGNPOST: ALL CLEAR` or what's still open and why.
- `/signpost --changed`: only the Markdown files you changed (add `--base main` for the whole branch).
- `/signpost docs`: only one folder or file.

| Flag | Meaning |
|---|---|
| SCRIPT_MISSING | `npm run x`, `pnpm x`, `yarn x`, `bun run x`, `npm test` / `npm start` with no such script where it runs (it tells you if another package has it) |
| TARGET_MISSING | `make x` with no such Makefile target |
| FILE_MISSING | a file or folder a command uses (`cp .env.sample .env`, `python scripts/seed.py`, `cd apps/web`, `pip install -r requirements-dev.txt`, `./setup.sh`) that isn't in the repo |
| MODULE_MISSING | `python -m yourpkg.cli` where `yourpkg` is in the repo but `cli` isn't |
| LINK_BROKEN | a relative link or image to a file that isn't there |
| ANCHOR_BROKEN | a `#section` link with no matching heading (in the same file or the linked one) |

It reads shell code blocks (bash, sh, console, no language) and inline code that starts with npm / pnpm / yarn /
bun / make. It follows `cd` within a section, a `git clone` of the repo, `cp` / `mkdir` that create files, the
workspace flags (`--filter`, `-w`, `--prefix`, `make -C`) and "from the `web` folder" right above a command.
Gitignored files (`.env`, build output) and URLs are not flagged.

The script also runs on its own (read only):
`python3 ~/.claude/skills/signpost/scripts/signpost.py [PATH] [--changed] [--base REF] [--json]`.
Python 3.8+, standard library only. Exit 1 on any finding, so it also works in CI.

## Limits

- It's a static check. It never runs the commands in your docs, so it can't tell you a script fails, only that it
  doesn't exist.
- Docs that describe a project the reader generates first (`npx create-...`), docs-site routes, and files a build
  creates can show up. Claude reads each line and marks those "fine".
- Anchors follow GitHub's heading rules. Custom heading ids from a docs framework may not match.
  MDX pages that import partials are skipped for anchors.
- Not covered: Docker Compose service names, Just/Task runners, env var names (other tools check those), external
  URLs.
- Not tested on Windows.
- Edits happen only after your yes. After that yes, Claude Code may ask once more before it re-runs the check.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
