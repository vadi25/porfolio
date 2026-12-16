# Rollcall: a Claude Code skill that checks every env var your code reads

Your agent writes `process.env.RESEND_API_KEY`, the code works on your machine, and the deploy breaks because
nobody added the name anywhere. `/rollcall` lists every environment variable the code reads, checks each one against
your `.env.example`, flags secret-looking names with a public browser prefix, adds the missing names (never values)
and tells you what you still have to set on your host.

## Install (3 lines)

```bash
curl -L -o /tmp/env-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s5/env-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/env-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your project and type /rollcall (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/rollcall`: Claude runs the scan, opens each flagged line, adds the real missing names to `.env.example` with empty
  values and ends with a short report: what it added, what you must set in your `.env` and your host
  (Vercel, Fly, Railway...), and any exposed secret.
- `/rollcall --all`: also lists every name that's already present and every unused one.

What the scan reports:

| Flag | Meaning |
|---|---|
| MISSING | read in code, not in the nearest example file |
| EXPOSED | public prefix (NEXT_PUBLIC_, VITE_, REACT_APP_, EXPO_PUBLIC_...) on a name that looks secret |
| NOT_SET | documented, but not in your local `.env` files (only names are read, never values) |
| UNUSED | in the example file, never read in code |

It understands `process.env.X`, `process.env["X"]`, `const { X } = process.env`, `import.meta.env.X`, `Bun.env.X`,
`Deno.env.get("X")`, Python `os.environ[...]` / `os.environ.get` / `os.getenv`, Go `os.Getenv`, Ruby `ENV[...]` and
Rust `env::var`. In a monorepo, each folder's own `.env.example` counts for the code under it.

The script also runs on its own, from inside your project:
`python3 ~/.claude/skills/rollcall/scripts/rollcall.py` (scan) or `... rollcall.py add NAME_ONE NAME_TWO`.
Python 3.8+, standard library only. Exit 1 when something is MISSING or EXPOSED, so it also works in CI.

## Limits

- It finds env reads by pattern, not by running your code: names built at runtime (`process.env[name]`) are only
  counted as a note, and config files (docker-compose, next.config env blocks, CI yaml) aren't parsed.
- EXPOSED is a name check. It can't tell whether the value is really secret.
- Runtime and platform names (NODE_ENV, CI, VERCEL_URL, Vite's MODE...) are skipped.
- It never writes `.env` files or host settings. You set the real values yourself.
- Not tested on Windows.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
