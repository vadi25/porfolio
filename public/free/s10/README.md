# Route-auth check: a Claude Code skill that finds the API routes anyone can call

Agents add API routes fast and often skip the login check. `/keycard` lists every route, server action, webhook
and edge function in your repo, flags the ones with no login, session or token check (and admin keys or
unsigned webhooks behind them), then has Claude add the same check your other routes already use, after you
say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/route-auth-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s10/route-auth-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/route-auth-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /keycard (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/keycard`: checks every route in the repo. Claude reads each flagged one, shows a plan (add the project's
  check / verify the webhook signature / add an owner filter / mark public on purpose) and waits for your yes.
  Then it checks again and ends with `LOCKED` or what's still open and why.
- `/keycard --new`: only routes in files you changed (add `--base main` for the whole branch).
- `/keycard apps/api`: only one folder.

| Flag | Meaning |
|---|---|
| ADMIN_KEY | no check AND it uses an admin / service-role key (skips row level security) |
| NO_AUTH | no login, session or token check found |
| UNSIGNED_WEBHOOK | a webhook route that never verifies the sender |
| CHECK_MIDDLEWARE | no check in the route, but a `middleware.ts` / `proxy.ts` has one: Claude checks the matcher |
| CHECK_WRAPPER | wrapped in a function from a package: Claude checks what it does |
| OWNER? | checks login and takes an id from the URL: Claude checks it only returns your own rows |
| PUBLIC? / PUBLIC | looks public by name (health, login, sitemap) / marked `keycard: public` on purpose |
| SIGNED / AUTH | verifies a signature or secret / has a login check |

Finds routes in Next.js (app router `route.ts`, `pages/api`, `'use server'` actions), SvelteKit, Remix,
Express / Hono / Fastify / Koa, FastAPI, Flask and Supabase edge functions. It follows helpers and wrappers
into the files they're imported from (`withAuth(...)`, `requireUser()`, `CurrentUser`).

The script also runs on its own (read only):
`python3 ~/.claude/skills/keycard/scripts/keycard.py [PATH] [--new] [--base REF] [--json]`.
Python 3.8+, standard library only. Exit 1 when something is flagged, so it also works in CI.

## Limits

- It matches code patterns, it doesn't run your app. A check with an unusual name can be missed (the route shows
  as NO_AUTH and Claude reads it), and a call named like a check counts as one. Treat it as a list of leads.
- A login check is not an ownership check. OWNER? only marks routes worth reading.
- Not covered: Django, Rails, Go, GraphQL resolvers, routes registered in loops or config files.
- Test, example and docs folders are skipped. OPTIONS / HEAD handlers are skipped.
- Not tested on Windows.
- Edits happen only after your yes (the skill says so, and in its default permission mode Claude Code asks
  before it edits).
- Pairs well with the built-in `/security-review`, which reviews the whole diff.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
