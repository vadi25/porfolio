# Import check: a Claude Code skill that finds the packages your code uses but never declared

Your code imports a package that happens to be on your machine (pulled in by another package, installed by hand,
hoisted in a monorepo). Nothing declares it, so a clean install, CI or the deploy breaks with "Cannot find module".
`/stowaway` lists every import in your JS/TS and Python code that package.json, requirements.txt or pyproject.toml
doesn't declare, then has Claude declare each one with your own package manager, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/import-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s11/import-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/import-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /stowaway (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/stowaway`: checks the whole repo. Claude reads each flagged import, shows a plan (the exact `pnpm add` /
  `npm install` / `uv add` command, pinned to the version you already have) and waits for your yes. Then it checks
  again and ends with `ALL ABOARD` or what's still open and why.
- `/stowaway --new`: only files you changed (add `--base main` for the whole branch).
- `/stowaway apps/api`: only one folder.

| Flag | Meaning |
|---|---|
| MISSING | not declared and not installed (or pnpm installed it only for another package): the import fails now, or the name is made up |
| UNDECLARED | installed but nothing you declared needs it: a clean install won't have it |
| TRANSITIVE | not declared, only there because a package you declared depends on it |
| DEV_ONLY | server / CLI code imports a devDependency: a production install drops it |

JS/TS: `import`, `export ... from`, `require()`, `import()` in .js/.ts/.jsx/.tsx/.mjs/.cjs/.vue/.svelte/.astro,
checked against the nearest package.json and its parents. Skips type-only imports, Node built-ins, relative
imports, tsconfig/jsconfig paths, vite-style aliases and `#` imports. Python: `import` / `from ... import` checked
against requirements*.txt, pyproject.toml (PEP 621, Poetry, uv, PDM, dependency groups), setup.cfg, setup.py and
Pipfile. Skips the standard library, your own modules, `try: import x / except ImportError` and `TYPE_CHECKING`.

The script also runs on its own (read only):
`python3 ~/.claude/skills/stowaway/scripts/stowaway.py [PATH] [--new] [--base REF] [--json]`.
Python 3.8+, standard library only (pyproject.toml needs Python 3.11+). Exit 1 on MISSING / UNDECLARED, so it also
works in CI.

## Limits

- To tell MISSING / UNDECLARED / TRANSITIVE apart it reads `node_modules` and your `.venv` / `venv`. With nothing
  installed every finding shows as UNDECLARED.
- Python import names don't always match package names (`yaml` is `pyyaml`). It knows the common ones and reads
  your virtualenv for the rest; a rare one can still be listed by mistake. Claude reads each line before acting.
- Big monorepos that rely on hoisted root packages can show a long list. Those are real (pnpm or a clean build
  would fail), but your team may accept them.
- Libraries that import optional extras lazily inside functions will show those extras.
- Not covered: Go, Rust, Ruby, Deno URL imports, imports built from variables.
- Not tested on Windows.
- Edits and installs happen only after your yes (the skill says so, and in its default permission mode Claude Code
  asks before it runs a package manager).

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
